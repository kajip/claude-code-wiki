---
type: concept
title: エージェントによる検証（verification）
updated: 2026-12-04
sources:
  - sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification
  - sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review
  - sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2
  - sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code
---

# エージェントによる検証（verification）

## 概要

エージェントが自分の変更を、テストや実際の実行といった証拠で確かめる仕組みの設計。Claude Code チームは、検証ループがあれば人が全部を確認しなくても、多くの Claude を並列に動かせると述べる（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。レビューの仕組みは [[concepts/code-review]]、評価の作り方は [[concepts/agent-evals]] を参照。

## 現状（as of 2026-12-04）

数値と運用はすべて記事の値（公開時点、Claude Code チームの社内運用）。

- 前提: Claude Code チームのコードの約90%は Claude が書いてレビューしている。別の grader が rubric で確認すると、構造化ファイル生成の社内テストで成功率が最大10ポイント上がった（母数なし）（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 投資すべきテスト3種: E2E（1つなら）、property（fast-check、Hypothesis、proptest。round-trip、invariants、idempotency、equivalence）、differential（旧システムを oracle にした移行検証）（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 避ける失敗: flaky だとエージェントは直さず再実行する。遅いとテスト回数が減る。重いテストはコミット前に回す（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 実行による検証: `.claude/skills/` に `verify` skill を置いてアプリの起動と操作を定型化し、速く確実に保つ。Web は Claude Chrome extension、モバイルは MCP、デスクトップは computer use を例示（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 人への引き継ぎ: チェックが3ラウンドで直らなければ止めて人を呼ぶ。所有者がチェックを書く。39項目の信頼性チェックリストを diff のトリガーで絞る（通常3〜10件）（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 検証の改ざん防止: 変更が自分を判定するチェックを書き換えられないようにする（`REVIEW.md` は base／既定ブランチから読む）。レビューはコミット単位（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 安い検査を先に: PR の前に tests、build、linter を回す。強制は hook か `/goal`（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- commit gate（社内）: セッションに `/code-review` か `/verify` が無いとブロックできる。off／observe／enforce。observe から始める。同一セッションで2回ブロックしたら次は通す。コミットに検証方法のスタンプ（"none" も記録）（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 検証器の検証: revert 数、マージ前の却下数、クリーンな変更との比較。インシデントから作る評価セットで、raw findings、検証後、最終を別々に測る（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]。毎日採点する運用は [[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- 見逃しはルールに: 2件以上の PR で現れ diff から判別できるパターンを3エージェントが反証し、人が承認。3つのバグ検出エージェントのうち2つが見つければ検出可能。ルールと検証手順は定期的に整理する（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- flaky テスト: skip、sleep、通るまでの再試行は禁止。原因が不明なら削除して理由を残す（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 参考（別の文脈）: 1,000エージェントの形式化の実験では、statement は Lean の checker に通ったときだけ証明済みとなり、main ブランチへの提出を grader が確認した。検証が機械的に決まる課題で、多数のエージェントを人の逐次確認なしに動かした例（記事の独自ハーネス。Claude Code の機能ではない）（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 手元での実践（2026-11-24 の記事、公開時点）: 繰り返すセットアップは `.claude/skills/verify/SKILL.md` に書く（起動、`/healthz` が 200 を返すまで待つ、シードしたテストアカウントでサインイン、変更したフローをブラウザで操作してスクリーンショット、実行した手順と見たものを報告）。数回走らせて flaky を直す。「人は信頼できない検証を無視する」（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- 同記事は、同じ問題への修正の push を最大3回にして、試した内容を報告して人に渡す。11-16 の「3ラウンドで直らなければ approach が間違っている」と同じ考えだと自ら述べる（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- watch の見張りは hooks の外で動く: watch の commit と push は git hooks の対象外なので、必要なチェックは CI とブランチルールに置く。AI のレビューは見逃すため、既存のテスト、スキャナ、レビュアーを残す（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。

## 変更履歴

- 2026-11-24 — claude.dev が、PR 後の手元の検証・見張りの運用を公開（verify skill の例、3回の上限）。取り込みは 2026-12-04（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）
- 2026-11-09 — claude.dev のマルチエージェント実験の記事を、機械的な検証の例として参照に追加（取り込み 2026-12-04）（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）
- 2026-11-16 — claude.dev が、検証（テスト3種と社内運用）の記事を公開（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。

## 未解決・矛盾

- 記事の数値（約90%、最大10ポイント、39項目）は自己申告で、測定方法が不明。製品の効果として断定しない。
- `/verify`、`/goal`、commit gate が製品機能なのか社内の仕組みなのかは、記事から判断できない。Claude Code の docs では未確認（docs の要約ページに記載なし）。
- `verify` skill は、記事（11-24）でも `.claude/skills/verify/SKILL.md` の例として出る。ただし、`/verify` コマンドが製品機能かは、依然として docs で未確認（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- 記事は「2人目のレビュアーより主レビュアーの調整」を勧める。2026-10-15 の記事は複数エージェントの投票で指摘を絞る構成を述べる。矛盾とは言えないが、両者の関係は直接説明されていない。
