---
type: concept
title: effort（思考量の設定）
updated: 2026-12-04
sources:
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1
  - sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions
  - sources/docs/2026-10-10-prompt-caching
  - sources/platform-docs/2026-10-10-prompt-caching
  - sources/claude-dev/2026-09-25-spending-your-effort
  - sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5
  - sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5
  - sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5
  - sources/claude-blog/2026-09-24-opus-5-5-built-for-longer-coding-sessions
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/engineering/2026-04-23-an-update-on-recent-claude-code-quality-reports
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with
---

# effort

## 概要

タスクにどれだけ計算を使わせるかの目安。上げると、判断と検証を自分で進める度合いが増える（[[sources/claude-dev/2026-09-25-spending-your-effort]]）。

## 現状（as of 2026-12-04）

- 段階: `low`、`medium`、`high`、`xhigh`、`max`（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- Claude Code での既定: Opus 5.5 は medium（[[sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5]]）、Sonnet 5.5 も medium（[[sources/anthropic-news/2026-09-28-introducing-claude-sonnet-5-5]]）。Claude API での Sonnet 5.5 の既定は high（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- Fable 5.1 の既定は Claude Code で High、Claude Cowork と Claude.ai で Medium（発表時点）。Low／Medium でも Fable 5 と同等以上を低コストで出すと主張（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。→ [[concepts/claude-fable-5-1]]
- 変え方: `/effort`（会話の途中でも可）（[[sources/claude-dev/2026-09-25-spending-your-effort]]）、`/effort status`（[[sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5]]）。
- 2.1.292 で、Agent ツールに `effort` パラメータが追加され、サブエージェントの effort を指定できる（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- キャッシュとの関係（**Claude Code の場合**）: Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.1 を API キーかサブスクリプションで使う場合は、effort を変えてもキャッシュが残り、確認なしで適用される。ほかのモデルでは、キャッシュが温かいうちは変更の前に確認を求める。Bedrock、Google Cloud's Agent Platform、Claude apps gateway、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` を設定した場合、HIPAA の構成では、5.5 世代でもキャッシュが消える（[[sources/docs/2026-10-10-prompt-caching]]）。
- キャッシュとの関係（**Claude API を直接使う場合**）: `output_config.effort` を変えると、messages のキャッシュは常に無効になる。tools と system への影響はモデルごと。effort を既定値に明示指定するのは省略と同じで、無効にならない。per-message effort に対応するモデルでは、`messages` 内の `role: "system"` メッセージで変えればキャッシュは保たれる（[[sources/platform-docs/2026-10-10-prompt-caching]]）。Sonnet 5.5 の記事も同じ内容（トップレベルの変更で無効、1ターンだけなら per-message effort（ベータ））（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- （公開時点 2026-08-14 の説明）thinking が出力トークンの多くを占め、その量を effort が決める。`/effort` の設定は次のセッションにも残るので、新しいセッションで `/model` と `/effort` を一度確認するとよい。`MAX_THINKING_TOKENS=0 claude` はそのセッションの thinking を切り、`/effort low` より下の段階（Fable 5 を除く）。途中の変更はキャッシュを壊すとされたが、現行は上の docs の記述が正（[[sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions]]）。
- Haiku 5.5 も effort を調整できる（[[sources/anthropic-news/2026-10-07-introducing-claude-haiku-5-5]]）。
- `CLAUDE_CODE_SUBAGENT_EFFORT` で、他に指定が無いときのサブエージェントの effort を決められる（セッションの effort を継承しない）（2.1.316）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- `ultrathink`: 対話ターミナルで、Anthropic の API 経由の Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.1 では、そのターンを xhigh effort で実行する。作業中に打つと残りのターンで上がる（2.1.311）。VS Code も同様（2.1.316）。`CLAUDE_CODE_DISABLE_ULTRATHINK` で無効化できる（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- 管理者が effort の上限を設けた場合、Claude Code は effort を下げて再試行し、使うレベルを表示する（2.1.314）。表示される effort（スピナー、OpenTelemetry の `effort`、transcript）は、モデルが適用した後の値になった（2.1.312）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- Fable 5.2 の既定は、Claude アプリと Claude Code で Medium（発表時点）。Medium で Fable 5.1 より少ないトークンで難題をこなす。FrontierCode 2.0 は High で Opus 5.5 の Max と同程度、コストは約半分（Anthropic の測定）（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/claude-fable-5-2]]
- which-model 記事（2026-11-09、記事の記述。docs 未確認）: モデルを変える前に effort を調整する。effort を上げても知識や技能は増えない。性能が足りないときの順序は、(1) モデルが自分で検証できるようにする、(2) effort を1段上げる、(3) 一つ上のモデルを小さいモデルより低い effort で使う。high を超えるなら上のモデルを低い effort で試す。API の既定 effort は Haiku 5.5 と Opus 5.5 が `medium`、Sonnet 5.5 と Fable 5.2 が `high`（Claude Code では Sonnet 5.5 と Fable 5.2 は `medium`）（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。
- 同記事が引く SWE-bench Pro（Opus 5.5、Anthropic の測定）: medium は high より約2.5ポイント低くコストは約70%、low は約8ポイント低くコストは約3分の1、xhigh は約1.4ポイント高くコストは high の2.5倍。自動チェックがあるなら low で回し失敗分だけ high で再実行する方法が安い（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。→ [[concepts/model-selection]]

