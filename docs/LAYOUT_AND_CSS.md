# EmDashサイトのレイアウトとCSS管理

更新日 2026年12月16日 ｜ EmDash 1.8.0 / Astro 7.5.2 / Cloudflare Workers

**本文の幅と余白はページまたはセクションごとに選びます。** [Base.astro](../src/layouts/Base.astro) は全幅の `main` を提供し、[global.css](../src/styles/global.css) が共通のレイアウト用クラスを定義します。現在の8つのページテンプレートでは、各ページが本文に `container page-content` を指定しています。

以前はGalleryにだけヘッダーやフォントの指定があり、記事一覧との間で表示に差がありました。現在は各ページが同じヘッダーと基本スタイルを利用します。公開ページ用のCSSは管理画面から独立しています。

## 1. デザインを変更するときに開くファイル

| 変更内容 | 対象ファイル |
|---|---|
| フォント、文字色、最大幅、余白の基準値 | [variables.css](../src/styles/variables.css) |
| ブラウザ既定の余白、画像のはみ出し対策 | [reset.css](../src/styles/reset.css) |
| ページ見出し、本文の書体・行間 | [typography.css](../src/styles/typography.css) |
| 横幅・左右余白と上下余白の計算 | [global.css](../src/styles/global.css) |
| 公開ページのHTML、SEO、EmDash連携 | [Base.astro](../src/layouts/Base.astro) |
| ロゴ、ナビゲーション、検索欄の配置 | [Header.astro](../src/components/layout/Header.astro) |
| ギャラリーの画像、名前、説明、カラム数 | [Gallery.astro](../src/components/works/Gallery.astro) |
| ギャラリーのデータ取得、ページ内の配置 | [works/gallery.astro](../src/pages/works/gallery.astro) |
| 記事一覧の間隔、記事1件の見た目 | [PostList.astro](../src/components/posts/PostList.astro) / [PostCard.astro](../src/components/posts/PostCard.astro) |
| 公開日、カテゴリー・タグのリンク | [PostDate.astro](../src/components/posts/PostDate.astro) / [TermLinks.astro](../src/components/posts/TermLinks.astro) |
| ページ送り、記事下のウィジェット | [Pagination.astro](../src/components/posts/Pagination.astro) / [PostSidebar.astro](../src/components/posts/PostSidebar.astro) |

## 2. ディレクトリと担当範囲

```text
src/
├── layouts/
│   └── Base.astro
├── styles/
│   ├── global.css
│   ├── variables.css
│   ├── reset.css
│   └── typography.css
├── components/
│   ├── layout/Header.astro
│   ├── works/Gallery.astro
│   └── posts/
│       ├── PostList.astro
│       ├── PostCard.astro
│       ├── PostDate.astro
│       ├── TermLinks.astro
│       ├── Pagination.astro
│       └── PostSidebar.astro
├── pages/                     URL、データ取得、ページ構成
├── utils/site-identity.ts     サイト名やロゴの解決
├── live.config.ts             EmDashローダーの登録
└── worker.ts                  Workersのエントリーポイント
```

### BaseとHeader

Baseはサイト設定と `primary` メニューを取得し、キャッシュが有効なら両方の `cacheHint` を登録します。ページから受け取ったメタ情報とコンテンツ参照を `createPublicPageContext` に渡します。本文の外側にはEmDashの出力位置を維持しています。

```text
head
└── title、EmDashHead
body.site
├── EmDashBodyStart
├── Header
│   └── nav.container → ロゴまたはサイト名、メニュー、LiveSearch
├── main
│   └── slot → 各ページのHTMLをそのまま配置
└── EmDashBodyEnd
```

Headerは `siteTitle`、`siteLogo`、`menu` を受け取ります。ロゴの寸法、リンク、折り返し、罫線はHeaderのスコープCSSが担当します。検索対象は従来どおり `posts` と `pages` です。各ページからヘッダーのDOM階層を指定してスタイルを変更しません。

