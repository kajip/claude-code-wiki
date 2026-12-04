---
type: concept
title: Code Mode（Claude が JavaScript を書いてツールを呼ぶ実験的モード）
updated: 2026-12-04
sources:
  - sources/docs/2026-12-04-code-mode
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
---

# Code Mode（Claude が JavaScript を書いてツールを呼ぶ実験的モード）

## 概要

2.1.323 で追加された、実験的でオプトインのモード。Claude が JavaScript を書いてツールを呼ぶ。有効化と、組織向けのオフ化の方法は `https://code.claude.com/docs/en/code-mode` にあると CHANGELOG は案内する（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。docs のページ（取得済み）によれば、デフォルトオフで、どのリリースでも変更・削除されうる（[[sources/docs/2026-12-04-code-mode]]）。

## 現状（as of 2026-12-04）

- 段階: 実験的、オプトイン（2.1.323）。docs は「experimental and off by default」「変更・削除されうる」とし、フィードバックは `/feedback`（[[sources/docs/2026-12-04-code-mode]]）。仕様と提供範囲は docs を正とする（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 有効化（docs）: 環境変数 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` をシェルかユーザー設定の `env` に置く。初回に確認ダイアログ。プロジェクトの settings では無視される。サブエージェントは `tools` に `REPL` を足す（[[sources/docs/2026-12-04-code-mode]]）。
- 要件（docs）: v2.1.323 以降（クラウドプロバイダは v2.1.331 以降）、native build、端末の対話的セッションのみ。対象は Claude サブスクリプション、Console、Amazon Bedrock・Google Cloud の Agent Platform・Microsoft Foundry など。gateway 経由と Claude for Government、HIPAA 構成、zero data retention は不可。対応モデルは Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2（[[sources/docs/2026-12-04-code-mode]]）。
- agent teams（docs）: v2.1.326 以降で併用可。teammate は in-process 表示モードで Code Mode、split pane では Code Mode なし（[[sources/docs/2026-12-04-code-mode]]）。
- 制限（docs）: 再開は Code Mode オンのみ（subscription／Console のセッションは Bedrock などで再開不可）、待機は10分で停止しバックグラウンドは最大2時間、Remote Control・Claude in Chrome・computer use・Desktop への移動・background session 化は不可、auto mode の分類器はコードを審査し個々の呼び出しは見ない（[[sources/docs/2026-12-04-code-mode]]）。
- 組織のオフ化（docs）: managed settings の `env` に `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` を `0`。managed settings からオンにすることはできない（[[sources/docs/2026-12-04-code-mode]]）。
- 管理: 管理者は managed settings で Code Mode をオフにできる。2.1.327 で、ツール呼び出しに hook する mod が入っていても起動を拒否しなくなった（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 他機能との併用: agent teams が有効でもオンにできる（2.1.326）。mods は Code Mode で `$.tool.call` と `$.tool.check` から Bash や Read を使える（2.1.326 の修正）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 権限: `$` シェルヘルパーは一部の値をエラーで拒否する（何も実行されない）。より多くの sandbox 内コマンドが尋ねるか拒否される（2.1.326）。auto と bypass のスクリプトが権限プロンプトや拒否を受ける問題を修正（2.1.327）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- hooks: UserPromptSubmit hook（managed のものを含む）をスクリプトの出力に動かさない。出力を伏せるには `updatedToolOutput` を使う PostToolUse hook（2.1.328）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.328 の改善: auto／bypass-permissions での、ほとんどのスクリプト後の 0.75 秒の待ちを除去。ツール説明の短縮によるトークン削減。MCP サーバーを持つ新規セッションの prompt caching の改善と、サーバーの接続中・一覧の変更を Claude に伝える。実行中のコマンドと出力の表示。変更のない edit でスクリプトが止まらず、失敗した edit の一致・最近接の位置を伝える。dev サーバーは `/tasks` に出るバックグラウンドタスクとして起動させる。Windows ではスクリプトのシェルコマンドが Git Bash で動き、PowerShell のエイリアスが同名の関数より優先されることを Claude に伝える（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.328 の修正（約13件）: 10分間開いたままの権限プロンプト・plan 承認・質問でのスクリプト停止、`--resume` ピッカーで選んだセッションでのバックグラウンド実行、再開時の skill・hook context の欠落、失敗したスクリプトが設定しなかったトップレベル変数を黙って `undefined` として使う問題、`{` ブロックで始まる有効なスクリプトや top-level の `await` と `return` の併用の拒否、read-only サブエージェントへの `write()`／`edit()` の提供、など（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.325 の修正: スクリプトが `EnterWorktree` で入った worktree を無視する問題、`~` パスをプロジェクトに書く問題、サインイン失効後も `/mcp` が MCP サーバーを接続済みと表示する問題、Yes と一緒に入力した語が Claude に届かない問題、Code Mode スクリプト中に終わったセッションの再開時に Claude が自発的に作業を始める問題（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。

- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 2.1.329: OpenTelemetry のイベントとメトリクスが有効でもオンにできる（各ツール呼び出しがイベントを送る。tracing 有効時はオフのまま）。telemetry、nonessential traffic、feature flags をオフにしていても起動する（管理者は managed settings でオフにできる）。PreToolUse hook のエラーはスクリプトのツール呼び出しを拒否しない（Code Mode 外と同じ。拒否させるには command／HTTP／MCP tool hook に `"onFailure": "block"`）。256 MiB 超の行範囲の読み取りを拒否。自分で `log`、`preview`、`sleep` を宣言するスクリプトを実行。
  - 2.1.331: Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、Claude Platform on AWS のターミナルセッションで使える。
  - 2.1.333: OpenTelemetry tracing 有効のセッションでも使える（コード内の各ツール呼び出しに専用の span。2.1.329 では tracing 有効時はオフとされていた）。大きな MCP 結果やコマンド出力での高いメモリ使用の修正。
  - 2.1.331: `--resume`／`--continue` で別の権限モードに移ったセッションが thinking と prompt cache を失う問題、auto mode で mod が skill ロード後にノートを足すと cache を書き直す問題などの修正。
  - 2.1.334: スクリプトのツール呼び出しが context サイズに数えられ早期に compaction していた問題、スクリプトの `rm` の確認での freeze などの修正（約5件）。mods が一部のツールだけを列挙しても Code Mode をオフにしなくなった（オフにするには managed settings）。

## 変更履歴

- 2026-12-04 — docs の code-mode ページを取り込み。有効化、要件、提供先、agent teams、制限を docs で確認し、CHANGELOG と照合（[[sources/docs/2026-12-04-code-mode]]）
- 2026-12-04 — 2.1.329〜2.1.336 を追記（OTel と tracing、telemetry オフ時の起動、第三者クラウドのターミナルでの対応など）（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-12-04 — ページ作成。2.1.323〜2.1.328 の CHANGELOG の記述を整理（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）

## 未解決・矛盾

- 解決済み（2026-12-04）: 「docs の code-mode ページは未取得」だった点。取得して有効化手順、設定キー、対象プロバイダ、実験段階を確認した（[[sources/docs/2026-12-04-code-mode]]）。実験段階の扱いは `recheck: weekly` で追う。
- 未確認: CHANGELOG 2.1.331 は提供先に Claude Platform on AWS を挙げるが、docs の要件は「Amazon Bedrock、Agent Platform、Microsoft Foundry など」の例示で明記がない。docs を正とするが、Claude Platform on AWS が対象かは不明（[[sources/docs/2026-12-04-code-mode]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- 補足: CHANGELOG 2.1.329 の「PreToolUse hook のエラーは拒否しない」は、docs ではタイムアウトは拒否、それ以外の失敗は権限チェックへ（`onFailure` で変更）と詳しい。食い違いではなく詳細化と読んだ（推測）（[[sources/docs/2026-12-04-code-mode]]）。
- 解決済み（2026-12-04）: 2.1.329 は「tracing が有効なら Code Mode はオフのまま」としていたが、2.1.333 で tracing 有効でも使えるようになった（後の版を採用。docs も v2.1.333 以降と一致）（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]、[[sources/docs/2026-12-04-code-mode]]）。
