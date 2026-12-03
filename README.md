# Shall 建築映像ポートフォリオ（GitHub → Vercel 公開用）

このフォルダの中身を、そのままGitHubリポジトリに入れるだけで公開準備ができます。

## ファイル
- `index.html` … サイト本体（写真は全部入り）。OGP・ファビコン・canonical・構造化データ設定済み
- `og-image.jpg` … OGP画像（1200×630、公式ロゴ入り、URL共有時のプレビュー用）
- `favicon.png` / `favicon-32.png` / `apple-touch-icon.png` … ファビコン一式（公式Sマーク）
- `logo-wordmark.png` … 公式ロゴ（白文字版・ダーク背景用。ヘッダー／フッターで使用）
- `logo-mark.png` … 公式Sマーク単体
- `logo-wordmark-black.png` … 公式ロゴ（黒文字版・明るい背景用、予備）
- `sitemap.xml` / `robots.txt` … SEO用ファイル

## Google Search Console（未実施・任意）
1. search.google.com/search-console で「ドメインプロパティ」に `shall-arch.com` を追加
2. 所有権確認は、表示されるTXTレコードを Vercel の Domains → shall-arch.com → DNS Records に追加
3. 確認後、サイトマップ `https://www.shall-arch.com/sitemap.xml` を送信

## 公開手順
1. GitHubで新しいリポジトリを作成（例：`shall-architecture-portfolio`、Public）
2. このフォルダの `index.html` と `README.md` をリポジトリにアップロード
3. Vercel（vercel.com）に登録し、「Add New → Project」からこのリポジトリを選んで Import → Deploy
4. 発行されたURLで表示を確認
5. 独自ドメインは Vercel の「Settings → Domains」から取得・接続

## 更新方法
- 内容の変更はLuke（Muse）が行い、新しい `index.html` を渡します
- GitHub上でファイルを差し替えると、Vercelが自動で再公開します
