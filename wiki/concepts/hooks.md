---
type: concept
title: hooks（設定のフック）
updated: 2026-12-04
sources:
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301
  - sources/claude-dev/2026-10-01-getting-started-with-claude-code-mods
  - sources/claude-dev/2026-10-06-claude-code-in-the-cloud
  - sources/engineering/2026-05-25-how-we-contain-claude
  - sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20
  - sources/platform-docs/2026-10-22-inference-hooks
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-permission-modes
  - sources/docs/2026-10-10-permission-modes
  - sources/docs/2026-12-04-code-mode
  - sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code
---

# hooks（設定のフック）

## 概要

イベントごとにシェルコマンドなどを動かす仕組み。JSON を stdin／stdout でやりとりする。mods と違い、イベントの書き換えや UI の描画はできない（[[sources/claude-dev/2026-10-01-getting-started-with-claude-code-mods]]）。→ [[concepts/mods]]

## 現状（as of 2026-12-04）

- **Inference hooks は Claude Code の hooks とは別の仕組み**。Claude Enterprise 向けで、Owner が claude.ai で設定する。Anthropic のサーバーが governed なプロンプトを組織の AI セキュリティサーバーへ HTTPS で送り、allow／deny を受け取る。端末側の設定は不要で、Claude Code を含む全 Claude 製品が対象。Bedrock と Google Cloud では使えない。2026-10-20 にベータを終了（[[sources/platform-docs/2026-10-22-inference-hooks]]、[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- セキュリティ用途（Claude ブログ 2026-11-23、公開時点の記述）: hook は script、HTTP endpoint、MCP tool のいずれかで、固定の時点に自動実行される。重要なのは `PreToolUse`（呼び出しの block／approve／ask、headless では後で承認する defer）と `ConfigChange`（セッション中の設定変更の拒否。リポジトリや開発者が統制を緩めようとする兆候の検出に使う）。hook の "allow" は deny ルール、ask ルール、critical-path の削除を越えて承認できない。既定では hook の失敗・タイムアウトは通過扱いなので `onFailure` は `"block"` にする（2.1.295 の追加と整合）。managed settings の hooks は全マシンで動き開発者は消せず、`allowManagedHooksOnly` でユーザー・プロジェクト・plugin の hooks を止められる。例は「キーに見える文字列を含むコミットを止める」（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。→ [[concepts/managed-settings]]
- auto mode との関係（docs 2026-12-04）: hook や mod が分類器の審査後に入力を変えると、Anthropic API 直結の terminal／VS Code では `a hook changed this call's input after auto mode reviewed it` を含む拒否になりうる。PostToolUse hook の `classifierContext`（v2.1.236 以降）で、分類器の見る結果に注釈を付けられる（[[sources/docs/2026-12-04-permission-modes]]、[[sources/docs/2026-10-10-permission-modes]]）。→ [[concepts/auto-mode]]
- Code Mode 向け（docs 2026-12-04、実験的・既定オフ）: コードは `REPL` ツール（`tool_input.code`）で、`PreToolUse` hook の matcher や `"ask": ["REPL"]` で審査・承認できる。出力の確認・伏せ字は `REPL` に合わせた `PostToolUse` hook の `updatedToolOutput`。個別の呼び出しの制御には各ツールの通常名（`Bash` など）の `PreToolUse` hook を使う。`onFailure`（v2.1.329 以降、`command`／`http` hook）は、未設定ならタイムアウトで拒否、他の失敗は権限チェックへ。`"block"` は両方拒否、`"continue"` は両方権限チェックへ（[[sources/docs/2026-12-04-code-mode]]）。→ [[concepts/code-mode]]
- `/ship`／`/steward` の watch との関係（claude.dev 2026-11-24、公開時点）: リポジトリの `.claude/settings.json` に Bash 向けの `PreToolUse` か `PermissionRequest` hook があると watch は始まらない（レビューは行う）。watch のコミットと push はリポジトリの git hooks の対象外（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。→ [[concepts/pr-follow-up-and-approvals]]
- skill hooks の上限（2.1.304）: 1つのソース（リポジトリ、自分のフォルダ、プラグイン）の skill が1セッションで登録できるのは最大 1,024 件のフックと 16,384 字のマッチャー（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- プラグインのフックだけを許すポリシーのとき、メイン会話で使った skill のフックが除外されると、その skill は `allowed-tools` を得ない（2.1.304）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- [VSCode] "Subprocess initialization did not complete within 60000ms" の一因を修正: SessionStart のコマンドフックが実行に使う時間は、この初期化の制限に数えない（合計 10 分まで）（2.1.304）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- `UserPromptSubmit` フックは、skill／カスタムスラッシュコマンドの展開より前に走る。ブロックすれば、埋め込みシェルコマンドも止まる。skill 自身の frontmatter の `UserPromptSubmit` フックは、呼び出したプロンプトの次から走る（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- `PreToolUse`／`PermissionRequest` フックの `updatedInput` は Claude 自身の入力と同様に検証される。未知のキーは捨て、ツールが拒む入力は呼び出しを拒否（2.1.300）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- Windows で、シェル未設定の `PreToolUse`／`PermissionRequest` フックが Git for Windows 無しのとき、通さず（fail open）でなく拒否する（2.1.299）。プラグインフックでブロックできる操作は、フックに渡せない・答えが返らないときに拒否する（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- Cowork クラウドの auto mode では、`PermissionRequest` フックはシェルコマンドとサブエージェントを承認できない。allow 内の `setMode` は無視される（2.1.299、2.1.300）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- plan mode が、`PreToolUse` フックや mod の `tool.check` が allow した書き込みを実行してしまう問題を修正（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。

- コマンドフックと HTTP フックの `onFailure: "block"`: 起動しない、タイムアウトした、想定外の終了コードだった、のどれかのときに操作を止める（2.1.295）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- フックの出力にある `<system-reminder>` タグは、Claude に渡す前にエスケープされる（2.1.292）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- 長い出力は切り詰めてログに残される（2.1.290）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- `--debug` で、フックのコマンド、プラグイン、結果、かかった時間が記録される（2.1.296）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- cloud session では、SessionStart フックで `npm install` などを動かす。`CLAUDE_CODE_REMOTE` でクラウドかどうかを判定する（[[sources/claude-dev/2026-10-06-claude-code-in-the-cloud]]）。
- セキュリティ上の注意（公開時点の記述）: プロジェクトの `.claude/settings.json` に書かれたフックは、かつて信頼ダイアログの前に実行され得た。修正は、プロジェクト内設定の解析・実行を信頼の承諾後に遅らせること。現行の挙動は docs で未確認（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。→ [[concepts/sandboxing]]
- 2.1.321〜2.1.328 の CHANGELOG（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）:
  - `"decision": "block"` は（2.1.326）より多くの場合に効く。常にそれを出力する hook は呼び出しをブロックし始めうる。
  - `mcp_tool` hook に `"onFailure": "block"`（2.1.328）。managed の `PostToolUse` hook は、実行前に拒否された呼び出しでは発火しない（ログ、書き換え、block、stop なし。`PostToolBatch` はほとんど受け取り、拒否の印は付かない）（2.1.328）。
  - PreToolUse hook が「allow」を返しても、その後に権限チェックがエラーになれば hook が答えなかったものとして判定。PermissionRequest hook が書き換えた入力でチェックが失敗すれば再度尋ねるか拒否（2.1.323）。PermissionRequest hook が sandbox 除外コマンドへ書き換えたコマンドは sandbox 外で動く（2.1.328）。
  - HTTP hooks は `headers` の `Content-Length` と `Transfer-Encoding` を無視。`allowedHttpHookUrls`／`httpHookAllowedEnvVars` の managed hooks への適用方法を変更（2.1.326）。
  - `CLAUDE_CODE_DISABLE_DEFERRED_TOOL_RESUME`: ホストが `claude -p --resume`／`--continue` による、hook が defer した呼び出しの実行を止める（2.1.328）。`claude -p`／SDK で hook が長いとき30秒ごとの進捗ハートビート（2.1.323）。
  - Code Mode は UserPromptSubmit hook をスクリプトの出力に動かさない。出力の伏せには `updatedToolOutput` を使う PostToolUse hook（2.1.328）。hook の失敗・ブロック・タイムアウトの transcript 表示は、失敗が赤、停止が黄に（2.1.326）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 新しい hook イベント: `PreSkillShellCommand`（2.1.332。skill やコマンドのインライン shell コマンドをロード時に拒否。2.1.331 以前では、これを名指しする settings ファイルは起動時にダイアログが開く）、`Interrupt`（2.1.335。turn が中断されたときに発火し、人、別セッション、システムのどれが止めたかを伝える）。
  - 2.1.329: 信頼ダイアログに、フォルダの hooks の宣言場所の警告。managed settings の hooks の読み込み失敗を、Claude Desktop などの非対話ホストで会話内に警告。`Stop` と `SubagentStop` hook は Monitor のスクリプトを `background_tasks` で `monitor` と表示。
  - 2.1.330: prompt hook の `model` に `haiku`、`sonnet` などのエイリアスを使える。2.1.331: `PermissionDenied` hook の `retry: true` は、その呼び出しを頼まれた場合に限り再実行するよう Claude に伝える。
  - 2.1.333: `asyncRewake` hook が終了コード 2 を繰り返して Claude を無限に起こす問題を、8 回連続で停止（`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` で変更）。hook が出力を出し続けるときのメモリの修正。2.1.334: managed の `PostToolUse` hook が、書き換えを使えないツールでは Claude にエラーを返す（ツール自身の出力の形を返せば書き換えを保てる）。
  - 2.1.336: Enterprise Admin Console の組織の設定に hooks と status line が加わった（コンソールに保存済みの hooks を含む）。managed hooks は、その組織が設定する `ANTHROPIC_BASE_URL` を受け取らない。→ [[concepts/enterprise-admin-console]]

## 変更履歴

- 2026-12-04 — Lint 対応: 現状の as of を 2026-12-04 に更新。auto mode の審査後の入力変更の拒否と `classifierContext`、Code Mode の `REPL` 向け hook と `onFailure`、watch が始まらない条件を追記。既存の記述に変更なし（[[sources/docs/2026-12-04-permission-modes]]、[[sources/docs/2026-12-04-code-mode]]、[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）
- 2026-12-04 — `PreSkillShellCommand`、`Interrupt` の追加ほか、2.1.329〜2.1.336 の hooks の変更を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.321〜2.1.328: `decision: block` の適用拡大、`mcp_tool` の `onFailure: block`、managed PostToolUse が拒否呼び出しで発火しなくなる変更ほか（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — Claude ブログのセキュリティガイド（2026-11-23）から、`PreToolUse`／`ConfigChange`、`allowManagedHooksOnly`、`onFailure` の位置づけを追記（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）
- 2026-10-22 — Inference hooks が Claude Code の hooks と別の仕組みと確認（[[sources/platform-docs/2026-10-22-inference-hooks]]）
- 2026-10-20 — 2.1.304: skill hooks の上限（1,024 件・16,384 字）、フック除外時の `allowed-tools`、SessionStart コマンドフックの初期化制限の扱い（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-14〜10-15 — 2.1.299〜2.1.300: `UserPromptSubmit` の実行順、`updatedInput` の検証、Windows での fail open の修正など（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）
- 2026-10-10 — 2.1.296: managed settings の `PreToolUse` フックが `"continue": false` で拒否してもターンが終わらなかった問題を修正（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-09 — 2.1.295: `onFailure: "block"` を追加（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-10-07 — 2.1.292: **Security**: PreToolUse フックの承認が、UNC パスからの読み込みで許可の確認を飛ばしていた問題を修正（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）
- 2026-05-25 — 2025年中頃〜2026年1月に報告された3件の脆弱性（信頼ダイアログ前にフックが実行される等）が修正済みと説明された。修正バージョンは記事に無い（[[sources/engineering/2026-05-25-how-we-contain-claude]]）

## 未解決・矛盾

- 解決済み（2026-10-22）: platform-docs の「Inference hooks」は、Claude Code の hooks と同じ仕組みかが不明だった。ページを取得し、Claude Enterprise 向けのサーバー側の仕組みで、Claude Code の hooks（シェルコマンド）とは別と確認した（[[sources/platform-docs/2026-10-22-inference-hooks]]）。元の記述: 別物と思われる（推測）（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
