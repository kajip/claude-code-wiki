---
type: source
source_id: claude-docs
title: Manage Claude Code in the terminal from the Enterprise Admin Console
url: https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code
published: unknown
retrieved: 2026-12-04
version: Claude Code 2.1.336 以降（ページの要件）
tier: primary
review: pending
recheck: none
fingerprint: sha256:d17ea4898c3dbc04d24218c7bedb40fc5366c58f6582ab93a500042d673a5734
archive_url:
---

# Manage Claude Code in the terminal from the Enterprise Admin Console

取得は URL 末尾に `.md` を付けた生データ（curl、HTTP 200、49,708 バイト）。fingerprint はその sha256。

## 要点

- Enterprise Admin Console（Organization settings > Desktop 3P）の設定を、ターミナルと VS Code の Claude Code に適用できる。開発者が組織にサインインすると、Claude Code はコンソールの設定を managed settings として適用し、**Connection** ページのプロバイダーかゲートウェイへモデルリクエストを送る。`managed-settings.json` の配布をやめる用途を想定している。
- サインインは開発者の任意で、コンソール単独では必須にできない。必須にするには端末側の小さな managed settings（`forceLoginOrgUUID`、`enforceAnthropicSignIn`、`requiredMinimumVersion`）が要るが、同じ端末の Claude Desktop が止まる場合がある。ページはコンソール設定を「クライアント側の統制で、セキュリティ境界ではない」と書く。
- 優先順位（低い順）は、開発者自身の設定ファイル、コンソール設定、端末の managed settings。端末に Claude Code の managed settings が1つでもあると、コンソールは完全に無視される。併用するなら端末側に組織 ID を書く。
- 前提は、Owner か Primary Owner であること、**Connection** ページを保存済みであること、Claude Code と VS Code 拡張が 2.1.336 以降であること。`stable` チャネルは約1週間遅れのため `latest` に切り替える。
- コンソールの **Claude Code** ページは `managed-settings.json` 形式の JSON を取るが、受け付けるのは固定の設定リストだけ。`hooks` と `statusLine` 以外はコマンド実行も権限付与もできず、allow ルールと既定の permission mode は適用されない。
- ページはプラン名、ベータなどの提供段階を書いていない。

## 具体的な値

**設定の優先順位**（低い順）: 開発者の設定ファイル、コンソール設定、端末の managed settings（`managed-settings.json`、macOS の MDM プロファイル、Windows の registry policy）。Claude Desktop 用の構成プロファイルと、`HKCU` の registry policy は数えない。サインインは `HKCU` の設定を置き換えるが、`cleanupPeriodDays` は例外。

**コンソール側の場所と項目**
- Connection ページ: Organization settings > Desktop 3P。**Model list**、**Bedrock base URL**（他のクラウドでも同名の欄）、**Helper script**、**Credential kind** の **Identity provider sign-in (OIDC)**。
- Capabilities ページ: **Allowed egress hosts**（入れると macOS、Linux、WSL2 でシェルコマンドがサンドボックス内で動く。`*` を含む一覧はターミナルでは無効）、**Built-in tool policy**（`ask` だと `claude -p` では拒否される）。
- Connectors ページ: **Allowed plugin MCP servers**（入れると開発者やプロジェクトの MCP サーバーは無視される）。
- Telemetry & updates ページ: **OTLP endpoint**、**OTLP headers helper script**、**Content capture**、**Block nonessential telemetry**（オンだと自動更新が止まる）、**End-user attribution**。
- Claude Code ページ: Organization settings > Products > Claude Code。スイッチ **Allow sign-in from Claude Code in terminals and IDEs**（既定オフ。グループ別は Organization settings > People > Permission policies、親組織がある場合）。オフのときのメッセージは `You chose an organization that is managed in Anthropic's Enterprise Admin Console`。
- 組織 ID は Organization settings > Organization and access の **Organization ID**（**Parent organization ID** ではない）。

