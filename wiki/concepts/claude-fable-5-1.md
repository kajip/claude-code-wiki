---
type: concept
title: Claude Fable 5.1 と Mythos 5.1
updated: 2026-12-04
sources:
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1
  - sources/pricing/2026-10-22-pricing
  - sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5
  - sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop
  - sources/docs/2026-10-10-prompt-caching
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes
  - sources/pricing/2026-12-04-pricing
  - sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
---

# Claude Fable 5.1 と Mythos 5.1

## 概要

Fable 5.1 と Mythos 5.1 は同じモデルで、安全策の強さだけが違う。Fable 5.1 は一般提供、Mythos 5.1 は信頼済みアクセスのプログラム経由のみ（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。Fable 5 に対し、価格（キャッシュ読み取り）、データ保持（EFS）、安全策の精度が改善された。

## 現状（as of 2026-12-04）

- API モデル ID は `claude-fable-5-1`。AWS、Google Cloud、Microsoft Azure を含む全プラットフォームで提供（発表時点）（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
- 価格（100万トークンあたり）: 入力 $10、出力 $50、キャッシュ書き込み $12.50（5分）／$20（1時間）、キャッシュヒット $0.25（入力の0.025倍）。Mythos 5.1 も同額（limited availability）。Fable 5 のキャッシュヒットは $1（[[sources/pricing/2026-10-22-pricing]]）。発表の価格（入力 $10、出力 $50、キャッシュ読み取り $0.25）は価格ページと一致（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
- コスト: キャッシュ読み取りの75%値下げにより、Fable 5 比で一般的な作業は約25%、エージェント的な作業は最大約45%安い（2026年8月の実利用による Anthropic の推計）（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。→ [[concepts/prompt-caching]]
- effort の既定: Claude Code は High、Claude Cowork と Claude.ai は Medium。Low／Medium でも Fable 5 と同等以上を低コストで出すと主張（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。→ [[concepts/effort]]
- 安全策: サイバーは Claude Code で1セッションの介入が平均約60%減。脆弱性の発見は可、penetration testing、exploit generation、binary-based vulnerability scanning は Opus に回される。生物は初歩的な質問への反応が85%減で、ライフサイエンスの R&D は Opus に回される（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。→ [[concepts/cyber-safeguards]]
- Mythos 5.1: Cyber Verification Program と Life Sciences Verification Program（米政府と提携）経由。現在は米国の組織に限る。Claude Security も Mythos 5.1 で動く（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
- データ保持: EFS が使えるまで、対象の顧客は ZDR で使える（発表時点。[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。EFS は 2026-11-23 にベータ提供が始まった（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。→ [[concepts/enterprise-frontier-safeguards]]
- 蒸留対策: 2026-08-31 以降に作られた新規 API アカウントは、thinking ブロックより前の内容を変えて再送すると 400 エラー（platform-docs。[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）。発表記事は「発表日以降の新規アカウント」とし、既存アカウントは当面対象外と説明（公開時点の表現。[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。→ [[concepts/distillation-defenses]]
- thinking: adaptive thinking は常に有効（always on）。既定 effort は `high`（Models overview。[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）。
- Claude Code の docs では、Fable 5.1 は effort 変更でキャッシュが残るモデルの一つ（[[sources/docs/2026-10-10-prompt-caching]]）。ultrathink の対象でもある（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- 性能: 発表の数値は [[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]] の「具体的な値」を参照（Anthropic による測定）。Opus 5.5 は多くの作業で Fable 5.1 と同程度とされる（[[sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5]]）。
- 価格ページ（2026-12-04 取得）でも 5.1 の単価は上記のまま（キャッシュヒット $0.25 は 0.025倍、Batch $5／$25）。5.2 の行が上に加わった（[[sources/pricing/2026-12-04-pricing]]）。
- 後継: 2026-11-09 に Fable 5.2 と Mythos 5.2 が発表された（価格は入力 $8／出力 $40 と、5.1 より低い。出力は最大30%速い。ブロックは約55%減）。→ [[concepts/claude-fable-5-2]]（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）

- claude.dev のモデル選択記事（2026-11-09）に出る 5.1 関連: Terminal-Bench 3.0 で 5.1 の max は 58.0%、Opus 5.5 の high は 58.9% でトークンは半分。Claude API では Fable 5.1 が Opus 5.5 の thinking block を読める。Fable 5.2 は 5.1 のフォールバック先（サイバーは Opus 4.8、生物は Opus 5）を引き継ぐ。→ [[concepts/model-selection]]（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）

## 変更履歴

- 2026-12-04 — 現状を見直し as-of を 2026-12-04 に更新: 価格は価格ページ（12-04）で変更なし、後継 5.2 の記述あり、EFS が 11-23 にベータ提供開始。5.1 の仕様（thinking、蒸留対策）に変更を示す新しい出典は無い
- 2026-12-04 — claude.dev のモデル選択記事を反映（5.1 の位置づけ、thinking block の互換、フォールバック）（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）
- 2026-12-04 — 価格ページ（12-04 取得）で 5.1 の単価に変更が無いことを確認（入力 $10、出力 $50、キャッシュヒット $0.25、Batch $5／$25）。後継 5.2 は $8／$40（[[sources/pricing/2026-12-04-pricing]]）
- 2026-12-04 — 後継の Fable 5.2 の発表（2026-11-09）を反映し、後継へのリンクを追記（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）
- 2026-11-07 — Lint: platform-docs で thinking の常時有効と蒸留対策の対象日（2026-08-31 以降）を照合し、現状と未解決を更新（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）
- 2026-11-07 — 発表の原典を取り込み、このページを新規作成（公開日は一覧の表示に従い 2026-09-15）（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）

## 未解決・矛盾

- 【解決済み 2026-11-07】thinking を切れないという 2026-10-22 の記事の主張（Fable 5.1 の部分）は、platform-docs のリリースノート（2026-09-01 の項）と Models overview が adaptive thinking を「always on」と記すことと整合する。ただし `thinking.types.disabled` の具体値は取得したページに無く、「切れない」は表記からの読み取り（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]、[[sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop]]）。
- 【解決済み 2026-11-07】蒸留対策の対象アカウントの日付: platform-docs は 2026-08-31 以降とする。発表記事の「発表日以降」は公開時点の表現。詳細は [[concepts/distillation-defenses]]（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）。
- 公開日の食い違い: 本ページは発表記事の一覧の表示で 2026-09-15 とするが、platform-docs のリリースノートは Fable 5.1 の公開を September 1, 2026 の項に載せる。どちらが提供開始日かは未確認（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]、[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
