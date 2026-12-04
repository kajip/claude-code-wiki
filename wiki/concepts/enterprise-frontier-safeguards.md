---
type: concept
title: Enterprise Frontier Safeguards（EFS）
updated: 2026-12-04
sources:
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1
  - sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
---

# Enterprise Frontier Safeguards（EFS）

## 概要

ZDR のプライバシーと、誤用検知の安全策を両立させる企業向けの仕組み。監視用の活動データは顧客が管理するクラウドに保存し、自動監視のフラグは顧客に直接届く（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。Claude Code も対応先に挙がっている（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。

## 現状（as of 2026-12-04）

- 段階的に展開中。開始は「この秋の後半」で、広く使える状態にするのが目標。それまで、対象の顧客は Fable 5 と Fable 5.1 で ZDR を受ける（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。
- Fable 5.1 の発表（2026-09-15）も同じ内容: 今秋から段階展開、EFS が使えるまで対象の顧客は Fable 5.1 と Fable 5 を ZDR で使える。100社超の顧客、AWS、Google Cloud、Microsoft Azure と共同開発。人によるレビューは既定で顧客自身が行う（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
- 対応先: Claude Code、Claude Enterprise、Claude Platform、Amazon Bedrock、Claude Platform on AWS、Google の Agent Platform、Microsoft Foundry（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。
- 構成: 顧客所有のストレージ、Customer-Managed Encryption Keys、完全自動のレビューは、いずれも opt-in。モデルの挙動、API 価格、レート制限は変わらない（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。
- 自動監視は、攻撃的なサイバー・生物能力の開発の試みや、認証情報の盗難・漏えいの兆候を探す。フラグは顧客に直接送られ、Anthropic の人によるレビューは要らない（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。
- Anthropic は無償。顧客のクラウドの保存・読み書き・egress の費用は、クラウド事業者が顧客に請求する（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。
- 背景の方針: 複数セッション・アカウントにまたがる誤用を見つけるため、Fable 5 から 30日のデータ保持を導入した。企業データでの学習が目的ではないと、Anthropic は述べている（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）。
- Fable 5.2 の発表（2026-11-09）時点で、EFS は private beta（Bridgewater、Salesforce、Stripe など）。企業顧客は担当チームかフォームで申し込む。対象の顧客は EFS の実装前でも Fable 5.2 と Mythos 5.2 を ZDR で使え、それ以外は安全監視のため30日保持（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- **2026-11-23 にベータとして提供開始**（リリースノート）。対象は Claude Platform、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）。適格な組織が Claude の最も高性能なモデルを使う場合の ZDR で、Anthropic はプロンプトと応答を保持しない。暗号化コピー（Sealed Safety Data）は顧客自身のクラウドアカウントのバケットに送られる。Anthropic 管理のストレージを使う workspace は対象外。アクセスは Console の setup guide（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- 顧客所有ストレージの監視用に organization webhooks（ベータ）へ `external_storage.failed`（毎日のチェックに失敗）と `external_storage.recovered` を追加（11-23）。暗号化キーについては `external_key.failed`／`external_key.recovered`（11-16）（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- 提供段階の整理（2026-12-04）: 2026-09-01 に「この秋の後半」から段階展開と予告、11-09 に private beta、11-23 に beta、GA は未確認（上の各行の出典）。claude.com の enterprise guide（2026-11-23）は、EFS を関連ページとして挙げるが、要約には EFS の段階展開の記述が無い。同記事の「段階的な導入」は Claude Code の設定のパイロット（低リスクのリポジトリで2週間、設定を変えずに実行し、OpenTelemetry の tool content export（beta）で拒否や egress を見直す）で、EFS の段階とは別の話（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。

## 変更履歴

- 2026-12-04 — Lint: 提供段階（予告 → private beta → beta）を整理。enterprise guide（11-23）の段階的な導入は Claude Code 設定のパイロットで、EFS の段階とは別と確認（要約に EFS の段階の記述は無く、原文の再取得はしていない）（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）
- 2026-11-23 — EFS を Claude Platform、Claude Platform on AWS、Google Cloud（Anthropic managed）でベータ提供。webhook イベントを追加（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-12-04 — Fable 5.2 の発表で EFS が private beta と判明（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）
- 2026-11-07 — Fable 5.1 の発表記事（2026-09-15）を取り込み、関連の記述を追記（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）
- 2026-10-22 出典の表記を整理（Lint）: 「（同）」「（同上）」6 件を直前の出典のリンクに展開。内容の変更なし
- 2026-09-01 — EFS を発表（[[sources/anthropic-news/2026-09-01-enterprise-frontier-safeguards]]）

## 未解決・矛盾

- EFS の個々の機能が Claude Code でどう設定されるかは、記事に書かれていない。docs 側の記載は未確認。
- 発表（2026-09-01）から取得日までに展開が進んだかは不明。記事は「later this fall」としか述べていない（recheck: weekly）。
- ZDR と cloud-sessions: クラウドセッションは ZDR の組織では無効（[[concepts/cloud-sessions]]）。EFS 下での扱いは、取り込んだ出典に無い。
- 解決済み（2026-12-04、部分）: 「展開が進んだか不明」は、発表（2026-11-09）で private beta と分かった。広く使える状態（GA）になったかは未確認（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 部分的に解決（2026-12-04）: 提供段階。11-09 の発表記事は private beta、platform-docs は 11-23 に「beta」で提供開始と記載。同じ段階の言い換えか、公開範囲が広がったのかは不明（アクセスは setup guide 経由で、申込みの要否は未確認）。GA は未確認（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]、[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 未確認: 記事が挙げていた Amazon Bedrock、Microsoft Foundry、Claude Code、Claude Enterprise は、11-23 のリリースノートの対象に無い（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。

