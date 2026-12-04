---
type: concept
title: MCP（Model Context Protocol）
updated: 2026-12-04
sources:
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301
  - sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5
  - sources/gh-changelog/2026-10-18-v2-1-302
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/docs/2026-10-22-managed-mcp
  - sources/anthropic-news/2026-10-22-donating-agent-skills-to-the-agentic-ai-foundation
  - sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-code-mode
  - sources/docs/2026-12-04-managed-settings
  - sources/docs/2026-12-04-server-managed-settings
---

# MCP（Model Context Protocol）

## 概要

Claude Code が外部のツールやデータにつなぐためのプロトコル。この期間に、プロトコル 2026-07-28 を既定でネゴシエーションするよう順次切り替わった（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。

## 現状（as of 2026-12-04）

- **allow ルールの変更（非互換の可能性、2.1.299）**: MCP の allow ルールは、名前を指したサーバーだけに効く。`mcp__a` は `a__b` や `a_` というサーバーを許可しなくなった。サーバーの正規化後の名前全体で `mcp__<server>__*` と書く。agent の `tools:` リストも同様で、`__` を含む名前のサーバーは `mcp__<whole name>__*` と書く。従来 `mcp__a` で複数のサーバーを一括許可していた設定は、許可されなくなる可能性がある（推測: 影響は名前に `__` や末尾の `_` を含むサーバーがある場合）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- deny／ask ルール（`mcp__<server>`）が、正規化後の名前に `__` を含むサーバーに効かなかった問題を 2.1.299 で修正。名前が `constructor`／`prototype` のサーバーが接続されない問題と、`constructor`／`toString` のツールが auto／bypass で確認を求める問題も修正（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- プロトコル既定: cloud session と Remote Control のコネクタは、フラグを取得しない環境でも 2026-07-28 を既定でネゴシエーションする。`MCP_PROTOCOL_NEGOTIATION=legacy` で無効（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- `api.anthropic.com` の第一者 MCP サーバーのツール説明とサーバー指示は、4,096 字で切られず全文が Claude に届く（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- claude.ai のコネクタプロキシ、Anthropic ホストの MCP サーバー、クラウド／self-hosted runner の MCP プロキシへのリクエストは、HTTP リダイレクトに従わない（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- ポリシーで拒否されるサーバーは、起動・接続する前に blocked と報告される（`claude mcp list`／`get`、サブエージェント、headless／SDK に追加したサーバー）（2.1.299）。入力スキーマを API が拒否した MCP ツールは、以後その会話ではパラメータ無しで送られる（2.1.300）。compaction 後に接続したサーバーのツールと指示は、次のツール呼び出しを待たずに Claude に伝わる（2.1.300）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- 以下は 2026-10-10 時点の記述（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）:
- ローカル（stdio）のサーバーは、すべての環境でプロトコル 2026-07-28 を既定でネゴシエーションする（2.1.292）。claude.ai のコネクタも同じ（2.1.295）。`MCP_PROTOCOL_NEGOTIATION=legacy` で元に戻せる（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 最初に送るツール説明とサーバー指示の上限は 4,096 字（2.1.296）。tool search 経由で読み込む説明は 16,384 字（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- WebSocket（`ws`）のサーバーで 16 MiB を超えるメッセージを受け取ると、接続を閉じる（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- キャッシュを保つため、MCP をセッションの途中からつながないこと、使わないサーバーは切ることが推奨されている（[[sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5]]）。
- 2.1.302（2026-10-17）: プロトコル 2026-07-28 をネゴシエーションするが `resultType`、`ttlMs`、`cacheScope` を返さないサーバーで、ツールが表示されない／全呼び出しが失敗する問題を修正（[[sources/gh-changelog/2026-10-18-v2-1-302]]）。
- **managed サーバーと `allowedMcpServers`（docs の規則）**: `allowedMcpServers` は `managed-mcp.json` のサーバーには原則かからない。例外は、command、args、`env`、url、headers のどれかで `${VAR}` 展開を使うサーバーで、これは allowlist で検査される（2.1.259 以降）。検査されないのは `${VAR}` を使わない managed サーバーだけ。`deniedMcpServers` は managed サーバーにも効き、何にも上書きされない（[[sources/docs/2026-10-22-managed-mcp]]）。2.1.305 の CHANGELOG はこれと食い違う記述があり、未解決（下の「未解決・矛盾」）。
- cloud session や SDK の `setMcpServers` で渡した MCP サーバーが、後から自分の設定の同名サーバーに置き換えられる問題を修正（2.1.305）。MCP の同意ダイアログは、プロンプト向けの Enter を Accept と取りにくくした（2.1.305）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- cloud session の最初のターンは、claude.ai から同期したプラグインのローカル（stdio）MCP サーバーを待たない。サーバーが `alwaysLoad: true` を指定する場合を除く（2.1.304）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- カスタム `ANTHROPIC_BASE_URL` 配下では tool search が既定でオンになった（2.1.304）。ゲートウェイが拒否する環境で全リクエストが失敗する回帰が出て、tool search 抜きで再試行するよう 2.1.305 で修正した（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- 組織・標準化: MCP は Agentic AI Foundation（AAIF）に寄贈済み。AAIF は Anthropic が Block と OpenAI と共に前年に共同設立した団体（記事の記述。設立の年月は記事に無い）（[[sources/anthropic-news/2026-10-22-donating-agent-skills-to-the-agentic-ai-foundation]]）。同じ AAIF に 2026-10-22 に Agent Skills の標準も寄贈された（[[concepts/skills]]）。寄贈の時期や管理体制の詳細は、この記事には書かれていない。
- MCP tasks のターミナル対応（2.1.319）: MCP サーバーがタスクとして実行するツール呼び出しは即バックグラウンドに移り、完了時に結果が Claude に伝えられる。feature-flag 取得なしでも動き、無効化は `CLAUDE_CODE_DISABLE_MCP_TASKS=1`、バックグラウンド化だけ止めるのは `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- `deniedMcpServers` の URL エントリは、upstream URL が一致する Anthropic 提供サーバーと、cloud sessions・self-hosted runner のコネクタもブロックする。それ以外のコネクタは名前で deny する（2.1.318）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- セキュリティ上の位置づけ（Claude ブログ 2026-11-23、公開時点の記述）: MCP サーバー、plugins、skills、subagent 定義、リポジトリの CLAUDE.md は依存と同じ審査が要る。読み込まれた時点で説明と指示がコンテキストに入るため、呼ばれるまで待つライブラリと違う。対策は marketplace allowlisting と、サーバーの allowlist（baseline は `allowedMcpServers`、locked は `allowManagedMcpServersOnly`）。MCP ツールの応答は prompt injection の経路の1つとして挙げられている。デスクトップアプリが配るコネクタはこの一覧を通らず、組織のコネクタ設定で制限する（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。→ [[concepts/managed-settings]]
- 古いハンドシェイクの MCP サーバーが接続できない問題、stdio サーバーが空の `AWS_BEARER_TOKEN_BEDROCK` を受け取る問題、`claude mcp add`／`remove` のロック問題などの修正（2.1.317〜2.1.319）（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）。
- 2.1.321〜2.1.328 の CHANGELOG（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）:
  - セキュリティ: MCP の OAuth リクエストで、サーバーがリダイレクトしたとき refresh token などが別ホストへ送られる問題を修正（2.1.321）。MCP サーバーのサインインを完了するツールは、bypass と auto でも確認を求める（2.1.323）。
  - 設定: `claude mcp add-json <name> -` で stdin から JSON を読める（2.1.327）。`claude mcp add --scope project` は、`.mcp.json` がトップレベルにサーバーを列挙し `mcpServers` キーが無いとき上書きせず停止し、以前の他キー削除は修正（2.1.327）。プロジェクト（`.mcp.json`）のサーバー承認は名前の完全一致で照合（2.1.323）。`deniedMcpServers` の `claude.ai <name>` 形式は cloud と self-hosted runner でも適用（2.1.328）。
  - hooks／tasks: `mcp_tool` hook の `"onFailure": "block"`（2.1.328）。背景 MCP タスクの質問で Esc は「あとで答える」になり、質問は `/tasks` に残る（2.1.325）。
  - スキーマ: `anyOf`／`oneOf`／`allOf` で始まる input schema のツールがサードパーティやテレメトリ・feature flag オフで消える問題、不正な schema のツールがリクエストを失敗させる問題を修正し、後者は除外して Claude に理由を伝える（2.1.328）。`/mcp` は schema のために除外されたツール数と理由を表示（2.1.323）。ルート `anyOf`／`oneOf` の引数の型変換（2.1.326）。
  - 接続: リモート MCP サーバーが長い障害後に切断されたままになる問題は、ホスト名で到達する https のサーバーを約1日バックグラウンドで再試行する形で修正（2.1.327）。MCP SDK は `MCP_SDK_GENERATION=v1` でも v2 クライアントの互換モードで動く（v1 クライアントは削除）（2.1.323）。cloud sessions の MCP ツール説明の上限が 4,096 から 16,384 文字（2.1.325）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - **MCP サーバーのスキル（beta、2.1.332）**: `/` メニューに `server:skill` として表示。→ [[concepts/skills]]
  - 2.1.335: `claude mcp add --web`（リモート MCP サーバーを claude.ai コネクタとして追加。有料プラン）。`/mcp enable`／`/mcp disable` は名前なしで MCP 画面を開く（`all` で全サーバー）。Enterprise Admin Console で管理される組織は、"Allow local MCP servers" がオフなら、管理者の allowlist が名指ししない限りローカル MCP サーバーを止める。5 分の OAuth アクセストークンを持つサーバーで毎リクエスト更新していた問題を修正（短命トークンは寿命の半分使う）。→ [[concepts/enterprise-admin-console]]
  - 2.1.330: `deniedMcpServers` の name エントリは、指名した claude.ai コネクタだけを隠す（同じ URL の他は隠さない。すべて止めるなら正確な URL を deny）。
  - 2.1.329: `/mcp` のサーバーページに "Server message" 行（リモート HTTP MCP サーバーが接続を拒否したときの JSON-RPC エラーメッセージ）。
  - 2.1.336: managed MCP servers は、Enterprise Admin Console の組織が設定する `ANTHROPIC_BASE_URL` を受け取らない。HTTP MCP サーバーのツールが最大 25 秒遅れて出る問題（変更通知ストリームが確認応答されない場合）を修正。2.1.334 と 2.1.333 でも、HTTP MCP の hang、CPU、メモリの修正が複数ある。
- Code Mode 下の MCP 呼び出し: sandbox の設定はコードが実行するシェルコマンドに適用され、JavaScript 自体と file／web／MCP の呼び出しは sandbox の外で動く（[[sources/docs/2026-12-04-code-mode]]）。→ [[concepts/code-mode]]、[[concepts/sandboxing]]
- 管理設定の読まれ方（docs、2026-12-04 取得）: `disableDirectMcpSkills`（v2.1.331 以降）と `allowManagedMcpServersOnly` は、既定の `"first-wins"` でも全 admin source から読まれる。`deniedMcpServers`、`allowAllClaudeAiMcps`、`disableClaudeAiConnectors` も同様。`managed-mcp.json` は server-managed では配れず、`managedMcpServers`（v2.1.259 以降、`http`／`sse` のみ）などを使う（[[sources/docs/2026-12-04-managed-settings]]、[[sources/docs/2026-12-04-server-managed-settings]]）。→ [[concepts/managed-settings]]

## 変更履歴

- 2026-12-04 — Lint 修正: as-of を更新し、Code Mode 下の MCP 呼び出しは sandbox の外、`disableDirectMcpSkills`／`allowManagedMcpServersOnly` は既定でも全 admin source から読まれる点を追記（[[sources/docs/2026-12-04-code-mode]]、[[sources/docs/2026-12-04-managed-settings]]）
- 2026-12-04 — MCP サーバーのスキル（beta）、`claude mcp add --web`、`deniedMcpServers` の変更ほかを追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.321〜2.1.328: OAuth 秘密のリダイレクト漏洩の修正、`add-json -`、`onFailure: block`、MCP SDK の v1 クライアント削除ほか（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — Claude ブログのセキュリティガイド（2026-11-23）から、MCP を依存として審査する考え方と allowlist の baseline／locked の設定名を追記（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）
- 2026-11-06 — 2.1.317〜2.1.319: MCP tasks をターミナルで対応、`deniedMcpServers` の URL 照合拡大（[[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]）
- 2026-11-02 — AAIF への寄贈済みという記述を追記（[[sources/anthropic-news/2026-10-22-donating-agent-skills-to-the-agentic-ai-foundation]]）
- 2026-10-22 出典の表記を整理（Lint）: 出典の無かった 1 行に出典を付与。内容の変更なし
- 2026-10-22 — docs の managed-mcp ページを取り込み、`${VAR}` を使う managed サーバーは allowlist で検査される、という docs の規則を `## 現状` に採用。2.1.305 の CHANGELOG の記述は未解決に移した（[[sources/docs/2026-10-22-managed-mcp]]）
- 2026-10-21 — 2.1.305: CHANGELOG によると `allowedMcpServers` が `managed-mcp.json` の stdio サーバー（`${VAR}` を `env` のみに使うもの）を絞り込まなくなった（docs と食い違い、未解決。allowlist 漏れが読み込まれうる）。`setMcpServers` のサーバーが置き換えられる問題を修正。2.1.304: stdio サーバーを待たない cloud session の最初のターン、tool search の既定オン（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-17 — 2.1.302: 2026-07-28 で `resultType`／`ttlMs`／`cacheScope` を省くサーバーの問題を修正（[[sources/gh-changelog/2026-10-18-v2-1-302]]）
- 2026-10-14 — 2.1.299: allow ルールを名前指定のサーバーだけに限定（非互換の可能性）。agent の `tools:` も同様。cloud／Remote Control のコネクタの 2026-07-28 既定をフラグ未取得の環境にも拡大。第一者サーバーの説明の 4,096 字切り詰めを廃止（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）
- 2026-10-10 — 2.1.296: 最初に送るツール説明の上限を 2,048 字から 4,096 字に変更（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-09 — 2.1.295: claude.ai のコネクタも 2026-07-28 を既定に。tool search 経由の説明の上限を 2,048 字から 16,384 字に変更（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-07 — 2.1.292: stdio のサーバーで 2026-07-28 を既定に（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）

## 未解決・矛盾

- **`allowedMcpServers` と `${VAR}`（セキュリティに関わる。2.1.305）**: CHANGELOG は「`managed-mcp.json` の stdio サーバーで `${VAR}` を `env` にだけ使うものは `allowedMcpServers` が絞り込まなくなった。allowlist に載せていなかったサーバーがアップグレードで読み込まれる。止めるには `deniedMcpServers`」と書く（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。一方 docs（2026-10-22 取得）は、`${VAR}` を command、args、`env`、url、headers のどれかで使う managed サーバーは allowlist で検査される、検査されないのは `${VAR}` を使わないものだけと書き、2.1.305 の変更に触れていない（[[sources/docs/2026-10-22-managed-mcp]]）。`env` だけに `${VAR}` を使うサーバーがどちらの扱いか不明。CHANGELOG が正しければ、allowlist 漏れのサーバーが通知なしで読み込まれる（推測: docs が未更新の可能性）。運用上は、止めたいサーバーに `deniedMcpServers` を入れておくのが確実（docs と CHANGELOG の両方が denylist は効くとしている）。
