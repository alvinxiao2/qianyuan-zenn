---
title: "Go製ゲートウェイで reasoning_content が消えるまで — レーン分岐と io.EOF の段組み"
emoji: "🧠"
type: "tech"
topics: ["go", "openai", "llm", "ai"]
published: true
---

## 思考ログが空のまま、課金だけが増える

Claude Code や OpenAI 互換クライアントを Go 製ゲートウェイ経由で安価なモデルに向ける。応答は正常に流れてくる。しかし思考パネルは空のまま、使用量集計では reasoning トークンがゼロ。クライアントは「モデルが指示を無視した」と判断して同じプロンプトを再送し、課金だけが積み上がる。

推論は最初からストリームの中にあった。キー名が違っただけだ。

これは `luqman-v1/9router-go` で実際に修正された不具合の記録である。マージコミットは `d40a815c5453ded7f836b03587403941051579c8`（PR #2170、#2149 をクローズ）。原因は2つ重なっていた。共有ヘルパーを通らないレーンと、最終読み取りの扱いを誤ったリーダーである。

## 同じ思考に対する2つのワイヤー形式

OpenAI 互換クライアントは `delta.reasoning_content` を読む。一方、一部のベンダーは `delta.reasoning` で流し、あるいは `delta.reasoning_details[]` に文字列または `{text}` / `{content}` オブジェクトの配列として入れてくる。

ゲートウェイには既に変換関数があった。`internal/proxy/executor/opencode_reasoning.go` の `liftReasoningAliasesPayload` である。挙動は3点に要約できる。

- ペイロードに `"reasoning` が含まれなければ、パースせずそのまま返す
- すでに空でない `reasoning_content` を持つ delta は触らない
- それ以外は `reasoning_content` → `reasoning` → `reasoning_details[]` の順でテキストを組み立て、**追加**する。元の別名は残す

最後の性質が重要だ。これはリネームではない。ベンダー別名を読むクライアントは動き続け、正規フィールドを読むクライアントが動き始める。

汎用パススルー・レーンはこの関数を呼んでいた。OpenDesign の chat レーンは呼んでいなかった。

## 原因1：レーンが自力でボディを書いていた

`internal/proxy/executor/opendesign.go` の `forwardOpenDesignLane` は、共有パススルーを通さない。ステータスコードを書いた後、上流のボディをそのままクライアントへコピーしていた。

```go
w.WriteHeader(resp.StatusCode)
if _, err := io.Copy(w, resp.Body); err != nil {
    return fmt.Errorf("opendesign write response: %w", err)
}
```

修正はリーダーを包むだけだが、条件は狭い。

```go
var body io.Reader = resp.Body
if lanePath == openDesignChatPath && resp.StatusCode == http.StatusOK &&
    strings.Contains(resp.Header.Get("Content-Type"), "text/event-stream") {
    body = &ssePayloadPatchReader{src: resp.Body, patch: liftReasoningAliasesPayload}
}
if _, err := io.Copy(w, body); err != nil {
```

必要な条件は3つ揃って初めて成立する。chat レーンであること、上流が 200 を返したこと、本文が実際にイベントストリームであること。Responses レーンは独自のワイヤー形式を持つため書き換えない。エラーボディを SSE として解釈しないためのガードでもある。

ここで得られる教訓は「ヘルパーを呼べ」ではない。**共有ヘルパーは、呼んでいるレーンの中でしか共有されない**ということだ。あるレーンがバイト列の書き込みを自前で持った瞬間、下流で行われていた書き換えは、その writer に付け直さない限り静かに消える。クラッシュもログも出ない。フィールドがただ存在しないだけになる。

## 原因2：EOF はレコード境界ではない

2つ目は SSE パッチリーダーに潜んでいた潜在バグで、ストリーム処理を書く人にとってこちらの方が示唆が大きい。

リーダーは上流のバイトを溜め、改行で分割し、`data: ` で始まる行ごとにパッチを当てる。EOF ではこうしていた。

```go
r.eof = true
if len(r.pending) > 0 {
    r.out = append(r.out, r.patchLine(r.pending)...)
    r.pending = nil
}
```

`patchLine` は**1行**を前提にしている。しかし `io.Reader` は `n > 0` と `io.EOF` を同じ呼び出しで返してよい。小さなバッファ済みボディはまさにそうなる。このとき `pending` は1行ではなく、残り全部——複数の `data:` ペイロードが連結された塊——である。

結果として何が起きるか。

1. `data: ` の前方一致は最初のペイロードにしか当たらない
2. 複数の JSON オブジェクトと空行を含む塊に対して JSON デコードを試みる
3. デコードに失敗し、関数は入力をそのまま返す

つまり、複数行からなる末尾のペイロードはすべて未パッチで通過する。短いストリームが1〜2回の読み取りに収まる場合、それはストリームの大半に相当する。

修正は末尾処理を分割ループの**後ろ**へ移し、行単位で当てる。

```go
// A last read can carry its EOF with the final bytes. That tail is
// still a line (or several): patch it here, never as one blob, or a
// multi-line tail passes through unpatched.
if r.eof && len(r.pending) > 0 {
    r.out = append(r.out, r.patchLine(r.pending)...)
    r.pending = nil
}
```

同じ2行で、位置だけが違う。そして位置がバグの本体だった。`io.Reader` は最終 `Read` がレコード境界で止まることを約束しない。フレーム付きプロトコルを書き換えるミドルウェアは、「データ付き EOF」をまずデータとして扱い、その後に EOF として扱わなければならない。

## 汎用化がバグを露出させた

リーダーは以前、特定ベンダーの名前を持ち、特定のパッチャーに直結していた。