### 各ページの構成

すべてのページがBaseを使い、サーバー側で描画されます。

| URL | ソース | 表示する内容 |
|---|---|---|
| `/` | [トップ](../src/pages/index.astro) | 新着10件まで。PostListに公開日の表示を指定 |
| `/posts` | [記事一覧](../src/pages/posts/index.astro) | 20件ずつ。タグを一括取得してPostListに渡し、Paginationを配置 |
| `/posts/:slug` | [記事詳細](../src/pages/posts/%5Bslug%5D.astro) | アイキャッチ、見出し、公開日、カテゴリー、本文、タグ、PostSidebar |
| `/:slug` | [固定ページ](../src/pages/%5Bslug%5D.astro) | 見出し、Portable Text本文 |
| `/category/:slug` | [カテゴリー別一覧](../src/pages/category/%5Bslug%5D.astro) | カテゴリーで絞り込んだPostListとPagination |
| `/tag/:slug` | [タグ別一覧](../src/pages/tag/%5Bslug%5D.astro) | タグで絞り込んだPostListとPagination |
| `/works/gallery` | [制作実績](../src/pages/works/gallery.astro) | CMSの見出しとGallery |
| `/404` | [404ページ](../src/pages/404.astro) | エラー案内とトップへのリンク |

## 3. CSSの読み込みと適用範囲

Baseのフロントマターで `import "../styles/global.css";` を一度実行します。global.cssは `variables.css`、`reset.css`、`typography.css` の順に読み込んでから、レイアウト用クラスを定義します。

| 指定 | 効果 |
|---|---|
| `body.site` | 公開サイト用の変数を定義し、bodyの既定余白を解除 |
| `.container` | 内容の最大幅と左右余白を設定し、中央に配置。上下余白は加えない |
| `.page-content` | 上下に共通の余白を追加。幅は変えない |
| `.page-title` | ページ見出しの下余白と可変文字サイズを指定 |
| `.prose` | Portable Textの本文に行間1.8を設定。見出しやリストの既定の構造を維持 |

基準値は `--content-width: 70rem`、`--gutter: 1.5rem`、`--section-space: 2.5rem` です。ルートの文字サイズが16pxの場合、コンテナの最大外幅は1168px、左右の余白は各24px、内容の最大幅は1120pxになります。画面幅390pxでは内容幅342pxです。

### 公開画面とCMS本文を保護するルール

- 共通CSSは公開レイアウトの `body.site` 配下に限定します。管理画面、Worker、CMS設定から読み込みません。
- 部品のスタイルは各 `.astro` 内の通常の `<style>` に置きます。ページ固有CSSはそのページのセクション配置などに限定します。
- EmDashが生成する子要素に届かせる場合のみ、`figure :global(img)` や `aside :global(.widget-area)` のように、ローカルな親要素で範囲を絞ります。
- リッチテキストの見出し、段落、リストの余白・マーカーを一括で消しません。記事一覧のリスト装飾はPostList内でのみ解除します。EmDashのブロック用CSSとAstroのレスポンシブ画像処理を維持します。
- BaseのスコープCSSでスロット先の見出しを一括指定せず、本文側で必要な要素に `.page-title` を付けます。

## 4. 全幅のビジュアルと背景付きセクションを作る

幅と余白は独立して選択できます。全幅の画像はコンテナの外側に置きます。背景を画面端まで広げるときは、外側のセクションに背景を指定し、内側の本文だけをコンテナに入れます。

以下は新しいページに組み込む場合の例です。`hero` はページ側で取得したEmDashの画像オブジェクトを想定しています。

```astro
<Base title={title}>
  <div class="hero">
    {hero && <Image image={hero} />}
  </div>

  <section class="intro page-content">
    <div class="container">
      <h1 class="page-title">{title}</h1>
      <p>{description}</p>
    </div>
  </section>
</Base>

<style>
  .hero :global(img) {
    display: block;
    width: 100%;
    height: auto;
  }

  .intro {
    background-color: #f5f5f5;
  }
</style>
```

