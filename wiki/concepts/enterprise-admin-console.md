---
type: concept
title: Enterprise Admin Console で管理される組織のサインイン
updated: 2026-12-04
sources:
  - sources/docs/2026-12-04-settings-reference-admin-console
  - sources/docs/2026-12-04-managed-settings
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-server-managed-settings
  - sources/claude-docs/2026-12-04-admin-console-claude-code
---

# Enterprise Admin Console で管理される組織のサインイン

## 概要

Anthropic の Enterprise Admin Console で管理される組織の設定を、Claude Code がサインイン後に適用し、組織のクラウドプロバイダーかゲートウェイを使う仕組み。2.1.330 で追加され、2.1.335〜2.1.336 で拡張が続いた（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。docs の managed-settings と settings reference は Admin Console を `enforceAnthropicSignIn` などで触れるだけだった。本体のガイド（claude.com の docs）を取り込み、仕組みと優先順位を確認した（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。対象プランと提供段階は、そのガイドにも記載が無い。

## 現状（as of 2026-12-04）

**server-managed settings との違い**: server-managed settings は Teams／Enterprise の Owner／Primary Owner が claude.ai の Organization settings > Claude Code > Managed settings で設定する別機能（[[sources/docs/2026-12-04-server-managed-settings]]）。Enterprise Admin Console は Organization settings > Desktop 3P 側（プロバイダーやゲートウェイの設定）で、docs は後者を別ガイド（claude.com 側）に委ねている（[[sources/docs/2026-12-04-server-managed-settings]]、[[sources/docs/2026-12-04-managed-settings]]）。両者を混同しない。

以下の CHANGELOG の行は、各行末の出典（2.1.329〜2.1.336 の要約）による。

- サインイン（2.1.330）: `claude auth login` の後、組織の設定を適用し、組織のクラウドプロバイダーかゲートウェイを使う（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- 組織の設定に hooks と status line が加わった（2.1.336。コンソールに保存済みの hooks を含む）。→ [[concepts/hooks]]（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- base URL: Amazon Bedrock、Mantle、Google Cloud の Agent Platform、Microsoft Foundry の接続で base URL を設定できる（2.1.336）。AWS GovCloud の Bedrock で base URL が無ければ FIPS エンドポイントを使う（2.1.336）。managed hooks、managed MCP servers、credential helpers は、この組織が設定する `ANTHROPIC_BASE_URL` を受け取らない（2.1.336）。→ [[concepts/claude-on-google-cloud]]（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- Bedrock プロキシの IdP サインイン（2.1.336）: 管理者が `/gateway-sign-in/callback` のアドレスを登録した後、`/login` で行う。2.1.335 では、ゲートウェイの IdP を通したサインインを、SSH 経由や表示のない Linux でも `/login` から完了できるようになった（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- `/status`（2.1.336）: 選んだ AWS profile と、サインインが自分の `ANTHROPIC_BASE_URL` とどう関係するかの行。computer の managed settings が組織の設定と部分的に適用されるとき、skipped と表示しない修正も入った（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- managed setting `allowedAdminConsoleOrgUUIDs`（2.1.336）: サインイン後に Enterprise Admin Console の組織の設定を適用し、`forceLoginOrgUUID` と違って API キーとトークンも許す。→ [[concepts/managed-settings]]（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- ローカル MCP サーバー（2.1.335）: "Allow local MCP servers" がオフなら、管理者の allowlist が名指ししない限り止める。→ [[concepts/mcp]]（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 周辺の修正（2.1.336）: `/login` を誤って勧める表示（エラー、`/voice`、プロンプト横の notice、`claude agents`）、`claude auth login` 後の初回セットアップの再サインイン、managed settings の OpenTelemetry の metric temporality が collector 設定時に無視される問題、サンドボックス内の `claude -p` が拒否・遅延される問題、[VSCode] のサインイン画面の問題など（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- `forceLoginOrgUUID` が大文字の組織 ID を拒否する問題を修正（2.1.335）（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- docs: `enforceAnthropicSignIn`（v2.1.329 以降、managed、Boolean）は claude.ai ログインか Enterprise Admin Console のサインインを要求する。Admin Console のサインインが数えられるのは `forceLoginOrgUUID` が組織を指し、`policyHelper` が無いとき。server-managed、HKCU、policy helper の出力では無視されるため、managed settings ファイル（MDM があれば MDM）に置く。Claude Desktop のクラウド／ゲートウェイのセッションも止まる（[[sources/docs/2026-12-04-settings-reference-admin-console]]）。
- docs: claude.ai の Organization settings > Desktop 3P でプロバイダーやゲートウェイを設定した場合は、managed settings の結合の前に、Enterprise Admin Console ガイドの「which settings take priority」を読むよう案内している（[[sources/docs/2026-12-04-managed-settings]]）。

