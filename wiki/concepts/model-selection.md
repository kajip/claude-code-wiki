---
type: concept
title: モデル選択（Fable・Opus・Sonnet・Haiku の使い分け）
updated: 2026-12-04
sources:
  - sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/pricing/2026-12-04-pricing
---

# モデル選択（Fable・Opus・Sonnet・Haiku の使い分け）

## 概要

現行の一般提供モデルは Haiku 5.5、Sonnet 5.5、Opus 5.5、Fable 5.2 の4つで、Mythos 5.2 は検証プログラム経由（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。選び方の基本は「Opus 5.5 を medium で始め、作業に応じて上下する」。effort も同じ軸で、モデルを変える前の細かいつまみとして使う。

## 現状（as of 2026-12-04）

- 開始点は Opus 5.5（medium）。Claude Code の既定モデルでもあり、公式の Fable 5.2 発表記事も同じ位置づけ（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]、[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 下げる先: 範囲の明確な作業は Sonnet 5.5、分類・ルーティング・抽出など大量処理と、小さな subagent は Haiku 5.5。ただし仕様が明確でも、移行や性能最適化は Opus 5.5 以上が要ることがある（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。
- 上げる先: 最難関の技術案件、Opus 5.5 の high でも足りないとき、長い無人実行は Fable 5.2（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。
- 価格（100万トークンあたり、記事の list price）は pricing の最新版と一致: Haiku 5.5 $0.10／$0.50（100K 超は $0.50／$2.50）、Sonnet 5.5 $2／$10、Opus 5.5 $4／$20、Fable 5.2 $8／$40（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]、[[sources/pricing/2026-12-04-pricing]]）。
- effort が先: モデルを上げる前に effort を調整し、high を超えるなら上のモデルを低い effort で試す。不足時の順序は、自己検証の手段を与える、effort を1段上げる、次のモデルへ。結果を自動で検証できるなら、low で全件を回し失敗分だけ high で再実行するのが安い（Anthropic の測定）（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。→ [[concepts/effort]]
- 既定 effort（API）: Haiku 5.5 と Opus 5.5 は medium、Sonnet 5.5 と Fable 5.2 は high。Claude Code では Sonnet 5.5 と Fable 5.2 が medium（記事の表）。Fable 5.2 の「Claude アプリと Claude Code は Medium」と整合（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]、[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 混在: 切り替えは自然な区切りで行う（キャッシュはモデルごと。最初のターンは書き込み価格）。subagent は定義の `model: haiku` や `CLAUDE_CODE_SUBAGENT_MODEL` で小さいモデルに。コード編集と判断はメインモデルに残す。advisor tool（beta）は、記事が引くコストガイドでは executor 単独に明確には勝っていない（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。→ [[concepts/subagents]]、[[concepts/prompt-caching]]
- 移行時の互換性: Fable 5.2 の preserved thinking（全アカウント、履歴は append-only）、forced tool use の 400、computer use は `computer_toolset_20260801` のみ、Haiku 4.5 から 5.5 への API の変更。詳細は要約ページ（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。→ [[concepts/claude-fable-5-2]]
- fast mode は Opus 5.5 と Fable 5.2 にあり、Sonnet 5.5 と Haiku 5.5 には無い（記事の表。[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。→ [[concepts/fast-mode]]
- 自分の作業で測ることを勧める: 結果チェック付きのサンプル、2〜3の effort、`usage` からのコスト、スコア対支出の図（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。

## 変更履歴

- 2026-12-04 — Lint: 出典の無かった行に which-model 記事へのリンクを付けた
- 2026-12-04 — claude.dev の記事（2026-11-09）を取り込み、このページを新規作成（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）

## 未解決・矛盾

- 食い違いは見つかっていない。価格は pricing（2026-12-04）と一致。ただし既定 effort の API 値（Sonnet 5.5 と Fable 5.2 が high）は、platform-docs 側の要約での確認が未了。
- 記事は公開時点（2026-11-09）の内容。Opus 5.5 が Claude Code の既定である点は docs（Claude Code）側での確認が未了。
- 著者 Addy Osmani の所属は記事に明記が無い（claude.dev は Anthropic の開発者によるブログ）。
