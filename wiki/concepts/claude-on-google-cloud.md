---
type: concept
title: Claude on Google Cloud
updated: 2026-12-04
sources:
  - sources/pricing/2026-11-07-pricing
  - sources/platform-docs/2026-11-07-fast-mode
  - sources/platform-docs/2026-11-05-release-notes-2026-11-02-to-11-05
  - sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30
  - sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud
  - sources/pricing/2026-12-04-pricing
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
---

# Claude on Google Cloud

## 概要

Google Cloud のプロジェクト経由で Claude を使う提供形態と、その上で Claude Code のコストを管理する方法。2026-10-22 に「Claude Models on Google Cloud（Anthropic managed）」が始まった（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）。Claude Code 向けの運用（spend cap、テレメトリ、ROI）は 10-27 の記事が扱う（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。

## 現状（as of 2026-12-04）

- 提供形態: Anthropic が運用する Claude API を、顧客の Google Cloud プロジェクト経由で使う。アクセス制御は Google Cloud IAM、課金は Google Cloud Marketplace。Opus 5.5 の fast mode も使える（10-22）（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）。
- message threads（ベータ、`message-threads-2026-08-12`）は、Claude Models on Google Cloud（Anthropic managed）でも使える（11-02）（[[sources/platform-docs/2026-11-05-release-notes-2026-11-02-to-11-05]]）。
- **fast mode（2026-12-04 取得の価格ページ）**: Fable 5.2 は Anthropic managed と Google managed の両方で使える（Google managed の価格は Google Cloud 側）。Opus 5.5 は Anthropic managed。Managed Agents の使用量は Anthropic managed では CCU で請求される（[[sources/pricing/2026-12-04-pricing]]）。
- 価格ページ（2026-12-04 取得、原文で確認）: Anthropic managed の Managed Agents の使用量は CCU（1 CCU = $0.01）で請求され、Claude Platform on AWS と同様に、セッションのトークン料金と runtime 料金（$0.08／session-hour、`running` のみ）が標準レートで換算される。Google managed の側は、パートナー運用のクラウドとして Google Cloud が請求する（[[sources/pricing/2026-12-04-pricing]]）。
- 課金: 消費量に応じた従量課金で、請求額は開発者の使用量の反映になる（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。単価は pricing を参照する（記事に数値は無い）。
- Claude Code の管理は3レバー: control（Claude apps gateway の spend cap、モデルの allowlist と既定モデル、admin API）、track（OpenTelemetry、BigQuery エクスポート、Cloud Monitoring）、prove（usage、satisfaction、impact の指標）（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。
- gateway は自己ホストで、Google Cloud のプロジェクト内で Claude Code と Claude on Google Cloud の間に置く。IdP（例: Google Workspace）でサインインさせ、リクエストに検証済みの身元を載せる（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。詳細は [[concepts/claude-apps-gateway]]。
- cap の挙動: Claude Code 内で 75% 超と 95% 超に警告し、cap に達すると gateway が 429 を返す。group と組織の cap は各メンバーが継承する既定値で、共有プールではない（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。共有の月間予算 `pooled_budget` は 2.1.316 で別に追加された（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- Google Cloud 側の機能: per-project billing、billing budgets and alerts、BigQuery exports、Quotas、Provisioned throughput、Spend caps（**Preview**）（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。
- テレメトリの属性付けは `OTEL_RESOURCE_ATTRIBUTES`。ユーザーのプロンプトの記録はオプトイン（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）。
- Vertex の fast mode（Claude Code 2.1.322）: global、us、eu で使え、Vertex が拒否したら標準速度にフォールバック（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。→ [[concepts/fast-mode]]
- Claude Code の CHANGELOG（Agent Platform、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 2.1.332: `sonnet` エイリアスは Sonnet 5.5（Foundry も同様）。`sonnet` とバックグラウンド要求は `VERTEX_REGION_CLAUDE_5_5_SONNET` を読み、`4_5` の変数だけなら `CLOUD_ML_REGION` か `us-east5` に送られる。Sonnet 5 または 5.5 に移されたターミナルと VS Code のセッションは、モード未設定なら auto mode で開始（`disableAutoMode` を `"disable"` で止める）。→ [[concepts/auto-mode]]
  - 2.1.331: ターミナルセッションで Code Mode が使える。2.1.336: Enterprise Admin Console の組織で base URL を設定できる。→ [[concepts/enterprise-admin-console]]
  - 2.1.330: Agent Platform 上の `claude -p` が `--settings '{"fastMode":true}'` を無視する問題を修正（fast mode の価格で課金される）。→ [[concepts/fast-mode]]
  - 2.1.333: Google Cloud の資格情報の実行ファイルが無い、または kill されたときに要求が hang する問題を修正。Agent Platform の Claude Desktop セッションが資格情報なしで macOS のローカルネットワークの許可を求める問題を修正（`GCE_METADATA_HOST` に名前のあるサーバーは引き続き使う）。

## 変更履歴

- 2026-12-04 — 現状を見直し as-of を更新（12-04 の価格ページの内容を反映済み）。Managed Agents の CCU 請求と runtime 料金を原文で確認して追記（[[sources/pricing/2026-12-04-pricing]]）
- 2026-12-04 — 2.1.330〜2.1.336 の Agent Platform 関連（`sonnet` エイリアス、`VERTEX_REGION_CLAUDE_5_5_SONNET`、Code Mode ほか）を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-12-04 — 価格ページ（12-04 取得）が、Fable 5.2 の fast mode を Google Cloud の Anthropic managed と Google managed の両方で使えると明記。Google managed の価格は Google Cloud が決める（[[sources/pricing/2026-12-04-pricing]]）
- 2026-11-07 — 価格ページが fast mode の提供先に Claude Models on Google Cloud (Anthropic managed)（Opus 5.5）を明記し、fast mode の未解決を解消（[[sources/pricing/2026-11-07-pricing]]）
- 2026-11-02 — message threads（ベータ）の提供先に Claude Models on Google Cloud（Anthropic managed）が含まれた（[[sources/platform-docs/2026-11-05-release-notes-2026-11-02-to-11-05]]）
- 2026-10-27 — Claude Code を Google Cloud で運用する際のコスト管理と ROI の手引きが公開された（[[sources/claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud]]）
- 2026-10-22 — Claude Models on Google Cloud（Anthropic managed）の提供を開始（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）

## 未解決・矛盾

- Vertex AI 経由の提供との違い、対象モデル、リージョンは、どちらの出典にも書かれていない。docs（`/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed`）の取得が必要。
- 解決済み（2026-11-07）: pricing 10-22 版の「fast mode はパートナーのクラウドでは使えない」と、リリースノートの「Google Cloud でも Opus 5.5 の fast mode が使える」の関係 → pricing 11-07 版と fast mode ページが、Claude Models on Google Cloud (Anthropic managed) での Opus 5.5 の fast mode を明記した。価格ページでは Anthropic 運営（Anthropic managed）とパートナー運営（Google managed）が区別されている（[[sources/pricing/2026-11-07-pricing]]、[[sources/platform-docs/2026-11-07-fast-mode]]、[[concepts/fast-mode]]）。
- 価格ページによると、`inference_geo` の 1.1倍は Claude Models on Google Cloud (Anthropic managed) に適用され、Google managed は独自のリージョン価格（[[sources/pricing/2026-11-07-pricing]]）。
- 記事の gateway の機能（spend cap、admin API、テレメトリ設定）は、gateway の docs 本体では確認していない。
