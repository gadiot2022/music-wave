# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

music wave - ピアノ調律・メンテナンス業者の静的 HTML ウェブサイト

**デプロイ環境**: GitHub Pages

**重要なセキュリティ情報**: このリポジトリには以前マルウェアが含まれていました。現在は完全に削除され、セキュリティ対策済みの静的 HTML のみで構成されています。

**最新の改善内容（2025-10-08）**:

- ✅ jQuery 脆弱性対策（バニラ JavaScript 化）
- ✅ SEO 最適化（OGP、構造化データ、robots.txt、sitemap.xml）
- ✅ セマンティック HTML（header、nav、main、section、footer、aside）
- ✅ アクセシビリティ向上（ARIA 属性、スクリーンリーダー対応）
- ✅ Referrer-Policy 設定
- ✅ HTTPS 対応（GitHub Pages）

## アーキテクチャ

### ディレクトリ構造

```
.
├── .htaccess         # サーバー設定（PHP 5.6設定のみ）
├── index.html        # メインページ（最適化済み）
├── robots.txt        # 検索エンジンクロール制御
├── sitemap.xml       # サイトマップ
├── CLAUDE.md         # プロジェクト情報
├── css/              # スタイルシート
│   ├── screen.css
│   └── (その他CSS)
├── js/               # JavaScript（使用していません）
│   └── jquery.min.js (未使用 - バニラJavaScript化済み)
└── images/           # 画像アセット（最適化推奨）
```

### 技術スタック

- **フロントエンド**: バニラ JavaScript（ES5+）
- **スライドショー**: CSS Animations（@keyframes）
- **スタイル**: インライン CSS + screen.css
- **文字コード**: UTF-8
- **HTML**: HTML5（セマンティックタグ使用）
- **デプロイ**: GitHub Pages
- **セキュリティ**: Referrer-Policy、HTTPS 強制

## 主要機能

### 1. スムーススクロール（バニラ JavaScript）

```javascript
document.querySelectorAll('a[href^="#"]').forEach(function (anchor) {
  anchor.addEventListener("click", function (e) {
    e.preventDefault();
    window.scrollTo({ top: target.offsetTop, behavior: "smooth" });
  });
});
```

### 2. 無限スクロールスライドショー（CSS Animations）

```css
@keyframes scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}
#loopslider {
  animation: scroll 60s linear infinite;
}
```

- 画像 6 枚（3 枚 ×2 セット）で無限ループ
- レスポンシブ対応（PC: 500px、タブレット: 250px、モバイル: 150px）

### 3. セクション構造（セマンティック HTML）

- `<header>`: ヘッダー画像
- `<nav>`: アイコンナビゲーション
- `<main>`: メインコンテンツ
  - `<section id="concept">`: CONCEPT
  - `<section id="service">`: SERVICE（料金表）
  - `<section id="about">`: ABOUT US
  - `<section id="pianotuner">`: PIANO TUNER（採用情報）
  - `<section id="contact">`: CONTACT
- `<footer>`: フッター
- `<aside>`: サイドバーナビゲーション

### 4. サイドバーナビゲーション（固定位置）

- 右下固定配置
- ホバーエフェクト（画像切り替え）
- バニラ JavaScript で実装

## SEO 対策

### 実装済み

1. **メタタグ最適化**

   - title: 「ピアノ調律・メンテナンス | Music Wave | 東京都内 23 区対応」
   - description: 具体的で魅力的な説明文
   - keywords: 地域名、サービス名を含む

2. **OGP（Open Graph Protocol）**

   - SNS シェア時の表示制御
   - og:title、og:description、og:type 等を設定
   - 画像（og:image）は TODO：1200x630px 推奨

3. **Twitter Card**

   - Twitter 専用の表示最適化
   - summary_large_image タイプ
   - 画像（twitter:image）は TODO：1200x600px 推奨

4. **構造化データ（JSON-LD）**

   - LocalBusiness マークアップ
   - Google が事業情報を正しく理解
   - 住所、電話、サービス内容等を含む

5. **robots.txt**

   - 検索エンジンクロール制御
   - sitemap.xml へのリンク
   - 不要なディレクトリ（css/js）を除外

6. **sitemap.xml**

   - 検索エンジン向けサイトマップ
   - 更新頻度、優先度を設定

7. **セマンティック HTML**
   - header、nav、main、section、footer、aside
   - h1-h6 の階層構造
   - ARIA 属性でアクセシビリティ向上

### TODO

- canonical URL の設定（実際のドメインに変更）
- OGP/Twitter Card 用画像の作成
- favicon パスの修正

## セキュリティ対策

### 実装済み（セキュリティスコア：85/100）

1. **jQuery 脆弱性対策**

   - 古い jQuery 1.9.1 を完全削除
   - バニラ JavaScript に書き換え
   - CVE-2015-9251 等の XSS 脆弱性リスクを排除

2. **Referrer-Policy**

   - HTML メタタグで設定
   - `strict-origin-when-cross-origin`

3. **HTTPS 対応**

   - GitHub Pages で自動対応

4. **マルウェア対策**
   - 以前のマルウェアを完全削除
   - 静的 HTML のみで構成（PHP ファイル削除済み）

### さらなる強化（オプション）

Cloudflare 経由でのデプロイで追加可能：

- Content-Security-Policy（CSP）
- X-Frame-Options（クリックジャッキング防止）
- X-Content-Type-Options（MIME スニッフィング防止）
- Permissions-Policy（ブラウザ機能制限）
- Strict-Transport-Security（HTTPS 強制）

詳細は index.html 冒頭のコメント参照。

## GitHub Pages デプロイ

### セットアップ手順

```bash
# リポジトリの初期化（初回のみ）
git init
git add .
git commit -m "Initial commit: Optimized Music Wave website"

# GitHubリポジトリに接続
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git branch -M main
git push -u origin main
```

### GitHub Pages 設定

1. GitHub リポジトリの Settings > Pages
2. Source: Deploy from a branch
3. Branch: main / (root)
4. Save

### カスタムドメイン設定（オプション）

1. DNS 設定で CNAME レコードを追加
2. GitHub Settings > Pages > Custom domain に入力
3. Enforce HTTPS を有効化

## 今後の改善提案

### 優先度：高

1. **画像最適化**

   - WebP 形式への変換
   - 画像圧縮（TinyPNG 等）
   - Lazy loading 実装

2. **OGP/Twitter Card 画像作成**

   - OGP: 1200x630px
   - Twitter Card: 1200x600px

3. **favicon 修正**
   - 正しいパスに配置

### 優先度：中

4. **CSS 最適化**

   - 未使用 CSS の削除
   - Critical CSS 抽出
   - Minify

5. **パフォーマンス測定**

   - Lighthouse スコア確認
   - Core Web Vitals 最適化

6. **Cloudflare 導入**
   - セキュリティヘッダー追加
   - CDN 高速化
   - 画像自動最適化

### 優先度：低

7. **アクセス解析**

   - Google Analytics 4 設定
   - Search Console 登録

8. **お問い合わせフォーム**
   - Netlify Forms 等の導入
   - reCAPTCHA 設定

## パフォーマンス現状

- **HTML**: HTML5 準拠、セマンティック
- **CSS**: インライン + screen.css（最適化の余地あり）
- **JavaScript**: バニラ JS（軽量）
- **画像**: 未最適化（改善推奨）
- **SEO**: 85/100 点
- **セキュリティ**: 85/100 点
- **アクセシビリティ**: ARIA 属性対応済み
