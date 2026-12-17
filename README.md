# IgxGrid 複数列ヘッダーへのスタイリング適用

IgxGrid の複数列ヘッダー (列グループのヘッダー) に、スタイルを適用するサンプルです。
`igx-column-group` の `headerGroupClasses` に CSS のクラス名を指定し、そのクラスの下にある見出しの要素にスタイルを指定します。
このサンプルでは、グループの見出しを緑色に、グループ配下の列の見出しを赤色にしています。

詳しい解説は、KB 記事「[IgxGrid 複数列ヘッダーへのスタイリング適用](https://kb.jp.infragistics.com/?p=512)」を参照してください。

## ポイント

- [src/app/home/home.html](src/app/home/home.html): `igx-column-group` の `headerGroupClasses` に `contact-group-column-header` を指定しています。
- [src/app/home/home.scss](src/app/home/home.scss): `contact-group-column-header` の下にある、グループの見出し (`igx-grid-thead__title`) と、列の見出し (`igx-grid-th__title`) に色を指定しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
