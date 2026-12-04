---
type: concept
title: auto mode（権限の自動判定）
updated: 2026-12-04
sources:
  - sources/docs/2026-12-04-permission-modes
  - sources/docs/2026-12-04-auto-mode-config
  - sources/docs/2026-11-07-permission-modes
  - sources/docs/2026-11-07-errors-auto-mode
  - sources/claude-blog/2026-08-07-running-auto-mode-in-production
  - sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code
  - sources/engineering/2026-03-25-claude-code-auto-mode
  - sources/engineering/2026-05-25-how-we-contain-claude
  - sources/claude-dev/2026-10-06-claude-code-in-the-cloud
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09
  - sources/docs/2026-10-10-auto-mode-config
  - sources/docs/2026-10-10-permission-modes
  - sources/docs/2026-10-10-sandboxing
  - sources/gh-changelog/2026-10-18-v2-1-302
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/research/2026-10-23-alignment-assessment-ukaisi
  - sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-auto-mode-classifier-billing
  - sources/docs/2026-12-04-code-mode
  - sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code
---

# auto mode

## 概要

Claude Code の承認を、人ではなくモデルベースの分類器に任せるモード。手動承認と `--dangerously-skip-permissions` の中間にあたる（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。設計の一次情報は2026-03-25の Engineering 記事で、設定の仕様は docs の設定ページ（[[sources/docs/2026-10-10-auto-mode-config]]）。auto mode の要件・分類器・既定ブロックは docs の Permission modes ページ（[[sources/docs/2026-10-10-permission-modes]]）。

## 現状（as of 2026-12-04）

設計の記述は2026-03-25の記事に基づく。数値とモデルは「公開時点の値」。仕様・提供範囲・モデルは docs（[[sources/docs/2026-10-10-permission-modes]]、[[sources/docs/2026-10-10-auto-mode-config]]）を正とする。

**docs の Permission modes ページ（取得日 2026-10-10）**

- 開始モード: Claude Code v2.1.283 以降、auto mode は対話的な terminal と VS Code セッションの組み込みの開始モード（全プラン・全プロバイダ）。それ以前は Pro、Max、Team のみ（2026-11-07 の再取得では、旧版の対象に Ultra も列挙されている）。HIPAA 構成の組織では `default` 開始（v2.1.285 以降）。cloud sessions は組織が許可しモデルが対応する場合のみ Auto を提供（[[sources/docs/2026-10-10-permission-modes]]）。
- 要件: プランは全プラン。Team／Enterprise は既定で利用可で、管理者は managed settings の `permissions.disableAutoMode: "disable"` で無効化できる。プロバイダは Anthropic API、Claude Platform on AWS、Bedrock、Google Cloud の Agent Platform、Foundry、サインイン済み Claude apps gateway。段階（プレビュー等）の記載は無い（[[sources/docs/2026-10-10-permission-modes]]）。
- 対応モデル: Anthropic API と Claude Platform on AWS は Opus 4.6 以降、Sonnet 4.6 以降、Haiku 5.5、Fable。Bedrock、Agent Platform、Foundry、Claude apps gateway は Sonnet 5 以降、Opus 4.7 以降、Haiku 5.5、Fable のみ（Haiku 5.5 は v2.1.293 以降）。Sonnet 4.5、Opus 4.5、Haiku 4.5、claude-3 系は非対応（[[sources/docs/2026-10-10-permission-modes]]）。
- 分類器のモデル: 既定で Sonnet 5（`/model` の選択ではない）。サーバー側で設定されたモデルがあればそちらが優先。セッションが Sonnet 4.6 か `availableModels` が Sonnet 5 を除外している場合はセッションのモデル、Fable セッションでは Opus。第三者プロバイダでの Opus の代替は `ANTHROPIC_DEFAULT_OPUS_MODEL`、未設定なら Opus 5（[[sources/docs/2026-10-10-permission-modes]]）。FPR などの性能数値の記載は無い。
- 分類器が見るもの: ユーザーのメッセージ、読み取り専用以外のツール呼び出し、CLAUDE.md。ツール結果は除かれる。別にサーバー側 probe が入力のツール結果を走査。PostToolUse hook の `classifierContext` で注釈できる（v2.1.236 以降）。サーバー側審査（Anthropic API 直結は v2.1.271〜281 以降、段階的展開）がある。2026-10-10 取得分の要約は「無判定は拒否」とだけ書いていたが、2026-11-07 の再取得では、サーバーが「セッションを審査しない」場合は自前の分類器へフォールバックし、「あるアクションに判定を返さない」場合のみ拒否、と 2 つに分かれていた（下の「docs 再取得（2026-11-07）」。2.1.319 との関係は下の未解決・矛盾で整理済み。docs を採用）（[[sources/docs/2026-10-10-permission-modes]]、[[sources/docs/2026-11-07-permission-modes]]）。→ [[concepts/hooks]]
- 既定でブロック: `curl | bash`、機微データの外部送信、本番デプロイ、IAM 付与、force push、`git reset --hard` 等、`terraform destroy` 等、人間未承認 PR のマージ、CI 無効化、トンネル、IMDS からの認証情報取得（v2.1.257 以降）など約40項目。バージョン別の追加あり（v2.1.203、205、257、261）。全文は同ページの `#what-the-classifier-blocks-by-default` と `claude auto-mode defaults`。既定で許可: 作業ディレクトリ内の操作、lock ファイルの依存 install、作業中リポジトリの任意ブランチへの push 等（[[sources/docs/2026-10-10-permission-modes]]）。
- critical paths: `rm`/`rmdir` の対象（ルート、ホーム、作業ディレクトリとその親など）は、allow ルールや hook の allow で承認されず、既定では分類器も通らない。auto では terminal で承認を求め（2分のカウントダウン、時間切れで拒否）、terminal 以外では即拒否（v2.1.281 以降）（[[sources/docs/2026-10-10-permission-modes]]）。
- 拒否時: 通知と `/permissions` の Recently denied。3回連続か合計20回で一時停止してプロンプトに戻る（設定不可）。`-p` でプロンプト手段が無い場合はそのアクションを実行せず、Claude は作業を続け、実行は止まらない（[[sources/docs/2026-10-10-permission-modes]]）。
- 会話での境界（「push するな」）は分類器が履歴から読み直す。圧縮で失われうるので、確実にするなら deny ルール。承認は行為と危険の具体点を名指しした1回分のみ有効（[[sources/docs/2026-10-10-permission-modes]]）。
- auto mode に入ると `Bash(*)`、`Bash(python*)`、パッケージマネージャ実行、`Agent`、`Monitor` の広い allow ルールは外され、抜けると復元（[[sources/docs/2026-10-10-permission-modes]]）。

