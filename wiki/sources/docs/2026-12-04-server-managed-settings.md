---
type: source
source_id: docs
title: Configure server-managed settings
url: https://code.claude.com/docs/en/server-managed-settings.md
published: unknown
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: d925d629e7b76bd6018dc0799261866e8b9c9e416b79f6c8a696a30f2bf94061
archive_url:
---

# Configure server-managed settings

## 要点

- 対象は Claude for Teams と Claude for Enterprise。設定と編集ができるのは Owner と Primary Owner だけ。場所は claude.ai の **Organization settings > Claude Code > Managed settings**。
- グループ別の設定（group configurations）は Enterprise プランのみ。Team は組織全体で一律。HIPAA を有効にした組織ではグループ別設定はまだ使えない。各グループは SCIM で IdP から同期したものか、admin console で作ったカスタムグループ。
- Enterprise Admin Console（claude.ai の **Organization settings > Desktop 3P** でプロバイダやゲートウェイを設定する機能）とは別機能。冒頭の注記が、後者は別ガイド（claude.com 側）に従うよう案内している。
- 優先順: server-managed と endpoint-managed は同じ最上位の managed tier にある。既定では policy key を1つでも届ける最初の経路を使い、server-managed を先に、次に endpoint-managed を見る。`managedSourcesBehavior` による結合は managed-settings 側のページに詳細がある。
- Claude apps gateway は、Bedrock、Google Cloud の Agent Platform、Foundry、Claude Platform on AWS の構成で、同等のリモート配信を担う。gateway にサインインしたクライアントは `api.anthropic.com` ではなく gateway から取得する。このページに、IdP グループ別に managed settings を配るという記述は無い。
- 取得は起動時と、セッション中の1時間ごとのポーリング。キャッシュは最後の成功から24時間で失効。クライアント側の統制であり、セキュリティ境界ではない。

## 具体的な値

### 対象と要件

- 要件: Teams／Enterprise プラン、Owner か Primary Owner のロール、`api.anthropic.com` へのネットワーク到達。
- 配信される認証情報: Team／Enterprise の OAuth ログイン、`CLAUDE_CODE_OAUTH_TOKEN`、直接設定した API キー、`user_oauth` の Anthropic profile（`base_url` が Anthropic API 以外なら対象外。v2.1.257 以降）。
- 配信されない: `apiKeyHelper` が返すキー、Workload Identity Federation。Console の API キーは別組織なので、claude.ai の設定は届かない（CI では `claude setup-token` の OAuth トークンか、endpoint-managed のファイルを使う。`--bare` は `CLAUDE_CODE_OAUTH_TOKEN` を読まない）。
- シェルで `CLAUDE_CODE_USE_*` か既定以外の `ANTHROPIC_BASE_URL` を export すると、取得がスキップされる（server-managed の `env` では解除できない）。
- Cowork のセッションは admin console から取得しない。`strictKnownMarketplaces` と `blockedMarketplaces` は claude.ai 側が適用する。

### グループ別設定（Enterprise）

- 1人のメンバーが受け取る設定は最大1つ。複数グループに属せば、ランクが最上位のもの。どれにも該当しなければ **Everyone else**（catch-all）。設定同士、また組織全体の設定とは結合しない。
- 手順: **Add configuration** で追加、**Everyone else** の **Set**、ドラッグでランク付け、**Check effective settings** で確認、**Switch to group-based configurations** で切り替え（約1時間で反映）。組織全体モードに戻してもグループ設定は残る。
- バージョン履歴: **Advanced** タブの version menu、**Restore this version**。削除後は復元不可。
- Claude Code Managed Settings API（beta）で一括コピーできる。Admin API キーは Primary Owner のみ作成可。リクエストごとに全設定を送る（置き換え）。
- `availableModels`: グループの制限はローカルセッションに効く。cloud sessions は catch-all のリスト（無ければ組織全体の設定）で縛られる。Enterprise の Cowork には適用されない。

### 設定の中身と制限

- `settings.json` の設定はほぼすべて可。OS レベルのポリシー限定のキー（`policyHelper`、`wslInheritsWindowsSettings`）は無効。
- `managed-mcp.json` は配れない。`allowedMcpServers`／`deniedMcpServers` か、v2.1.259 以降の `managedMcpServers`（`http`／`sse` のみ）を使う。
- ログインキーの扱い: gateway 用のログインキー `forceLoginGatewayUrl`、`gatewayInternalNetworks`、`forceLoginMethod` の `"gateway"` は server-managed からは読まれない。`forceLoginOrgUUID` と `"claudeai"`／`"console"` は、全クライアントが v2.1.299 以降になるまで MDM／ファイルと server-managed の両方に置く。
- `forceRemoteSettingsRefresh: true`（endpoint-managed に置くのが確実）で、取得失敗時に起動を止める。gateway 経由のクライアントは常に起動時の取得を待ち、失敗すれば終了する（`claude auth` は除外）。
- `claude doctor` の `Managed settings (remote)` 行（v2.1.248 以降）、`/status` の `Setting sources`（`remote`）、`/permissions`。デバッグは `claude --debug-file <path>` で `Remote settings` を検索。
- キャッシュ: `~/.claude/remote-settings.json`。初回起動は最大5秒待つ。`managedMcpServers` のキャッシュは最大30秒待つ。`model`、OpenTelemetry の exporter 設定、`env` からの変数削除は次の起動で反映。
- 承認ダイアログ: v2.1.315 以降、Team／Enterprise の claude.ai ログインで `api.anthropic.com` から取得し、`forceLoginOrgUUID` が未設定か一致すれば省略。API キー、`CLAUDE_CODE_OAUTH_TOKEN`、gateway サインインでは出る。hooks、シェルコマンド系、sandbox のバイナリとネットワーク系、プロキシ等の `env`、`prependPlugins`／`appendPlugins` が対象。`claudeMd` は不要（v2.1.260 以降）。
- 監査: 設定変更の監査ログは compliance API か audit log export（Anthropic のアカウントチームに問い合わせ）。
- 検証エラー: 一部が不正でも残りは適用（v2.1.169 以降）。全項目が不正なら何も適用せずキャッシュも変えない。
- 秘密を設定から消しても、過去のバージョンに残る。ローテーションが必要。

## 関連ページ

- [[concepts/managed-settings]]
- [[concepts/claude-apps-gateway]]
- [[concepts/enterprise-admin-console]]
- [[sources/docs/2026-12-04-managed-settings]]
- [[sources/docs/2026-12-04-settings-reference-admin-console]]

## 取り込みメモ

- 公開日はページに無い。`published: unknown`。ファイル名の日付は取得日。
- llms.txt で URL を確認（233〜234 行目に managed-settings と server-managed-settings）。curl で `.md` を生データ取得（約 490 行、58,515 バイト）。fingerprint はその sha256。
- ページ冒頭の注記が参照する Enterprise Admin Console ガイド（claude.com/docs/third-party/...）は `sources.md` の対象外のため取得していない。
- 「gateway が IdP グループ別に managed settings を配る」は、このページには書かれていない。既存の CHANGELOG 要約にある gateway の `managed.policies[]`、upstream の `groups` との関係は確認できていない。
- 上の要点の「グループ別設定は Enterprise のみ」は、ページの2か所（グループ別の節と Current limitations）で一致している。
- ページ内に指示文は見つからなかった。