### claude.com docs（Manage Claude Code in the terminal from the Enterprise Admin Console、2026-12-04 取得）

仕様は docs を正とする。CHANGELOG の行とは矛盾しない（下の未解決欄を参照）。

- 仕組み: 開発者が組織にサインインすると、Claude Code がコンソールの設定を managed settings として適用し、**Connection** ページのプロバイダーかゲートウェイへリクエストを送る。`managed-settings.json` の配布をやめる用途。要件は Owner か Primary Owner、**Connection** ページ保存済み、Claude Code と VS Code 拡張が 2.1.336 以降（2.1.336 より前はコンソールを無視するか一部だけ従う）（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- サインインを許すスイッチ **Allow sign-in from Claude Code in terminals and IDEs**（Organization settings > Products > Claude Code）。既定はオフで、オフだと `You chose an organization that is managed in Anthropic's Enterprise Admin Console` と出てサインインが保存されない。後でオフにすると、サインイン済みの開発者の Claude Code が起動しなくなる（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- 優先順位（低い順）: 開発者の設定ファイル、コンソール設定、端末の managed settings（`managed-settings.json`、MDM、registry policy）。端末に Claude Code の managed settings が1つでもあれば、コンソールは完全に無視される。Claude Desktop 用の構成プロファイルと `HKCU` は数えない。`HKCU` のポリシーはサインインで置き換わる（`cleanupPeriodDays` を除く）（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。→ [[concepts/managed-settings]]
- コンソールの **Claude Code** ページ（Organization settings > Products > Claude Code）に `managed-settings.json` 形式の JSON を置ける。固定の設定リストだけが有効で、`hooks` と `statusLine` 以外はコマンド実行も権限付与もできず、allow ルールと既定の permission mode は適用されない。サインイン、プロバイダー、モデルの選択も不可。Claude Desktop の Code セッションには適用されない（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- コンソールが必須にできないもの: サインインそのもの（コンソールはクライアント側の統制で、セキュリティ境界ではない）、プラグインと MCP サーバーのインストール、`requiredMinimumVersion`、`cleanupPeriodDays`、`allowedProviders`、managed `CLAUDE.md`。必須化には端末側に `forceLoginOrgUUID`、`enforceAnthropicSignIn`、`requiredMinimumVersion` を置くが、Claude Desktop を同じプロバイダーで動かす端末では後者2つを置かない（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- サインインは最大約1か月で、切れると起動せず、CI は約3週間ごとの再ログインが要る。反映は起動時の取得と、開いたセッションの1時間ごとの再確認。接続、**Model list**、OTel の変更は次回起動（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- **Desktop 3P 側の項目**（ターミナルでも従うもの）: Connection ページ（**Model list**、**Bedrock base URL** など）、Capabilities ページ（**Allowed egress hosts**、**Built-in tool policy**）、Connectors ページ（**Allowed plugin MCP servers**）、Telemetry & updates ページ（**OTLP endpoint**、**Content capture**、**Block nonessential telemetry** ほか）。全項目の一覧は reference ページにあり未取得（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- サインインに伴う副作用: Remote Control、cloud sessions、voice mode、claude.ai アカウントのコネクタは使えない。コンソールにサインインした開発者の一覧は無く、**Desktop usage** にも出ない（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。