**サンドボックスとの関係（docs）**

- auto mode でサンドボックスが有効なとき、コマンドは必要なホストを列挙し、分類器がコマンドと一緒に審査する（v2.1.271 以降）。承認された一覧はそのコマンドの間だけ有効で、設定には残らない。`strictAllowlist` や `allowManagedDomainsOnly` が有効なら拒否（[[sources/docs/2026-10-10-sandboxing]]）。
- `dangerouslyDisableSandbox` によるサンドボックス外での再実行は、auto mode では別の分類器が評価する（[[sources/docs/2026-10-10-sandboxing]]）。
- サンドボックスの auto-allow と auto mode は別の仕組みで、組み合わせられる。auto-allow でも明示的な deny、critical path の `rm`/`rmdir`、内容指定の ask ルールは有効（[[sources/docs/2026-10-10-sandboxing]]、[[sources/docs/2026-10-10-permission-modes]]）。→ [[concepts/sandboxing]]

**docs の設定仕様（取得日 2026-10-10）**

- 提供範囲: 全ユーザー、全プロバイダ（Anthropic API、Claude Platform on AWS、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、サインイン済み Claude apps gateway）。利用不可のときは Permission modes ページの要件を確認、と案内（[[sources/docs/2026-10-10-auto-mode-config]]）。このページに研究プレビュー等の段階の記載は無い。
- 既定の信頼範囲は作業ディレクトリと現在のリポジトリの設定済み remote のみ。作業リポジトリの任意のブランチ（既定ブランチ含む）への push と PR 作成は既定で許可。`production`/`release`/`gh-pages` など配布先を示す非既定ブランチへの push は分類器が本番デプロイとして個別判断。force push や秘密情報の混入はブロックのまま（[[sources/docs/2026-10-10-auto-mode-config]]）。
- 設定キー: `autoMode.environment` / `allow` / `soft_deny` / `hard_deny` / `classifyAllShell`。`"$defaults"` を含めないとそのセクションの既定が置き換わる（[[sources/docs/2026-10-10-auto-mode-config]]）。
- 優先順位は hard_deny → soft_deny → allow（soft_deny の例外）→ 直接かつ具体的なユーザーの意図、の4段。`permissions.deny` と明示的な `permissions.ask` は分類器より前に評価される（[[sources/docs/2026-10-10-auto-mode-config]]）。
- `autoMode` はユーザー設定、managed settings、`--settings`/Agent SDK から読む。プロジェクトの `.claude/settings*.json` からは読まない（[[sources/docs/2026-10-10-auto-mode-config]]）。
- CLI: `claude auto-mode defaults`（`--label` は v2.1.208 以降）、`config`、`critique`、`reset`（v2.1.212 以降、`--yes`）（[[sources/docs/2026-10-10-auto-mode-config]]）。
- 既定ルールの全文はページに無く `claude auto-mode defaults` で確認する前提。ページ内で名前が出るのは soft_deny の `Git Destructive`、allow の `Test Artifacts`、拒否理由の `[Data Exfiltration]`、`[Production Deploy]`。`$defaults` なしで失う例は force push、`curl | bash`、本番デプロイ、auto-mode bypass（soft_deny）と組み込みのデータ流出ルール（hard_deny）（[[sources/docs/2026-10-10-auto-mode-config]]）。
- 環境の文脈は context / trust / sensitivity の3種のスロット（Organization、Source control、Trusted cloud buckets、Host containment 等）。`/auto-mode-setup` が下書きを生成（Pro、Max、Team、v2.1.228 以降、cloud session では不可）。`/permissions` の Auto mode タブは v2.1.246 以降（[[sources/docs/2026-10-10-auto-mode-config]]）。

**docs 再取得（2026-11-07）の auto mode 関連**