```go
type mistralVibeSSEPatchReader struct {
    src     io.Reader
    pending []byte
    out     []byte
    patcher *mistralVibeStreamPatcher
    eof     bool
}
```

PR #2170 はこれを `ssePayloadPatchReader` に改名し、具体型を関数に置き換える。

```go
type ssePayloadPatchReader struct {
    src     io.Reader
    pending []byte
    out     []byte
    patch   func([]byte) []byte
    eof     bool
}
```

Responses ブリッジは `patch: (&mistralVibeStreamPatcher{}).Process` で従来の挙動を保ち、OpenDesign の chat レーンは `patch: liftReasoningAliasesPayload` を得る。1つのリーダー、2つの呼び出し地点、両方に効く1つの末尾修正である。

ここが本当の収穫だった。末尾バグは元のリーダーにも存在していたが、Mistral レーンでは複数ペイロードの末尾がほとんど発生しないため、表面化しなかった。汎用化によって、バグが到達可能な経路に載った。

## SSE をもう一段だけ分解する

ここで扱っているのは `text/event-stream`、つまり行指向のプロトコルである。1イベントは `data: ` で始まる1行（または複数行）と空行で構成され、JSON はその行の中身だ。プロキシがやることは単純に見える。行を取り出し、`data: ` を剥がし、JSON をデコードし、フィールドを足し、再エンコードして戻す。

しかし実際のストリームは、この「行」が読み取り境界と一致しない。上流は 4KB のバッファで書くかもしれないし、TCP の分割は任意の位置で起きる。リーダーは必然的に「途中まで読めた行」を保持し、次の読み取りと連結する必要がある。`pending` バッファはそのためのものだ。

問題は、この保持ロジックが「通常の読み取り」と「最終読み取り」で同じ形をしていないことにある。通常時は改行を見つけるたびに行を切り出してパッチを当てる。最終時だけは、残りをまとめて渡していた。プロトコルが行指向であることを知っているコードが、最後の1回だけ行指向を忘れている。

さらに厄介なのは、この手の不具合が**上流のバッファサイズに依存して出たり出なかったりする**点だ。開発環境では1回の読み取りに収まって再現し、本番では分割されて出ない、あるいはその逆。再現条件を「短いストリーム」と表現したのはそのためで、モデルの種類やプロバイダの違いではない。

## 影響範囲をどう見積もるか

この不具合の影響は「思考が見えない」だけでは終わらない。OpenAI 互換クライアントの多くは、`reasoning_content` の有無で後続の挙動を変える。

- 思考が空なら、モデルが指示を読み落としたと判断して再試行する実装がある
- 使用量集計が `reasoning_content` を基準にしている場合、課金対象のトークン数が実際とずれる
- エージェント型のクライアントでは、思考が無いことを「推論ステップの失敗」と解釈してフォールバックモデルへ切り替えるものもある

つまり症状は表示だけではなく、**再試行とモデル選択という行動の変化**として現れる。ストリームの1フィールドを落とす修正が、課金と品質の両方に効いてしまう理由がここにある。

## テストが固定した4つの性質

追加された `opendesign_lift_reasoning_test.go` は130行、4つのテストで構成される。

1. **chat レーンで別名が昇格する** — `"reasoning_content":"hmm"` が現れ、かつ `"reasoning":"hmm"` が残り、`[DONE]` の枠組みが壊れていないこと
2. **別名を含まないストリームはバイト単位で同一** — パースも再エンコードも空白変更も起きないこと
3. **Responses レーンは昇格しない** — 独自形式のままパースできること
4. **EOF 付き末尾読み取りがパッチされる** — `n>0` と `io.EOF` を同時に返すリーダーで、2つ目のバグを直接再現する

4番目はそのまま盗む価値がある。フィクスチャは数行で、コードレビューでは確実に捕まらない類の規則を固定できる。

## ゲートウェイ運用者向けチェックリスト

- **writer を全部数える** — 応答経路ごとに「この地点より後でどんな書き換えが走るか」を問う。自前の `io.Copy` を持つレーンには何も走っていない
- **別名は追加であって置換ではない** — 正規フィールドを足し、ベンダー別名は消さない
- **フレーム化していないバッファをパッチしない** — データ付き EOF は正常系。行単位で処理し、残りも行単位で流す
- **マーカーが無ければ何もしない** — JSON デコード前の部分文字列チェックが、reasoning を含まない大多数のチャンクのホットパスを守る
- **Content-Type とステータスで絞る** — エラーボディや非 SSE 応答の書き換えは、修正を障害に変える最短経路である

マージされた差分は小さい。あるファイルで16行、別で12行、さらに3行、加えてテスト。しかし取り除かれた障害は小さくない。空の思考パネルは「モデルが推論をやめた」状態と区別がつかず、利用者は同じリクエストをもう一度課金して確かめる。

もう一点、設計上の示唆を残しておきたい。今回の修正は「共有関数を呼ぶようにした」のではなく、「レーンがバイト列の所有権を持つ場所に、書き換えを付け直した」。プロキシを多機能化していくと、応答の書き込み経路は必ず分岐する。分岐ごとに `io.Copy` が生え、そのたびに共通処理の適用範囲が静かに狭くなる。新しいレーンを追加するときは、コードを書く前に「この writer より後で何が走るか」を列挙する。それができないなら、そのレーンはまだ設計途中だ。

---

*同じようなストリーム書き換えを追っているなら、マージ済みコミット [`d40a815`](https://github.com/luqman-v1/9router-go/pull/2170) の差分は一息で読める長さだ。*

参考：https://qianyuan.ltd/?src=zenn
