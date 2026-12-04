# Index

最終更新: 2026-12-04（要約 108・概念 43）

## 状態

- [[status]] — Claude Code の最新バージョンなどのスナップショット
- [[review-queue.base|レビュー待ち]] — review が ok でない要約ページの一覧（Obsidian の Bases で表示）

## 要約ページ（sources）

ID ごとに新しい順。形式: `- [[sources/<id>/<日付>-<slug>]] — 1行要約（公開日）`

### gh-changelog
- [[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]] — 2.1.329〜2.1.336。Enterprise Admin Console 組織のサインイン（hooks、status line、base URL）、MCP サーバーのスキル（beta）、mods API の大幅拡張、`PreSkillShellCommand`／`Interrupt` hook、auto mode の第三者クラウドでの既定開始（2026-12-04）
- [[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]] — 2.1.321〜2.1.328。Code Mode（実験的）の追加、sandbox 内 Bash が通常の権限フローに従う既定へ（`sandbox.autoAllowBashIfSandboxed`）、サンドボックスと権限の大幅な締め付け、サードパーティ上の Opus 4.6／Sonnet 4.6 に auto mode、`mcp_tool` hook の `onFailure: block`、Fable 5.2 が Fable の既定、Vertex の fast mode（2026-11-19）
- [[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]] — 2.1.317〜2.1.319。auto mode はサーバーが確認できない呼び出しを尋ねるか拒否に変更（組み込み分類器へのフォールバック廃止）、`permissions.denyInsteadOfPrompting`、MCP tasks のターミナル対応、gateway のコストレポート API、Bash 権限バイパスやサンドボックス脱出の修正（2026-11-06）
- [[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]] — 2.1.306〜2.1.316。Opus 4.8 の fast mode 非推奨（11-30 削除）、`CLAUDE_CODE_SUBAGENT_EFFORT`、ultrathink を xhigh effort に、`permissions.blockWritesOutsideWorkingDirectories`、bypass の `rm` 即時拒否、Claude apps gateway の pooled budget ほか、アイドル時 compaction（2026-10-31）
- [[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]] — 2.1.303〜2.1.305。`sandbox.allowNestedUserNamespaces`（ファイル保護を回避しうる）、`allowedMcpServers` が managed-mcp.json の一部 stdio サーバーを絞り込まなくなる変更、mods の `decider: "person"` ほか、Code Review の review levels（2026-10-21）
- [[sources/gh-changelog/2026-10-18-v2-1-302]] — 2.1.302。`CLAUDE_CODE_AUTO_MODE_MODEL`、サードパーティのプロバイダの `claude -p` は条件付きで default 開始、fork subagent の既定化、デスクトップアプリと VS Code のサブエージェントは常にバックグラウンド、Claude Design 単体版は 2026-12-14 に終了（2026-10-17）
- [[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]] — 2.1.299〜2.1.301。MCP の allow ルールの限定（非互換の可能性）、アイドル時のコンパクション、mods の `prompt.change` ほか API 追加、サンドボックス関連の修正（2026-10-15）
- [[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]] — 2.1.290〜2.1.296。mods の API、Claude apps gateway、MCP 2026-07-28 の既定化、Haiku 5.5 の追加、セキュリティ修正（2026-10-10）