**JSON の例（ページの記載）**: `permissions.deny`、`deniedModels`、`disableWorkflows`、`env: {"CLAUDE_CODE_ENABLE_TELEMETRY": "0"}`（ターミナルからの OTel 送信を止める）。コンソールの JSON で無視されるもの: `strictKnownMarketplaces`、`allowManagedPermissionRulesOnly`、`sandbox.filesystem.allowManagedReadPathsOnly`、`autoMode`。コンソールに置き場が無いもの: `requiredMinimumVersion`、`cleanupPeriodDays`、`allowedProviders`、managed `CLAUDE.md`、プラグインと MCP サーバーのインストール。`permissions.allow`、既定の permission mode、added directories、`skillOverrides`、`claudeMdExcludes`、`autoMemoryEnabled` は開発者側の設定が決める。

**hooks**: JSON に `hooks`／`statusLine` を置ける（`args` と絶対パス、`onFailure: "block"` の例）。確認は `/status` の **Managed settings (remote)** 行。端末が「組織のコマンドを受け入れる」条件を満たす場合のみ適用（他組織のコマンドが直近30日にそのユーザーで動いた端末は不可）。**Gateway-managed Claude Code** が **Interactive sign-in** で IdP なしの場合は、どちらも適用されない。`claude --bare` とサインアウトでは hooks なしで動く。hook が `allow` を返すと、deny／ask ルールが無い限りサンドボックス外の Bash が通りうる。

**サインインと運用コマンド**: `claude auth login`、`claude auth login --organization-gateway`（VS Code でゲートウェイが IdP 経由の場合）、`claude auth logout`（全アカウントからサインアウトし、保存済みの MCP ログインとプラグインの秘密情報も削除）、`/login`（ゲートウェイ／Bedrock プロキシ独自のサインイン）。承認プロンプトは `Yes, I trust these settings`（対話セッションのみ。`claude -p` と VS Code 拡張は聞かずに適用）。サインインは最大約1か月。切れると Claude Code は起動せず（終了コード 1）、CI は約3週間ごとの再ログインが要る。2.1.336 より前は1回だけ拒否して以後はコンソールの接続なしで起動する。

**`/status` の行**: `Setting sources` に `Enterprise managed settings (remote)`、`API provider`（末尾 `(chosen by your organization)`）、`Anthropic base URL`、`Gateway sign-in`、`Telemetry`（`(set by your organization)`）、`Managed settings (remote)`。

**リダイレクト URI**（Bedrock プロキシ／ゲートウェイの IdP）: Entra ID は `http://127.0.0.1/gateway-sign-in/callback`、ポートも照合する Okta 系は `http://127.0.0.1:53180/gateway-sign-in/callback`（**Redirect port** に合わせる）。ホストが `localhost` なら置き換える。ゲートウェイのサインインが `broker` の場合、ゲートウェイ版は Entra broker のガイドで「browser sign-in を許可」、Bedrock プロキシ版はターミナルから使えず、端末側のプロバイダーと認証情報が要る。

**必須化のキー**:
```json
{
  "forceLoginOrgUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "enforceAnthropicSignIn": true,
  "requiredMinimumVersion": "2.1.336"
}
```
未サインインで起動すると `This computer's managed settings require a sign-in to Anthropic` と出て終了。`enforceAnthropicSignIn` と `requiredMinimumVersion` は、Claude Desktop を同じプロバイダーで動かす端末には置かない（Code セッション、Cowork、Chat、定期タスクが止まる、または Desktop 内蔵の Claude Code が古いと全セッションが起動しない）。その場合は `forceLoginOrgUUID` と `"parentSettingsBehavior": "merge"` を使う。

