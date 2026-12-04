---
type: concept
title: managed settings（管理者による設定の配布と固定）
updated: 2026-12-04
sources:
  - sources/docs/2026-12-04-managed-settings
  - sources/docs/2026-12-04-settings-reference-admin-console
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-server-managed-settings
  - sources/docs/2026-12-04-code-mode
  - sources/docs/2026-12-04-permission-modes
  - sources/claude-docs/2026-12-04-admin-console-claude-code
---

# managed settings（管理者による設定の配布と固定）

## 概要

組織が Claude Code の設定を中央から配布し、開発者が変更できないよう固定する仕組み。記事は、固定することで文書上の方針が強制されるセキュリティ統制になると説明する（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。docs の Deploy managed settings で仕様を確認した（[[sources/docs/2026-12-04-managed-settings]]）。

## 現状（as of 2026-12-04）

docs（2026-12-04 取得）の記述を先に置き、その後に記事（公開時点）と CHANGELOG の記述を並べる。仕様は docs を正とする。

### docs（Deploy managed settings）

- 配布経路は4つ。server-managed（claude.ai の admin console か自前の Claude apps gateway）、MDM／OS ポリシー（macOS の plist `com.anthropic.claudecode`、Windows の `HKLM\SOFTWARE\Policies\ClaudeCode` の値 `Settings`）、ファイル（`managed-settings.json`、`managed-settings.d/`、`managed-mcp.json`）、HKCU レジストリ（Windows と WSL）。優先順は remote、MDM、ファイル、HKCU。HKCU は admin source ではない。ファイルの置き場所は macOS `/Library/Application Support/ClaudeCode/`、Linux と WSL `/etc/claude-code/`、Windows `C:\Program Files\ClaudeCode\`（[[sources/docs/2026-12-04-managed-settings]]）。
- 既定（`"first-wins"`）は、policy key を持つ最上位の1経路だけを使い、他は警告なしで無視する。ただしサンドボックスのロック、`allowManagedMcpServersOnly`、`env`（変数ごと）など一部のキーは全 admin source から読む。`managedSourcesBehavior: "merge"`（v2.1.242 以降）は最上位の経路に置き、リストは和集合、ロックは最も厳しい値、制限系 allowlist は最上位のリスト全体、で結合する。HKCU は結合に加わらない。ログインキー（`forceLoginOrgUUID`、`forceLoginMethod`）は「remote を優先して読む」一般規則の例外で、`"merge"` の説明では常に MDM／ファイルが remote より優先される。server-managed 側の docs も、gateway 用のログインキーは remote から読まれない（MDM／ファイルから読む）と書く。`forceLoginOrgUUID` と `"claudeai"`／`"console"` は、全クライアントが v2.1.299 以降になるまで両方に置く（[[sources/docs/2026-12-04-managed-settings]]、[[sources/docs/2026-12-04-server-managed-settings]]、[[sources/docs/2026-12-04-settings-reference-admin-console]]）。
- `/status` の `Setting sources` 行に `Enterprise managed settings (remote | plist | HKLM | file | drop-ins | HKCU | parent process | helper)` が出る。結合時は `(remote + file, merged)` の形。使われなかった経路は `Skipped sources` 行（v2.1.242 以降）。`claude doctor` は落とされた項目と server-managed の fetch 結果を示す（[[sources/docs/2026-12-04-managed-settings]]）。
- docs の本ページには baseline／locked の語が無い。ロックは `allowManaged*Only` などの managed 専用キー、`"merge"` 下では「Locks」の種別として扱われる（[[sources/docs/2026-12-04-managed-settings]]）。
- キー名の確認: `permissions.blockReadsOutsideWorkingDirectories`、`disableDesktopLocalSessions`、`sandbox.failIfUnavailable`、`sandbox.allowUnsandboxedCommands` は settings reference の索引に実在する（[[sources/docs/2026-12-04-settings-reference-admin-console]]）。`allowManagedDomainsOnly` は正式には `sandbox.network.allowManagedDomainsOnly`（[[sources/docs/2026-12-04-managed-settings]]）。
- Anthropic-hosted の cloud sessions は MDM やファイルを読まないため server-managed が必要。Claude Tag は server-managed を受け取らない。Cowork は admin console から取得しない（[[sources/docs/2026-12-04-managed-settings]]）。
- Code Mode（実験的、既定オフ）: managed settings の `env` に `"CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "0"` を置くとオフにできるが、managed settings からオンにはできない。既に MDM／ファイルの方針があるなら、その `env` に足す（新しい上位の managed ソースに置くと既存方針の権限ルール等が既定で無視される）。クラウドプロバイダ経由のユーザーには MDM／ファイルで配る（シェルやユーザー設定の `CLAUDE_CODE_USE_BEDROCK` などで server-managed を受け取らずに起動できるため）（[[sources/docs/2026-12-04-code-mode]]）。詳細は [[concepts/code-mode]]。
- HIPAA 構成の組織: v2.1.326 以降の terminal と VS Code は auto で開始する。組織で auto mode を外すには managed settings の `permissions.disableAutoMode: "disable"`、`bypassPermissions` を止めるには `permissions.disableBypassPermissionsMode: "disable"`（[[sources/docs/2026-12-04-permission-modes]]）。→ [[concepts/auto-mode]]