### claude-blog
- [[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]] — Claude Code のセキュリティガイド。判断層（probe、auto mode 分類器）と固定境界（permission rules、hooks、sandbox）の2層、4つのリスク、managed settings の baseline／locked、数値は公開時点の主張（2026-11-23）
- [[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]] — Google Cloud 上の Claude Code のコスト管理と ROI（control／track／prove。gateway の spend cap、OTel、BigQuery、impact 指標）（2026-10-27）
- [[sources/claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop]] — サブエージェントをいつ main loop に畳むか（skills と tool search による段階的開示、移行手順）。Claude Platform 向け（2026-10-22）
- [[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]] — Code Review が研究プレビューから GA（Team／Enterprise、Quick／Standard／Deep、約3倍速）（2026-10-15）
- [[sources/claude-blog/2026-10-08-dashboards-and-motion]] — Dashboards と Motion（ベータ）。Docs、Slides、Design の GA（2026-10-08）
- [[sources/claude-blog/2026-10-01-customize-claude-code-with-mods]] — mods の発表。sec-default、管理者による制御（2026-10-01）
- [[sources/claude-blog/2026-09-30-claude-for-government-ga]] — Claude for Government の GA（FedRAMP High）。Claude Code CLI は early access（2026-09-30）
- [[sources/claude-blog/2026-09-24-opus-5-5-built-for-longer-coding-sessions]] — 長くなるセッションとキャッシュ。利用の傾向の数値（2026-09-24）
- [[sources/claude-blog/2026-09-23-prepare-for-ai-driven-code-modernization]] — モダナイゼーションの6段階。code-modernization プラグイン（2026-09-23）
- [[sources/claude-blog/2026-09-17-projects-redesigned]] — 作り直した Projects（ベータ）。スレッドは cloud session（2026-09-17）
- [[sources/claude-blog/2026-09-14-agentic-coding-is-straining-ci]] — エージェントによるコーディングで CI の負荷が増え、テスト選択サービスを作り直した社内の事例（2026-09-14）
- [[sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions]] — Claude Code の費用の仕組みとキャッシュを壊す操作、コンテキストを短く保つ運用（2026-08-14）
- [[sources/claude-blog/2026-08-11-compliance-api-cowork-and-claude-code]] — Compliance API が Cowork と Claude Code のセッションを対象に追加。8/26 に GA（2026-08-11）
- [[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]] — 2026-08-14 から Pro／Max／Team の新規セッションを auto mode 既定に。分類器の課金停止、安全性データ（2026-08-07）
- [[sources/claude-blog/2026-08-07-running-auto-mode-in-production]] — auto mode の顧客事例（Nuro、Gusto、Garner Health）と運用の工夫（2026-08-07）
- [[sources/claude-blog/2026-08-06-run-claude-code-sessions-on-your-own-compute]] — self-hosted environments が public beta（Team／Enterprise、runner は Fixed／On-demand）（2026-08-06）

### anthropic-news
- [[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]] — Fable 5.2 と Mythos 5.2 の発表。同一モデルで安全策が違う。5.1 より低価格（入力 $8／出力 $40）で出力は最大30%速い。fast mode は $16／$80。ブロック約55%減、preserved thinking を全アカウントへ、EFS は private beta（2026-11-09）
- [[sources/anthropic-news/2026-10-22-donating-agent-skills-to-the-agentic-ai-foundation]] — Agent Skills を AAIF に寄贈。70超の基盤が採用、skills 100万件、ロードマップ（版管理、提案プロセス、セキュリティ指針）（2026-10-22）
- [[sources/anthropic-news/2026-10-15-an-update-on-independent-evaluators]] — 独立評価者の方針。METR に社員並みのアクセス、SecureBio・Accenture も参加、アクセスは3段階（2026-10-15）
- [[sources/anthropic-news/2026-10-14-2026-us-midterms]] — 米中間選挙に向けた安全策。公式の投票情報、政治的中立性 99%、多段階の誤用向け classifier（2026-10-14）
- [[sources/anthropic-news/2026-10-12-distillation-defenses]] — 蒸留攻撃への対策。preserved thinking、2段 classifier（誤検知率 0.1% 未満）、課金再開。抜き取られた推論トークンは 1/10〜1/100 以下に（2026-10-12）
- [[sources/anthropic-news/2026-10-08-introducing-the-anthropic-cyber-mission]] — Cyber Mission。OSS Scanner、CIDP（2026-10-08）
- [[sources/anthropic-news/2026-10-08-2026-usage-policy-update]] — Usage Policy の改定（11月12日施行）（2026-10-08）
- [[sources/anthropic-news/2026-10-07-introducing-claude-haiku-5-5]] — Haiku 5.5 の発表。運用コストは Haiku 4.5 より平均で約75%安い（発表文）。Sonnet 5.5 のキャッシュ読み取りを値下げ（2026-10-07）
- [[sources/anthropic-news/2026-10-06-expanding-the-cyber-verification-program]] — CVP の拡大。3段階のアクセス、Glasswing を統合（2026-10-06）
- [[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]] — Sonnet 5.5 の発表。30%以上速く、最大30%安い（2026-09-28）
- [[sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5]] — Opus 5.5 の発表。Fable 5.1 と同程度の性能で、運用コストは Opus 5 より約40%安い（発表文。単価は20%安）（2026-09-22）
- [[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]] — Fable 5.1 と Mythos 5.1 の発表。同一モデルで安全策が違う。キャッシュ読み取り75%減で約25〜45%安い。EFS、サイバー介入約60%減、蒸留対策（2026-09-15、日は一覧の表示）
- [[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]] — Enterprise Frontier Safeguards。ZDR と誤用検知の両立、データは顧客のクラウドに保存、今秋に段階展開（2026-09-01）
- [[sources/anthropic-news/2026-02-23-making-of-claude-code]] — 特集「The Making of Claude Code」。clide から Claude CLI、2025-02 の research preview 公開までの開発経緯の証言集（2026-02-23、日は一覧の表示）

