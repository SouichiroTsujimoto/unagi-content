# unagi-content

[unagi](https://github.com/SouichiroTsujimoto/unagi)の記事・画像の正本です。

- `articles/<slug>.md`: frontmatterは`title`、`emoji`、`type`、`topics`だけ
- `images/`: 記事から`/images/<filename>`で参照する
- 公開切替はサイトの`/admin`。Git側に`published`は置かない
- 公開後のslug renameはしない。ファイルを消すとDBの記事・コメント・ステッカーも消える
- `main`へのpushで全量同期する。PRはdry-runだけ

接続手順はunagi側の`deploy/content-sync/README.md`。