### docs（Configure server-managed settings）

- 対象は Claude for Teams と Enterprise。設定・編集できるのは Owner と Primary Owner。場所は claude.ai の Organization settings > Claude Code > Managed settings（[[sources/docs/2026-12-04-server-managed-settings]]）。
- グループ別の設定は Enterprise のみ（Team は組織全体で一律。HIPAA 有効の組織では未対応）。メンバーは最上位ランクの1設定だけを受け取り、設定同士は結合しない。どのグループにも属さない人は catch-all（Everyone else）（[[sources/docs/2026-12-04-server-managed-settings]]）。
- Enterprise Admin Console（Organization settings > Desktop 3P）とは別機能で、docs は後者を別ガイドに委ねる（[[sources/docs/2026-12-04-server-managed-settings]]）。
- 管理組織内の優先順は、既定で server-managed を先に、次に endpoint-managed。`managed-settings.json`／MDM と同じ最上位 tier にあり、docs の Deploy managed settings の順序（remote、MDM、ファイル、HKCU）と一致する。ただし gateway 用のログインキー（`forceLoginGatewayUrl`、`gatewayInternalNetworks`、`forceLoginMethod: "gateway"`）は server-managed からは読まれず、MDM／ファイルから読む（[[sources/docs/2026-12-04-server-managed-settings]]、[[sources/docs/2026-12-04-managed-settings]]）。
- 取得は起動時と1時間ごと。キャッシュは24時間で失効。`forceRemoteSettingsRefresh: true` で取得失敗時に起動を止める。クライアント側の統制で、セキュリティ境界ではない。MDM 管理下の端末は endpoint-managed のほうが強い保証になる（[[sources/docs/2026-12-04-server-managed-settings]]）。
- `managed-mcp.json` は server-managed では配れない。OS 限定キー（policyHelper、wslInheritsWindowsSettings）も無効（[[sources/docs/2026-12-04-server-managed-settings]]）。
- 取得されない場合: Console API キー、`apiKeyHelper` のキー、WIF、シェルの `CLAUDE_CODE_USE_*`／既定以外の `ANTHROPIC_BASE_URL`。Cowork も取得しない（[[sources/docs/2026-12-04-server-managed-settings]]）。

### claude.com docs（Enterprise Admin Console で Claude Code を管理、2026-12-04 取得）

- コンソール設定（Desktop 3P）は managed settings の第4の配布経路ではなく、サインイン後に Claude Code が managed settings として適用する別の源。優先順位は、開発者の設定ファイル < コンソール設定 < 端末の managed settings（`managed-settings.json`、MDM、registry policy）。端末に Claude Code の managed settings が1つでもあればコンソールは完全に無視される（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- `/status` の `Setting sources` では、コンソール設定は `Enterprise managed settings (remote)` と表示される（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。docs の Deploy managed settings の `remote` と同じ名前で、claude.ai の server-managed settings との区別は `/status` からは付かない（推測。照合は未実施）。
- `allowedAdminConsoleOrgUUIDs`（2.1.336 以降）: 端末側の managed settings に組織 ID の配列を書く。Anthropic API キーが要る端末で `forceLoginOrgUUID` の代わりに使う。`forceLoginOrgUUID` が設定されていると無視され、`forceLoginMethod` は削除が必要。`parentSettingsBehavior` は、Claude Desktop も同じプロバイダーで動く端末では `"merge"` にする（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- コンソールの JSON（Claude Code ページ）で無視されるキー: `strictKnownMarketplaces`、`allowManagedPermissionRulesOnly`、`sandbox.filesystem.allowManagedReadPathsOnly`、`autoMode`。置き場が無く端末側が要るもの: `requiredMinimumVersion`、`cleanupPeriodDays`、`allowedProviders`、managed `CLAUDE.md`（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- `enforceAnthropicSignIn` と `requiredMinimumVersion` は、Claude Desktop を同じプロバイダーで動かす端末では、Desktop のセッションも止めるため置かない。その端末では `forceLoginOrgUUID` と `"parentSettingsBehavior": "merge"` を使う（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。