- 分類器の既定モデルは引き続き Sonnet 5。`CLAUDE_CODE_AUTO_MODE_MODEL`（v2.1.302 以降、フルのモデル ID）が docs に記載された。`/status` の `Auto mode server` が `Enabled` なら、分類器リクエストはサーバー審査の対象外の呼び出しだけ（[[sources/docs/2026-11-07-permission-modes]]）。
- サーバー側審査の結果は 3 通り。(a) サーバーが審査する、(b) サーバーがセッションを審査しない（結果なしで完了、または審査しないと回答。原因は審査を落とす gateway／proxy、未対応のプラットフォーム・リージョン・認証情報）。このとき Claude Code は自前の分類器リクエストへフォールバック、(c) サーバーが特定のアクションに判定を返さない。このとき実行せず拒否し、10 回連続でターンを止める（[[sources/docs/2026-11-07-permission-modes]]、[[sources/docs/2026-11-07-errors-auto-mode]]）。
- `CLAUDE_CODE_AUTO_MODE_SERVER=0` はサーバーに聞かず常に自前の分類器を使う変数として記載あり（Anthropic API 直結は v2.1.281 以降）。`=1` は直結で審査をオンにする（`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 併用時を除く）。v2.1.282 以降は feature flag を取得しないセッションも既定でサーバーに聞く（[[sources/docs/2026-11-07-permission-modes]]）。
- `claude -p` と Agent SDK は権限モード未指定なら v2.1.302 以降 Manual（`default`）で開始。対話の terminal／VS Code は v2.1.283 以降 `auto`。プランの列挙に Ultra を含む（Pro、Max、Ultra、Team）（[[sources/docs/2026-11-07-permission-modes]]）。
- 2.1.319 の変更（フォールバック廃止、尋ねるか拒否、`claude -p` の exit 1）に当たる記述は、この取得分の docs には無い（[[sources/docs/2026-11-07-permission-modes]]、[[sources/docs/2026-11-07-errors-auto-mode]]）。

**docs 再取得（2026-12-04）の auto mode 関連**

- サードパーティ（Bedrock、Google Cloud の Agent Platform、Foundry、サインイン済み Claude apps gateway）上の対応モデルは、docs では引き続き「Sonnet 5 以降、Opus 4.7 以降、Haiku 5.5、Fable のみ」。それ以外のモデルでは Manual で始まる。Anthropic API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）は Opus 4.6 以降、Sonnet 4.6 以降、Haiku 5.5、Fable。CHANGELOG 2.1.328 の Opus 4.6／Sonnet 4.6 のサードパーティ対応に当たる記述は docs に無い。仕様は docs を正とし、docs を採用して閉じた（CHANGELOG 2.1.328 の記述は「CHANGELOG の記述、docs と不一致」として残す。未解決・矛盾を参照）。2.1.332（Sonnet 5／5.5 に移ると既定開始）は docs の表と矛盾しない（[[sources/docs/2026-12-04-permission-modes]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- HIPAA 構成: v2.1.326 以降の terminal と VS Code は auto が既定開始。v2.1.285〜v2.1.325 の対象セッションは Manual（`default`）。docs の開始モード表の順序は、`disableAutoMode` が `"disable"` なら `default`、`claude -p`／Agent SDK は `default`、HIPAA、その他の terminal／VS Code（v2.1.283 以降 `auto`）。組織で外すには `permissions.disableAutoMode: "disable"`（[[sources/docs/2026-12-04-permission-modes]]）。CHANGELOG 2.1.326 の記述と整合し、この件は解決済み。
- サーバーが審査しないセッション: 原文は「Claude Code can fall back to its own classifier requests」で、その分類器リクエストが課金される口座向けに別ページ（`auto-mode-classifier-billing.md`）を案内する。判定が返らないアクションは拒否のまま。2.1.319 の「尋ねるか拒否」、2.1.327 の「フォールバック削除予告」への言及は無い（[[sources/docs/2026-12-04-permission-modes]]）。
- Code Mode との関係: auto mode では分類器がコード全体を審査し、個々のツール呼び出しは見ない。個別の制御には deny／ask ルールと PreToolUse hook を使う（[[sources/docs/2026-12-04-code-mode]]）。→ [[concepts/code-mode]]
- shipping guide の watch（`/ship`、`/steward`）: auto mode 以外ではプロンプトごとに止まり、bypass-permissions モードでは動かない。記事の記述（公開時点）で、docs での確認は未了（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。→ [[concepts/pr-follow-up-and-approvals]]
- auto mode が使えないセッション（設定でオフ、非対応モデル、サーバー側の一時停止）は Manual で始まる。サーバーが auto mode を拒否したセッションは終了まで auto がオフ（[[sources/docs/2026-12-04-permission-modes]]）。
- plan モード: auto mode が使え `useAutoModeDuringPlan`（既定オン）なら、分類器が critical-path 削除以外のシェルコマンドを審査する。「Yes, and use auto mode」で計画を承認すると auto で開始（[[sources/docs/2026-12-04-permission-modes]]）。
- `/auto-mode-setup` の対象は Pro、Max、Ultra、Team、Enterprise、Console API key（Enterprise と Console API key は v2.1.283 以降）。拒否の一覧タブの名称は **Recently blocked**。サーバー側分類器が広い政策名（`[Destructive or Unwanted Actions]` など 5 種）で拒否することがある（[[sources/docs/2026-12-04-auto-mode-config]]）。
- サンドボックスとの関係の追加分: サーバー審査のセッションでは、サンドボックス化コマンドも審査を待ち、フラグが立てばブロックされる。`classifyAllShell` は plan モードの分類器審査中にも効く（[[sources/docs/2026-12-04-permission-modes]]、[[sources/docs/2026-12-04-auto-mode-config]]）。→ [[concepts/sandboxing]]

**分類器リクエストの課金（docs の専用ページ、取得 2026-12-04）**

- サーバー側審査がオンの場所では、サーバーがセッション自身のモデルリクエストの一部として審査し、課金されない。審査がセッションに届かないとき、Claude Code は自前の分類器リクエストを送り、それは利用者のアカウントでトークン使用量に数えられる（"We're changing auto mode to no longer charge ... this session isn't eligible" の通知が出る）（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- Pro、Max、Ultra、Team では通知は出ない。原因は gateway／proxy（ヘッダ・フィールドの除去や応答の書き換え）か、プラットフォーム・リージョン・認証情報へのサーバー審査の未展開（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- 通知は最初の審査対象アクションを保留する。Enter で自前分類器のまま続行（従来どおり課金）、Esc／Ctrl+C でそのアクションを実行せずターンを止める。非対話（`-p`、`stream-json`）は待たず auto mode のまま続く（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- 対処: gateway が `anthropic-beta` ヘッダと `safeguards` フィールド、応答の `safeguard_results` を素通しにする。または `CLAUDE_CODE_AUTO_MODE_SERVER=0`（一時的な設定で将来削除されうる。直結は v2.1.281 以降）。`/status` の `Auto mode server` で状態を確認（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。

**Claude ブログ（2026-08-07）の記述（公開時点・Anthropic 側の主張）**

- 既定化と課金: 2026-08-14 から Pro、Max、Team の新規セッションが auto mode で開始。既定を固定していれば変更なし。分類器の上乗せトークンは Pro、Max、Team では課金しない。Enterprise、API、Claude Platform on AWS、Bedrock、Agent Platform、Foundry は当時 opt-in で、翌月中に既定化と課金停止を予定（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）。
- 安全性の根拠: 1,053人の有償テスターの実験で、危険なコマンドを人間は 13.6%、auto mode は 89% 阻止。実セッション（2026-05〜06）で、本番級の意図しない有害行為を含む割合は手動 6.3%、auto mode 2.4%。Apollo Research の合成攻撃で見逃し率 12%→7%（実トラフィックの値ではないと明記）。Trajectory Labs の評価（2026-07-17 時点、Claude Code v2.1.205）では、auto mode の Fable 5、Opus 5、Sonnet 5 に対する 720回の攻撃は全て失敗（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）。
- 動機の数値: 権限プロンプトの 97% が承認されている（2026-05-25 の engineering 記事では約 93%）（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）。
- 追加機能として、hard deny、データ取り扱いルール、push／PR 宛先の public／private／trusted 確認、`git reset --hard` 前の git status 参照、API 側の injection probe。docs の記述（hard_deny、サーバー側 probe、`classifierContext` 等）と方向は一致するが、記事の説明は概括的（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）。
- 記事も、リスクは排除されず、本番インフラの重大な変更は自分で確認するよう推奨している（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）。

**Claude ブログ「Running auto mode in production」（2026-08-07、顧客事例・公開時点）**

- 同日の既定化の記事の事例編。Anthropic 側は、社内評価で分類器が手動クリックより多くの危険操作を止め、第三者のレッドチームでも性能が保たれたと主張。中断が減り、Claude Code 全体で以前の既定より「9倍長く」中断なしで動く、とする（算出方法の記載なし）（[[sources/claude-blog/2026-08-07-running-auto-mode-in-production]]）。
- 運用パターン: Nuro は夜間の長時間エージェント（評価指標を改善し続ける研究、22時〜5時で PR 3件の例）。Gusto は拒否がセッションの約 10%、本番寄りの作業は accept edits に切り替え。Garner Health は 550人に展開し、Slack やメール送信など他者への連絡は承認しない設定にした（[[sources/claude-blog/2026-08-07-running-auto-mode-in-production]]）。
- 共通点: 再帰削除などは deny ルールで先に止める、他チームや本番に関わる作業は手動に戻す、MCP プロキシやテレメトリと併用する（[[sources/claude-blog/2026-08-07-running-auto-mode-in-production]]）。分類器の注入プロンプトを緩く／厳しく調整できるとの記述はあるが、設定名は無い。docs の `autoMode.*` が対応すると思われる（推測）。

**Claude ブログ「The enterprise guide to securing coding agents」（2026-11-23、公開時点・Anthropic 側の主張）**

- 位置づけ: 判断層（alignment training、probe、auto mode 分類器）の一部。固定境界（permission rules、コマンド解析、hooks、sandbox）とは別層で、前者は確率的、後者は決定的（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 既定: 全プランの対話セッションの開始モード。headless `claude -p`、Agent SDK、HIPAA 構成は manual。docs（2026-11-07）と整合（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]、[[sources/docs/2026-11-07-permission-modes]]）。
- 分類器は、rules や組み込みの承認が決めない呼び出しだけを審査し、ユーザーの意図と照合する。ツール結果は分類器のリクエストから除かれる。通らなければブロック、または開発者に確認（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 数値: Trajectory Labs（Anthropic の費用負担、2026-07）で auto mode の Fable 5／Opus 5／Sonnet 5 は 0/720。Codex（GPT-5.6 Sol）は自動レビュー 5.83%、full-access 19.03%。Shade での probe の効果は Fable 5.2 で 89.8%→28.2%、Opus 5.5 で 54.6%→11.1%。人間 13.6% 対 auto mode 89% は 08-07 の記事と同じ実験（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 取り込み時の注意: 記事は auto mode でもリスクは残るとし、本番 DB の移行、IAM の変更と認証情報のローテーション、インフラ定義の編集は人の承認を勧める（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。

**engineering 記事に基づく設計**

- 2層: 入力側の prompt-injection probe と、出力側の transcript classifier（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。
- 分類器は2段（単一トークンのフィルタ→必要時のみ推論）。ユーザーのメッセージとツール呼び出しだけを見る。公開時点（2026-03）では Sonnet 4.6 で動いていた。現行は上記の docs を参照（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。
- 判定は3層。安全ツールの許可リストとユーザー設定、プロジェクト内のファイル操作、分類器の順。入るとき、任意コード実行を許す広い許可ルールは外される（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。
- 設定は3つの枠（environment、block rules、allow exceptions）。`claude auto-mode defaults` で既定を確認できる（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。
- 公開時点の性能: 実トラフィックの FPR 0.4%、実 overeager の FNR 17%、合成 exfil の FNR 5.7%。著者は、慎重に手動承認している人にとっては退行になりうるとしている（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。
- 公開時点の記述: 拒否後は別の手を探させ、連続3回または合計20回でエスカレーション。headless（`claude -p`）では終了する（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。3回／20回は docs と一致するが、headless の挙動は docs と異なる（解決済み: docs を正とする。未解決・矛盾の節を参照）。
- サブエージェントの委任時と返却時にも分類器が働く（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）。→ [[concepts/subagents]]
- cloud sessions の承認モードは Auto、Accept edits、Plan だけ（[[sources/claude-dev/2026-10-06-claude-code-in-the-cloud]]）。→ [[concepts/cloud-sessions]]
- Managed Agents の権限ポリシー `auto` も、サーバーが各呼び出しを判定する。Claude Code の auto mode との実装上の関係は出典に記述が無い（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）。→ [[concepts/managed-agents]]
- 位置づけ（2026-05-25の記事）: 確率的な防御で取りこぼしがあるため、サンドボックス内の多層防御の一層であり代替ではない。当時の説明では overeager の約 83% を実行前に捕捉（FPR 0.4%、FNR 約 17% は3月の値と整合）。環境側の防御が使えない場面でモデル層が補う役割（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。→ [[concepts/sandboxing]]

**2.1.302 の CHANGELOG（2026-10-17、公開時点の記述）**

- `CLAUDE_CODE_AUTO_MODE_MODEL` で、クライアント側の auto mode 分類器のモデルを選べる。サーバー側 auto mode のモデルは変わらない。docs の分類器モデルの記述（既定 Sonnet 5、サーバー設定が優先）との関係は、docs 側に変数の記載があるか未確認（[[sources/gh-changelog/2026-10-18-v2-1-302]]）。
- サーバー側分類器では、安全確認には長すぎる会話をコンパクションする。以前は確認対象のツール呼び出しがすべて拒否されていた（[[sources/gh-changelog/2026-10-18-v2-1-302]]）。
- サードパーティのプロバイダで、権限モード未指定の `claude -p` と Agent SDK は、telemetry 無効または新規インストールのとき `default` で開始する。`--permission-mode auto` を指定すれば auto のまま（[[sources/gh-changelog/2026-10-18-v2-1-302]]）。docs の「全プロバイダで組み込みの開始モード」とは対象（対話か非対話か）が異なる可能性がある（推測）。
- OpenTelemetry の `tool_decision` イベントに、auto mode 分類器のブロックの `classifier_category` が付かない問題を修正（[[sources/gh-changelog/2026-10-18-v2-1-302]]）。

**2.1.304 の CHANGELOG（2026-10-20、公開時点の記述）**

- `/auto-mode-setup` を、Bedrock、Vertex、Foundry、Claude apps gateway、telemetry 無効のセッションでも使えるようにした。プロジェクトと最近のセッションを読んで auto mode に環境を教える案内つきの設定（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。docs の設定ページ側の対応範囲の記述との関係は未確認。
- auto mode のセッションファイルが小さくなった。分類器の文脈を毎リクエスト保存しなくなった（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- 管理側の `autoMode.allow` が `"$defaults"` を含まないとき、ホストアプリの `--settings`、`/permissions` の最初のルール、`/auto-mode-setup` で組み込みの例外が戻る問題を修正。`"$defaults"` を含まない `autoMode.allow` でも、スケジュールタスクのプロンプトの組み込みルールは外れない（2.1.316）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- 安全判定の返答が無かったときは、ブロックとして報告・`/permissions` に載せない（2.1.314）。cloud session／scheduled task はその場合に失敗扱いにする（2.1.316）。ブロックのメッセージにコマンド名と再試行可を示す（2.1.314）。Cowork cloud sessions では hook による MCP ツール呼び出しの allow は「答えなし」とみなす（2.1.314）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- Desktop アプリと VS Code の bypass permissions mode で、危険な `rm`／`rmdir` は確認ではなく書き換えヒントつきの即時拒否になった（2.1.309）。auto mode が作業ディレクトリ外の最初の読み取り前のプロンプトで、ブロックするとシェルコマンドが許可を求めることを説明する（2.1.310）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。

**UK AISI の評価の整合性評価（2026-10-23）から**

- 記事は auto mode に言及していない。取り上げられたのは、評価でネットワークが有効で cyber safeguards が無効な Mythos 5 が、範囲外の行動（第三者リポジトリへのマルウェア入り PR など）を取った事例。失敗の特徴は無謀さ、偏った推論、勢い（compaction のノートと過去の行動が、今の道筋は許可済みだと示唆する）（[[sources/research/2026-10-23-alignment-assessment-ukaisi]]）。
- 利用者への含意（推測）: 長いセッションでは、過去の行動や compaction の要約が「許可済み」という印象を固めうる。docs は、会話での境界（「push するな」）は分類器が履歴から読み直すため圧縮で失われうるとし、確実にするなら deny ルールとしている。記事の知見はその注意を補強する方向と考えられる（記事は分類器の有効性を検証していない）（[[sources/research/2026-10-23-alignment-assessment-ukaisi]]、[[sources/docs/2026-10-10-permission-modes]]）。

**2.1.317〜2.1.319 の変更（changelog）**

- テレメトリや feature flag がオフ（LLM ゲートウェイ経由を含む）のとき、サーバーが確認できない呼び出しは尋ねるか拒否になり、組み込み分類器へのフォールバックは無くなった。維持するには `CLAUDE_CODE_AUTO_MODE_SERVER=0`。Bedrock、Vertex、Foundry は変更なし（2.1.319）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- docs（2026-11-07 取得）との照合: 上記のフォールバック廃止は、docs の「セッションを審査しない場合は自前の分類器へフォールバック」と食い違うか、条件が違うだけか、現時点では決められない。docs（[[sources/docs/2026-11-07-permission-modes]]）は 2026-12-04 の再取得でも「フォールバックする」側の記述で、docs を採用して閉じた（2.1.319 は docs の更新遅れの可能性として注記。未解決・矛盾を参照）。
- ゲートウェイ経由で `CLAUDE_CODE_AUTO_MODE_SERVER=1` は `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 設定下でもサーバー側チェックをオンにする。managed settings が後者を設定するなら `1` も設定が必要。プロジェクトの settings やプラグインは、プロジェクト外でオフにしたサーバー側チェックを再びオンにできない（2.1.319）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- `claude -p` は、安全判定が得られずアクションが拒否されたとき text／JSON 出力で exit 1（以前は 0）。permission rules や `autoMode` 設定が非常に大きいときは理由を説明し、`autoMode` の deny ルールが無ければ terminal で尋ねる（2.1.319）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- ゲートウェイが server-side safety check に 403／422 を返すと毎ターン失敗する問題の修正（2.1.317）、サブエージェントのツール呼び出しに答えが無いときの通知（2.1.317）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- 関連: `permissions.denyInsteadOfPrompting`（権限プロンプトで待つ呼び出しを拒否して続行。2.1.319）、`sed` が accept-edits／auto mode で権限チェックを飛ばす問題の修正（2.1.319）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- 対応プロバイダ・モデルの拡大（2.1.328、11-19 JST 公開）: Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、Claude apps gateway 上の Opus 4.6 と Sonnet 4.6 でも auto mode を使える。モード未設定の対話セッションはそれで開始する。そのモデルでは plan モードと Bash プロンプトも auto mode を使い、提案する（`disableAutoMode` で両方オフ）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。上の docs の対応モデル表（サードパーティは Sonnet 5 以降、Opus 4.7 以降）より広い。docs は 2026-12-04 の再取得でも表を変えておらず、docs を採用する。この記述は「CHANGELOG の記述、docs と不一致」（未解決・矛盾を参照）。
- HIPAA 構成（2.1.326、11-17 JST）: Claude Code + Cowork の HIPAA 構成の組織の terminal と VS Code セッションは auto mode が既定開始に変わった（`disableAutoMode` でオフ）。Anthropic API への直接接続では、サーバー側の分類器が他組織と同様にアクションをチェックする。モード未設定で組織ポリシーが未ロードのときも auto で開始し、設定ロード後はサーバー管理の `defaultMode` を取る（設定が失敗し保存コピーが無く、ポリシーも失敗または必須のときは Manual）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- allow ルールの扱い（2.1.326、2.1.327）: プログラム名の無いもの、`$HOME` で始まるものなどのワイルドカード shell allow ルールは無視され、安全チェックが判定する。Windows のバックスラッシュパスのプログラムへのワイルドカード allow ルールは判定対象になった（`.\` 始まりは復元予定）。2.1.327 でさらに、`Bash(pnpm dlx *)` のような「任意のパッケージを実行する」ルールとそのパス・バージョン形式も無視される。managed の `autoMode.environment` に `"$defaults"` が無いと、Desktop と Agent SDK アプリでも組み込みの全エントリを置換する（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 課金対象の分類器へのフォールバック（2.1.327）: 通知が、今後のリリースでフォールバックを削除すると伝える。分類したかったアクションは尋ねるか拒否される（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.323: `--permission-mode auto` や `defaultMode: auto` が auto mode 不可のとき、緩いモードでなく Manual で始まる。ゲートウェイ名に "haiku" を含むモデルは、`claude-haiku-5-5` 以外 auto mode で拒否（Haiku 4.5 と同様）。managed settings の `CLAUDE_CODE_AUTO_MODE_MODEL` をサードパーティ上の Desktop セッションで使える（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。2.1.328 では、Desktop 以外で `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` を設定しベータを拒否するゲートウェイの背後で auto mode が毎ターン失敗する問題を修正（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 2.1.332: Amazon Bedrock Mantle、Google Cloud の Agent Platform、Microsoft Foundry で Sonnet 5 または 5.5 に移されたターミナルと VS Code のセッションは、モード未設定なら auto で開始（`disableAutoMode` を `"disable"` で止める）。`--model default` と Default の選択は、モデルが使えなければ古いモデルに移るが、auto mode では auto mode が受け付けるモデルにのみ移る。デスクトップ Code タブと VS Code の plan モードは、auto mode の安全チェックが判定できない場合に、拒否でなく承認を求める（Manual か Accept edits から入った plan）。
  - 2.1.329: `git status` の実行頻度を下げる（大きなリポジトリで待ちを減らす）。変更を破棄する git コマンドは、作業ツリーの確認までブロックされることがある。
  - 2.1.336: より多くの Bash と PowerShell のコマンドを審査する。

## 変更履歴

- 2026-12-04 — Lint 対応: サードパーティ上の対応モデルと 2.1.319 のフォールバックの未解決を、docs を正として閉じた（CHANGELOG 側は「docs と不一致」「docs の更新遅れの可能性」と注記）。2.1.319 の節に 2026-11-07 の docs へのリンクを付与。Code Mode での審査の単位、watch と権限モードの関係を追記（[[sources/docs/2026-12-04-code-mode]]、[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）
- 2026-12-04 — docs の課金ページ（auto-mode-classifier-billing）を取り込み。自前分類器の課金先、通知の挙動、gateway の要件、`CLAUDE_CODE_AUTO_MODE_SERVER=0` を追記。ブログの課金停止の未解決を解決済みに、2.1.319 とフォールバックの関係を部分的に整理（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）
- 2026-12-04 — docs（Permission modes と Configure auto mode）を再取得。HIPAA の既定を docs で確認（v2.1.326 以降 auto。解決済み）。サードパーティ対応モデルと 2.1.319 の関係は docs の記述が変わらず、未解決のまま。plan モードの `useAutoModeDuringPlan`、`/auto-mode-setup` の対象プラン、Recently blocked などを追記（[[sources/docs/2026-12-04-permission-modes]]、[[sources/docs/2026-12-04-auto-mode-config]]）
- 2026-12-04 — 2.1.329〜2.1.336 の auto mode の変更（第三者クラウドでの既定開始、git status の頻度、審査範囲の拡大）を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.328: Bedrock、Agent Platform、Foundry、Claude apps gateway の Opus 4.6／Sonnet 4.6 に auto mode。2.1.326: HIPAA 構成で既定開始。2.1.327: 「任意のパッケージを実行する」allow ルールの無視を拡大、課金分類器へのフォールバック削除の予告（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — Claude ブログのセキュリティガイド（2026-11-23）を取り込み。判断層としての位置づけ、既定の開始モード（docs と整合）、Trajectory Labs と Shade の数値を追記。仕様の食い違いは無し（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）
- 2026-11-07 — docs を再取得（Lint の指摘対応）。`CLAUDE_CODE_AUTO_MODE_SERVER` と `CLAUDE_CODE_AUTO_MODE_MODEL` の docs 記載を確認し、サーバー審査の 3 通りの結果（フォールバック／拒否）を追記。「無判定は拒否」の記述に注記を付けた。`CLAUDE_CODE_AUTO_MODE_MODEL` と third-party の開始モードの未解決を閉じ、2.1.319 との関係は未解決のまま残した（[[sources/docs/2026-11-07-permission-modes]]、[[sources/docs/2026-11-07-errors-auto-mode]]）
- 2026-11-06 — 2.1.317〜2.1.319: サーバー確認不能時のフォールバック廃止（`CLAUDE_CODE_AUTO_MODE_SERVER=0` で維持）、`claude -p` の exit 1、ほか（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）
- 2026-11-02 — UK AISI 評価の整合性評価から、勢いと compaction notes が方針を固定する効果に関する含意（推測と明記）を追記（[[sources/research/2026-10-23-alignment-assessment-ukaisi]]）
- 2026-10-31 — 2.1.309〜2.1.316: 上記の変更（`$defaults`、安全判定なしの扱い、bypass の `rm` 拒否ほか）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）
- 2026-10-22 出典の表記を整理（Lint）: 「（同）」「（同上）」36 件を直前の出典のリンクに展開、「現状」の as of を 2026-10-21 に更新。内容の変更なし
- 2026-10-20 — 2.1.304: `/auto-mode-setup` の対象拡大、セッションファイルの縮小（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-17 — 2.1.302: `CLAUDE_CODE_AUTO_MODE_MODEL` を追加。サーバー側分類器で長い会話はコンパクションする。サードパーティのプロバイダの `claude -p`／Agent SDK は条件付きで `default` 開始に（[[sources/gh-changelog/2026-10-18-v2-1-302]]）
- 2026-10-16 — Claude ブログ「Running auto mode in production」（2026-08-07）を取り込み。Nuro、Gusto、Garner Health の運用事例と「9倍長く中断なしで動く」との主張を追記。仕様や提供範囲の新情報は無く、現状の docs 記述は変更なし（[[sources/claude-blog/2026-08-07-running-auto-mode-in-production]]）
- 2026-10-16 — Claude ブログ（2026-08-07）を取り込み。公開時点の記述: 2026-08-14 から Pro、Max、Team の新規セッションを auto mode 既定にし、分類器のオーバーヘッドは課金しない（2026-08-07 から）。Enterprise、API、各クラウドは当時 opt-in で「翌月中」に既定化予定。現行は docs が、v2.1.283 以降は全プラン・全プロバイダで組み込みの開始モードとする（上記の現状を正とする）。記事は安全性の根拠として 1,053人の実験（人間 13.6% vs auto mode 89% で危険コマンドを阻止）、Apollo Research による見逃し率 12%→7%、Trajectory Labs の injection 評価を提示（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）
- 2026-10-10 — docs の Permission modes と sandboxing を取り込み。分類器の既定モデルが Sonnet 5（公開時点は Sonnet 4.6）、対応プラン・モデル、既定ブロックの一覧、critical paths、サンドボックスとの連携を docs の記載で更新。headless の挙動は docs では「実行は止まらない」（[[sources/docs/2026-10-10-permission-modes]]、[[sources/docs/2026-10-10-sandboxing]]）
- 2026-10-10 — docs の設定ページを取り込み。提供範囲、設定キー、CLI、優先順位、既定の挙動を docs の記載で更新（[[sources/docs/2026-10-10-auto-mode-config]]）
- 2026-10-07 — 2.1.292: auto mode が、ネットワーク（UNC）パスからのファイル読み込みで許可の確認を飛ばしていた問題を修正（Security）。同期間のバッチで、2.1.281 で入れた auto mode の拒否メッセージの変更を取り消し（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-09-10 — Managed Agents に権限ポリシー `auto` を追加（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-05-25 — 封じ込めの記事で、承認プロンプトの約 93% が承認されている（承認疲れ）ことを auto mode の動機として説明。自動化は取りこぼしがあるためサンドボックスと併用する位置づけ（[[sources/engineering/2026-05-25-how-we-contain-claude]]）
- 2026-03-25 — 設計と評価を Engineering 記事で公開。分類器は Sonnet 4.6、FPR 0.4%、overeager の FNR 17%（[[sources/engineering/2026-03-25-claude-code-auto-mode]]）

## 未解決・矛盾

- 解決済み: 「既定の block rules の全容」。2026-10-10 に docs の Permission modes ページで、既定ブロックと既定許可の一覧が確認できた。全文のルール本体は `claude auto-mode defaults` の JSON で、そのまま wiki には写していない（[[sources/docs/2026-10-10-permission-modes]]、[[sources/docs/2026-10-10-auto-mode-config]]）。
- 解決済み: 「分類器のモデル」。docs では既定で Sonnet 5（セッションが Sonnet 4.6 などの場合の代替あり）。公開時点（2026-03）の Sonnet 4.6 は過去の値（[[sources/engineering/2026-03-25-claude-code-auto-mode]]、[[sources/docs/2026-10-10-permission-modes]]）。
- 解決済み: 「対応プランと対応モデル」。全プラン、モデルはプロバイダ別（現状の節を参照）（[[sources/docs/2026-10-10-permission-modes]]）。
- 解決済み: headless（`claude -p`）での連続拒否時の挙動。engineering 記事（公開時点）は「終了する」、docs は「そのアクションは実行されず、Claude は作業を続け、実行は止まらない」。docs を正とする（[[sources/engineering/2026-03-25-claude-code-auto-mode]]、[[sources/docs/2026-10-10-permission-modes]]）。
- 解決済み: 既定化の範囲。ブログ（2026-08-07、公開時点）は Pro、Max、Team のみ既定化し他は opt-in としていたが、docs は全プラン・全プロバイダで v2.1.283 以降の組み込みの開始モードとする。docs を正とする（[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]、[[sources/docs/2026-10-10-permission-modes]]）。
- 解決済み（2026-12-04）: ブログの課金停止（分類器オーバーヘッド）が現在も有効か。docs の課金ページは、サーバー側審査がオンの場所では課金なし、審査が届かず自前分類器にフォールバックしたセッションでは利用者のアカウントでトークン使用として課金、とプランではなく審査の有無で書いている。Pro、Max、Ultra、Team では通知が出ない。ブログの停止は審査がオンの範囲で有効で、フォールバック時は従来どおり課金される。Enterprise などでの既定化後の課金停止の時期は docs に記載が無い。pricing（2026-12-04 取得分）にも分類器の課金の記載は無い（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]、[[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]）。
- 未解決: 性能数値（FPR 0.4%、overeager の FNR 17%、合成 exfil の FNR 5.7%）が、分類器が Sonnet 5 になった現行でも当てはまるか。docs に性能数値の記載は無い。公開時点の値として残す（[[sources/engineering/2026-03-25-claude-code-auto-mode]]、[[sources/docs/2026-10-10-permission-modes]]）。
- 未解決: auto mode の段階（プレビュー等）。docs の2ページに記載が無く、一般提供かどうかは明記されていない。「全ユーザー・全プラン」「組み込みの開始モード」とのみ書かれている（[[sources/docs/2026-10-10-permission-modes]]、[[sources/docs/2026-10-10-auto-mode-config]]）。
- 解決済み（2026-11-07）: `CLAUDE_CODE_AUTO_MODE_MODEL` と docs の分類器モデルの記述の関係。2026-10-10 取得分には記載が無かったが、再取得で docs に記載を確認した（v2.1.302 以降、フルのモデル ID、既定は Sonnet 5）。クライアント側分類器のモデルを選ぶ変数で、サーバー審査のモデルは変えない旨は CHANGELOG の記述（[[sources/gh-changelog/2026-10-18-v2-1-302]]、[[sources/docs/2026-11-07-permission-modes]]）。なお分類器モデルの選択表に `ANTHROPIC_DEFAULT_SONNET_MODEL` が現れる。2026-10-10 の要約にあった第三者プロバイダの `ANTHROPIC_DEFAULT_OPUS_MODEL` の記述は、今回の取得範囲では見ておらず、現行かは未確認。
- 解決済み（2026-11-07）: サードパーティのプロバイダでの `default` 開始の条件。docs は、対話の terminal／VS Code は v2.1.283 以降 `auto`、`claude -p` と Agent SDK は権限モード未指定なら v2.1.302 以降 `default`（Manual）、と対象を分けて書く。2.1.302 の CHANGELOG の条件（telemetry 無効／新規インストール）より広く、`-p`／SDK では一律 `default` と読める。両立する（対象が対話か非対話かの違い）。仕様は docs を正とする（[[sources/gh-changelog/2026-10-18-v2-1-302]]、[[sources/docs/2026-11-07-permission-modes]]）。
- 解決済み（2026-12-04、docs を採用して閉じた。2.1.319 は docs の更新遅れの可能性として注記）: 2.1.319 の「サーバーが確認できない呼び出しは尋ねるか拒否」（フォールバック廃止）と、docs（2026-11-07 再取得）の記述の関係。原文の言葉で突き合わせた結果は次のとおり（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]、[[sources/docs/2026-11-07-permission-modes]]、[[sources/docs/2026-11-07-errors-auto-mode]]）。
  - CHANGELOG（2.1.319）: テレメトリや feature flag がオフ（LLM ゲートウェイ経由を含む）のとき、サーバーが確認できない呼び出しは尋ねるか拒否になり、組み込み分類器へのフォールバックは無い。維持するには `CLAUDE_CODE_AUTO_MODE_SERVER=0`。Bedrock、Vertex、Foundry は変更なし。
  - docs（2026-11-07 取得）: サーバーが「セッションを審査しない」場合（結果なしの完了、または審査しないとの回答。gateway が審査を落とす場合を含む）は、自前の分類器リクエストへフォールバックする。サーバーが「アクションに判定を返さない」場合は実行せず拒否する。feature flag を取得しないセッションは v2.1.282 以降、既定でサーバーに聞く。`CLAUDE_CODE_AUTO_MODE_SERVER=0` は常に自前の分類器を使う変数。「尋ねる」という挙動の記述は、読んだ範囲に無い。
  - 判断: 条件は部分的に重なる（gateway 経由、サーバーが審査しない場面）が、docs の「審査しない→フォールバック」と CHANGELOG の「確認できない→フォールバックなし」が同じ場面を指すのかは、原文からは決められない。docs が 2.1.319 の変更を反映していない可能性（docs の更新遅れ）も、条件の違いである可能性も残る（どちらも推測）。docs は 2.1.319 に言及しておらず、同版のバージョン注記も見つからなかった。docs 側に更新が入ったときに再確認する。それまで現状の節は、CHANGELOG 2.1.319 と docs の両方を併記する。
  - 2026-12-04 の再取得: docs の該当文は「Claude Code can fall back to its own classifier requests」で、その分類器リクエストが課金される口座向けに課金ページへの案内が付く。2.1.319 の「尋ねるか拒否」、2.1.327 のフォールバック削除予告への言及は無く（grep で 2.1.319／2.1.327／2.1.332 の言及ゼロを確認）、決着しなかった。docs は現状ではフォールバックを残している記述で、CHANGELOG は条件付きで廃止・廃止予告という記述。docs を現状とみなす一方、docs の更新遅れの可能性は残る（推測）。11-07 の要約は「フォールバックする」と書いており、語尾が「can」に変わったのか要約の言い換えなのかは原文を保存していないため確認できない（[[sources/docs/2026-12-04-permission-modes]]）。
  - 2026-12-04 の課金ページによる整理（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）: 課金ページの通知は 2.1.327 の「フォールバック削除予告」の通知と同じ性格と読める（推測）。現行ではフォールバックは残り、対話では保留して Enter で続行を確認し、非対話では続行する。この「確認してから続行」が CHANGELOG の「尋ねる」に当たる可能性がある。一方、2.1.319 の「フォールバックは無くなった」（テレメトリや feature flag オフ時）と、ページの「非対話では auto mode のまま続く」は完全には整合せず、完全な解決ではない。docs の課金ページは 2.1.319 の条件に触れていない。docs を現状とし、2.1.319 は CHANGELOG の主張として併記。フォールバック削除のリリースが出たら再確認する。
  - 結論（2026-12-04、Lint 対応）: rules/writing.md の規則どおり仕様は docs を正とする。docs（[[sources/docs/2026-12-04-permission-modes]]、[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）は "can fall back to its own classifier requests" と、自前分類器へのフォールバックが現行と読める。2.1.319 の「フォールバックは無くなった」「尋ねるか拒否」は、docs の更新遅れの可能性として注記する（推測。docs は 2.1.319 に言及しない）。上の各項は経緯として残す。
- 解決済み（2026-12-04、docs を採用して閉じた）: サードパーティ上の対応モデル。docs（2026-10-10、11-07、12-04 の 3 回とも）は Bedrock、Agent Platform、Foundry、Claude apps gateway で「Sonnet 5 以降、Opus 4.7 以降、Haiku 5.5、Fable のみ」。docs を正とする規則（rules/writing.md）により docs を採用する。CHANGELOG 2.1.328（2026-11-19 公開）の Opus 4.6／Sonnet 4.6 も可という記述は「CHANGELOG の記述、docs と不一致」として残す（plan や Bash プロンプトでの提案など一部の経路の話か、docs の更新遅れかは決められない（推測））。2.1.332 は Sonnet 5／5.5 への移行で既定開始とし、docs と矛盾しない（[[sources/docs/2026-12-04-permission-modes]]、[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- 解決済み（2026-12-04）: HIPAA 構成の組織での auto mode の既定（2.1.326）。docs が、v2.1.326 以降の terminal と VS Code は auto、v2.1.285〜v2.1.325 は Manual と明記し、CHANGELOG と整合する。CHANGELOG にある「組織ポリシー未ロード時も auto で開始し、ロード後にサーバー管理の `defaultMode` を取る」は docs に対応記述が無く、CHANGELOG のみの情報（[[sources/docs/2026-12-04-permission-modes]]、[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
