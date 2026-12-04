---
type: source
source_id: docs
title: Auto mode classifier request charges
url: https://code.claude.com/docs/en/auto-mode-classifier-billing.md
published: unknown
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: 6dddedb1e4300067620afba330e652d9066c471fe2803828d433190faffd10b0
archive_url:
---

# Auto mode classifier request charges

## 要点

- auto mode の分類器は、シェルコマンドやネットワークリクエストなどの実行前に確認する。サーバー側審査がオンの場所では、サーバーがセッション自身のモデルリクエストの一部として審査し、課金はされない。
- 通知「this session isn't eligible」は、サーバー審査がセッションに届かず、Claude Code が自前の分類器リクエストを送っていることを示す。そのリクエストは、利用者のアカウントでトークン使用量に数えられる。
- Pro、Max、Ultra、Team プランでは通知は出ない。出る場合の主因は LLM gateway／proxy。もう1つは、プラットフォーム・リージョン・認証情報にサーバー審査がまだ届いていないこと。
- 通知は最初の審査対象アクションを保留し、Enter で自前分類器のまま続行（課金は従来どおり）、Esc／Ctrl+C でそのアクションを実行せずターンを止める。非対話モードでは待たずに auto mode のまま続く。
- 対処は、gateway 側でヘッダとフィールドを素通しにするか、`CLAUDE_CODE_AUTO_MODE_SERVER=0` で最初から自前分類器に固定する（この変数は一時的で、将来削除されうる）。

## 具体的な値

- 通知の文言: `We're changing auto mode to no longer charge for classifier requests in Claude Code. However, this session isn't eligible.`
- 通知への応答: Enter は続行。gateway 名が出た通知なら、その認識が同一マシンで 24 時間保たれる。名前が無い通知は、次にフォールバックしたセッションで再表示。Esc／Ctrl+C は取り消しで何も記憶されず、次の審査対象アクションの前に再表示。
- 非対話: `-p` では通知の文言が stderr に出る。`stream-json` では `system` の warning メッセージ（Agent SDK のメッセージストリームで読める）。
- gateway の要件（リクエスト）: `anthropic-beta` ヘッダと body の `safeguards` フィールドを対で変更せず転送。Amazon Bedrock InvokeModel 形式ではヘッダの代わりに body の `anthropic_beta`。
- gateway の要件（レスポンス）: フィールドを落とさず、tool-use ID を書き換えず、`safeguard_results` フィールドを保持。
- `CLAUDE_CODE_AUTO_MODE_SERVER=0`: シェルか settings の `env` キーで、セッション開始前に設定。以後、分類器リクエストは常に Claude Code 自前で、同じ課金。通知は出ない。Anthropic API 直結では v2.1.281 以降が必要。
- `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` は、`CLAUDE_CODE_AUTO_MODE_SERVER` 未設定ならサーバー審査もオフにする（例外は llm-gateway-protocol の「Disable pre-release capabilities」）。
- 確認: `/status` の **Auto mode server** 行が、サーバー審査が判定中なら `Enabled`、フォールバック後は `Disabled`。
- gateway が応答を切り詰めたり読めない形に書き換えたりした場合は、通知ではなく「verdict なしの拒否」になる（permission-modes と errors ページに案内）。

## 関連ページ

- [[concepts/auto-mode]]
- [[sources/docs/2026-12-04-permission-modes]]
- [[sources/docs/2026-11-07-errors-auto-mode]]
- [[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]
- [[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]
- [[sources/claude-blog/2026-08-07-auto-mode-default-in-claude-code]]

## 取り込みメモ

- 記事ページ本体を curl で取得（HTTP 200、7423 バイト）。ページ内に指示文は無かった。`published` はページに日付が無いため unknown。
- 課金の対象は「あなたのアカウント」とだけ書かれ、API 従量課金かサブスクリプションの利用枠かなど、課金の仕組みは書かれていない。Enterprise／Console API key で通知が出るかは明記が無い（「Pro、Max、Ultra、Team では出ない」とのみ）。
- 無料になる条件は、プランではなく「サーバー側審査がオンの場所か」で書かれている。どのセッションが審査を受けるかの詳細は permission-modes の Server-side classifier review に委ねられている。
- 通知文の「We're changing ... no longer charge」は、課金停止が進行中の変更であることを示唆する（推測）。
