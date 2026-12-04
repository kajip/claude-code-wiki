---
type: source
source_id: docs
title: Choose a permission mode
url: https://code.claude.com/docs/en/permission-modes.md
published: unknown
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: 62ab71fd96850a41e3823f3f6cf03e2f735c5f63bae3836da5b1e2cf369c859b
archive_url:
---

# Choose a permission mode（2026-12-04 再取得・auto mode とサンドボックス関連を中心に）

## 要点

- 3 つの未解決の突き合わせが目的。結果は、(1) サードパーティ上の対応モデルは 2026-11-07 取得分から変わらず「Sonnet 5 以降、Opus 4.7 以降、Haiku 5.5、Fable」。2.1.328 の Opus 4.6／Sonnet 4.6 への拡大に当たる記述は無い。(2) サーバーが審査しないセッションの扱いは「Claude Code can fall back to its own classifier requests」（「can」。条件として、その分類器リクエストが課金される口座向けに別ページ `auto-mode-classifier-billing.md` を案内）。2.1.319 の「尋ねるか拒否」や 2.1.327 の「フォールバック削除予告」への言及は無い。(3) HIPAA 構成は v2.1.326 以降の terminal と VS Code が auto で開始、v2.1.285〜v2.1.325 は Manual（`default`）。CHANGELOG 2.1.326 と整合する。
- 開始モードの表に行が増えた。先頭は「どの設定ファイルでも `disableAutoMode` が `"disable"` なら `default`」。次が `claude -p`／Agent SDK は `default`。その次が HIPAA。最後が terminal／VS Code（v2.1.283 以降 `auto`）。
- auto mode が選ばれても使えないセッション（設定でオフ、非対応モデル、Anthropic がサーバー側で一時停止）は Manual で始まる。サーバーが auto mode を拒否した場合、そのセッションは終了まで auto mode オフのまま。
- plan モードの扱いが新しく書かれている。auto mode が使え、設定 `useAutoModeDuringPlan`（既定オン）のとき、分類器が critical-path removal 以外のシェルコマンドを審査する。使えない／オフなら、組み込みの読み取り専用セット外のコマンドは承認を求める（サンドボックスの auto-allow が有効でも）。
- 拒否の記録タブの名称は **Recently blocked**（`/permissions`）。

## 具体的な値

**サードパーティ上の対応モデル（要件）**
- Anthropic API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）: Claude Opus 4.6 以降、Sonnet 4.6 以降、Haiku 5.5、または Fable モデル。
- Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry、サインイン済み Claude apps gateway: 「only Claude Sonnet 5 or later, Opus 4.7 or later, Haiku 5.5, and the Fable models」。それ以外のモデルでは Manual で始まる。Haiku 5.5 は v2.1.293 以降。
- Sonnet 4.5、Opus 4.5、Haiku 4.5、claude-3 系はどのプロバイダでも非対応。
- 上記プロバイダでは、モード未設定なら対話セッションは auto で開始、`claude -p`／Agent SDK は Manual（`default`）で開始。`--permission-mode auto`、SDK の `permissionMode: "auto"`／`permission_mode="auto"` で auto にできる。