## 変更履歴

- 2026-12-04 — claude.com の Admin Console ガイドを取り込み、優先順位、サインインのスイッチ、JSON の制限、Desktop 3P の項目、`allowedAdminConsoleOrgUUIDs` の仕様を追加。未解決のうち `allowedAdminConsoleOrgUUIDs`、`enforceAnthropicSignIn`／`forceLoginOrgUUID` との関係、優先関係を解決（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）
- 2026-12-04 — Lint 修正: 各行に出典を付与し、server-managed settings（Teams／Enterprise の Owner 設定）との違いを追記（[[sources/docs/2026-12-04-server-managed-settings]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-12-04 — docs（managed-settings、settings reference）を取り込み、`enforceAnthropicSignIn` と Desktop 3P の案内を追記（[[sources/docs/2026-12-04-settings-reference-admin-console]]、[[sources/docs/2026-12-04-managed-settings]]）
- 2026-12-04 — ページ作成。2.1.330（サインイン）、2.1.335〜2.1.336（拡張）を整理（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）

## 未解決・矛盾

- 未解決（2026-12-04 の再確認後も）: 対象プランと提供段階（ベータ等）。claude.com の Admin Console ガイドにも記載が無く、権限要件（Owner／Primary Owner）があるだけ（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。親ページ（`admin-console`）と reference ページは未取得。グループ別ポリシーは「親組織がある場合」と書かれ、プランとの対応は不明。
- 解決済み（2026-12-04）: `allowedAdminConsoleOrgUUIDs` は docs に記載がある。端末に Anthropic API キーが要るときに `forceLoginOrgUUID` の代わりに使い、2.1.336 以降が要る。`forceLoginOrgUUID` が設定されていると無視される。`forceLoginMethod` は削除が必要。サインイン後はコンソールに従い、サインイン前は API キーが使える（`enforceAnthropicSignIn` があれば別）。claude.ai と Claude Console のログインは制限しない。CHANGELOG 2.1.336 の「`forceLoginOrgUUID` と違って API キーとトークンも許す」と一致する（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- 解決済み（2026-12-04）: `enforceAnthropicSignIn`／`forceLoginOrgUUID` との関係。`forceLoginOrgUUID`＋`enforceAnthropicSignIn`＋`requiredMinimumVersion` を端末に置くと、サインイン済みでなければ cloud／gateway のセッションが起動しない。`allowedAdminConsoleOrgUUIDs` を使う端末では、必須化の `forceLoginOrgUUID` の代わりにこれを残すと書く。ただし `allowedAdminConsoleOrgUUIDs` に `enforceAnthropicSignIn` を併用する構成は、必須化の節に「その設定を残す」とあるだけで、動作の詳細は reference ページ未確認（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]、[[sources/docs/2026-12-04-settings-reference-admin-console]]）。
- 解決済み（2026-12-04）: Admin Console の設定と端末の managed settings の優先関係。端末側が上位で、端末に Claude Code の managed settings が1つでもあればコンソールは無視される。組織名を端末側に書いた場合の結合（接続は置き換え、制限は併用、一部の設定は失効）は reference ページの「Managed settings beside the console」にあり未取得（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。server-managed settings（claude.ai 側）との優先関係は、このガイドには出てこない。
- 解決済み（2026-12-04）: 「組織の設定に hooks と status line」と `allowManagedHooksOnly` の関係。hooks は端末が「組織のコマンドを受け入れる」場合のみ適用され、`hook_execution_complete` は `allowManagedHooksOnly` を設定しない限り開発者自身の hooks も数える。コンソールの JSON は `allowManagedPermissionRulesOnly` などを無視する（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- 食い違い（軽微）: CHANGELOG はサインインの追加を 2.1.330 とし、docs の要件は 2.1.336 以降。docs を現状とし、2.1.330〜2.1.335 は段階的な拡張で、完全に従うのは 2.1.336 以降と読む（OTel は 2.1.331、`allowedAdminConsoleOrgUUIDs` 使用時は 2.1.336。推測を含む）（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
