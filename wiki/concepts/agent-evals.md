---
type: concept
title: エージェントの評価（evals）
updated: 2026-12-04
sources:
  - sources/engineering/2026-01-09-demystifying-evals-for-ai-agents
  - sources/claude-dev/2026-09-28-automating-eval-design-and-hillclimbing
  - sources/engineering/2026-02-05-infrastructure-noise
  - sources/engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes
  - sources/engineering/2026-03-24-harness-design-long-running-apps
  - sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop
  - sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification
  - sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2
---

# エージェントの評価（evals）

## 概要

エージェントに入力を与え、採点ロジックで出力や環境の最終状態を測るテスト。ターンをまたいで状態を変えるエージェントは、単発の評価より難しい（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）。作り方の原則は上の記事に、Claude Code 上での自動化は `claude-api` スキルにある（[[sources/claude-dev/2026-09-28-automating-eval-design-and-hillclimbing]]）。

## 現状（as of 2026-12-04）

- 用語: task、trial、grader、transcript、outcome、evaluation harness、agent harness、evaluation suite。評価の対象はモデル単体ではなく、harness とモデルの組（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]、2026-01-09 時点）。
- 採点器は code-based、model-based、human の3種類。決定的なものを優先し、経路ではなく成果物を採点する。部分点を入れる（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）。
- capability eval は低い合格率から始め、regression eval はほぼ100%を保つ。高くなった capability eval は regression へ移す（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）。
- 非決定性: pass@k と pass^k。顧客向けのように一貫性が要るときは pass^k（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）。
- 始め方: 実際の失敗から20〜50件。曖昧さのないタスクと参照解、双方向（するべき／すべきでない）のケース、各 trial のクリーンな環境、トランスクリプトを読む、飽和の監視（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）。
- 自動評価は、本番監視、A/B テスト、ユーザーフィードバック、人間によるレビューと組み合わせる（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）。
- 実行環境もスコアを左右する。Terminal-Bench 2.0 では資源の余裕の違いだけで最大 6 ポイント（p < 0.01）差が出た。タスク指定の約 3x までは主にインフラエラーが減り、それ以上は評価が測るものが変わる。保証量と上限を別々に指定して報告し、リーダーボードの 3 ポイント未満の差は設定が揃うまで懐疑的に見る（[[sources/engineering/2026-02-05-infrastructure-noise]]、2026-02-05 時点の値）。
- Claude Code では `/claude-api build-eval`（ケースの収集、採点器の選択、ベースライン診断）と `/claude-api hillclimb`（train と test に分けて1回に1修正）が使える（[[sources/claude-dev/2026-09-28-automating-eval-design-and-hillclimbing]]）。
- 自律エージェントでは、検証器がほぼ完全でないと、エージェントは誤った問題を解く。テストの出力は Claude が読む前提で設計する（2026-02-05 公開の事例）（[[sources/engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes]]）。
- 自律エージェントの自己評価は甘くなりやすい。作る役と評価する役を分け、評価役を懐疑的に調整する方が扱いやすい。評価役は Playwright MCP で実アプリを操作させ、判断が人とずれた例を見て調整した。それでも深い機能の見落としが残った（2026-03-24 公開、Sonnet 4.5〜Opus 4.6 の時点）（[[sources/engineering/2026-03-24-harness-design-long-running-apps]]）。
- （2026-10-22 の記事、Claude Platform で作るエージェント向け）構成を変える前に小さな end-to-end の task-completion eval を作る。10 件の golden examples からでも始められ、同じタスクを複数回実行する（壊れ方が2回に1回しか出ない例があった）。サブエージェントを skills と MCP tools に畳むときは1つずつ変え、元の構成と比べて、持ちこたえたものを残す。局所的すぎる eval（各チームが自分の部分だけ測る）は大企業で起きがちな失敗として挙がる。体制は、システムプロンプトと全体の品質を持つ小さな中央チームと、skills／tools を持つ各チームの DRI とされる。skill ごとの eval を明示した記述は、取り込んだ要約には無い（記事本文は未再確認）。比較の具体的な測定値は記事に出ていない（[[sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop]]）。
- 同記事のスキル: `/claude-api build-eval` で eval を作り、`/claude-api hillclimb` で畳んだ版が元のサブエージェントに並ぶか比べる（[[sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop]]）。
- （2026-11-16 の記事、Claude Code チームの社内運用。公開時点）レビュアーの評価セットは、過去のインシデントと revert から作る。各例でレビュー時点のリポジトリを再現し、バグの1文の正解を付け、正解を述べた指摘だけに点を与える。マージ済みで安定した変更を対照にして過剰な指摘を防ぎ、チューニング用セットと固定のテストセットを分ける。raw findings、検証後、最終の再現率は別々に測る。再現率は、次の改善が評価セットへの過剰適合になる手前まで上げる。別の grader が rubric で確認すると成功率が最大10ポイント上がった（構造化ファイル生成、母数なし）。詳細は [[concepts/agent-verification]]（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- 検証器の例（2026-11-09、claude.dev）: 1,000エージェントのチームによる Fermat の最終定理の Lean 形式化では、Lean の checker が証明の正否を判定する検証器の役を担ったと読める（推測。記事の要約は、各エージェントに Lean と Mathlib を渡したと述べる）。60 statements のうち54件で終了。Fable 5.2 の早期版での toy experiment（公開時点）。詳細は [[concepts/multi-agent-teams]]（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）

## 変更履歴

- 2026-12-04 — Lean の checker を検証器とする大規模マルチエージェントの例を追記（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）
- 2026-11-16 — レビュアー評価セットの作り方（インシデント由来、対照、段階別の再現率）を追記（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）
- 2026-11-02 — 構成変更時の eval の進め方（task-completion eval、golden examples、skill ごとの eval）を追記（[[sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop]]）
- 2026-03-24 — 評価役（evaluator）の分離と、主観品質を採点基準で採点可能にする手法が公開された。モデル名は公開時点（[[sources/engineering/2026-03-24-harness-design-long-running-apps]]）
- 2026-09-28 — `/claude-api build-eval` と `hillclimb` による評価設計の自動化が示された（[[sources/claude-dev/2026-09-28-automating-eval-design-and-hillclimbing]]）
- 2026-02-05 — インフラ設定（資源の割り当てと強制方法）が評価スコアに与えるノイズが定量化された。数値は公開時点（[[sources/engineering/2026-02-05-infrastructure-noise]]）
- 2026-01-09 — 評価の用語、採点器、8段階の手順が整理された。記事中のモデル名と数値（Opus 4.5 の CORE-Bench 42%→95%、SWE-bench Verified 80%超など）は公開時点の値（[[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]]）

## 未解決・矛盾

- 2026-01 の記事が使う例のモデルは当時のもの。現行モデルでの数値は確認していない。