既存のページにこの構成を導入する場合は、ページ全体を囲む `container` を内側のブロックへ移します。コンテナを入れ子にすると左右の余白が二重になります。Baseや共通ヘッダーの変更は不要です。

## 5. EmDashデータとコンポーネントの境界

### 制作実績

[ページ](../src/pages/works/gallery.astro) が `getEmDashEntry("works", "gallery")` で1件取得し、エラー、404、キャッシュ、Baseに渡すコンテンツ参照を処理します。

```astro
<article class="container page-content" lang="ja">
  <h1 class="page-title" {...work.edit.heading}>{heading}</h1>
  <Gallery items={gallery} edit={work.edit.gallery} />
</article>
```

[Gallery](../src/components/works/Gallery.astro) は自動生成された [Work型](../emdash-env.d.ts) の `gallery` を受け取り、配列順に画像、名前、説明を描画します。編集用属性は一覧のルート要素に渡します。画像はEmDashの `Image` にオブジェクトごと渡し、URLを手作業で組み立てません。

列間隔は `--space-lg`（2rem）、標準1列、48rem以上で2列です。最大幅や列数、余白を変更した場合は、同じファイル内の `Image` の `sizes` も確認します。

### 記事・固定ページ

- URLには `entry.id`、コンテンツ参照やタグの一括取得には `entry.data.id` を使用します。
- 記事一覧は取得したエントリーを編集用の `edit` と一緒にPostListからPostCardへ渡します。タグの一括取得は記事一覧ページに残し、カードごとの問い合わせを避けます。
- PostListは `showDate`、`tagsByEntry`、空のときの `empty` スロットを受け取ります。ページ送りはPaginationが担当します。
- 記事詳細・固定ページは `getSeoMeta` と `PortableText` を維持します。記事下のPostSidebarは `WidgetArea name="sidebar"` を描画し、利用可能な横幅に応じてウィジェットを折り返します。
- プレビューや編集モードは既存のEmDashのリクエスト処理を利用します。公開データの固定化や、ページ独自の下書き取得処理は加えません。

## 6. 検証方法と今回の結果

プロジェクトルートで開発サーバーを起動し、別のターミナルで型チェックとビルドを実行します。

```sh
npm run dev
npm run typecheck
npm run build
```

2026年12月16日のローカル確認では、下記11 URLをChromeの1280px幅と390px幅で検証しました。

| 対象 | 確認したこと |
|---|---|
| `/`、`/posts`、`/posts/welcome` | 記事、日付、タグ、本文、ウィジェット。ヘッダー検索でWelcomeへのリンクを確認 |
| `/about`、`/テスト` | 固定ページ、見出し、番号付きリスト、本文画像 |
| `/category/general`、`/category/updates` | 記事ありと空の一覧 |
| `/tag/example`、`/tag/starter` | タグ別一覧と記事リンク |
| `/404` | 404応答と案内 |
| `/works/gallery` | 登録順と画像表示。1280px幅で544pxの2列、390px幅で342pxの1列。767pxと768pxの境界も確認 |

各URLで横方向のはみ出しがなく、変更前後のHTTPステータス、タイトル、説明・OG・canonical情報、リンク先と本文テキストが一致しました。管理画面のログインページでは公開用CSSが読み込まれていません。型チェックはエラー・警告ともに0件、ビルドは成功し、500kBを超えるチャンクの警告が出ました。

**検証範囲**　編集用属性の出し分けとページ送りはテストデータで確認しました。ログイン後の管理画面からの下書きプレビュー、実際の編集操作、Cloudflare本番キャッシュの無効化は今回のローカル検証に含みません。

今後の実装方針は [AGENTS.md](../AGENTS.md) の「Project layout and CSS conventions」にも記載しています。
