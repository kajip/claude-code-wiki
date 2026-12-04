---
type: concept
title: PR のフォローアップと承認（Claude Ship、/ship、/steward、PR Steward、Claude Approvals）
updated: 2026-12-04
sources:
  - sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code
---

# PR のフォローアップと承認（Claude Ship）

## 概要

PR を開いた後の作業（CI 失敗、レビューコメント、コンフリクト）と、マージの可否の判断をエージェントに任せる仕組み。記事は「Claude Ship」を、Code Review（GA）、PR Steward（beta）、Claude Approvals（beta）の3エージェントと説明する（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。Code Review 単体は [[concepts/code-review]] を参照。

## 現状（as of 2026-12-04）

**情報源は claude.dev の記事1本のみ（公開 2026-11-24）。docs と gh-changelog の要約には、下記の機能の記載がまだ無い。製品としての仕様は未確認。**

- 手元のコマンド: `/code-review`（レビュー）、`/ship`（コミット、PR 作成、レビュー、最大7日間の watch）、`/steward`（watch のみ）。いずれも自分のセッション・自分の権限・自分の利用枠で動く。管理者が何も有効にしていなくても使える（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- チーム向けのサービス: PR Steward は管理者の有効化後に `claude[bot]` として Anthropic のクラウドで動く（beta。Manual モードでは `@claude steward` で起動、`@claude stop` で停止）。承認もマージもしない設計。Claude Approvals は既定ブランチの `.claude/approvals.yml` のポリシーに従い、observe モードで判定を記録する（beta）（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- watch の制限: 自分が開いた PR のみ、bypass-permissions では動かない、Windows では始まらない、Bash 向けの PreToolUse／PermissionRequest hook があると始まらない、小さな変更のみで同じ問題への push は最大3回。PR のマージはしない。信頼できるリポジトリのみで使う（基底ブランチに変更を入れられる人が、自分のマシンでコマンドを走らせられる）（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- ルールの置き場所: CLAUDE.md（規約）、REVIEW.md（レビュー専用）、`.claude/skills/verify/SKILL.md`（起動と確認）、`.claude/skills/steward/SKILL.md`（PR の面倒の見方。ローカル watch は作業ディレクトリ、PR Steward は既定ブランチから読む）。2 件以上の PR で繰り返したものだけをルール化し、人が承認する（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- 承認ポリシーの導入: 既定ブランチを保護、observe モードで開始、1〜2 週間観察して enforce へ。Claude の承認は GitHub 上で本物の承認に数えられる。Code Review を名指しするポリシーは、Code Review をオフにしたリポジトリでも課金を生みうる（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- 費用: watch はモデルのターンを消費し、プランの枠か API 課金に計上される。`/code-review ultra` はクラウドで動き、別課金の可能性がある。金額は記事に無い（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。

## 変更履歴

- 2026-11-24 — claude.dev が Claude Ship の使い方の記事を公開。取り込みは 2026-12-04（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）

## 未解決・矛盾

- `/ship`、`/steward`、PR Steward、Claude Approvals の公式な仕様（docs）、提供プラン、料金、GA の時期は未確認。「Claude Ship launch」の発表記事も未取得。
- PR Steward と Claude Approvals の beta の段階と範囲は記事の記述のみ。変わりやすいので再確認が要る。
- 記事は「ローカル `/code-review` は REVIEW.md を読まない」と書くが、gh-changelog は 2.1.333 以降のローカルレビューが REVIEW.md に従うと記す。記事公開後に変わったと読める（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- 既存の「Code Review は PR を承認もブロックもしない」（[[concepts/code-review]]）と、Claude Approvals が承認できる点は別の機能として併存する（推測。docs 未確認）。
