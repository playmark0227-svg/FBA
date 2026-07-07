# FBA（fba-sapporo.jp）静的HTMLサイト

WordPress + Elementor で構築されていた `https://fba-sapporo.jp` を、ビジュアルを完全維持したまま静的HTMLへ変換したものです。WordPress・PHP・データベースは一切不要で、どのサーバーでもそのまま公開できます。

## 公開方法

1. `site/` フォルダの中身をそのままWebサーバーのドキュメントルートにアップロードするだけです（Apache / Nginx / Xserver / さくら / Netlify / お名前.com 等どこでも可）。
2. トップページは `site/index.html` です。
3. `/contact/` のような各ページは `contact/index.html` という構成です。ディレクトリURL（末尾スラッシュ）でアクセスすると自動で `index.html` が表示されます。
4. ローカルで確認する場合は `site/` 内で簡易サーバーを立ててください：
   `python3 -m http.server` → ブラウザで `http://localhost:8000/`

## 構成

- `index.html` … トップページ
- `news/`, `case/`, `event/` … 記事（お知らせ・実績・イベント、計84件）
- `member/` … 会員企業紹介（17社）
- `contact/`, `group/`, `draft/` … 固定ページ
- `wp-content/` … 画像・CSS・JavaScript・Webフォント（すべてサイト内に同梱、外部依存なし）

## 注意（WordPressの動的機能について）

静的HTMLのため、サーバー処理が必要だった以下は**表示は元サイトと全く同じですが、動作には別途連携が必要**です：

- **お問い合わせフォーム**（`/contact/`）… 見た目は同一ですが、送信処理は元のWordPress（admin-ajax）に依存していたため、そのままでは送信できません。Formspree・Googleフォーム・自前のメール送信スクリプト等への接続が必要です（ご希望あれば対応します）。
- **Facebookページ埋め込み**（一部の実績ページ）… facebook.com から読み込むため、インターネット接続時は元サイト同様に表示されます。
- **SNSシェアボタン（AddToAny）** … 各社CDNから読み込み、オンラインで正常動作します。

## ビジュアル検証

全111ページについて、元のライブサイトと静的版を同一条件でスクリーンショット撮影し、ピクセル単位で比較（間違い探し）済みです。全ページで一致を確認しています。
