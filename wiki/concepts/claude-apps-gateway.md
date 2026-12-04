---
type: concept
title: Claude apps gateway
updated: 2026-12-04
sources:
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud
  - sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-server-managed-settings
  - sources/docs/2026-12-04-auto-mode-classifier-billing
  - sources/claude-docs/2026-12-04-admin-console-claude-code
---

# Claude apps gateway

## 概要

組織が Claude Code や Claude Desktop と、各モデル提供元（Anthropic API、Amazon Bedrock、Vertex、Foundry など）の間に置くゲートウェイ。サインイン、ポリシーの配布、上流へのフェイルオーバー、監査ログを担う。CHANGELOG の記述から読み取れる範囲の要約である（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。

## 現状（as of 2026-12-04）

- `code` ポリシーの `env` に `CLAUDE_CODE_ATTRIBUTION_HEADER=0` を置くと、Desktop の Code タブの attribution ブロックを無効にできる。gateway 経由の Claude Code セッションの attribution ブロックには1フィールドが加わり、同じ変数で消せる（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- policy の `availableModelsMatch: exact` や `deniedModels` が拒否するモデルを、gateway が提供してしまう問題を修正。今は 400 を返し、モデル一覧にも出さない（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- `forceLoginGatewayUrl` が Anthropic 運営の gateway で、セッションのホスト名を扱うなら、Desktop の Code タブは managed settings を適用する（起動時に到達できること）。`claude gateway` は、Desktop が gateway から使えない `desktop:` ポリシーキーがあると、キー名を示して起動を止める（従来は警告で起動）（2.1.300）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。

- `managed.policies[]` の `code` キー（2.1.296）: `cli` と同じ設定を Claude Desktop の Code タブにも効かせる（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 上流ごとの `models` リスト（`*` のワイルドカード可）と `timeouts.upstream_ttfb_ms` の設定（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- `forceLoginMethod: "gateway"` と `forceLoginGatewayUrl` を、managed settings の無いマシンではユーザー設定にも書ける（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 監査イベント `inference` に `upstream_request_id`、応答に `request-id` ヘッダーが付く（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- Bedrock ではトークン数を CountTokens API で数える。`bedrock:CountTokens` の権限が必要（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 背景のリクエストには Haiku 4.5 を使う。提供されていなければセッションのモデルを使う（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 対応する PostgreSQL の最低バージョンは 11（2.1.290 で 14 から変更）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 2.1.307〜2.1.316 の追加: 共有の月間予算 `pooled_budget`（spend limits の admin API。2.1.316）、`managed.policy_mode: layered`（一致する全ポリシーを重ねる。2.1.316）、Bedrock upstream の `guardrail.input_tagging`（2.1.316）と `guardrail_trace`（2.1.314）、upstream の `groups`（IdP グループで振り分け。フェイルオーバーにも適用。2.1.314）、`oidc.user_id_claim`（2.1.312）。要求が名指しする全モデルを `availableModels`、`deniedModels`、`models` と照合するよう修正（2.1.316）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- Google Cloud での運用（10-27 の記事）: gateway は自己ホストで、Google Cloud のプロジェクト内に置く。IdP グループ別のモデル allowlist、user／IdP group／組織の spend cap（日・週・月）、cap 到達時の 429、75%／95% の警告、spend limits の admin API、テレメトリ送信先の一括設定（検証済みメールと IdP グループを付与）を挙げている。group と組織の cap は各メンバーが継承する既定値（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]、詳細は [[concepts/claude-on-google-cloud]]）。
- 2.1.317〜2.1.319 の追加: 管理 API のコストレポート `GET /v1/organizations/analytics/cost`（合計・開発者別・日別・IdP グループ別）と、`admin:` 設定時の IdP グループ日次記録（`admin.identity_retention_days`）（2.1.317）。`admin.pooled_conflict_rule`／`admin.pooled_priority_order`、任意の `login_notice`、`CLAUDE_GATEWAY_LOG_FORMAT=json`、`desktopHome` 無しのポリシー等への起動警告（2.1.319）。`mantle` upstream の `assume_role`（2.1.318）。グループのプール予算が尽きると開発者自身の上限が100%と表示される問題と、Bedrock の "Input is too long." を隠す問題を修正（2.1.317）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- 2.1.321〜2.1.328（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）: `attributionProject` 設定で、`admin.billing_group_tag` を設定した gateway 向けにセッションの課金グループを指定（2.1.327）。`x-claude-code-managed-settings-checksum` をヒントヘッダーに追加（2.1.327）。policy の `maxEffortLevel` が無効な値のときの起動警告（2.1.328）。gateway の `/v1/models` が、全 upstream で context window が確実なモデルに `max_input_tokens` を示す。JSON ログの制御文字の二重エスケープを修正（2.1.323）。auto mode は gateway 上の Opus 4.6／Sonnet 4.6 でも使える（2.1.328）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 2.1.329: `access_control.allow_cidrs` が空のときの起動警告を、毎回の notice（テキストログでは枠付き）に変更。「ゲートウェイを公開インターネットに出さない」。
  - 2.1.331: `oidc.groups_jsonpath`（オブジェクトのリストから groups を JSONPath（RFC 9535）の小さな部分集合で読む）、`CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME=1`（`oidc.use_proxy: true` で `NO_PROXY` を設定していても `https` の IdP のホスト名をプロキシへ渡す）。
  - 2.1.332: built-in モデル一覧で Sonnet 5.5 が Sonnet 4.5 に代わり2番目に。Claude Desktop は Opus 4.6 を許さないポリシーなら Sonnet 5.5 で開始。2.1.333: ユーザーの spend limit に達したときの 429 に `error.details.error_code: spend_limit_reached`。
  - 2.1.334: `claude gateway --config <file> --check config`（起動せずに設定を検査。起動時は Postgres 接続の前に不正な managed policy を報告）、`pricing.overrides` に `cache_write_5m`、`cache_write_1h`、`long_prompt`（旧キーも有効）、テレメトリの collector や signal の失敗が他の export とモデル要求を遅らせる問題を修正、managed MCP server に `${...}` のプレースホルダーがあると起動時に警告、ログの改善。2.1.330: ゲートウェイにサインインしたターミナルのサブエージェントの進捗サマリを短いメモから書く。

