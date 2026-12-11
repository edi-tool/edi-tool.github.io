# 進捗: edi-tool 組織ルートサイト

## 2026-12-12 UI点検

- キーボード操作時に「ツール一覧へ移動」を表示し、Tab → Enter でツール一覧に移動できるようにした。既存テスト5件、HTMLチェック、Edgeの320px・1280px幅で確認。判断と配色の試行は [組織共通の作業記録](https://github.com/edi-tool/.github/blob/main/records/2026-12-12-ui-review.md) を参照。作業時点では未配信。

## 2026-12-03 セッション（検索経由の利用の改善）

- Search Console（直近3か月）: クリック 62・表示 732・平均順位 7.5。表示が多いのは常用漢字さん 357、教育漢字さん 202。
- 登録済みは8ツール。ハブの `/` は「クロール済み - インデックス未登録」（前回クロール 2026-07-14）。`/book_mockup/` は未登録。
- `/sitemap.xml` は 2026-11-06 の送信から「取得できませんでした」のまま。公開ファイルは HTTP 200・XML として正常（10 URL）。
- 対応: 一覧の下に閉じた「ツールの概要・よくある質問」を追加し、`sitemap.xml` の lastmod を更新。AGENTS.md の古い配色の記述を直した。
- ユーザーの許可を得て、Google に `/sitemap.xml` を再送信し、`/` と `/book_mockup/` のインデックス登録をリクエストした（再送信直後の表示は「取得できませんでした」のまま）。
- Bing Webmaster Tools: `index.html` の `msvalidate.01` タグで所有権を確認し、`/sitemap.xml` を送信した（送信直後は Processing）。旧 `/page-count/`・`/kanji-checker/`・`/edu-kanji-checker/` の sitemap.xml 3件は登録されたまま。
- 次の一手: 1〜2週間後に Google・Bing のサイトマップの状態と、`/`・`/book_mockup/` の登録状況を確認する。

## 2026-11-27 セッション（ライセンス統一・帰属表示）

- 現行リポジトリの独自コードを Apache License 2.0、独自マニュアル・解説を CC BY 4.0、名称・ロゴを権利留保とする方針に統一。第三者ライセンスと過去版の許諾は維持。
- 公開サイトのフッターのライセンスリンクは Apache 2.0 公式 URL のみに簡素化。NOTICE はリポジトリ側に保持。独自 HTML・JS に SPDX・著作権者・開発元のコメントを追加。
- 11 リポジトリのデフォルトブランチの index.html を再取得し表示・コメントを確認。file-viewer は PR #9 で未マージ。
- 詳細・コミット・第三者ライセンスの監査と残課題は [組織共通の作業記録](https://github.com/edi-tool/.github/blob/main/records/2026-11-27-licensing.md) に集約。全サイトの本番配信と CI・ブラウザ動作は未確認。残課題は同記録から引き継ぐ。

## 2026-11-06 セッション（検索対策）

- Search Console（https://edi-tool.github.io/ の URL プレフィックス、認証ファイル `googled180bd734463e748.html`）を確認。送信済みのサイトマップは 2026-04 の旧 `/edu-kanji-checker/sitemap.xml`・`/kanji-checker/sitemap.xml`・`/page-count/sitemap.xml`（いずれも取得不可）だけで、ルートの `/sitemap.xml` は未送信だった。インデックス登録済みはハブ・ページ調整さん・常用漢字さん・教育漢字さんの4件。
- ユーザーの許可を得て、ルートの `sitemap.xml` を送信し、旧3件を削除した。送信直後の表示は「取得できませんでした」（初回は数日で読み込まれることが多い。改善しなければ要再確認）。
- 8ツールに「できること・使い方・よくある質問」の節を追加（各リポジトリの progress.md）。`sitemap.xml` の lastmod を 2026-11-06 に更新。
- 次の一手: 数日後に Search Console の「サイトマップ」で検出ページ数 9、「ページ」で登録数が増えたかを確認する。

## 2026-11-06 セッション（edi-tool 共通デザイン 2026-11-06 版の適用）

ハブと8ツールすべてを、edi-tool/.github の `DESIGN.md` 新版（案C ソフト面×蛍光オレンジ）にそろえて公開した。決定の理由・各リポジトリのコミット・検証・残課題は Editorial-Workspace の `docs/261106_edi-tool_design_refresh.md`。下はハブ分。

- edi-tool/.github の `DESIGN.md` 2026-11-06 版（案C「ソフト面×蛍光オレンジ」）に合わせて配色を置換した。背景 #f8f6f2 → #f5f5f7、アクセント #f28c06 → #ff6a00、文字用アクセントとフォーカス枠 #9a5200・#b35f00 → #c2410c、ダークは無彩の黒（#0b0b0c・#161618 ほか）に。
- 角丸の 6/10/14/20px を 8/12/16/24px に置き換えた（それ以外の値はそのまま）。
- `ogp.png` は旧配色のまま（`scripts/ogp/gen.js` は未変更・未再生成）。
- 見出しを左寄せにしてロゴ印を付け、ツールのアイコン地を淡オレンジから `--accent`（墨のアイコン）に。カード hover の枠を墨に。`--accent-soft` を無彩の薄灰に。
- 404 の矢印を線のアイコンに。`meta description` を追加（check-static の警告を解消）。
- OGP 画像を新しい配色で作り直し（`scripts/ogp/gen.js`。文字数集計さんを追加、配色さん→配色提案さん、Noto Sans JP がなければ実行環境のフォントで描く）。全9枚を各リポジトリの `ogp.png` に配置。
- ファビコンを共通の形（蛍光オレンジの角丸＋ツールの線アイコン）に。`favicon.svg`・`favicon.ico`（16/32/48）・`favicon.png`（192）・`apple-touch-icon.png`（180）を置き、`<head>` の指定を3行にそろえた（生成はハブの `scripts/ogp/favicon.js`）。 ハブは一覧を表す格子のアイコン。`scripts/ogp/favicon.js` を追加し README に手順を記載。
- ブックマーク名（`<title>`・`og:title`）を「短い用途｜ツール名」にそろえ、「編集・制作の実務ツール集｜edi-tool」にした。登録済みのブックマーク名は自動では変わらない。
- 社内向けの QRコードさん（sku-to-qr）を、カードにせず一覧の下の「社内向け」欄に `rel="nofollow"` で載せた（ユーザー判断: 控えめに。ハブには「社内向け」とツール名だけを出し、社名は書かない）。sitemap には載せない。`tests/hub.test.js` と AGENTS.md の規則を合わせて改め、`scripts/ogp/` の生成対象に加えた（ハブの OGP 画像のアイコン列には入れない）。

## 2026-10-13 セッション（漢字2ツール・表記統一さんの精度見直し）

| 対象 | 内容 |
| --- | --- |
| 常用漢字さん・教育漢字さん | PDF.js 6.4.299 と CMap 指定（フォント非埋め込みの日本語 PDF が読めなかった）、PDF 由来の部首用文字コード（⻑・⺠ など）の自動置き換え、文章の貼り付け・.txt 対応 |
| 常用漢字さん | 人名用漢字に「勒」（2026-06-26 追加、864 字）、常用漢字表の字体「塡・剝・頰・𠮟」を常用漢字扱いに、旧字体（互換漢字）を指摘 |
| 教育漢字さん | 「その他」を「中学〜」（常用漢字 1,110 字）と「表外」に分割 |
| 表記統一さん | 活用形・行末で切れた語の検出、既定辞書の見直し（172 → 212 ルール、ルールごとの自己テスト）、Beta タブ（活用形・辞書設定）の使い勝手 |
| ハブ | 上記に合わせて 3 ツールの紹介文と入力形式のタグを更新 |

詳細は各リポジトリの `progress.md`・`CHANGELOG.md`。漢字 2 ツールの `kanji-normalize.js` は同一内容（片方を直したらもう片方へコピー）。

## 2026-10-01 セッション（保守・全ツール横断）

| 対象 | 内容 |
| --- | --- |
| 全ツール・ハブ・.github | GitHub Actions を Node 24 対応の最新メジャー版へ（Node 20 は 2026-09-23 に撤去） |
| ハブ・.github | Dependabot を追加（Actions と npm、月1回・グループ化で PR とビルドを抑制） |
| hyoki-checker / kanji-checker / edu-kanji-checker | mammoth 1.13.0 へ更新し、CDN スクリプトに SRI を付与（未公開原稿を扱うため） |
| 公開7サイト | 読み込み時のコンソールエラーなし、各リポジトリのテスト全件成功、表記統一さんの検出を実機確認 |

下記「未対応（ユーザー判断待ち）」は変更なし（オレンジボタンのコントラストはブランドの見た目に関わるため判断待ちのまま）。

## 2026-09-24 セッション（SEO）

### 全体まとめ（ハブ＋5ツール、すべてマージ済み）

| リポジトリ | PR |
| --- | --- |
| edi-tool.github.io | #6, #7 |
| hyoki-checker | #39, #40 |
| kokuban-adjust | #17, #18 |
| page-count | #5, #6 |
| edu-kanji-checker | #4, #5 |
| kanji-checker | #5, #6 |

- 各ツール: `<title>`・`og:title` をキーワード先頭（「{機能名} | {ツール名}」）に。JSON-LD を `@graph` 化（WebApplication に url・operatingSystem・offers・image・isPartOf/publisher、BreadcrumbList を追加）。`og:site_name` を追加。
- edu-kanji-checker / kanji-checker: meta description を具体化。head の mammoth・データ JS を `defer` 化、preconnect を cdn.jsdelivr.net に修正（.docx 読み込みを Chromium で動作確認済み）。
- 4ツール（hyoki-checker 以外）: Search Console 確認ファイルを jekyll-sitemap の出力から除外。
- 残作業（手動）: Rich Results Test で各ツールのパンくず検出を確認／Search Console の URL 検査で各ツールのインデックス登録をリクエスト。

- `og:site_name`（edi-tool）を追加
- 構造化データを `@graph` 化し、WebSite に `@id`（`#website`）と publisher、Organization（`#organization`）を追加。各ツールの WebApplication から参照される

## 2026-07-14 新規作成

- 組織 `edi-tool` のルートサイト `edi-tool.github.io` を新規作成し公開。
- `index.html`（公開4ツールのハブ）、`robots.txt`、`sitemap.xml`（5URL）、
  Search Console 検証ファイル、`_config.yml`、favicon、LICENSE を配置。
- GitHub Pages を `master` ルートから有効化しビルド完了。HTTPS強制が有効。
- 稼働確認済み: `/`・`/sitemap.xml`・`/robots.txt`・検証ファイルすべて200で配信。

## 2026-09-24 セッション（ハブのデザイン改善）

- 各カードにアイコン（インライン SVG）・対応形式チップ・右上の矢印を追加。ホバーで枠をアクセント色に。
- リード文の下に「ブラウザ完結・無料・登録不要」のバッジ。説明文の `word-break` を normal に（英字の途中折れ防止）。
- フッターに GitHub 組織へのリンク。`--text-sub` を #6b6b6b に（コントラスト改善）。
- 同日、5ツール側にも「edi-tool」リンク・ツール一覧への導線・コントラスト調整を入れた（各リポジトリの progress.md 参照）。

## 2026-09-24 セッション（第2弾: 404・OGP・改行）

- **404.html** を追加（組織サイト直下の存在しない URL で表示。ハブと同じトークン、ツール一覧へのリンク、noindex、アセットは絶対 URL）。
- **OGP**: 共有カード用の `ogp.png`（1200×630、Noto Sans JP で生成）を追加し、`og:image` をファビコンから差し替え、`twitter:card` を `summary_large_image` に。
- **改行**: body の `word-break: break-all` を `normal` + `overflow-wrap: anywhere` に変更。和文は従来どおり1字単位で折り返し、英単語（License、Word 等）は途中で割らない。

## 2026-09-24 セッション（ハブの簡素化）

- ヘッダー下の「ブラウザ完結・無料・登録不要」バッジを削除（かえって胡散臭く見えるため）。共有用 `ogp.png` のバッジも同様に削除して再生成。
- フッターの GitHub リンクを削除。

## 2026-09-24 セッションのまとめ（5ツール横断の UI/デザイン改善）

同日に各リポジトリで PR を出し、すべてマージ済み。詳細は各リポジトリの progress.md。

| リポジトリ | 主な変更 |
|---|---|
| edi-tool.github.io | カードのアイコン・対応形式・矢印、404.html、OGP 画像、特長バッジと GitHub リンクの削除 |
| edu-kanji-checker | ドロップゾーン、学年別分布バー、出現回数、タブの ARIA／キーボード操作、全学年印刷 |
| kanji-checker | ドロップゾーン、集計とコピー、文脈の折りたたみ、PDF 進行表示、印刷 |
| hyoki-checker | スマホで崩れていたレイアウトの修正、PC の作業領域を画面高に、絵文字→SVG、Render ビルド修正 |
| kokuban-adjust | PC でのドラッグ＆ドロップ・貼り付け |
| page-count | 全角数字入力、案ごとの背幅と「近い」表示 |

全ツール共通: 見出し上の「edi-tool」リンクとフッターのツール一覧リンク、`--text-sub` を #6b6b6b に、
文字用アクセント `--accent-text: #b35f00`（WCAG AA）、カードの上寄せ、`word-break: normal` + `overflow-wrap: anywhere`、
1200×630 の OGP 画像（生成スクリプトは `scripts/ogp/`）。

### 未対応（ユーザー判断待ち）

- ~~オレンジ（#f28c06）のボタン上の白文字はコントラスト 2.4:1 で WCAG AA 未達~~ → 2026-11-06 解消（蛍光オレンジ #ff6a00 に墨の文字で 6.90:1）。
- ~~ダークモード~~ → 2026-11-05〜06 に全ツールで対応済み。
- Render の hyoki-checker-api（未接続のバックエンド）は、ビルド修正後にダッシュボードの Start Command
  （`uvicorn backend.main:app --host 0.0.0.0 --port $PORT`）の確認が必要。使わないなら停止してよい。

## 残タスク（手動）

- Google Search Console で `https://edi-tool.github.io/` を URLプレフィックスで登録・検証し、
  `sitemap.xml` を送信する。

## メモ

- `sitemap.xml` は手動管理。ツール増減時は `index.html` と併せて更新する。
- sku-to-qr は社内用(noindex)のため一覧・サイトマップに非掲載。
