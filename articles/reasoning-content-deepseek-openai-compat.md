---
title: "OpenAI 互換プロバイダで reasoning_content が消える — DeepSeek thinking + tools の 400 をソースコードから追う"
emoji: "🧠"
type: "tech"
topics: ["deepseek", "openai", "llm", "claude", "python"]
published: true
---

## はじめに：2 ターン目だけ落ちる

DeepSeek の thinking モデルを OpenAI 互換クライアント経由で tools と組み合わせると、1 ターン目は通るのに 2 ターン目で 400 が返る。メッセージは概ね次のとおり。

```
Error code: 400 - {"error":{"message":"thinking is enabled but reasoning_content is missing in assistant tool call message","type":"invalid_request_error"}}
```

疑うべきはモデル側やプロキシ側ではなく、クライアント側の「メッセージ再構築」工程であることが多い。題材は Mirascope の OpenAI 互換レイヤー（commit `ab2486e6dbdc`）だが、同じ構造は他の互換クライアントにも当てはまる。

## 何が起きているか

DeepSeek の thinking モードでは assistant メッセージに `reasoning_content` が付く。tools 併用時、2 ターン目には直前の assistant メッセージ（tool_calls を含む）をそのまま積み直す必要がある。ここで `reasoning_content` が欠けると、サーバーは「thinking を有効にしたのに reasoning が無い」と判断して 400 を返す。

失敗条件は 3 つ揃ったときだ。thinking が有効、tools を使っている（assistant メッセージを往復させる）、そして往復の途中で `reasoning_content` が脱落する。3 つ目がクライアントの責任範囲になる。

## 高速パスの条件が純正 OpenAI に固定されている

Mirascope のエンコード処理は `python/mirascope/llm/providers/openai/completions/_utils/encode.py` にある。assistant メッセージの変換は `_encode_assistant_message` が担当し、冒頭に「raw をそのまま流用する」高速パスがある。

```python
if (
    message.provider_id in ("openai", "openai:completions")
    and message.provider_model_name
    == model_name(model_id=model_id, api_mode="completions")
    and message.raw_message
    ...
):
    return cast(..., message.raw_message)
```

条件の 1 行目が効いている。`provider_id` が `openai` または `openai:completions` のときだけ、サーバーから返ってきた raw をそのまま返す。`atlascloud`、`together`、`openrouter`、そして今回の DeepSeek 系互換プロバイダは、すべてこの条件で false になる。

結果として処理は 216 行目以降の「再構築」ブランチに落ちる。

## 再構築ブランチは content part しか見ていない

再構築側は、メッセージを content part の配列として組み直す。対象は `text`、`tool_call`、`thought` の 3 種類だけだ。

```python
for part in message.content:
    if isinstance(part, Text):
        ...
    elif isinstance(part, ToolCall):
        ...
    elif isinstance(part, Thought):
        ...
```

ここに `reasoning_content` は登場しない。そもそも Mirascope のメッセージモデルにおいて `reasoning_content` は content part ではない。サーバーが返した raw の中にしか存在しないフィールドで、再構築の対象外に置かれている。

したがって、互換プロバイダ経由では次の順序で情報が失われる。

1. 1 ターン目のレスポンスに `reasoning_content` が含まれる
2. 2 ターン目のリクエスト組み立てで再構築ブランチに入る
3. content part だけを並べ直すので `reasoning_content` が写されない
4. サーバーが 400 を返す

「モデルが壊れている」のではなく、「クライアントが 1 フィールド落としている」だけだ。この違いが回避策の選び方に直結する。

## 最小の修正：provider を渡して、同一 provider のときだけコピーする

方針は 2 つ。高速パスの条件を広げるか、再構築ブランチで `reasoning_content` を明示的に写すか。現実的なのは後者だ。raw を丸ごと流用するとプロバイダごとの差分（キー名の揺れ、余計なフィールド）まで送ることになり、別の 400 を招く。

エンコーダに送信先の provider を渡し、「そのメッセージが同じ provider 由来のときだけ」コピーする。

