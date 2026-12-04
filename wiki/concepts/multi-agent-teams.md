---
type: concept
title: 大規模マルチエージェントチームの協調と安全策
updated: 2026-12-04
sources:
  - sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2
  - sources/engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-code-mode
---

# 大規模マルチエージェントチームの協調と安全策

## 概要

多数のエージェントを1つのチームとして動かすときの、協調の仕組みと安全策の事例。Claude Code の機能の説明ではなく、Anthropic の実験の報告（Claude Code の subagents／agent teams との関係は [[concepts/subagents]]、長時間のハーネス一般は [[concepts/long-running-agent-harness]]）。

## 現状（as of 2026-12-04）

数値はすべて記事の値（公開時点、Fable 5.2 の早期版を使った toy experiment）。

- 実験: 1,000エージェント（lead 1、helper 999）が、Git と共有 Postgres だけで Fermat の最終定理の Lean 形式化を28.7時間で再現。9月の形式化（11日、約60億出力トークン）に比べ、出力トークンは3分の1、証明の長さは7分の1（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 協調: 人が設計した専用基盤（Prove2Me）の代わりに、lead が自分で5つのテーブル（Announce、Assign、Notes、Subtasks、Landed）を作った。helper は task を claim し、メモを残し、完了を記録した。後半は helper が自分でタスクを増やし、最難の statement を深さ10・2,418タスクのツリーに分けた（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 規模の制約: 1台の共有マシンは約100エージェントで限界だったため、エージェントごとに軽量 VM の sandbox を用意した（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 安全策は3層: (1) sandbox（ネットワーク無し、ゲートウェイ経由のみ、ID はゲートウェイが付与、権限最小、カーネルは lockdown）、(2) 全ツール呼び出しを実行前に判定する LLM 分類器（ブロックでチーム全体が停止し、人が確認するまで再開しない）、(3) オフライン監視（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 監視の評価: sabotage 評価で、CoT とエージェント間通信を見る monitor が全ての試みを検出した。行動のみの monitor も並行して動かす。今回の実行は行動のみの monitor だけで、CoT monitor は直後に追加（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 限界の自己評価: 専用ハーネスが不要になる結果ではない。エージェントは難題を諦めやすく難易度を見誤るため、人の励ましが有効な場面がある。helper は60件中47件を「不可能」と判断したが、大半は証明された（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 比較: 2026-02 の実験では16エージェントがロックファイルで分担した（Opus 4.6 の時点）。今回は SQL のトランザクションが同時書き込みを受ける設計（[[sources/engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes]]、[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- Code Mode と agent teams の併用（2.1.326）: agent teams が有効なときも Code Mode をオンにできる。既にオンなら、teams オンのセッションは Code Mode で始まる（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- Code Mode との併用（docs、2026-12-04 取得）: agent teams との併用は v2.1.326 以降。teammate は既定の in-process 表示モードでは Code Mode で、split pane では Code Mode なしで始まる（[[sources/docs/2026-12-04-code-mode]]）。→ [[concepts/code-mode]]
- split-pane の teammates は、要求が team lead からのものか確認する。lead より長生きした teammate の要求は拒否され、plan approval は `/clear` や `/resume` 後に再送が必要（2.1.323）。tmux と iTerm2 の teammates は、セッションのフォルダで始まる（2.1.325）。リードと別モデルの in-process teammates は自分のモデルと context 上限で compaction（2.1.327）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 2.1.329: 一部のチームメイトの pane は `/bin/sh` 経由で起動し、shell の起動ファイルを読まないことがある。
  - 2.1.333: agent team の受信箱が読み書きできないときにメッセージが失われ、チームメイトが無限に turn を繰り返す問題、SendMessage が agent teams について Claude を誤解させる問題（忙しいチームメイトやリードは turn の終了時にメッセージを読む。チームメイトのいないリードには `main` 宛てに送る）、チームメイトの画面が長いコマンド中に空白になる問題を修正。2.1.334: cmux で pane ID が "[invalid id]" と出る問題と、リードの承認待ちの表示の問題を修正。
  - 2.1.336: in-process のチームメイトの権限プロンプトに Remote Control から答えられる。チームメイトを止めた後もプロンプトが開いたままになる問題を修正。

## 変更履歴

- 2026-12-04 — Code Mode との併用（v2.1.326 以降。in-process は Code Mode、split pane は無し）を docs で確認して追記（[[sources/docs/2026-12-04-code-mode]]）
- 2026-12-04 — 2.1.329〜2.1.336 の agent teams 関連（`/bin/sh` での pane 起動、SendMessage、Remote Control からの権限応答）を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.323〜2.1.327: Code Mode との併用、teammates の lead 検証ほか（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — ページ作成。2026-11-09 の claude.dev の記事（1,000エージェントの実験と3層の安全策）を取り込み（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。

## 未解決・矛盾

- 使われたのは Fable 5.2 の早期版。リリース版での再現や、Claude Code での同様の運用（agent teams、権限、分類器）は記事に無く、未確認。
- 分類器のブロック基準、sabotage 評価の規模は記事に無い。「全て検出」は公開時点の主張。
- 著者の所属（Anthropic か外部か）は Tianyi Peng 以外は本文から未確認（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 関連: [[concepts/unintended-model-actions]]（封じ込めと監視の背景）、[[concepts/claude-fable-5-2]]（発表記事は同じ実験を「約1,000エージェント、30時間」と要約）。