### 記事・CHANGELOG

- 配布経路は3つ: Claude 管理コンソールの server-managed settings、MDM／OS レベルのポリシー、managed settings ファイル。Anthropic-hosted の cloud sessions に届くのは server-managed のみ（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 既定では、ポリシーキーを持つ最初の1経路だけが適用され、他は警告なしで無視される。例: MDM がサンドボックスを有効にし、managed settings ファイルが egress allowlist を持つと、allowlist は適用されない。`managedSourcesBehavior: "merge"` で管理者の経路を結合する。確認は `/status`（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 2段階の使い分け: baseline（組織の既定。開発者が追加できる）と locked（開発者は上書き不可）（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- locked の設定キー（ローカル）: `failIfUnavailable`、`allowUnsandboxedCommands: false`、`allowManagedDomainsOnly`、`permissions.blockReadsOutsideWorkingDirectories`、`sandbox.filesystem.denyRead`、`allowManagedMcpServersOnly`、`allowManagedPermissionRulesOnly`、`allowManagedHooksOnly`、`permissions.disableBypassPermissionsMode`。baseline: `sandbox.enabled`、`sandbox.network.allowedDomains`、`permissions.deny`、`allowedMcpServers`、`sandbox.credentials`。デスクトップのローカルセッションは `disableDesktopLocalSessions` で無効化でき、ターミナルでは無効化できない（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- managed settings の deny ルールと hooks は、ユーザー・プロジェクトの設定では上書き・削除できない（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- cloud sessions 側は claude.ai の管理設定で扱う。Owner が共有環境と既定環境を公開する。組織全体の allowlist は Anthropic-hosted 環境には無く、完全な固定には self-hosted environments（public beta）が要る（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 2.1.321〜2.1.328 の CHANGELOG（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）:
  - `sandbox.autoAllowBashIfSandboxed: true` を最上位の managed ソースに置くと、sandbox 内 Bash のプロンプト無し実行を維持できる（2.1.325）。
  - `prependPlugins`／`appendPlugins` に managed settings が宣言したリモートマーケットプレイスのプラグインは組織のものとして数え、`pluginDigests` は非推奨で無視される（2.1.325）。`policyHelper` はユーザー／`--settings` の環境変数を受け取らない（2.1.323）。
  - `x-claude-code-managed-settings-checksum` を gateway のヒントヘッダーに追加（`CLAUDE_CODE_GATEWAY_HINT_HEADERS=1` の場合）、managed settings の特定のキー名で起動できなくなる問題の修正（2.1.327、2.1.326）。サブエージェントのモデルを managed settings で設定した場合、Desktop の Code タブでも自分の設定を上書きする（プロバイダやゲートウェイも選ばない限り）（2.1.326）。
  - 管理者は managed settings で Code Mode をオフにできる（2.1.327 の記述）。`allowManagedModsOnly` は埋め込みアプリが有効にできるが、managed settings が優先（2.1.328）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - `allowedAdminConsoleOrgUUIDs`（2.1.336）: サインイン後に Enterprise Admin Console の組織の設定を適用し、`forceLoginOrgUUID` と違って API キーとトークンも許す。→ [[concepts/enterprise-admin-console]]
  - `disableWindowsBashCommandSplit`（Windows、2.1.335。Pro と Max で `true` なら Bash コマンドを1つの引数のままにする。長いものは失敗しうる）。2.1.336 で、2.1.335 の Windows の Bash 修正を Team、Enterprise、API キーにも適用。
  - `bashEditDiffEnabled`（2.1.330）: self-hosted runner の Bash コマンドは diff が不要なら省略。managed settings で true にすると全 diff。
  - managed の `extraKnownMarketplaces`（2.1.331 の予告）: 2026-11-30 以降のリリースで既定で自動更新。オプトアウトはエントリに `"autoUpdate": false`。`/status` に "Marketplace auto-update" 行（自動更新されない managed マーケットプレイスと理由）（2.1.329）。
  - Windows のレジストリの managed settings（2.1.331）: `HKLM` ポリシーは `managed-settings.json` より優先し、壊れた値で起動できなくなることがある。アップグレード前に確認。2.1.335: 組織がプラグインを有効にするだけなら managed settings の承認ダイアログを出さない。
  - 2.1.329: 信頼ダイアログに hooks の宣言場所の警告、managed hooks の読み込み失敗の警告。2.1.336: managed hooks、managed MCP servers、credential helpers は Enterprise Admin Console の組織が設定する `ANTHROPIC_BASE_URL` を受け取らない。

