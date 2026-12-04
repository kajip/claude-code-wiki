---
type: concept
title: 蒸留攻撃への対策（distillation defenses）
updated: 2026-12-04
sources:
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1
  - sources/anthropic-news/2026-10-12-distillation-defenses
  - sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5
  - sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5
  - sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09
  - sources/research/2026-09-29-glm-5-3-and-the-spread-of-advanced-cyber-capabilities
  - sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
---

# 蒸留攻撃への対策（distillation defenses）

## 概要

蒸留攻撃は、不正なアカウント網を使って Claude の能力を大量に抜き取り、別のモデルに複製する行為。最も価値が高いのは推論（thinking）の記録なので、Anthropic の対策は推論に近づけなくすることに集中している（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。API 利用者には、preserved thinking と、推論の抽出を狙う依頼の遮断・課金という形で見える。

## 現状（as of 2026-12-04）

- 3つの柱: 推論の行き先の制御、2段 classifier による遮断、繰り返しの試行の抑止（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- preserved thinking: 2026-08-31 以降に作られた新規 API アカウントは、過去のコンテキストを編集できない。Fable 5.1 と Opus 5.5 で導入（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。Opus 5.5 の発表記事も同じ日付を挙げている（[[sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5]]）。platform-docs のリリースノートも、Fable 5.1 の前置の確認は 2026-08-31 以降に作られた新規アカウントが対象で、違反は 400 エラーと述べる（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）。
- （公開時点の表現）Fable 5.1 の発表（2026-09-15）は、「発表日以降に作られた新規 API アカウント」が対象と述べ、段階的に展開し既存アカウントは当面対象外、今後のモデルでは全ユーザーに適用すると説明する（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
- Sonnet 5.5 では、推論記録は依頼した組織だけが読める（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。Sonnet 5.5 の発表記事は、thinking が作ったアカウントに結び付くと説明している。Claude Code でセッション中にアカウントを切り替える場合に影響する（[[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]]）。
- 2段 classifier の対象: Sonnet 5.5、Opus 5 と 5.5、Fable 5 と 5.1。誤検知率 0.1% 未満（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- 課金: 応答前に遮断された依頼のうち、`bio`、`frontier_llm`、`reasoning_extraction` の3分類は課金される（2026-09-24 から）（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）。記事は同じ日付の再開を、誤検知率 0.1% 未満の分野（蒸留を含む）への措置と説明している（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- 効果（Anthropic の推計）: 蒸留者が抜き取った推論トークンは 1/10〜1/100 以下。数万のアカウントを停止（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- 開発者への影響: preserved thinking により、一部の開発者は連携の更新が必要（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- Fable 5.2（2026-11-09）: 「過去のどのモデルより強い蒸留対策」で、蒸留者が抜き取るデータは90〜99%減とされる。preserved thinking は**全アカウントに拡大**（Fable 5.1 の発表の「今後のモデルでは全ユーザーに適用」の予告と整合）。API の連携の更新は preserved thinking の docs を参照するよう案内（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/claude-fable-5-2]]
- platform-docs のリリースノート（11-09）: Fable 5.2 と Mythos 5.2 では、`prefix_mismatch_behavior` 未設定で preserved thinking の prefix check に失敗すると**全アカウントで 400 エラー**。thinking blocks は生成したアカウントかリンクされたアカウントでのみ有効で、他のモデルへ切り替えるとエラー無しで破棄される。5.1 の「2026-08-31 以降の新規アカウントのみ」から広がっている（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。

## 変更履歴

- 2026-11-09 — Fable 5.2 から preserved thinking の prefix check の失敗が全アカウントで 400 エラーに（platform-docs で確認）（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-12-04 — Fable 5.2 で preserved thinking が全アカウントに拡大（発表記事）（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）
- 2026-11-07 — platform-docs のリリースノートで、Fable 5.1 の対象が 2026-08-31 以降のアカウントと確認し、日付の食い違いを解決済みにした（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）
- 2026-11-07 — Fable 5.1 の発表記事（2026-09-15）を取り込み、関連の記述を追記（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）
- 2026-10-22 出典の表記を整理（Lint）: 「（同）」「（同上）」2 件を直前の出典のリンクに展開。内容の変更なし
- 2026-10-12 — 対策の全体像と効果を公開（取り込みは 2026-10-21）（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）
- 2026-09-28 — Sonnet 5.5 で preserved thinking を拡大（[[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]]）
- 2026-09-24 — 遮断された依頼への課金を再開（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-09-22 — Opus 5.5 で preserved thinking（2026-08-31 以降のアカウント）（[[sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5]]）

## 未解決・矛盾

- Claude Code のセッション運用（コンテキストの編集、アカウント切り替え、compaction など）への影響は、記事には書かれていない。docs や platform-docs の preserved thinking の記載を確認する必要がある。
- 効果の数値は Anthropic 自身の推計で、独立した検証はない。記事も長期の効果は未確定と述べている（[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- 【解決済み 2026-11-07】対象アカウントの日付: platform-docs のリリースノートは「2026-08-31 以降に作られた新規アカウント」とする（[[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]]）。発表記事の「発表日以降」は公開時点の表現として残す。当初の食い違い: Fable 5.1 の発表（公開日は一覧の表示で 2026-09-15、記事ページは「September 2026」のみ）は「発表日以降」、2026-10-12 の記事と Opus 5.5 の発表は 2026-08-31 以降。両方を残す。展開が段階的だったための差か、日付の誤記かは不明（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]、[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- 未確認（2026-12-04）: preserved thinking の全アカウント適用の開始日、対象モデル（Fable 5.2 のみか、既存モデルにも及ぶか）は記事に無い。platform-docs の記載は未確認。効果の数値（90〜99%減）は Anthropic の推計で、2026-10-12 の記事の「1/10〜1/100 以下」と整合（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]、[[sources/anthropic-news/2026-10-12-distillation-defenses]]）。
- 部分的に解決（2026-12-04）: 全アカウントへの拡大は platform-docs で確認（Fable 5.2 の項、11-09）。ただし開始日はリリースノートに明示が無く、11-09 の Fable 5.2 の提供開始と同時と読める（推測）。5.1 など既存モデルにも及ぶかは、リリースノートに記載が無く未確認（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。

