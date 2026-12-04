---
type: concept
title: Claude Sonnet 5.5
updated: 2026-12-04
sources:
  - sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09
  - sources/pricing/2026-10-10-pricing
  - sources/platform-docs/2026-10-10-prompt-caching
  - sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5
  - sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5
  - sources/anthropic-news/2026-10-07-introducing-claude-haiku-5-5
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
  - sources/pricing/2026-12-04-pricing
  - sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with
---

# Claude Sonnet 5.5

## 概要

Claude 5.5 ファミリーの2番目のモデル。2026-09-28 に発表された。Sonnet 5 より30%以上速く、多くの作業で最大30%安い（[[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]]）。仕様がはっきりしていて、結果を確かめられる作業に向く（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。

## 現状（as of 2026-12-04）

- モデル ID は `claude-sonnet-5-5`（Bedrock では `anthropic.claude-sonnet-5-5`）。コンテキスト 1M、最大出力 128k（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- 価格（100万トークンあたり）: 入力 $2、出力 $10、キャッシュ書き込み $2.50（5分）／$4（1時間）、**キャッシュヒット $0.10**（入力単価の0.05倍）（[[sources/pricing/2026-10-10-pricing]]）。
- Claude Code: v2.1.284 から `sonnet` エイリアスが Sonnet 5.5 を指す。既定の effort は `medium`。thinking は切れず、fast mode も無い（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- Claude API を直接使う場合、`output_config.effort` を変えると messages のキャッシュが常に無効になる（per-message effort なら保たれる）。Claude Code では API キーかサブスクリプションなら残る（[[concepts/effort]]）。最小キャッシュ可能長は 512 トークン。mid-conversation の `role: "system"` メッセージに対応（[[sources/platform-docs/2026-10-10-prompt-caching]]）。
- Claude Code の `/cost`、ステータスライン、`--max-budget-usd` は、2.1.296 からキャッシュ読み取りを $0.10 で計算する（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- Sonnet 5 からの移行: `thinking: {"type": "disabled"}` と強制の `tool_choice` は 400 エラーになる。`between_tools` と `auto`＋strict ツールに置き換える（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- thinking block は、作ったアカウントか、それに紐付くアカウントでしか効かない。別のアカウントから送ると、そのブロックは捨てられる（リクエストは成功する）（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）。
- Sonnet で初めてサイバーの安全策が入った。リスクの高いサイバー作業は Sonnet 5 に回される（[[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]]）。→ [[concepts/cyber-safeguards]]
- Sonnet 4.5（`claude-sonnet-4-5-20250929`、`claude-sonnet-4-5`）は 2026-11-30 に Claude API で退役し、全リクエストがエラーになる。移行先として Sonnet 5.5 が推奨されている（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。

- 価格ページ（2026-12-04 取得）でも Sonnet 5.5 は入力 $2、出力 $10、キャッシュヒット $0.10（0.05倍）、Batch $1／$5 で変わらない。Sonnet 5 の $2／$10 は、発表時に 2026-08-31 までの導入価格とされたが標準価格になり、9 月 1 日の $3／$15 への引き上げは行われない（原文の脚注。脚注は Sonnet 5 の行に付く）（[[sources/pricing/2026-12-04-pricing]]）。
- which-model 記事（2026-11-09、記事の記述。docs 未確認）: Sonnet 5.5 は範囲の明確な日常作業、チャット、繰り返す agent 作業、文書・スライド・表計算の開始点。Claude API の既定 effort は `high`、Claude Code は `medium`。thinking は adaptive で既定で有効（`between_tools` で最初の thinking を省略）。fast mode は無い。Sonnet 5 より30%速い（照合していない）。ファイル検索・ログ読みの subagent は Haiku 5.5 か Sonnet 5.5（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。→ [[concepts/model-selection]]

## 変更履歴

- 2026-12-04 — 価格ページで単価の不変と Sonnet 5 の脚注（導入価格が標準価格に、値上げ中止）を確認。which-model 記事の要点を追記（[[sources/pricing/2026-12-04-pricing]]、[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）
- 2026-11-30 — Sonnet 4.5 を Claude API で退役。移行先に Sonnet 5.5 を推奨（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-10-10 — Claude Code 2.1.296 で、費用表示のキャッシュ読み取り単価を $0.10 に更新（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-07 — キャッシュ読み取り単価を $0.20 から $0.10 に引き下げ（入力単価の0.1倍から0.05倍へ）（[[sources/anthropic-news/2026-10-07-introducing-claude-haiku-5-5]]、[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-09-28 — 発表、提供開始。キャッシュ読み取りは $0.20（[[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]]）

## 未解決・矛盾

- （なし）
