---
type: source
source_id: docs
title: Deploy managed settings
url: https://code.claude.com/docs/en/managed-settings.md
published: unknown
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: 9438799ca91f36dcaefed53242bf20d372352affe116c7bc663eecef0e6f7efd
archive_url:
---

# Deploy managed settings

## 要点

- managed settings は他のどの設定レベル（user、project、local、`--settings`）よりも上で適用される。ただし、下位のより厳しい値が有効になる「security-sensitive exceptions」が少数ある。
- 配布経路は4つ。server-managed（claude.ai の admin console か、自前の Claude apps gateway）、MDM／OS ポリシー（macOS の plist、Windows の `HKLM`）、ファイル（`managed-settings.json`）、`HKCU` レジストリ（Windows と WSL）。MDM とファイルを合わせて「endpoint-managed」と呼ぶ。
- 複数の経路が同じマシンに届く場合、既定（`"first-wins"`）は、policy key を1つでも持つ最上位の1経路だけを使い、残りは警告なしで無視する。`managedSourcesBehavior: "merge"`（v2.1.242 以降）で、すべての admin source を結合できる。優先順は remote、MDM、ファイル、HKCU。HKCU は admin source ではなく、結合にも加わらない。
- どの経路が使われたかは `/status` の `Setting sources` 行で確認する。使われなかった経路は `Skipped sources` 行に出る（v2.1.242 以降）。
- docs はこのページで baseline／locked という語を使わない（推測: 同じ区別は、ロック系キー、リスト系キー、`allowManaged*Only` として表現されている）。Enterprise Admin Console は別のガイド（claude.com 側）への参照だけで、このページに本体の記述は無い。

## 具体的な値

### 配布経路と置き場所

- ファイル: macOS は `/Library/Application Support/ClaudeCode/managed-settings.json`、Linux と WSL は `/etc/claude-code/managed-settings.json`、Windows は `C:\Program Files\ClaudeCode\managed-settings.json`。旧パス `C:\ProgramData\ClaudeCode\managed-settings.json` は読まない。`managed-settings.d/`（`*.json` をアルファベット順に結合）と `managed-mcp.json` も同じディレクトリ。
- macOS の configuration profile: managed preferences ドメイン `com.anthropic.claudecode`。
- Windows: `HKLM\SOFTWARE\Policies\ClaudeCode` の値 `Settings`（`REG_SZ` か `REG_EXPAND_SZ` の JSON）。`HKCU` も同じ値名。
- 読み込みの頻度: server-managed は起動時に取得し、1時間ごとにポーリング。MDM は起動時と30分ごとの確認。ファイルは起動時とファイル変更時。HKCU は起動時と30分ごと。
- 制御キー（配布の挙動を決める）: `policyHelper`、`wslInheritsWindowsSettings`、`managedSourcesBehavior`。ゲートウェイのログインキー: `forceLoginGatewayUrl`、`gatewayInternalNetworks`、`forceLoginMethod` の `"gateway"`。サインイン要件: `enforceAnthropicSignIn`。`parentSettingsBehavior`（`"merge"` で埋め込みホストの parent settings を結合）。

### 結合（merge）

- `managedSourcesBehavior`: `"first-wins"`（既定）または `"merge"`。最上位の経路に置く。そのキーか policy key を持つ最上位の経路からだけ読まれ、下位の経路は自分で merge に入れない。MDM だけが届くマシンは、MDM プロファイルにもこのキーが要る。`managed-settings.json` はもっとも下位の admin source なので、そこに置いても結合先が無い。
- policy key は、`wslInheritsWindowsSettings` と `managedSourcesBehavior` 以外のすべてのキー。この2つしか持たない MDM やファイルは数えず、次の経路に進む。
- `"merge"` の結合規則: リストは和集合、ロックは最も厳しい値（緩い値は最上位の経路のものだけ）、制限系の allowlist は最上位の経路のリスト全体（下位の項目は足さない）、`env` は変数ごと。ログインキー（`forceLoginOrgUUID`、`forceLoginMethod`）は常に MDM／ファイルが remote より優先。
- `"first-wins"` でも全 admin source から読まれるキーがある: `sandbox.network.allowManagedDomainsOnly`、`sandbox.filesystem.allowManagedReadPathsOnly`、`allowAllClaudeAiMcps`、`allowManagedMcpServersOnly`（v2.1.273 以降で allowlist の扱いが変わる）、`deniedMcpServers`、`disableClaudeAiConnectors`、`disableDirectMcpSkills`（v2.1.331 以降）、`sandbox.bwrapPath`、`sandbox.socatPath`、`sandbox.ripgrep`、`sandbox.filesystem.disabled`、`sandbox.network.strictAllowlist`、`useAutoModeDuringPlan`、`syncClaudeAiSkills`、`syncClaudeAiPlugins`、`enableArtifact`（v2.1.242 以降）、`maxEffortLevel`（v2.1.267 以降）、`forceRemoteSettingsRefresh`、`env`（v2.1.223 以降）。`allowedProviders` は v2.1.285 以降で独自の規則。
- `managed-settings.d/` 内の結合: 単一値は後のファイルが勝つ、リストは重複を除いて結合、入れ子のブロックはキーごとに結合、`fallbackModel`／`extraKnownMarketplaces`／`managedMcpServers`／`modelPicker` は後のものが全体を置き換える。