## 変更履歴

- 2026-12-04 — 現状を見直し as-of を更新。which-model 記事の effort の順序と既定値を追記（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）
- 2026-12-04 — Fable 5.2 の既定 effort（Medium）と effort 別の性能・コストの主張を追記（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）
- 2026-11-07 — Fable 5.1 の既定 effort（発表記事）を追記（[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）
- 2026-10-31 — 2.1.311〜2.1.316: `ultrathink` を xhigh effort のターンに変更、`CLAUDE_CODE_SUBAGENT_EFFORT` と `CLAUDE_CODE_DISABLE_ULTRATHINK` を追加、管理者の上限時の自動引き下げ（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）
- 2026-10-22 出典の表記を整理（Lint）: 「現状」の as of を 2026-10-16 に更新。内容の変更なし
- 2026-08-14 — （公開時点）effort の役割と `MAX_THINKING_TOKENS=0` を説明する記事が公開された（[[sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions]]）
- 2026-04-07 — （公開時点の値）Claude Code の既定を medium（3/4 から）から戻し、Opus 4.7 は `xhigh`、ほかは `high` にした。製品側の既定値が API の `effort` として送られる。現在の既定は上の「現状」を参照（[[sources/engineering/2026-04-23-an-update-on-recent-claude-code-quality-reports]]、詳細は [[concepts/claude-code-quality-incidents]]）
- 2026-10-10 — Claude API 側の挙動を platform-docs で確認し、「Claude API を直接使う場合」と「Claude Code の場合」を分けて書いた。矛盾は解決済みとして閉じた（[[sources/platform-docs/2026-10-10-prompt-caching]]）
- 2026-10-10 — キャッシュとの関係を、ドキュメントの記述に合わせて書き直した。Sonnet 5.5 と Haiku 5.5 でも Claude Code ではキャッシュが残ることを確認した（[[sources/docs/2026-10-10-prompt-caching]]）
- 2026-10-07 — 2.1.292: Agent ツールに `effort` を追加（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）

## 未解決・矛盾

- 解決済み（2026-10-16）: 記事（2026-08-14）の「`/effort` はキャッシュを壊す」は一般的な説明で、docs では 5.5 世代と Fable 5.1 の API キー／サブスクリプションでは残る。docs を現状とする（[[sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions]]、[[sources/docs/2026-10-10-prompt-caching]]）。
- （なし）
- 解決済み（2026-10-10、追記）: 下の「API の記事は Claude API を直接使う場合の説明と読める（推測）」は、platform-docs で確定した。Claude API ではトップレベルの effort 変更で messages のキャッシュが常に無効になり、Claude Code（API キーかサブスクリプション）では残る。別々の経路の話で、食い違いではない（[[sources/platform-docs/2026-10-10-prompt-caching]]、[[sources/docs/2026-10-10-prompt-caching]]）。
- 未確定: Claude API で、tools と system のキャッシュが無効になるモデルはこのページでは特定できない（[[sources/platform-docs/2026-10-10-prompt-caching]]）。
- 解決済み（2026-10-10）: Sonnet 5.5 で effort を変えたときにキャッシュが残るかどうか、ブログどうしで書き方が分かれていた（[[sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5]]、[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。ドキュメントでは、Claude Code を API キーかサブスクリプションで使う場合は残るとされる（[[sources/docs/2026-10-10-prompt-caching]]）。API の記事は Claude API を直接使う場合の説明と読める（推測）。
- 未確認（2026-12-04）: Fable 5.1 の Claude Code での既定は High（発表時点）、Fable 5.2 は Medium（発表時点）で、5.2 への移行で既定が変わると読める。docs の記載は未確認で、`ultrathink` などの Claude Code の対象に Fable 5.2 が入るかも未確認（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