**サーバー側審査（Server-side classifier review）**
- 審査を聞くセッションの版条件は 2026-11-07 取得分と同じ（terminal は v2.1.271／v2.1.278、`-p` と VS Code は v2.1.278、Agent SDK とデスクトップは v2.1.281、クラウドプロバイダと gateway は v2.1.278、Claude apps gateway は v2.1.280。v2.1.282 以降は feature flag 非取得でも聞く）。Anthropic ホストの cloud session は、Web・モバイル・デスクトップの Cloud で開始した場合に聞く。cloud の scheduled task は展開中。
- サーバーが審査しないセッション（結果なしで完了、または審査しないと回答。原因は審査を落とす gateway／proxy、未対応のプラットフォーム・リージョン・認証情報）: 「Claude Code can fall back to its own classifier requests」。課金される口座は `auto-mode-classifier-billing.md` を参照、とある。
- サーバーがアクションに判定を返さない場合: 実行せず拒否（どの接続でも、結果到着前にレスポンスが終わる／読めない形で届く。Anthropic API 直結ではサーバーのチェック自体の失敗も）。10 回連続の判定なしでターンを止めうる。hook や mod が審査後に入力を変えた場合は、直結の terminal／VS Code で `a hook changed this call's input after auto mode reviewed it` を含む拒否になりうる。
- `CLAUDE_CODE_AUTO_MODE_SERVER=0`: サーバーに聞かず常に自前の分類器（直結は v2.1.281 以降）。`=1` は直結でサーバー審査をオン（`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 併用時を除く）。`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` で `CLAUDE_CODE_AUTO_MODE_SERVER` 未設定ならサーバーにも聞かない（例外は llm-gateway-protocol の記述）。
- 分類器モデルの記述は 2026-11-07 取得分と同じ（既定 Sonnet 5、`/status` の `Auto mode server` が `Enabled` ならサーバー審査外の呼び出しだけ、`ANTHROPIC_DEFAULT_SONNET_MODEL`、`CLAUDE_CODE_AUTO_MODE_MODEL`（v2.1.302 以降）など）。`CLAUDE_CODE_AUTO_MODE_MODEL` に Opus 5、Sonnet 5.5、Opus 5.5、またはポリシーで除外のモデルを設定すると既定の分類器が審査する。プロバイダが供給できないモデルだと、チェックが失敗して各アクションを拒否。
- `Auto mode server` が `Disabled` のときの確認手順: `claude --permission-mode auto --debug-file classifier-debug.log` で `curl https://example.com` を実行させ、ログの `classifier_request_started` と `model=` を見る。

**HIPAA 構成の開始モード**
- 開始モード表: HIPAA 構成が適用され、セッションが対象（eligible）のとき、v2.1.285〜v2.1.325 は `default`。それ以外の版は次の行（terminal／VS Code は v2.1.283 以降 `auto`）に従う。
- 専用の節: v2.1.326 以降の terminal と VS Code は auto で開始。v2.1.285〜v2.1.325 の対象セッションは Manual。Manual に留めるには `permissions.defaultMode`。組織で auto を外すには managed settings の `permissions.disableAutoMode: "disable"`、`bypassPermissions` を止めるには `permissions.disableBypassPermissionsMode: "disable"`。
- CHANGELOG 2.1.326 にある「組織ポリシー未ロード時も auto で開始し、ロード後はサーバー管理の `defaultMode` を取る」には、docs（今回読んだ範囲）に対応する記述が無い。

**開始モードと設定**
- `.claude/settings.json` と `.claude/settings.local.json` に `"auto"` を書いても効かず、`~/.claude/settings.json` の `defaultMode` も使われず組み込みの既定になる。`"bypassPermissions"` を書くと効かず Manual で始まる。
- 組み込みの `auto` 既定は v2.1.228 以降（macOS／Linux／WSL）、v2.1.233 以降（ネイティブ Windows）。それ以前の組み込み既定は Manual。
- `manual` は `default` の別名（`claude --permission-mode manual`、`"defaultMode": "manual"`）。
- プランの列挙は Pro、Max、Ultra、Team。

**拒否まわり**
- 3 回連続／合計 20 回で auto mode は一時停止しプロンプトに戻る（設定不可）。`-p`（`--permission-prompt-tool` なし）は実行せず作業を続ける。分類器リクエスト自体を別の安全チェックが拒否した場合は、どちらの閾値にも数えない。
- 3 回連続のあとの 2 分カウントダウン（`Claude Code will automatically block this request`）。時間切れでブロックし作業は続く。Code Mode 以外では、その連続のブロックの次のプロンプトは回答まで待つ。
- 「No verdict from the classifier」: 通知も **Recently blocked** の記録も無しでブロック。
- 分類器チェック中にモードを切り替えると、新しいモードが要求しない判定は破棄され、承認を求める（`dontAsk` なら自動拒否）。