### 関連ページ（概念）

[[concepts/sandboxing]]、[[concepts/hooks]]、[[concepts/mcp]]、[[concepts/auto-mode]]、[[concepts/cloud-sessions]]、[[concepts/code-mode]]、[[concepts/enterprise-admin-console]]

## 変更履歴

- 2026-12-04 — claude.com の Admin Console ガイドを取り込み、コンソール設定と端末の managed settings の優先関係、`allowedAdminConsoleOrgUUIDs` の仕様、コンソールの JSON が無視するキーを追記。`allowedAdminConsoleOrgUUIDs` が docs 未記載だった点を解決（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）
- 2026-12-04 — Lint 修正: ログインキーを「remote を読まない例外」と明記（server-managed docs と一致）、出典の無い「関連:」行を節の外へ移動、Code Mode のオフ化（`env` の `0`、オンにはできない）と HIPAA 構成の `permissions.disableAutoMode`／`disableBypassPermissionsMode` を追記（[[sources/docs/2026-12-04-code-mode]]、[[sources/docs/2026-12-04-permission-modes]]、[[sources/docs/2026-12-04-server-managed-settings]]）
- 2026-12-04 — docs の Configure server-managed settings を取り込み、対象プラン、ロール、グループ別設定（Enterprise のみ）、取得とキャッシュ、gateway 用ログインキーの扱いを追記。未解決だった対象プランの項目を解決（[[sources/docs/2026-12-04-server-managed-settings]]）
- 2026-12-04 — docs の Deploy managed settings と settings reference の抜粋を取り込み、配布経路・結合・`/status`・キー名を docs で確認（[[sources/docs/2026-12-04-managed-settings]]、[[sources/docs/2026-12-04-settings-reference-admin-console]]）
- 2026-12-04 — `allowedAdminConsoleOrgUUIDs`、`disableWindowsBashCommandSplit`、managed マーケットプレイスの自動更新予告などを追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.321〜2.1.328 の CHANGELOG から、managed settings に関わる変更（`autoAllowBashIfSandboxed`、`prependPlugins`／`appendPlugins`、`policyHelper` ほか）を追加（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — ページを作成。Claude ブログのセキュリティガイドの Chapter 5 を要約（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）

## 未解決・矛盾

- 解決済み（2026-12-04）: 記事の「最上位の経路だけ適用、`merge` で結合、`/status` で確認」は docs と一致する。違いは、docs の経路が4つ（HKCU を含む）であること、`merge` は最上位の経路に置く必要があること、一部のキーは既定でも全 admin source から読まれること（記事の「他は無視」は単純化）。出典: [[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]、[[sources/docs/2026-12-04-managed-settings]]。
- 解決済み（2026-12-04）: 記事のキー名のうち `permissions.blockReadsOutsideWorkingDirectories` は docs に実在する（[[sources/docs/2026-12-04-settings-reference-admin-console]]）。追加された版は未確認（CHANGELOG 2.1.314 は Writes 版。[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- 解決済み（2026-12-04）: CHANGELOG 2.1.331 の `disableDirectMcpSkills` は docs が v2.1.331 以降と一致する。`managedSourcesBehavior` と `/status` の `Skipped sources` は v2.1.242 以降（docs）で、2.1.329〜2.1.336 の範囲外の機能。
- 未解決: baseline／locked は記事の用語で docs に無い。docs に合わせた対応づけ（ロック＝`allowManaged*Only` など）は推測。
- 解決済み（2026-12-04）: server-managed settings の対象プランは Teams／Enterprise、グループ別の設定は Enterprise のみ（[[sources/docs/2026-12-04-server-managed-settings]]）。
- 未解決: Claude apps gateway が IdP グループ別に managed settings を配るかは、server-managed-settings のページに記述が無い。gateway の CHANGELOG 要約には `managed.policies[]` や upstream の `groups` があるが、同一機能かは確認できていない。
- 解決済み（2026-12-04）: `allowedAdminConsoleOrgUUIDs` は code.claude.com の docs には見つからないが、claude.com の Admin Console ガイドに仕様がある（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。code.claude.com の settings reference（取り込んだ抜粋）には無いまま。
- 未解決: Admin Console のコンソール設定と server-managed settings（claude.ai）が同じ組織で併用されたときの優先関係。Admin Console のガイドは claude.ai 側の server-managed settings に触れない（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]、[[sources/docs/2026-12-04-server-managed-settings]]）。