### `/status` での確認

- `Setting sources` 行に `Enterprise managed settings` と、選ばれた経路が括弧で出る: `(remote)`、`(plist)`、`(HKLM)`、`(file)`、`(drop-ins)`、`(file + drop-ins)`、`(remote + file, merged)` のように `, merged` で終わる形、`(HKCU)`、`(parent process)`、`(helper)`。
- 経路が見つかったのに選ばれなかったとき、`Skipped sources` 行がそれを列挙する。
- 行が無い場合は、policy key を持つ managed source が無い。サーバー側の配信なら `claude doctor` が fetch の結果を示す。`claude doctor` は、落とされた項目も列挙する。
- 組織の Owner が設定する Remote Control と cloud sessions の設定は `claude doctor` の `Organization policy` 行（v2.1.261 以降）で確認する。

### 適用範囲

- ターミナル、VS Code／JetBrains 拡張、デスクトップの Code タブ、Agent SDK は managed settings を読む。Anthropic-hosted の cloud sessions はデバイスの MDM やファイルを読まないため、server-managed から届ける必要がある。self-hosted environment のセッションは runner イメージ内のファイルも読む（既定では server-managed が policy key を届けないときだけ）。
- Claude Tag のセッションは server-managed settings を受け取らない。Cowork のセッションは admin console から server-managed settings を取得せず、ユーザーのマシンでは MDM／ファイルを読む。
- 検証失敗時: JSON として読めないファイル、plist、HKLM 値があると、別の経路が有効な policy を届けていても起動を拒否する。単一の制限値を持つキーは、読めない値のとき制限側の値として扱う（fail closed。v2.1.282 以降）。`requiredMinimumVersion` と `requiredMaximumVersion` は fail open。
- 限界: マシンの管理者権限を持つ開発者はソースを書き換えられる。managed settings は Claude Code にだけ効く。リスト系は開発者が項目を追加できるため、`allowManaged*Only` を併用する。

### managed 専用キー（表にあるもの）

- `allowAllClaudeAiMcps`、`allowedChannelPlugins`、`allowManagedHooksOnly`、`allowManagedMcpServersOnly`、`allowManagedPermissionRulesOnly`、`blockedMarketplaces`、`channelsEnabled`、`disableCommandPluginSources`、`disableDirectMcpSkills`（Team／Enterprise で skills を有効化。v2.1.331 以降）、`disableSideloadFlags`、`forceRemoteSettingsRefresh`、`managedMcpServers`（v2.1.259 以降）、`managedSourcesBehavior`、`parentSettingsBehavior`、`pluginSuggestionMarketplaces`、`pluginTrustMessage`、`policyHelper`、`sandbox.filesystem.allowManagedReadPathsOnly`、`sandbox.network.allowManagedDomainsOnly`、`strictKnownMarketplaces`、`strictPluginOnlyCustomization`、`wslInheritsWindowsSettings`。
- 例（ファイル）: `{"permissions": {"deny": ["Read(./.env)", "Read(./secrets/**)"], "disableBypassPermissionsMode": "disable"}, "allowManagedPermissionRulesOnly": true}`。
- テレメトリの無効化: managed の `env` に `"DISABLE_TELEMETRY": "1"`。承認ダイアログは出ない。組織の analytics dashboard へ送るデータも止まる。

## 関連ページ

- [[concepts/managed-settings]]
- [[concepts/enterprise-admin-console]]
- [[sources/docs/2026-12-04-settings-reference-admin-console]]
- [[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]
- [[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]

## 取り込みメモ

- 公開日は記事ページに無い。`published: unknown`。ファイル名の日付は取得日。
- curl で `.md` を生データ取得（489 行）。fingerprint はその sha256。
- `allowedAdminConsoleOrgUUIDs` はこのページに出てこない。Enterprise Admin Console は `claude.com/docs/third-party/claude-desktop/admin-console-claude-code` のガイドに委ねられている。そのページは `sources.md` の取得対象に無く、llms.txt にも無いので取得していない。
- baseline／locked という語は docs の本ページに無い。対応づけは推測。
- 「How Claude Code combines managed sources」の節の内部アンカー（`#which-managed-source-claude-code-uses` など）には、本文に無い見出しへの参照がある。docs 側の揺れとみられる（推測）。
- ページ内に指示文は見つからなかった。
