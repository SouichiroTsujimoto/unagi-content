---
title: "unagiへようこそ"
emoji: "🍣"
type: "tech"
topics: ["Go", "Zenn", "ブログ"]
---

個人用の技術ブログ **unagi** の最初の記事です。

記事リポジトリの `articles/` にMarkdownを置き、`title` / `emoji` / `type` / `topics` を書きます。公開切替は管理画面で行います。

## できること

- 記事一覧・詳細・トピック(タグ)絞り込み
- `/feed.xml` と `/sitemap.xml`
- GitHub ActionsからPostgresへ全量同期

## Markdownの例

通常の強調や `インラインコード` に加え、コードブロックも使えます。

```go
package main

import "fmt"

func main() {
	fmt.Println("hello, unagi")
}
```

### Zenn風のメッセージ

:::message
これは情報メッセージです。Zennの `:::message` 記法に対応しています。
:::

:::message alert
注意が必要な内容は `alert` を付けます。
:::

### 折りたたみ

:::details 詳細を開く
ここに補足を書けます。
:::

画像はZennと同じく `/images/...` で参照します。

> 静かな技術ノートを、ひとつのバイナリで。
