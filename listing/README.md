# App Store リスティング用の画像(配信専用)

`03_開発/ks-receipt/docs/assets/listing/` の生成物を、App Store リスティングへ
アップロードするために公開配信しているコピー。

Shopify のリスティング編集フォームにはローカルファイルを直接渡せないため
(claude-in-chrome の file_upload は「ユーザーが共有したファイル」しか受け付けず、
ローカルサーバーへの fetch は Chrome の Private Network Access で遮断される)、
GitHub Pages の CORS 許可(`Access-Control-Allow-Origin: *`)を使って
ページ内 fetch → File 化 → input 注入する経路に載せている。

**原本はアプリ側リポジトリ**。ここは手で編集せず、`npm run listing:all` で
再生成したものをコピーすること。

`2026-10-16/` の2枚(特集メディア・購入者ページ)は、事業ドキュメント側
`shopify-receipt/05_集客/リスティング改訂案_2026-10-16/` の生成スクリプトで作ったもの
(領収書の紙面は本番と同じ `generateReceiptPdf()` で生成)。

`2026-12-23/screenshot-setup.png` は、初期設定の手順の画像(デスクトップの1枚目)。ks-receipt の
設定の画面と「お客様が使うリンクを置く」の部品をそのまま描き、見本の PDF は本番と同じ
`buildSettingsSample()` で作った。

`2026-12-23/1-feature.png`、`3-buyer.png`〜`7-accounting.png` は、特集メディアとデスクトップの2〜6枚目、
`8-phone-buyer.png`〜`10-phone-history.png` はモバイルの1〜3枚目(番号は掲載ページで並ぶ順)。ks-receipt の画面の部品に見本のデータを入れて描き、書類は本番と同じ
PDF の関数で作った。
