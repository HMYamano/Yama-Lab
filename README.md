# 山さんのラボ計画 — ポータルサイト

ポッドキャスト／YouTube番組「[山さんのラボ計画](https://www.youtube.com/@yamalab_radio)」の
ポートフォリオ兼ブログサイトです。[Jekyll](https://jekyllrb.com/) で構築し、
**GitHub Pages** で公開します。

- 🌐 公開URL: `https://hmyamano.github.io/Yama-Lab/`
- 🎧 Spotify: https://open.spotify.com/show/033HI81tcMepYOwrtVL7af
- ▶️ YouTube: https://www.youtube.com/@yamalab_radio

---

## 📝 記事（エピソード要約）の追加方法

記事は `_posts/` フォルダに **Markdown ファイルを1つ置くだけ** で追加できます。
GitHub にプッシュすると自動でサイトがビルドされ、記事一覧・トップページに反映されます。

### 1. ファイルを作る

ファイル名は必ず **`YYYY-MM-DD-slug.md`** の形式にします（日付が公開日になります）。

```
_posts/2026-07-10-ep006-example.md
```

### 2. 先頭に「front matter」を書く

```markdown
---
layout: post
title: "#006 エピソードのタイトル"
subtitle: "サブタイトル（任意）"
episode: 6
date: 2026-07-10 09:00:00 +0900
tags: [タグ1, タグ2]
# 分かれば追記（任意）↓
# spotify_episode: 4rOoJ6Egrf8K2IrywzwOMk   ← Spotifyのエピソード埋め込み用ID
# youtube: https://www.youtube.com/watch?v=xxxxxxxx
---

ここに導入の一文（記事一覧の抜粋にもなります）。

<!--more-->

## 見出し

本文を **Markdown** で書きます。リスト・リンク・引用など自由に使えます。
```

### front matter の各項目

| 項目 | 必須 | 説明 |
| --- | --- | --- |
| `layout` | ✅ | 必ず `post` |
| `title` | ✅ | 記事タイトル（`#006 …` のように番号を入れると統一感が出ます） |
| `episode` | 任意 | エピソード番号。入れると `EP #006` バッジが表示されます |
| `date` | ✅ | 公開日時。ファイル名の日付と合わせます |
| `subtitle` | 任意 | 一覧・記事上部に出るサブタイトル |
| `tags` | 任意 | タグ（配列） |
| `spotify_episode` | 任意 | **そのエピソードの** Spotify ID。入れると記事内にプレーヤーが埋め込まれます |
| `youtube` | 任意 | そのエピソードの YouTube 動画URL |

> **`spotify_episode` の調べ方**: Spotifyでエピソードを開く → 「共有」→「リンクをコピー」
> → `https://open.spotify.com/episode/XXXXXXXX` の `XXXXXXXX` の部分がIDです。

### 3. 抜粋（一覧に出る要約）

本文の途中に `<!--more-->` を入れると、それより前が一覧ページの抜粋になります。

### 💡 GitHub の画面だけで追加することもできます
リポジトリの `_posts/` を開き **「Add file → Create new file」** から
上記の形式でファイルを作成・コミットすれば、パソコンに環境を作らなくても記事を追加できます。

---

## 🚀 GitHub Pages への公開（初回のみ設定）

1. このリポジトリを GitHub にプッシュします。
2. GitHub のリポジトリページ → **Settings** → **Pages** を開く。
3. **Build and deployment** の **Source** を **「Deploy from a branch」** にする。
4. **Branch** を **`main`** / フォルダは **`/ (root)`** に設定して **Save**。
5. 数分待つと `https://hmyamano.github.io/Yama-Lab/` で公開されます。

> 以降は `main` ブランチにプッシュ／コミットするたびに自動で再ビルド・再公開されます。

---

## 🖥 ローカルでプレビューする（任意）

手元で見た目を確認したい場合は Ruby と Bundler が必要です。

```bash
# 初回のみ
bundle install

# プレビュー起動（http://localhost:4000/Yama-Lab/ で確認）
bundle exec jekyll serve
```

---

## 🗂 サイト構成

```
.
├── _config.yml            # サイト設定（タイトル・URL・SNSリンクなど）
├── index.html             # トップページ
├── articles.html          # 記事一覧ページ
├── about.md               # About ページ
├── 404.html               # 404 ページ
├── _posts/                # ★記事はここに追加する
├── _layouts/              # ページのテンプレート
├── _includes/             # ヘッダー・フッターなど共通パーツ
└── assets/
    ├── css/style.css      # デザイン
    └── js/main.js         # ダークモード切替・モバイルメニュー
```

## ⚙️ 設定の変更

サイト名・キャッチコピー・SNSリンクなどは [`_config.yml`](_config.yml) で変更できます。
（`_config.yml` を編集した場合、ローカルプレビューは再起動が必要です）

---

## 📌 メモ：現在の記事について

`_posts/` に入っている #001〜#005 の記事は、Spotifyの各エピソード概要をもとにした
**下書き（要約案）** です。公開日や本文の細部はご自身の内容に合わせて調整してください。
各エピソードの `spotify_episode` ID を追記すると、記事内にプレーヤーが表示されます。