**サンドボックスとの関係（このページの記述）**
- 権限モードは「聞くかどうか」、Bash サンドボックスと外側の隔離は「実行後に届く範囲」を決める。サンドボックスと auto mode は独立に動き、組み合わせられる。
- 設定例の表: ローカルで分類器なしにプロンプトを減らす場合は、`claude --permission-mode default` で `/sandbox` を実行し auto-allow を選ぶ（必要な隔離は組み込みの Bash サンドボックス、macOS／Linux／WSL2）。deny ルールは有効、`Bash(git push *)` のような内容指定の ask ルールもプロンプトを出す。`sandbox.enabled` と `sandbox.autoAllowBashIfSandboxed` で設定ファイルからも有効化できる。完全無人は `claude -p "<prompt>" --dangerously-skip-permissions` で、コンテナ、VM、または sandbox runtime が必須（Linux／macOS は非 root）。
- サンドボックス化コマンドはネットワークに既定で出られない。Claude がコマンドに必要なホストを名指しし、分類器がコマンドと一緒に審査し、承認された一覧がそのコマンドだけに有効。サンドボックス経由のネットワークは接続ごとの分類器リクエストを追加しない。
- サーバー審査のあるセッションでは、ファイル編集、読み取り専用のシェルコマンド、サンドボックス化されたシェルコマンドも、審査を待ち、フラグが立てばブロックされる。
- per-command allowed domains のあるコマンドは、allow ルールに一致しても分類器に回る（ルールはコマンドを承認するのであってホストではないため）。
- `permissions.blockReadsOutsideWorkingDirectories`（v2.1.257 以降）が有効なら、ファイルを読む Bash コマンドは auto mode と `bypassPermissions` でもプロンプト。承認が要る unsandboxed retry も同様。サンドボックスがブロックを強制しているコマンドには適用されない。
- `permissions.blockWritesOutsideWorkingDirectories`（v2.1.314 以降）: `Write`、`Edit`、`NotebookEdit` を拒否。シェルコマンド、MCP ツール、hook のプログラムは制限しないため、シェルの書き込み先はサンドボックスで制限する。
- critical-path 削除: サンドボックスは書き込み先パスを OS が制限するが、作業ディレクトリは消せる。既定では sandboxed command を sandbox 外で再実行できる。allow ルールや `bypassPermissions` はその再実行を確認なしで承認できる。strict sandbox mode で再実行をオフにできる。auto-allow モードも、critical-path 検査が見逃す削除コマンドを承認しうる。
- `--dangerously-skip-permissions` の root／sudo 検査は、認識されたサンドボックス内では自動で省略される。
- `CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1`（v2.1.311 以降、起動環境のみ。settings の `env` では無視）で、`bypassPermissions` の critical-path `rm`／`rmdir` をプロンプトなしにできる。`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` はカウントダウンの挙動を変える。

## 関連ページ

- [[concepts/auto-mode]]
- [[concepts/sandboxing]]
- [[sources/docs/2026-11-07-permission-modes]]
- [[sources/docs/2026-10-10-permission-modes]]
- [[sources/docs/2026-12-04-auto-mode-config]]
- [[sources/gh-changelog/2026-11-06-v2-1-317-to-2-1-319]]
- [[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]
- [[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]

## 取り込みメモ

- ページは約 1090 行。読んだのは、モード表と「どのモードで始まるか」、HIPAA、plan モード、auto mode の要件・サーバー審査・分類器モデル・フォールバック・評価順序・サブエージェント、critical paths の一部、bypass のうちサンドボックスに触れる箇所。ブロック既定の一覧（約 450〜530 行）、モード切替（Desktop／Web）、`dontAsk`、protected paths、critical paths の細部は通読していない。
- 2026-11-07 の要約（取得時の原文は保存していない）と比べて「今回変わった」と断定できるのは、wiki 要約と照合できた範囲に限る。フォールバックの文は、11-07 の要約が「Claude Code は自分の分類器リクエストへフォールバックする」と書いており、今回の原文は「can fall back」。原文の語尾が変わったのか、要約が言い換えたのかは確認できない（推測）。
- docs 本文に 2.1.319、2.1.327、2.1.332 への言及は無い（grep で確認）。
- ページ内に読み手への指示文は見つからなかった。冒頭の Documentation Index の案内のみ（従っていない）。
- 取得は curl（`.md` の生データ）。fingerprint はその sha256。