## docs（Configure server-managed settings）より（2026-12-04 取得）

- 自己ホストの gateway は、Bedrock、Google Cloud の Agent Platform、Foundry、Claude Platform on AWS の構成で、server-managed settings と同等のリモート配信を担う。gateway にサインインしたクライアントは `api.anthropic.com` ではなく gateway から取得する（[[sources/docs/2026-12-04-server-managed-settings]]）。
- 起動時の取得失敗: gateway のクライアントは必ず取得を待ち、到達できなければエラーで終了する（キャッシュにフォールバックしない）。例外は、対話的な起動で gateway が `401` を返した場合で、`Cloud gateway session expired — run /login to reconnect.` を出して未サインインで開く。`claude auth` は除外。1時間ごとのバックグラウンド更新は両経路とも fail-open（[[sources/docs/2026-12-04-server-managed-settings]]）。
- gateway サインインでは承認ダイアログが出る。承認は gateway ごとに1回で、設定が変わるか別の gateway か新しい証明書を受け入れたときに再表示（[[sources/docs/2026-12-04-server-managed-settings]]）。
- `forceLoginGatewayUrl`、`gatewayInternalNetworks`、`forceLoginMethod: "gateway"` は server-managed settings からは読まれず、MDM／ファイルから読む（[[sources/docs/2026-12-04-server-managed-settings]]）。
- IdP グループ別に managed settings を配るという記述は、このページには無い。グループ別の設定（Enterprise のみ）は claude.ai の admin console の機能で、SCIM で同期したグループかカスタムグループを使う（[[sources/docs/2026-12-04-server-managed-settings]]）。

## Admin Console のガイド（claude.com docs、2026-12-04 取得）

- Admin Console の **Connection** ページがゲートウェイを指す場合、Claude Code は `claude auth login` で組織にサインインした後、そのゲートウェイへリクエストを送る。ゲートウェイに独自のサインインがあれば、`/login` で2回目のサインインをする。IdP 経由の場合、VS Code では `claude auth login --organization-gateway` を使う（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- サインインのフローが `broker` のとき、ターミナルからゲートウェイを使うには Entra broker のガイドで browser sign-in を許可する必要がある。それ以外の IdP 経由では、Claude Desktop 用に登録済みの SSO アプリへ、ターミナル用のリダイレクト URI（`http://127.0.0.1/gateway-sign-in/callback`、ポートも照合する場合は `:53180` 付き。**Redirect port** に合わせる）を追加する。未登録だと `You are not signed in to your organization's gateway` で拒否される（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- **Gateway-managed Claude Code** が **Interactive sign-in** で IdP なしの場合、`/login` 後はゲートウェイ側の設定が適用され、コンソールの JSON の `hooks` と `statusLine` は適用されない（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
- Claude apps gateway の製品としての挙動と、Admin Console 経由の接続の関係（同一のゲートウェイを指すのか）は、このガイドからは分からない。reference ページ（Credentials and gateways）が詳細を持つが未取得。

