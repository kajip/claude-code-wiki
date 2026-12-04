---
type: concept
title: Enterprise Admin Console で管理される組織のサインイン
updated: 2026-12-04
sources:
  - sources/docs/2026-12-04-settings-reference-admin-console
  - sources/docs/2026-12-04-managed-settings
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-server-managed-settings
---

# Enterprise Admin Console で管理される組織のサインイン

## 概要

Anthropic の Enterprise Admin Console で管理される組織の設定を、Claude Code がサインイン後に適用し、組織のクラウドプロバイダーかゲートウェイを使う仕組み。2.1.330 で追加され、2.1.335〜2.1.336 で拡張が続いた（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。docs の managed-settings と settings reference は Admin Console を `enforceAnthropicSignIn` などで触れるだけで、本体のガイドは claude.com 側にあり未取得。対象プランと提供段階は未確認。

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

## 変更履歴

- 2026-12-04 — Lint 修正: 各行に出典を付与し、server-managed settings（Teams／Enterprise の Owner 設定）との違いを追記（[[sources/docs/2026-12-04-server-managed-settings]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-12-04 — docs（managed-settings、settings reference）を取り込み、`enforceAnthropicSignIn` と Desktop 3P の案内を追記（[[sources/docs/2026-12-04-settings-reference-admin-console]]、[[sources/docs/2026-12-04-managed-settings]]）
- 2026-12-04 — ページ作成。2.1.330（サインイン）、2.1.335〜2.1.336（拡張）を整理（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）

## 未解決・矛盾

- 未解決: 対象プランと提供段階（ベータ等）。docs の2ページとも書かない。本体は `claude.com/docs/third-party/claude-desktop/admin-console-claude-code`（`sources.md` の対象外、llms.txt にも無く未取得）。（server-managed settings が Teams／Enterprise 向けなのは別機能で、混同しない。）
- 未解決: `allowedAdminConsoleOrgUUIDs` は docs の managed-settings と settings reference に記載が見つからない。CHANGELOG 2.1.336 の記述だけ（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。`enforceAnthropicSignIn` と `forceLoginOrgUUID` の組み合わせとの関係は未確認。
- 未確認: 「組織の設定に hooks と status line」と、既存の managed settings（`allowManagedHooksOnly` など、[[concepts/managed-settings]]）との優先関係。docs の結合の説明は、Admin Console 側の設定を admin source として数えているか書いていない。
