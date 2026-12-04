---
type: concept
title: Enterprise Admin Console で管理される組織のサインイン
updated: 2026-12-04
sources:
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
---

# Enterprise Admin Console で管理される組織のサインイン

## 概要

Anthropic の Enterprise Admin Console で管理される組織の設定を、Claude Code がサインイン後に適用し、組織のクラウドプロバイダーかゲートウェイを使う仕組み。2.1.330 で追加され、2.1.335〜2.1.336 で拡張が続いた（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。現時点の出典は Claude Code の CHANGELOG のみで、Enterprise Admin Console 自体の docs や提供範囲（対象プラン、段階）は未取得。

## 現状（as of 2026-12-04）

以下はすべて CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）の記述。

- サインイン（2.1.330）: `claude auth login` の後、組織の設定を適用し、組織のクラウドプロバイダーかゲートウェイを使う。
- 組織の設定に hooks と status line が加わった（2.1.336。コンソールに保存済みの hooks を含む）。→ [[concepts/hooks]]
- base URL: Amazon Bedrock、Mantle、Google Cloud の Agent Platform、Microsoft Foundry の接続で base URL を設定できる（2.1.336）。AWS GovCloud の Bedrock で base URL が無ければ FIPS エンドポイントを使う（2.1.336）。managed hooks、managed MCP servers、credential helpers は、この組織が設定する `ANTHROPIC_BASE_URL` を受け取らない（2.1.336）。→ [[concepts/claude-on-google-cloud]]
- Bedrock プロキシの IdP サインイン（2.1.336）: 管理者が `/gateway-sign-in/callback` のアドレスを登録した後、`/login` で行う。2.1.335 では、ゲートウェイの IdP を通したサインインを、SSH 経由や表示のない Linux でも `/login` から完了できるようになった。
- `/status`（2.1.336）: 選んだ AWS profile と、サインインが自分の `ANTHROPIC_BASE_URL` とどう関係するかの行。computer の managed settings が組織の設定と部分的に適用されるとき、skipped と表示しない修正も入った。
- managed setting `allowedAdminConsoleOrgUUIDs`（2.1.336）: サインイン後に Enterprise Admin Console の組織の設定を適用し、`forceLoginOrgUUID` と違って API キーとトークンも許す。→ [[concepts/managed-settings]]
- ローカル MCP サーバー（2.1.335）: "Allow local MCP servers" がオフなら、管理者の allowlist が名指ししない限り止める。→ [[concepts/mcp]]
- 周辺の修正（2.1.336）: `/login` を誤って勧める表示（エラー、`/voice`、プロンプト横の notice、`claude agents`）、`claude auth login` 後の初回セットアップの再サインイン、managed settings の OpenTelemetry の metric temporality が collector 設定時に無視される問題、サンドボックス内の `claude -p` が拒否・遅延される問題、[VSCode] のサインイン画面の問題など。
- `forceLoginOrgUUID` が大文字の組織 ID を拒否する問題を修正（2.1.335）。

## 変更履歴

- 2026-12-04 — ページ作成。2.1.330（サインイン）、2.1.335〜2.1.336（拡張）を整理（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）

## 未解決・矛盾

- 未確認: Enterprise Admin Console の docs、対象プラン、提供段階（ベータ等）。CHANGELOG は段階を書かない。docs の取り込みで確認する。
- 未確認: 「組織の設定に hooks と status line」と、既存の managed settings（`allowManagedHooksOnly` など、[[concepts/managed-settings]]）との優先関係。CHANGELOG は書かない。