## auto mode のサーバー審査を gateway で通す要件（docs、2026-12-04 取得）

- サーバー側審査がオンの場所では、サーバーがセッション自身のモデルリクエストの一部として審査し、分類器の課金はされない。LLM gateway／proxy が間にあると、サーバー審査が届かず Claude Code が自前の分類器リクエストを送り、通知「this session isn't eligible」が出る。その分はアカウントのトークン使用量に数えられる。Pro、Max、Ultra、Team では通知は出ないとされ、主因は gateway／proxy（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- リクエスト側の要件: `anthropic-beta` ヘッダと body の `safeguards` フィールドを対で変更せず転送する。Amazon Bedrock InvokeModel 形式ではヘッダの代わりに body の `anthropic_beta`（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- レスポンス側の要件: フィールドを落とさず、tool-use ID を書き換えず、`safeguard_results` フィールドを保持する。切り詰めや読めない形への書き換えは、通知ではなく「verdict なしの拒否」になる（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- 回避: `CLAUDE_CODE_AUTO_MODE_SERVER=0`（シェルか settings の `env`、セッション開始前）で最初から自前分類器に固定できる。一時的な変数で将来削除されうる。確認は `/status` の **Auto mode server** 行（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）。
- この docs のページは Claude apps gateway（自己ホストの製品）を名指しせず、LLM gateway／proxy 一般について書く。Claude apps gateway が上記ヘッダとフィールドを素通しするかは、取り込んだ出典に記述が無い（確認が必要。CHANGELOG 2.1.328 は gateway 上の Opus 4.6／Sonnet 4.6 で auto mode が使えると記す）（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]、[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。→ [[concepts/auto-mode]]

## 変更履歴

- 2026-12-04 — claude.com の Admin Console ガイドから、ゲートウェイ接続のサインイン手順、リダイレクト URI、`broker` フローの扱いを追記（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）
- 2026-12-04 — Lint 修正: auto mode のサーバー審査を通すための gateway の要件（`anthropic-beta`／`safeguards` と `safeguard_results` の素通し）を追記し、as-of を更新（[[sources/docs/2026-12-04-auto-mode-classifier-billing]]）
- 2026-12-04 — docs の server-managed settings から、gateway 経由の配信と起動時の失敗の扱いを追記（[[sources/docs/2026-12-04-server-managed-settings]]）
- 2026-12-04 — 2.1.329〜2.1.336 のゲートウェイの変更（`oidc.groups_jsonpath`、`--check config`、`spend_limit_reached` ほか）を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.323〜2.1.328: `attributionProject`、ヒントヘッダー、`maxEffortLevel` 警告、`/v1/models` の `max_input_tokens`（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-11-06 — 2.1.317〜2.1.319: コストレポート API、プール予算の優先設定、`login_notice`、`assume_role`、ログの JSON 化ほか（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）
- 2026-10-27 — Google Cloud でのコスト管理の記事が gateway の spend cap と telemetry を説明（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）
- 2026-10-31 — 2.1.307〜2.1.316: 上記の追加（`pooled_budget`、`layered` policy、guardrail 関連、`groups`、`oidc.user_id_claim`）。`claude auth login` が gateway 必須の環境で gateway サインインを出すように、VS Code のチャットパネルからもサインイン可（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）
- 2026-10-14 — 2.1.299〜2.1.300: attribution ブロックの無効化、拒否モデルの扱いの修正、`desktop:` キーでの起動停止（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）
- 2026-10-10 — 2.1.296: `code` キーを追加（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-09 — 2.1.295: `models`、`timeouts.upstream_ttfb_ms`、ログイン設定ほかを追加（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-06 — 2.1.290: サインイン承認ページに Deny ボタンを追加。PostgreSQL の最低バージョンを 11 に変更（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）

## 未解決・矛盾

- ゲートウェイの全体像を説明する一次情報（docs の claude-apps-gateway ページ）はまだ取り込んでいない。週次の docs Check で補う。
- 未解決: gateway が IdP グループ別に managed settings を配る点は、CHANGELOG の `managed.policies[]` と upstream の `groups` から推測されるが、server-managed-settings の docs には記述が無く未確認（[[sources/docs/2026-12-04-server-managed-settings]]）。
- 未解決: Admin Console の **Connection** ページで指すゲートウェイと、自己ホストの Claude apps gateway の関係。ガイドは「provider or gateway」と書くだけで、製品名を挙げない（[[sources/claude-docs/2026-12-04-admin-console-claude-code]]）。