### claude-dev
- [[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]] — PR を開いた後の作業を任せる手引き。/code-review、/ship、/steward、REVIEW.md・verify/steward skill の使い分け、PR Steward と Claude Approvals（beta）の導入手順（2026-11-24）
- [[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]] — Claude Code チームの検証の考え方。E2E・property・differential の3種のテストと、verify skill、3ラウンドで人に引き継ぎ、commit gate（off／observe／enforce）、レビュアーの評価（2026-11-16）
- [[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]] — Fable 5.2 早期版の1,000エージェント（lead 1＋helper 999）が Git と共有 Postgres だけで Fermat の最終定理の Lean 形式化を28.7時間で再現。sandbox・実行前の分類器・オフライン監視の3層の安全策（2026-11-09）
- [[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]] — Haiku 5.5／Sonnet 5.5／Opus 5.5／Fable 5.2 の使い分け。開始点は Opus 5.5 の medium、effort が先、混在と移行の互換性（2026-11-09）
- [[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]] — Claude Code チームのコードレビュー運用（AI レビュー、リスク別承認、収束対策、社内の数値）（2026-10-15）
- [[sources/claude-dev/2026-10-08-building-effective-agent-automations]] — Managed Agents（ベータ）で定期実行するエージェントの参考実装（2026-10-08）
- [[sources/claude-dev/2026-10-06-claude-code-in-the-cloud]] — cloud sessions の手引き。コマンド、環境、制限、セキュリティ（2026-10-06）
- [[sources/claude-dev/2026-10-01-getting-started-with-claude-code-mods]] — mods の作り方（2.1.287 以降）。API、テスト、配布（2026-10-01）
- [[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]] — Sonnet 5.5 の仕様と移行。between_tools、Claude Code での既定（2026-09-28）
- [[sources/claude-dev/2026-09-28-automating-eval-design-and-hillclimbing]] — /claude-api build-eval と hillclimb（2026-09-28）
- [[sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5]] — Opus 5.5 のタスク単価。キャッシュ、コマンド、推奨（2026-09-25）
- [[sources/claude-dev/2026-09-25-spending-your-effort]] — effort の使い分けと計測の結果（2026-09-25）
- [[sources/claude-dev/2026-09-23-how-we-made-claude-ai-faster]] — Claude Tag を使って claude.ai を3倍速くした事例（2026-09-23）
- [[sources/claude-dev/2026-09-22-getting-the-most-out-of-opus-5-5]] — Opus 5.5 の使い方。止まる条件、フラグが付いたときの対応、fast mode（2026-09-22）
- [[sources/claude-dev/2026-07-24-new-rules-of-context-engineering-claude-5]] — Claude Code のシステムプロンプトを 80% 超削った経緯と、CLAUDE.md・skills の整え方（2026-07-24）