```diff
 def _encode_assistant_message(
-    message: AssistantMessage, model_id: OpenAIModelId, encode_thoughts_as_text: bool
+    message: AssistantMessage,
+    model_id: OpenAIModelId,
+    encode_thoughts_as_text: bool,
+    provider_id: str,
 ) -> openai_types.ChatCompletionAssistantMessageParam:
@@
     if tool_call_params:
         message_params["tool_calls"] = tool_call_params
 
+    raw = message.raw_message
+    if (
+        isinstance(raw, dict)
+        and isinstance(raw.get("reasoning_content"), str)
+        and message.provider_id == provider_id
+    ):
+        message_params["reasoning_content"] = raw["reasoning_content"]
```

`message.provider_id == provider_id` の比較が要点だ。ある provider で生成したメッセージを別の provider に送り直すケース（フォールバックやモデル切り替え）では false になり、コピーしない。reasoning の形式はプロバイダ間で互換が保証されていないので、意図的にそうしている。

呼び出し側では `_encode_assistant_message` の全呼び出しに `provider_id` を渡す。非ストリーミングとストリーミングの両経路があり、片方だけ直すと「ストリーミングのときだけ 400」という分かりにくい挙動になる。

## ストリーミング経路も同じ穴を持つ

ストリーミングでは delta を積み上げて最終 assistant メッセージを組み立てるが、この処理が `reasoning_content` を捨てている実装をよく見る。

典型的には`delta.content` と `delta.tool_calls` だけを連結し、`delta.reasoning_content` を無視するコードだ。結果として、非ストリーミングでは通るのにストリーミングでは 2 ターン目に落ちる。

切り分けは単純で、1 ターン目のレスポンスをログに落とし `reasoning_content` の有無を見る。存在するのに 400 が出るなら再構築で落ちている。存在しないなら thinking の指定自体が届いていない。

## この修正が効かないケース

以下のいずれかに該当するなら、このパッチでは解決しない。

- **サーバーが `reasoning_content` を返していない**：thinking の有効化パラメータがプロキシで落ちている。クライアント側をいくら直しても無駄で、プロキシの設定を見る必要がある。
- **プロバイダが `reasoning_content` を別名で返している**：`reasoning`、`thinking`、`reasoning_details` など、実装ごとに名前が揺れる。raw のキー名を実際に確認してから写す対象を決める。
- **プロバイダが reasoning の再送を仕様として拒否する**：一部のゲートウェイは、assistant メッセージ内の reasoning フィールドを検証で弾く。この場合はフィールドを落とすのではなく、リクエストから除外する設定が必要になる。
- **モデル切り替えを跨いでいる**：DeepSeek で生成した reasoning を別モデルへ送っている。形式が違うので再送すべきではない。

## やってはいけないこと

- **raw を無条件に流用する**：プロバイダ固有の余計なフィールドまで送ることになり、別の 400 を招く。
- **`reasoning_content` を空文字で埋める**：存在だけ満たしても検証は通らず、「reasoning が空のまま tool call した」という別エラーになる。
- **1 ターン目だけテストして完了とする**：必ず 2 ターン目以降で出る。tools を 2 回以上呼ぶシナリオで確認する。
- **片方の経路だけ直す**：ストリーミングと非ストリーミングの両方に呼び出しがある。片方だけの修正は必ず再発する。

## 確認の手順

修正後の確認は 3 点。1 ターン目の生レスポンスに `reasoning_content` があること、2 ターン目のリクエストボディに直前 assistant メッセージの `reasoning_content` が含まれること、2 ターン目が 200 で返り 3 ターン目も通ること。2 番目は HTTP デバッグログかエンコード直後の dict 出力で見る。ここを見ずに終わらせると、別プロバイダに切り替えた瞬間に再発する。

## 最後に

`reasoning_content` の消失は、モデルの不具合ではなく再構築ロジックの穴であることが多い。高速パスが純正 OpenAI に固定され、互換プロバイダは fallback の再構築に落ち、そこで content part 以外が写されない。直すときは「どの provider 由来か」を条件に入れる。入れないと、モデル切り替えやフォールバックで別の事故になる。
