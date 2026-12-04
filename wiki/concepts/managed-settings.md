---
type: concept
title: managed settings（管理者による設定の配布と固定）
updated: 2026-12-04
sources:
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
---

# managed settings（管理者による設定の配布と固定）

## 概要

組織が Claude Code の設定を中央から配布し、開発者が変更できないよう固定する仕組み。記事は、固定することで文書上の方針が強制されるセキュリティ統制になると説明する（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。現時点の出典はこのブログ記事1件で、docs の managed settings のページは未取り込み。

## 現状（as of 2026-12-04）

以下はすべて記事（公開時点の記述）による。仕様は docs を正とするが未確認。

- 配布経路は3つ: Claude 管理コンソールの server-managed settings、MDM／OS レベルのポリシー、managed settings ファイル。Anthropic-hosted の cloud sessions に届くのは server-managed のみ（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 既定では、ポリシーキーを持つ最初の1経路だけが適用され、他は警告なしで無視される。例: MDM がサンドボックスを有効にし、managed settings ファイルが egress allowlist を持つと、allowlist は適用されない。`managedSourcesBehavior: "merge"` で管理者の経路を結合する。確認は `/status`（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 2段階の使い分け: baseline（組織の既定。開発者が追加できる）と locked（開発者は上書き不可）（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- locked の設定キー（ローカル）: `failIfUnavailable`、`allowUnsandboxedCommands: false`、`allowManagedDomainsOnly`、`permissions.blockReadsOutsideWorkingDirectories`、`sandbox.filesystem.denyRead`、`allowManagedMcpServersOnly`、`allowManagedPermissionRulesOnly`、`allowManagedHooksOnly`、`permissions.disableBypassPermissionsMode`。baseline: `sandbox.enabled`、`sandbox.network.allowedDomains`、`permissions.deny`、`allowedMcpServers`、`sandbox.credentials`。デスクトップのローカルセッションは `disableDesktopLocalSessions` で無効化でき、ターミナルでは無効化できない（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- managed settings の deny ルールと hooks は、ユーザー・プロジェクトの設定では上書き・削除できない（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- cloud sessions 側は claude.ai の管理設定で扱う。Owner が共有環境と既定環境を公開する。組織全体の allowlist は Anthropic-hosted 環境には無く、完全な固定には self-hosted environments（public beta）が要る（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- 関連: [[concepts/sandboxing]]、[[concepts/hooks]]、[[concepts/mcp]]、[[concepts/auto-mode]]、[[concepts/cloud-sessions]]。auto mode を無効化する `permissions.disableAutoMode` は docs の要約にある（[[concepts/auto-mode]]）。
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

## 変更履歴

- 2026-12-04 — `allowedAdminConsoleOrgUUIDs`、`disableWindowsBashCommandSplit`、managed マーケットプレイスの自動更新予告などを追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.321〜2.1.328 の CHANGELOG から、managed settings に関わる変更（`autoAllowBashIfSandboxed`、`prependPlugins`／`appendPlugins`、`policyHelper` ほか）を追加（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — ページを作成。Claude ブログのセキュリティガイドの Chapter 5 を要約（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）

## 未解決・矛盾

- 未解決: 上記のキー名と「最上位の経路だけ適用」の挙動は記事の記述のみで、docs で未確認。docs の settings／managed settings のページを取り込んで照合する。
- 未解決: 記事は `permissions.blockReadsOutsideWorkingDirectories` を locked の読み取り制限に挙げる。changelog では `permissions.blockWritesOutsideWorkingDirectories`（2.1.314）が確認済みで、Reads 版の追加時期は未確認（`bwrap` の修正が 2.1.311 にある）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