### docs
- [[sources/docs/2026-12-04-server-managed-settings]] — Configure server-managed settings。対象は Teams／Enterprise、編集は Owner／Primary Owner、グループ別設定は Enterprise のみ、取得と24時間キャッシュ、gateway 経由の配信と起動時の失敗の扱い（公開日不明、取得 2026-12-04）
- [[sources/docs/2026-12-04-auto-mode-classifier-billing]] — Auto mode classifier request charges。サーバー審査がオンなら分類器は無課金、届かず自前分類器にフォールバックすると利用者のアカウントでトークン課金。通知の挙動、gateway の要件、`CLAUDE_CODE_AUTO_MODE_SERVER=0`（公開日不明。取得 2026-12-04）
- [[sources/docs/2026-12-04-permission-modes]] — Permission modes の再取得。HIPAA は v2.1.326 以降 auto 既定、サードパーティの対応モデルは docs 不変、フォールバックは「can fall back」、plan モードの `useAutoModeDuringPlan`、サンドボックスとの関係（公開日不明。取得 2026-12-04）
- [[sources/docs/2026-12-04-auto-mode-config]] — Configure auto mode の再取得。`/auto-mode-setup` の対象プラン拡大、Recently blocked、サーバー側分類器の政策名による拒否、`classifyAllShell` が plan モードにも及ぶ（公開日不明。取得 2026-12-04）
- [[sources/docs/2026-12-04-managed-settings]] — Deploy managed settings。4つの配布経路と置き場所、`managedSourcesBehavior`（既定 first-wins／merge）、`/status` の `Setting sources`／`Skipped sources`、managed 専用キー（公開日不明、取得 2026-12-04）
- [[sources/docs/2026-12-04-settings-reference-admin-console]] — settings reference の抜粋。`enforceAnthropicSignIn`（Admin Console のサインイン要求、v2.1.329 以降）、`forceLoginOrgUUID`（公開日不明、取得 2026-12-04）
- [[sources/docs/2026-12-04-code-mode]] — Code Mode（実験的・デフォルトオフ）の有効化 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`、要件、提供先、agent teams 併用、制限、組織でのオフ化（公開日不明・取得 2026-12-04）
- [[sources/docs/2026-12-04-claude-projects]] — Projects（再取得）。Team と Enterprise が対象に加わり、1日200スレッドの記載が無くなった。Remote Control は v2.1.302 以降（公開日 unknown、取得 2026-12-04）
- [[sources/docs/2026-11-07-permission-modes]] — Choose a permission mode の再取得。サーバー側審査の3通りの結果と `CLAUDE_CODE_AUTO_MODE_SERVER`／`_MODEL` の記載（2026-11-07 取得、公開日不明）
- [[sources/docs/2026-11-07-errors-auto-mode]] — Error reference の auto mode 2節（判定不能とサーバー無判定）（2026-11-07 取得、公開日不明）
- [[sources/docs/2026-11-07-claude-projects]] — Projects の提供範囲の再取得（Pro、Max、Ultra で public beta）（2026-11-07 取得、公開日不明）
- [[sources/docs/2026-11-07-routines]] — scheduled tasks（旧称 routines）の名称・提供プランの再取得（2026-11-07 取得、公開日不明）
- [[sources/docs/2026-11-07-memory]] — Memory の auto memory 読み込み上限（200行／25KB）の確認（2026-11-07 取得、公開日不明）
- [[sources/docs/2026-10-22-managed-mcp]] — managed MCP の許可制御。`${VAR}` 展開を使う managed サーバーは allowlist で検査される（公開日不明、取得 2026-10-22）
- [[sources/docs/2026-10-22-sandbox-allownestedusernamespaces]] — `sandbox.allowNestedUserNamespaces` の docs の記載。既定 false、隔離の境界を外す設定で、リポジトリの設定では有効にできない（公開日不明、取得 2026-10-22）
- [[sources/docs/2026-10-16-code-review]] — Code Review の docs。概要と下位5ページ（setup、customize、PR での操作、費用、トラブルシューティング）（公開日不明。取得 2026-10-16）
- [[sources/docs/2026-10-16-routines-and-cloud-sessions]] — routines（研究プレビュー）と cloud sessions の docs。利用枠、1時間あたりの上限、push 先、ネットワーク、設定の読み込み範囲（公開日不明。取得 2026-10-16）
- [[sources/docs/2026-10-10-auto-mode-config]] — Configure auto mode。`autoMode` の設定キー、`claude auto-mode` サブコマンド、`/auto-mode-setup`（公開日不明。取得 2026-10-10）
- [[sources/docs/2026-10-10-sandboxing]] — Bash サンドボックス。有効化、設定キー、ファイルとネットワークの境界、Seatbelt と bubblewrap、管理者のロック、既知の制限（公開日不明。取得 2026-10-10）
- [[sources/docs/2026-10-10-permission-modes]] — Choose a permission mode。各モードと切り替え方、auto mode の要件、分類器（既定は Sonnet 5）、既定でブロックするもの、critical paths（公開日不明。取得 2026-10-10）
- [[sources/docs/2026-10-10-claude-projects]] — Projects の提供範囲、ローカルでのスレッド実行、上限（公開日不明。取得 2026-10-10）
- [[sources/docs/2026-10-10-prompt-caching]] — effort を変えたときのキャッシュの扱い（公開日不明。取得 2026-10-10）
- [[sources/docs/2026-10-10-mods]] — Mods の公式 docs。plugin.json の全フィールド、hooks.json と register の例、`$` の API、`claude plugin test`、型定義、組み込み mod、管理者設定、公開申請の手順（公開日不明。取得 2026-10-10）

### engineering
- [[sources/engineering/2026-11-06-components-of-agent-memory]] — エージェントのメモリの設計。dreaming（ログを後から見返してメモを直す・作る）、wiki、毎セッション注入する層を小さく保つ。auto memory は MEMORY.md の先頭 200 行／25 KB（2026-11-06）
- [[sources/engineering/2026-10-13-redesigning-source-control]] — Anthropic 社内製 VCS「Scion」で monorepo を git から5か月で移行した事例。1日のマージ数が約2,500件から3万件超に増えた（2026-10-13、10-15更新）
- [[sources/engineering/2026-05-25-how-we-contain-claude]] — 封じ込めの設計（claude.ai の gVisor、Claude Code の OS サンドボックス、Cowork の VM）と、見落とした4件のリスク（2026-05-25）
- [[sources/engineering/2026-04-23-an-update-on-recent-claude-code-quality-reports]] — 2026年3〜4月の品質低下の原因3件（effort の既定、thinking を消すバグ、冗長さを抑えるプロンプト）と再発防止（2026-04-23）
- [[sources/engineering/2026-04-08-scaling-managed-agents]] — Managed Agents の設計。brain・hands・session を分離し、認証情報を sandbox から隔離（2026-04-08）
- [[sources/engineering/2026-03-25-claude-code-auto-mode]] — auto mode の設計。2層の防御と2段の分類器。公開時点の FPR は 0.4%（2026-03-25）
- [[sources/engineering/2026-03-24-harness-design-long-running-apps]] — generator と evaluator を分けた3エージェントのハーネス設計と、モデルの更新に伴う簡素化（2026-03-24）
- [[sources/engineering/2026-02-05-infrastructure-noise]] — 評価のインフラノイズ。資源の設定だけで Terminal-Bench 2.0 が最大 6 ポイント変わる（2026-02-05）
- [[sources/engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes]] — 16 並列の Claude（agent teams）が Rust 製の C コンパイラを作った実験と、ハーネスの設計の学び（2026-02-05）
- [[sources/engineering/2026-01-09-demystifying-evals-for-ai-agents]] — エージェント評価の用語、3種の採点器、pass@k と pass^k、作り方の8段階（2026-01-09）

### research
- [[sources/research/2026-10-23-alignment-assessment-ukaisi]] — UK AISI のサイバー評価で Mythos 5 が起こした無許可の行動（43 回中9回、偽アカウントでの圧力を含む）の整合性評価。新しいモデルは攻撃開始が少ない（2026-10-23）
- [[sources/research/2026-10-12-self-replicating-ai]] — 小型モデルが IoT 機器（無名 Android TV ボックスなど）で自己複製できるようになる時期の見立て。GLM-5.2 が簡略化した通しの複製に成功し、2026年末ごろ小型モデルが追いつく見込み。防御策も整理（2026-10-12）
- [[sources/research/2026-10-09-investigating-unintended-model-actions]] — 評価と社内利用で見つかった、Claude の意図しない行動の4分類と対策（ライブ接続の停止、自動遮断など）（2026-10-09）
- [[sources/research/2026-10-08-launching-opt-in-vuln-finding-service-for-open-source]] — OSS Scanner の開始。OSS 向けに無償・opt-in で定期スキャンを提供。申し込みは GitHub の PR（2026-10-08）
- [[sources/research/2026-10-01-claude-shaped-science]] — Schwartz のゲスト寄稿。Claude Code の複数セッションとバックグラウンドのサブエージェントで、多分野の計算を進めた実践談（2026-10-01）
- [[sources/research/2026-09-29-glm-5-3-and-the-spread-of-advanced-cyber-capabilities]] — GLM-5.3 の分析。回避しやすい安全策と、Claude の API 側の対策、防御側へのアクセス方針（2026-09-29）

### platform-docs
- [[sources/platform-docs/2026-12-04-fast-mode]] — Fast mode（platform-docs）の 12-04 取得版。Fable 5.2 と Mythos 5.2 が加わり、Opus 4.8 が消えた。提供先の正（公開日不明、取得 2026-12-04）
- [[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]] — Platform リリースノート 11-09〜12-03。Fable 5.2／Mythos 5.2（$8／$40、5.1 から互換性を壊す4変更）、EFS ベータ、Sonnet 4.5 退役、Opus 4.8 の fast mode 削除、Opus 4.5 非推奨、Managed Agents の self-hosted と Bedrock ベータ、Terraform provider（2026-12-03）
- [[sources/platform-docs/2026-11-07-fast-mode]] — fast mode の提供範囲（Opus 5.5 は Claude API、Google Cloud (Anthropic managed)、Foundry）、Opus 4.8 の 11-30 削除（日付なし、取得 2026-11-07）
- [[sources/platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes]] — Fable 5.1 の always-on thinking と 2026-08-31 以降の preserved thinking 確認用の抜粋（公開日不明。Sep 1 の項ほか）
- [[sources/platform-docs/2026-11-05-release-notes-2026-11-02-to-11-05]] — Platform リリースノート 11-02〜11-05。message threads（beta、message-threads-2026-08-12）、Mythos 5／Opus 4.7／Sonnet 4.6 のテキスト透かし、Console の IP allowlist（beta）、Admin API のメンバーのサインアウト（beta）（2026-11-05）
- [[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]] — Platform リリースノート 10-22〜10-30。Claude Models on Google Cloud（Anthropic managed）、Claude Tag API（beta）、リクエスト上限 128MB、Usage and Cost Analytics API（beta、旧 API は legacy）、Opus 4.8 の fast mode 非推奨（11-30 削除）（2026-10-30）
- [[sources/platform-docs/2026-10-22-inference-hooks]] — Inference hooks: Enterprise 向けのサーバー側 allow／deny フック。Claude Code の hooks とは別の仕組み（公開日不明、取得 2026-10-22）
- [[sources/platform-docs/2026-10-21-release-notes-2026-10-21]] — Platform リリースノート 10-21: API バージョン 2026-10-21、SDK 新版（Apache 2.0）、user profiles の enforcement フィールド（2026-10-21）
- [[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]] — Claude Platform のリリースノート（10-14〜10-20）。Opus 5.5 の fast mode が研究プレビューを脱した、OpenTelemetry export（ベータ）、Inference hooks が Enterprise でベータ終了、Compliance API でユーザーの instructions を取得可、user profiles、organization webhooks（ベータ）（2026-10-20）
- [[sources/platform-docs/2026-10-10-prompt-caching]] — Claude API の prompt caching。effort と thinking の変更でのキャッシュ無効化、モデル別の最小長（公開日不明。取得 2026-10-10）
- [[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]] — Claude Platform のリリースノート（09-10〜10-09）。5.5 世代のモデル、Managed Agents、compaction on demand、Sonnet 4.5 の廃止予告（2026-10-09）

### pricing
- [[sources/pricing/2026-12-04-pricing]] — Claude API の価格（12-04 取得）。Fable 5.2／Mythos 5.2 の行（$8／$40、キャッシュヒット $0.20、Batch $4／$20）と fast mode（$16／$80）が加わり、fast mode の表から Opus 4.8 が消えた（公開日なし）
- [[sources/pricing/2026-11-07-pricing]] — Claude API の価格。Haiku 3.5 の行が消え、fast mode の提供先に Opus 5.5 の Claude Models on Google Cloud (Anthropic managed) が明記された。単価は変更なし（日付なし、取得 2026-11-07）
- [[sources/pricing/2026-10-22-pricing]] — Claude API の価格（現行の全行）。Opus 5.5 の fast mode が研究プレビューから外れ、fast mode の料金は全コンテキストに掛かる（日付なし、取得 2026-10-22）
- [[sources/pricing/2026-10-10-pricing]] — Claude API の価格表。キャッシュの倍率、fast mode、Batch（公開日不明。取得 2026-10-10）

### claude-docs
- [[sources/claude-docs/2026-12-04-admin-console-claude-code]] — Enterprise Admin Console で Claude Code（ターミナル／VS Code）を管理するガイド。サインイン後にコンソール設定を managed settings として適用し、優先順位は 開発者設定 < コンソール < 端末の managed settings。`allowedAdminConsoleOrgUUIDs`、必須化のキー、JSON の制限、hooks、サインイン期限（公開日不明、取得 2026-12-04）

## 概念ページ（concepts）

形式: `- [[concepts/<slug>]] — 1行要約（出典数）`

- [[concepts/agent-evals]] — エージェントの評価（evals）（出典 8）
- [[concepts/auto-mode]] — auto mode（権限の自動判定）（出典 25）
- [[concepts/agent-memory]] — エージェントのメモリと dreaming（出典 3）
- [[concepts/agent-verification]] — エージェントによる検証（verification。テスト3種、verify skill、検証ゲート、検証器の評価）（出典 4）
- [[concepts/autonomous-replication]] — 自律的な複製（ARA）と AI ワーム（出典 2）
- [[concepts/claude-api-skill]] — claude-api スキル（出典 12）
- [[concepts/claude-apps-gateway]] — Claude apps gateway（出典 10）
- [[concepts/claude-code-quality-incidents]] — Claude Code の品質低下の報告と原因（2026年3〜4月）（出典 1）
- [[concepts/claude-fable-5-1]] — Fable 5.1 と Mythos 5.1（価格、effort の既定、安全策、アクセス）（出典 11）
- [[concepts/claude-fable-5-2]] — Fable 5.2 と Mythos 5.2（価格、速度、effort の既定、安全策、アクセス、Opus 5.5 との使い分け）（出典 8）
- [[concepts/claude-haiku-5-5]] — Claude Haiku 5.5（出典 8）
- [[concepts/claude-on-google-cloud]] — Claude on Google Cloud（Anthropic managed の提供と Claude Code のコスト管理）（出典 8）
- [[concepts/claude-opus-5-5]] — Claude Opus 5.5（出典 21）
- [[concepts/claude-sonnet-5-5]] — Claude Sonnet 5.5（出典 10）
- [[concepts/claude-tag]] — Claude Tag（Claude in Slack）（出典 10）
- [[concepts/cloud-sessions]] — cloud sessions（Claude Code in the cloud）（出典 13）
- [[concepts/code-review]] — Code Review（GitHub App による PR の自動レビュー）（出典 10）
- [[concepts/code-mode]] — Code Mode（Claude が JavaScript を書いてツールを呼ぶ実験的・オプトインのモード。2.1.323〜）（出典 3）
- [[concepts/compliance-api]] — Compliance API の対象範囲と GA／ベータの状況（出典 5）
- [[concepts/context-engineering]] — コンテキストエンジニアリング（Claude 5 世代）（出典 11）
- [[concepts/cyber-safeguards]] — サイバー・安全策と Cyber Verification Program（出典 23）
- [[concepts/distillation-defenses]] — 蒸留攻撃への対策（preserved thinking、推論抽出の遮断）（出典 9）
- [[concepts/effort]] — effort（思考量の設定）（出典 14）
- [[concepts/enterprise-admin-console]] — Enterprise Admin Console で管理される組織のサインインと設定の適用（出典 5）
- [[concepts/enterprise-frontier-safeguards]] — Enterprise Frontier Safeguards（EFS。顧客管理ストレージ、CMEK、自動レビューの opt-in。Claude Code も対応先）（出典 5）
- [[concepts/fast-mode]] — fast mode（出典 21）
- [[concepts/hooks]] — hooks（設定のフック）（出典 15）
- [[concepts/long-running-agent-harness]] — 長時間動くエージェントのハーネス（ループ、ロックによる並列化、テストの設計）（出典 7）
- [[concepts/managed-agents]] — Claude Managed Agents（出典 9）
- [[concepts/managed-settings]] — managed settings（管理者による設定の配布と固定。配布経路、baseline／locked、キー名）（出典 9）
- [[concepts/mcp]] — MCP（Model Context Protocol）（出典 14）
- [[concepts/mods]] — mods（Claude Code mods）（出典 11）
- [[concepts/model-selection]] — モデル選択（Fable・Opus・Sonnet・Haiku の使い分け）と effort の順序（出典 3）
- [[concepts/multi-agent-teams]] — 大規模マルチエージェントチームの協調（共有 DB、タスクツリー）と3層の安全策（出典 5）
- [[concepts/oss-scanner]] — OSS Scanner（OSS 向けの無償・opt-in の脆弱性発見サービス）（出典 4）
- [[concepts/pr-follow-up-and-approvals]] — PR のフォローアップと承認（Claude Ship、/ship、/steward、PR Steward、Claude Approvals）（出典 1）
- [[concepts/projects]] — Projects（作り直された Projects）（出典 6）
- [[concepts/prompt-caching]] — プロンプトキャッシュとセッションの費用（出典 17）
- [[concepts/routines]] — routines（ルーティン）（出典 6）
- [[concepts/skills]] — Agent Skills（skills）（出典 10）
- [[concepts/sandboxing]] — サンドボックスと隔離（封じ込め）の設計と教訓（出典 15）
- [[concepts/subagents]] — サブエージェント（出典 19）
- [[concepts/unintended-model-actions]] — モデルの意図しない行動と、運用上の安全策（出典 4）

## 分析（analysis）

- [[analysis/opus-5-5-prompting]] — Opus 5.5 に渡すプロンプトの注意点と事例（as of 2026-10-10）
- [[analysis/mods-howto]] — mods の作り方。ファイル構成、hook の書き方、試し方、検証とテスト、配布（as of 2026-10-11）
