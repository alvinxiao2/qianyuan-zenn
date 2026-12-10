# qianyuan-zenn

Zenn 記事のソースリポジトリ（GitHub 連携デプロイ用）。

## 構成

```
articles/   記事（1ファイル1記事、ファイル名 = slug）
books/      本（ディレクトリ = slug、config.yaml + 章ファイル）
```

## 記事の追加

`articles/<slug>.md` を作成。slug は 12〜50 文字の英小文字・数字・ハイフン・アンダースコア。

```yaml
---
title: "記事タイトル"
emoji: "🛠"
type: "tech"        # tech / idea
topics: ["unity", "mcp"]
published: false    # true にすると公開
---
```

## 本の追加

`books/<slug>/config.yaml` と章ファイル（`01-xxx.md` など）を作成。

## デプロイ

Zenn ダッシュボード → Deploys でこのリポジトリを連携。`published: true` の記事のみ公開される。

<!-- deploy trigger 2026-12-10T09:1x -->
