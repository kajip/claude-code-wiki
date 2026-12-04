---
type: concept
title: Claude Managed Agents
updated: 2026-12-04
sources:
  - sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09
  - sources/claude-dev/2026-10-08-building-effective-agent-automations
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/engineering/2026-04-08-scaling-managed-agents
  - sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
  - sources/pricing/2026-12-04-pricing
---

# Claude Managed Agents

## 概要

Anthropic の基盤で、サーバー側で動くエージェントを作る仕組み。vault（認証情報）、メモリストア、スケジュールされた deployment、予算の上限を持つ（[[sources/claude-dev/2026-10-08-building-effective-agent-automations]]）。

## 設計思想（2026-04-08 の記事より。公開時点）

- エージェントを session（追記専用イベントログ）、harness（Claude を呼ぶループ）、sandbox（実行環境）に仮想化し、それぞれを独立に差し替え・失敗させられる設計。harness 自体は特定のものに固定しない meta-harness で、Claude Code も載せ得るハーネスの一例とされる（[[sources/engineering/2026-04-08-scaling-managed-agents]]）。
- 認証情報は sandbox から到達できない vault などに置く。MCP 呼び出しは専用プロキシ経由で行い、harness は資格情報を扱わない（[[sources/engineering/2026-04-08-scaling-managed-agents]]）。
- コンテナを必要時だけ起動する構成で、公開時点の p50 TTFT は約 60%、p95 は 90% 超短縮（[[sources/engineering/2026-04-08-scaling-managed-agents]]）。この値は公開時点のもので、現在の値は未確認。

## 現状（as of 2026-12-04）

- **ベータ**（[[sources/claude-dev/2026-10-08-building-effective-agent-automations]]）。
- 資源は `ant apply <file>` で作る。手動で動かすには `ant beta:deployments run --deployment-id <id>`（[[sources/claude-dev/2026-10-08-building-effective-agent-automations]]）。
- 予算: `budget.type: limit`、`max_list_cost`。上限に達すると `budget_reached` で一時停止する（[[sources/claude-dev/2026-10-08-building-effective-agent-automations]]）。
- Claude Code からは `/claude-api managed-agents-onboard <url>` と `/claude-api managed-agents-onboard <quickstart-name>` で構成を作れる（2.1.290）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。

- 権限ポリシーに `auto` がある。サーバーが各呼び出しを判定して、実行する、拒否する、承認を待つ、のどれかにする（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）。
- `web_fetch` は、セッションにすでに現れた URL しか取得しない。networking が `limited` の環境では、`allowed_hosts` が web ツールにも適用される（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）。
- dynamic workflows（**ベータ**）: 多数のエージェントを段階的に動かすプログラムを、エージェント自身に書かせて実行させられる（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）。
- scheduled deployments が Claude Platform on AWS で使える（10-14）（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- OpenTelemetry export（**ベータ**）で、Managed Agents のセッションを自前の観測基盤でトレースできる（10-14）（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- `/claude-api managed-agents-secure`（2.1.304）で、agent の設定を Anthropic 公開のセキュリティガイドと比較できる（変更はしない）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- `/claude-api` スキルは Managed Agents の subagent チームを `multiagent_20261001`（dynamic workflows 既定オン）で作る。以前は `coordinator`（2.1.309）。workflow run を改善するために agent を変える前に、その run の workflow を読むか尋ねる（2.1.314）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- self-hosted Claude Managed Agents（11-12）: サービス全体（agents、sessions、履歴）を自社インフラで運用できる。モデルのリクエストは選択した provider（既定は Anthropic）へ。アクセスは Anthropic の担当チームへ依頼（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- **Amazon Bedrock でベータ**（12-01）: AWS が運用して課金し、AWS IAM でアクセスを制御する（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- Dreams（研究プレビュー）が Fable 5.2 に対応（11-09）（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- Terraform provider（**ベータ**、12-03）で agents、environments、vaults、skills を管理できる。Bedrock 上では agents、memory stores、memories（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- Opus 4.8 で `speed: "fast"` を設定した agent は、11-30 の fast mode 削除後は `speed` を除いて更新する必要がある（新しい agent version ができる）（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- 料金（価格ページ、2026-12-04 取得。原文で確認）: トークンはモデル単価どおり。加えて Session runtime が $0.08 USD／session-hour。計測は `running` 状態の間だけ（ミリ秒単位）で、`idle`、`rescheduling`、`terminated` は数えない。code execution のコンテナ時間課金に代わり、二重には請求されない。Batch は適用外。`model.speed` が `"fast"` なら fast mode の割増単価、`inference_geo` を `"us"` に固定すると1.1倍（[[sources/pricing/2026-12-04-pricing]]）。
- 請求経路（同）: Claude Platform on AWS では、セッションのトークンと runtime の料金が CCU（1 CCU = $0.01）に換算される。Claude Models on Google Cloud (Anthropic managed) も Managed Agents の使用量を CCU で請求する。パートナー運用のクラウドは Amazon Bedrock を除き対象外で、Bedrock では AWS が請求し、価格ページの Managed Agents の料金は適用されない（[[sources/pricing/2026-12-04-pricing]]）。

## 変更履歴

- 2026-12-04 — 価格ページで Session runtime（$0.08／session-hour、`running` のみ）と、Google Cloud (Anthropic managed)・Claude Platform on AWS の CCU 請求を原文で確認して追記（[[sources/pricing/2026-12-04-pricing]]）
- 2026-12-03 — Terraform provider（ベータ）。12-01 Bedrock でベータ。11-12 self-hosted を提供。11-09 Dreams が Fable 5.2 に対応（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-10-23 — 2.1.309: `/claude-api` が Managed Agents の subagent チームを `coordinator` から `multiagent_20261001` に切り替え（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）
- 2026-10-22 出典の表記を整理（Lint）: 「（同）」「（同上）」5 件を直前の出典のリンクに展開。内容の変更なし
- 2026-10-20 — 2.1.304: `/claude-api managed-agents-secure` を追加（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-14 — scheduled deployments が Claude Platform on AWS で利用可。OpenTelemetry export をベータで開始（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）
- 2026-10-09 — dynamic workflows をベータで提供（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-10-07 — `web_fetch` の取得先を制限。`limited` networking で web ツールにも `allowed_hosts` を適用（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-09-10 — 権限ポリシー `auto` と `ant beta:sessions connect` を追加（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-10-06 — 2.1.290: `/claude-api managed-agents-onboard` を追加（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-04-08 — Engineering 記事で設計（brain / hands / session の分離）と TTFT 短縮（p50 約 60%）が公開された（[[sources/engineering/2026-04-08-scaling-managed-agents]]）

## 未解決・矛盾

- 記事の関数名（`execute`、`wake` など）が現行 API の公開名と一致するかは、platform-docs で未確認。