**`allowedAdminConsoleOrgUUIDs`**（2.1.336 以降）:
```json
{
  "allowedAdminConsoleOrgUUIDs": ["xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"]
}
```
- 端末に Anthropic API キー（`ANTHROPIC_API_KEY`、`ANTHROPIC_AUTH_TOKEN`、`apiKeyHelper`）が要るときに、`forceLoginOrgUUID` の代わりに使う（`forceLoginOrgUUID` がある端末では、これらがあるセッションは起動しない）。
- `forceLoginOrgUUID` が設定されている間は `allowedAdminConsoleOrgUUIDs` は無視される。`forceLoginMethod` は値を問わず削除する（あるとキー付きセッションが起動しない）。2.1.336 より前は無視され、その端末はコンソールを無視する。
- 一度もサインインしていない、または `claude auth logout` 後は、キーが使われる（`enforceAnthropicSignIn` があれば別）。サインイン中は端末がコンソールに従い、接続を使っている間はキーは使われない。サインイン期限切れ後は、キーがあっても起動しない。
- 他の組織: コンソール管理の他組織へのサインインは拒否するが、claude.ai／Claude Console のログインは制限しない。その場合、Team／Enterprise の組織の managed settings が端末の hooks や deny ルールの代わりに適用されうる。

**OTel の版**: managed settings に OTel 変数を残す場合、各端末が Claude Code 2.1.331（`allowedAdminConsoleOrgUUIDs` を使う端末は 2.1.336）になるまで残す。

**テレメトリのイベント**（collector 側で hooks を確認）: `claude_code.managed_settings_resolved`、`claude_code.hook_registered`、`claude_code.hook_execution_complete`。`OTEL_RESOURCE_INCLUDE_HOST: "1"` で `host.name` を含める（Anthropic には送らない）。

**更新タイミング**: 起動時に取得、開いたセッションは1時間ごとに再確認。接続、**Model list**、OTel の変更は次回起動で反映。サインイン中に Anthropic へ届かないと起動しない。

**アクセス要件**: 端末は `api.anthropic.com`、`platform.claude.com`、OTel collector に到達できること。ブラウザは `claude.com`、`claude.ai`、`platform.claude.com`、`hcaptcha.com`、`*.hcaptcha.com`、SSO なら `sso.claude.com`。AWS GovCloud で **Bedrock base URL** なしの場合は FIPS エンドポイント（`bedrock-runtime-fips.<region>.amazonaws.com`、`bedrock-fips.<region>.amazonaws.com`。2.1.336 より前は FIPS なしのホスト）。

**範囲外**: サインイン中はこの端末の全 Claude Code セッションが組織のプロバイダーと設定を使う。Remote Control、cloud sessions、voice mode、claude.ai アカウントのコネクタは使えない。コンソールはサインインした開発者を一覧せず、**Desktop usage** ページにも出ない。JSON は Claude Desktop の Code セッションには適用されない（**Desktop 3P** の各項目に従う）。

## 関連ページ

- [[concepts/enterprise-admin-console]]
- [[concepts/managed-settings]]
- [[concepts/claude-apps-gateway]]
- [[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]
- [[sources/docs/2026-12-04-managed-settings]]
- [[sources/docs/2026-12-04-settings-reference-admin-console]]

## 取り込みメモ

- 公開日はページに無いため `published: unknown`。ファイル名の日付は取得日。
- ページ本体のみ取得。リンク先の `admin-console-claude-code-reference`（Where data goes、Settings that Claude Code applies、Managed settings beside the console など）、`admin-console`、`bedrock`、`entra-broker`、`credential-helper` は未取得。固定の設定リストの全体と、端末側と併用したときの結合の詳細は、reference ページにある。
- **対象プランと提供段階は、ページに記載が無い**。「Owner か Primary Owner」という権限要件があるだけで、ベータや early access の表示も無い。このためページ側からは `recheck: weekly` を付ける根拠が無く、`none` とした。親ページの admin-console は未確認（推測を避けるため書かない）。
- 「組織に親組織がある場合のグループ別ポリシー」の記述があり、グループ別設定は親組織を持つ構成が前提のように読める。プランとの対応は未確認。
- ページ内の「開発者への案内文」の雛形は管理者向けの文面で、取得側への指示ではない。取り込み側への指示文は見つからなかった。
- 優先順位の節の「when console settings apply」は、ページの見出しは "Which settings take priority"。依頼文の表現とは異なる。
