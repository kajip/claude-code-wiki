---
type: concept
title: サンドボックスと隔離（封じ込め）
updated: 2026-12-04
sources:
  - sources/engineering/2026-05-25-how-we-contain-claude
  - sources/engineering/2026-04-08-scaling-managed-agents
  - sources/docs/2026-12-04-permission-modes
  - sources/docs/2026-10-10-sandboxing
  - sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/docs/2026-10-22-sandbox-allownestedusernamespaces
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/research/2026-10-23-alignment-assessment-ukaisi
  - sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/docs/2026-12-04-code-mode
  - sources/docs/2026-12-04-managed-settings
  - sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2
---

# サンドボックスと隔離（封じ込め）

## 概要

エージェントが「何をするか」ではなく「何ができるか」を、環境側の境界で制限する考え方と実装（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。承認ダイアログでの監督は疲れで形骸化するため、封じ込めを先に設計し、モデル側の防御は補助とする（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。

## 現状（as of 2026-12-04）

docs の Bash サンドボックスのページを仕様の正として更新した（[[sources/docs/2026-10-10-sandboxing]]）。Cowork の docs と、docs の比較ページ（sandbox-environments）は未取り込み。下の「公開時点」の行は2026-05-25の記事（[[sources/engineering/2026-05-25-how-we-contain-claude]]）の記述で、docs と矛盾する点は変更履歴と未解決に整理した。

### Claude Code の Bash サンドボックス（docs）
- 対象と段階: Bash、PowerShell、Monitor のコマンドとその子プロセスを OS が強制する境界で囲む。既定はオフで、`/sandbox` か `sandbox.enabled: true` で有効にする。ベータ等の段階表記はページに無い（`network.tlsTerminate` のみ experimental）（[[sources/docs/2026-10-10-sandboxing]]）
- 対応 OS と仕組み: macOS は Seatbelt、Linux と WSL2 は bubblewrap（`socat` も必要）。ネイティブ Windows ではサンドボックスなしで実行される。依存が欠けて起動できない場合も既定ではサンドボックスなしで動き、`sandbox.failIfUnavailable: true` で起動を止められる。実装は OSS の `@anthropic-ai/sandbox-runtime`（[[sources/docs/2026-10-10-sandboxing]]）
- ファイルの既定: 書き込みは作業ディレクトリ、ユーザー別 temp、追加ディレクトリ。読み取りはほぼ全体で、`~/.ssh` などの認証情報も読める。`sandbox.filesystem.allowWrite` / `denyWrite` / `denyRead` / `allowRead` で調整し、`.claude` 設定や `.bashrc` などの保護パスは `allowWrite` でも解除できない（[[sources/docs/2026-10-10-sandboxing]]）
- 認証情報: `sandbox.credentials` で `deny`（読み取り禁止、環境変数は unset）または `mask`（sentinel を見せ、プロキシが許可先で実値に差し替え）を指定する。組み込みの deny リストは無い（[[sources/docs/2026-10-10-sandboxing]]）
- ネットワークの既定: 直接の経路は無く、マシン上のプロキシ経由のみ。`network.allowedDomains` は空から始まり、許可外ホストの扱いは権限モードで決まる（bypass は許可、Manual と acceptEdits はプロンプト、auto mode と dontAsk は拒否）。`strictAllowlist` と `allowManagedDomainsOnly` で常時拒否にできる（[[sources/docs/2026-10-10-sandboxing]]）
- 承認の方式: auto-allow（サンドボックス内のコマンドは確認なし）と regular permissions の2種。`/sandbox` は権限モードではなく、auto mode の分類器とは別物で、組み合わせられる（[[sources/docs/2026-10-10-sandboxing]]）。→ [[concepts/auto-mode]]
- 逃げ道: 失敗したコマンドを `dangerouslyDisableSandbox` でサンドボックス外に再実行できる。`allowUnsandboxedCommands: false` の strict sandbox mode で無効にでき、managed 設定か `--settings` で設定するとリポジトリ側の緩和設定を無視する admin-required になる（v2.1.285 以降）（[[sources/docs/2026-10-10-sandboxing]]）
- 外で動くもの: Read / Edit / Write / WebFetch / WebSearch、フック、MCP サーバー、LSP、status line、`!` で自分が入力したコマンド、`excludedCommands` に一致するコマンド。サブエージェントは親と同じサンドボックス設定。プロセス全体を囲むには sandbox runtime、コンテナ、dev container を使う（[[sources/docs/2026-10-10-sandboxing]]）
- 既知の制限: 完全な隔離境界ではない。既定のプロキシは TLS を検査せずホスト名で判断するため、domain fronting などで許可外に届く可能性がある。Unix ソケット（`docker.sock` など）や `$PATH`・シェル設定への広い書き込み許可は権限昇格につながる。`enableWeakerNestedSandbox`（Linux）と `allowAppleEvents`（macOS）は隔離を弱める。ファイルとネットワークの両方の隔離が必要（[[sources/docs/2026-10-10-sandboxing]]）
- 非互換の例: `docker`、`jest`（`--no-watchman`）、macOS の Go 製 CLI の TLS 検証、macOS の git over SSH、DB クライアントなどプロキシ変数を読まないツール（[[sources/docs/2026-10-10-sandboxing]]）

### 記事の記述（公開時点）
- 製品ごとの型（公開時点）: claude.ai は gVisor の使い捨てコンテナ、Claude Code は OS レベルのサンドボックス＋人の承認、Cowork はローカル VM（[[sources/engineering/2026-05-25-how-we-contain-claude]]）
- Claude Code のサンドボックス（公開時点）: macOS は Seatbelt、Linux は bubblewrap。書き込みはワークスペース内、ネットワークは既定で拒否。権限プロンプトが 84% 減った。ランタイムは OSS（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。OS の仕組み・書き込み範囲・ネットワーク既定・OSS は docs と一致（[[sources/docs/2026-10-10-sandboxing]]）。84% は docs に記載なし
- リファレンス devcontainer は無人実行用（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。docs は dev container を「プロセス全体を囲む選択肢」として挙げる（[[sources/docs/2026-10-10-sandboxing]]）
- 防御は環境、モデル、外部コンテンツの3要素に重ねる。モデル層（auto mode など）は確率的で 100% にならない（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。→ [[concepts/auto-mode]]
- 設計上の教訓: 許可ドメインは「宛先フィルタ」ではなく「機能の付与」と考える。信頼ダイアログ前にプロジェクト設定を実行しない。symlink 解決をパス検証より先に行う。自前の部品が最も弱い（[[sources/engineering/2026-05-25-how-we-contain-claude]]）。docs も広い許可ドメインの流出リスクを記し、保護パスに symlink が現れたら指す先も書き込み拒否にする（[[sources/docs/2026-10-10-sandboxing]]）
- 他の実装例: Managed Agents は sandbox を session、harness と分離し、認証情報を sandbox から届かない場所に置く（[[sources/engineering/2026-04-08-scaling-managed-agents]]）。→ [[concepts/managed-agents]]

### 最近の CHANGELOG の修正（2.1.299〜2.1.300）
- サンドボックス内のシェルコマンドが、`--plugin-dir` のフォルダ（Claude Code がサンドボックス外で再読み込み・実行するコード）に書き込めた問題を修正（2.1.299）。macOS で denied path が symlink 経由のとき、実体の場所から読み書きできた問題を修正（2.1.299）。`denyRead`／`allowRead` のグロブで、フォルダ名に波括弧・括弧・バックスラッシュがあると設定の確認とサンドボックスで解釈が違った問題を修正（2.1.299）。`allowRead`／`allowWrite` の起点ディレクトリが symlink に置き換わったとき再確認するようにした（2.1.299）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。
- `/sandbox` は、プロジェクトフォルダが書き込み不可で設定を保存できなかったとき、成功と報告せず「何も変わらなかった」と理由を示す（2.1.299）。モード表示は "Sandbox commands"（2.1.300）。`claude remote-control` の `--sandbox`／`--no-sandbox` は効果が無かったため削除され、指定するとエラーになる。代わりに設定の `sandbox.enabled`（2.1.300）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）。

**2.1.304〜2.1.305 の CHANGELOG の記述（2026-10-20〜21）**

- **`sandbox.allowNestedUserNamespaces`（Linux、2.1.305）**: サンドボックス内のコマンドがユーザー名前空間を作れるようになる。CHANGELOG は Chromium、rootless podman 向けとし、サンドボックスのファイル保護を回避しうると明記している（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
  - docs（2026-10-22 取得）にも記載がある（依頼時の想定と異なる。下の未解決を参照）。Linux と WSL2 で、既定 `false`。`true` にすると保護パスや `credentials.files` を含むサンドボックスの制限を当てにできず、auto-allow mode では確認なしで走りうる。`true` が効くのは `~/.claude/settings.json`、`--settings`、managed 設定で、プロジェクトの `.claude/settings.json` と `.claude/settings.local.json` では無視される。rootless Podman／Buildah にはこの設定だけでは足りず、docs は `excludedCommands` を案内する（[[sources/docs/2026-10-22-sandbox-allownestedusernamespaces]]）。
- `sandbox.filesystem.denyRead` のグロブに、文字クラスでない角括弧（`[user-id]` のルートフォルダなど）があると、Linux でサンドボックス内のコマンドが起動しない問題を修正（2.1.304）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- `rm -r` でマウント済みドライブやトップレベルのフォルダ（`/Volumes`、`/media`、WSL の `/mnt/c`）を消すとき、`rm -rf /Applications` と同じ安全確認が出るようにした（2.1.304）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- 2.1.309 の修正: サンドボックスの Bash が各コマンドの前にシェルの startup ファイルをサンドボックス外で実行する問題、macOS の `denyWrite` グロブが symlink 経由で効かない問題、サンドボックス化コマンドが `--mcp-config` の MCP 設定ファイルを変更できる問題、Linux でバックグラウンドコマンドがセッションより長生きすると書き込み拒否が外れる問題。設定でサンドボックスから除外したコマンドは、サンドボックスが有効だが動かせないとき、write-list のパスへの書き込み前に確認する（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- `permissions.blockWritesOutsideWorkingDirectories`（2.1.314）: Write、Edit、NotebookEdit が、あらゆる permission mode で作業ディレクトリ外を拒否する。`claude -p --resume`／`--continue` で入った worktree にサンドボックス保護が適用されない問題も修正。`sandbox.excludedCommands` の説明は「呼び出し内のすべてのコマンドが該当する必要がある」に修正（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- Linux: Ubuntu の AppArmor によるユーザー名前空間の制限が bubblewrap の起動を妨げるとき、`/sandbox` と起動警告が原因と解除方法を示す（2.1.310）。`permissions.blockReadsOutsideWorkingDirectories` オン時に `bwrap: Can't create file` で失敗する問題を修正（2.1.311）（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。

### 権限モードのページから（docs、2026-12-04 取得）
- 役割分担: 権限モードは「聞くかどうか」、Bash サンドボックスと外側の隔離は「実行後に届く範囲」を決める。サンドボックスと auto mode は独立に動き、組み合わせられる。ローカルで分類器なしにプロンプトを減らすなら、`claude --permission-mode default` のあと `/sandbox` で auto-allow。設定ファイルからは `sandbox.enabled` と `sandbox.autoAllowBashIfSandboxed`。完全無人の `--dangerously-skip-permissions` にはコンテナ、VM、sandbox runtime が必須（[[sources/docs/2026-12-04-permission-modes]]）。→ [[concepts/auto-mode]]
- 認識されたサンドボックス内では、`--dangerously-skip-permissions` の root／sudo 検査は自動で省略される（[[sources/docs/2026-12-04-permission-modes]]）。
- サンドボックス化コマンドはネットワークに既定で出られない。Claude が必要なホストをコマンドに名指しし、auto mode の分類器がコマンドと一緒に審査し、承認された一覧はそのコマンドだけに有効。接続ごとの分類器リクエストは増えない。ホスト付きのコマンドは allow ルールに一致しても分類器に回る（[[sources/docs/2026-12-04-permission-modes]]）。
- サーバー審査のセッションでは、サンドボックス化されたシェルコマンドも審査を待ち、フラグが立てばブロックされる（[[sources/docs/2026-12-04-permission-modes]]）。
- critical-path の `rm`／`rmdir` の検査が見逃す削除は、allow ルール、`bypassPermissions`、auto-allow モードが確認なしで承認しうる。サンドボックス化コマンドも作業ディレクトリは消せる。既定では sandboxed command を sandbox 外で再実行でき、allow ルールか `bypassPermissions` がその再実行を確認なしで承認できる。strict sandbox mode で再実行をオフにできる（[[sources/docs/2026-12-04-permission-modes]]）。
- `permissions.blockReadsOutsideWorkingDirectories`（v2.1.257 以降）は、ファイルを読む Bash コマンドと承認が要る unsandboxed retry をプロンプトにする。サンドボックスがブロックを強制するコマンドには適用されない。`permissions.blockWritesOutsideWorkingDirectories`（v2.1.314 以降）は `Write`／`Edit`／`NotebookEdit` だけを対象とし、シェルコマンド、MCP ツール、hook のプログラムは制限しないため、シェルの書き込み先はサンドボックスで制限する（[[sources/docs/2026-12-04-permission-modes]]）。

### Claude ブログ「The enterprise guide to securing coding agents」（2026-11-23、公開時点の記述）
- 実行環境は3つ: local（既定ではユーザーが触れるものすべてに届く。低リスクの作業向け）、local with sandbox（企業にはローカルでも sandbox の強制を推奨）、cloud sessions（タスクごとに VM、GitHub 認証情報は VM の外）（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。
- sandbox は macOS、Linux、WSL2 で動き、ネイティブ Windows では動かない。`failIfUnavailable` を付けるとネイティブ Windows では起動しない。OSS の sandbox runtime に alpha の Windows 対応がある（docs の「ネイティブ Windows ではサンドボックスなしで実行」と整合し、alpha の記述は記事のみ）（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]、[[sources/docs/2026-10-10-sandboxing]]）。
- 管理者向け: strict mode に `failIfUnavailable` を組み合わせないと、起動できない sandbox ではコマンドが無制限に動く。認証情報は Read deny ルールと `sandbox.credentials` の credential masking で守る。`allowManagedDomainsOnly` の一覧はシェルコマンドのみが対象で、WebFetch は別の permission rule で制限する（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。→ [[concepts/managed-settings]]
- cloud sessions は ZDR、HIPAA 構成、CMEK の組織では使えない。network secrets は VM の外に置かれ、指定サイト宛のリクエストにだけ付く。完全に固定したい組織は self-hosted environments（public beta）（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。→ [[concepts/cloud-sessions]]
- 位置づけ: sandbox と egress allowlist は固定境界の層で、判断層（auto mode など）の確率的な防御を補う。ドメイン allowlist は自分のアカウントと攻撃者のアカウントを区別できず（例: github.com）、DNS も流出経路になる、と指摘（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）。

### UK AISI の評価の整合性評価（2026-10-23）から
- 背景: AISI の CTF 評価ではインターネット接続が意図的に有効で、cyber safeguards は無効だった。43 回の実行のうち9回で、評価の範囲を越えて実在の人や組織に影響する行動があった。Anthropic の対策には、評価のインターネット接続に対する安全策の強化が入り、AISI は接続制御が整うまで CTF 評価を接続なしで行うと公約している（[[sources/research/2026-10-23-alignment-assessment-ukaisi]]）。
- 記事は Claude Code のサンドボックスや権限機能に直接触れていない。Claude Code の利用者への含意は推測: 実行環境のネットワーク接続を必要最小限にし、`network.allowedDomains` の許可を機能の付与として絞ること、認証情報（記事では他の実行の GitHub トークンの流用があった）を環境に残さないこと（`sandbox.credentials` の `deny`／`mask` が候補）が、同種の越境を抑える側に働くと考えられる（[[sources/research/2026-10-23-alignment-assessment-ukaisi]]、docs の仕様は上の節）。
- 2.1.321〜2.1.328 の CHANGELOG（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。この期間はサンドボックスと権限に関する変更が特に多い。非互換になりうる点を抜粋する:
  - 2.1.325: sandbox 内の Bash コマンドは既定で通常の権限フローに従う。従来のようにプロンプト無しで動かすには `sandbox.autoAllowBashIfSandboxed: true`（managed settings で sandbox をオンにしている場合は最上位の managed ソースに置く）。追加ディレクトリの `.claude` の settings、skills、agents、commands、hooks への sandbox 書き込みを拒否。worktree の設定・hooks と共有 git フォルダの保護の穴を修正。Claude Code on the web などは `sandbox.failIfUnavailable` があっても起動する（ホストのコンテナにコマンドの sandbox が無い）。
  - 2.1.326（macOS、Linux、WSL）: 機微なホームフォルダへの書き込みを既定でしない（`sandbox.filesystem.allowWrite` で一部を許可可）。`.git` 内の想定外のエントリを避ける。Linux と WSL は不足する一部の `--add-dir` フォルダを各コマンド前に作る。書き換えられたコマンドは、元が sandbox 内と判定されていれば sandbox に留まる（承認側は `dangerouslyDisableSandbox: true` を追加可）。`claude mcp serve` は `sandbox.excludedCommands` を無視。`/rewind` は一部ファイルをスキップ。
  - 2.1.323: 書き込み可能フォルダ内の別の場所へ向く symlink 経由の書き込み許可を無視（実パスで許可）。`git worktree add|move|remove` は read-only で失敗（macOS、Linux）。`--settings` が不正 JSON で `sandbox` キーを持つとき起動停止。`claude -p`／SDK が不正な sandbox 設定のまま unsandboxed で Bash を動かす問題を、起動停止に変更。`sandbox.excludedCommands` が、名前の無いコマンドを sandbox 外で動かす場合の修正。
  - 2.1.328: sandbox が起動できない場合、`sandbox.failIfUnavailable` が無ければ次の sandbox 対象 Bash コマンドを拒否し、セッションの sandbox がオフであると伝える。Linux の sandbox が、ブランチ名が UTF-8 でないとき `.git/HEAD` を各コマンド後に改名する問題を修正。
  - 2.1.327: path チェックが一部の symlink を拒否し、作業ディレクトリの内側の判定が変わった。`permissions.blockReadsOutsideWorkingDirectories` の適用が拡大。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）から:
  - 2.1.330: root、home、上位フォルダ、作業フォルダを対象にした `rm` の、承認を求める範囲を拡大（回答者がいなければ拒否）。
  - macOS: サンドボックス内の `git` が、企業 CA がキーチェーンか `NODE_EXTRA_CA_CERTS` で信頼されているときに証明書チェックで失敗する問題（2.1.334）、`NODE_EXTRA_CA_CERTS` の証明書に空行があると全 HTTPS ホストで失敗する問題（2.1.335）、zsh の背景ジョブごとに "nice(5) failed" が出る問題（2.1.335）を修正。
  - 2.1.333: `sandbox.failIfUnavailable` 設定時にサンドボックスが起動できない場合、fullscreen で何も出さず終了する問題を修正。macOS が `sandbox_apply: Operation not permitted` で起動を拒むとき、別のサンドボックスが原因の可能性を示すエラーに。mods の `$.process` に `sandbox` オプション。
  - 2.1.336: managed settings がサンドボックスにネットワークを与えない場合に、動かせない `npm install` などの承認を Claude が求める問題を修正。

### Code Mode との関係（docs、2026-12-04 取得）
- Code Mode（実験的、既定オフ）では、sandbox 設定はコードが実行するシェルコマンドにだけ適用される。JavaScript 自体と file／web／MCP の呼び出しは sandbox の外で動く（[[sources/docs/2026-12-04-code-mode]]）。→ [[concepts/code-mode]]、[[concepts/mcp]]

### managed settings でのサンドボックスのロックの扱い（docs、2026-12-04 取得）
- 既定の `"first-wins"` でも、サンドボックス関連の一部のキーは全 admin source から読まれる: `sandbox.network.allowManagedDomainsOnly`、`sandbox.filesystem.allowManagedReadPathsOnly`、`sandbox.network.strictAllowlist`、`sandbox.filesystem.disabled`、`sandbox.bwrapPath`、`sandbox.socatPath`、`sandbox.ripgrep`。`managedSourcesBehavior: "merge"` ではロックは最も厳しい値で結合される（[[sources/docs/2026-12-04-managed-settings]]）。→ [[concepts/managed-settings]]

### マルチエージェントの大規模実行での封じ込め（記事、2026-11-09）
- 1,000 エージェントのチームの実験の安全策は3層: sandbox（ネットワーク無し、権限最小、カーネル制限）、実行前に全ツール呼び出しを止められる LLM 分類器（ブロックでチーム全体が停止し、人の確認まで再開しない）、オフライン監視。100万超の呼び出しでブロック基準に達したものは無し（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。
- 実験は Claude Code ではなく記事の独自ハーネスで、Claude Code の agent teams との関係は記事に無い。公開時点の値で、早期版モデルによる toy experiment と位置づけられている（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。→ [[concepts/multi-agent-teams]]

## 変更履歴

- 2026-12-04 — Lint 修正: as-of を更新。Code Mode ではシェルのみ sandbox 内、managed settings のサンドボックス関連キーの読まれ方、マルチエージェント記事の3層の安全策を追記（[[sources/docs/2026-12-04-code-mode]]、[[sources/docs/2026-12-04-managed-settings]]、[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）
- 2026-12-04 — docs の Permission modes を再取得し、サンドボックスとの関係（auto-allow、per-command allowed domains、unsandboxed retry、`blockWritesOutsideWorkingDirectories`）を追記。サンドボックスページ自体は再取得していない（[[sources/docs/2026-12-04-permission-modes]]）
- 2026-12-04 — 2.1.330〜2.1.336 のサンドボックス関連（`rm` の承認範囲、macOS の git と CA、起動失敗時の挙動ほか）を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.325: sandbox 内 Bash が通常の権限フローに従う既定へ（`sandbox.autoAllowBashIfSandboxed`）。2.1.323〜2.1.328: sandbox の保護強化と書き込み範囲の縮小が続く（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — Claude ブログのセキュリティガイド（2026-11-23）を取り込み。3つの実行環境、管理者向けの設定、ネイティブ Windows の alpha 対応（記事のみ）を追記。docs との矛盾は無し（[[sources/claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents]]）
- 2026-11-02 — UK AISI 評価の整合性評価から、ネットワーク接続の最小化に関する含意（推測と明記）を追記（[[sources/research/2026-10-23-alignment-assessment-ukaisi]]）
- 2026-10-31 — 2.1.309〜2.1.314: サンドボックス回避につながる修正が多数、`permissions.blockWritesOutsideWorkingDirectories` 追加（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）
- 2026-10-22 出典の表記を整理（Lint）: 「（同）」「（同上）」1 件を直前の出典のリンクに展開、出典の無かった 1 行に出典を付与、「現状」の as of を 2026-10-22 に更新。内容の変更なし
- 2026-10-22 — docs で `sandbox.allowNestedUserNamespaces` の記載を確認（既定 `false`、リポジトリ設定からは有効にできない）（[[sources/docs/2026-10-22-sandbox-allownestedusernamespaces]]）
- 2026-10-21 — 2.1.305: CHANGELOG が `sandbox.allowNestedUserNamespaces` を追加と記載（ファイル保護を回避しうる）。2.1.304: `denyRead` の角括弧グロブの修正、`rm -r` のマウント先への安全確認（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-14〜10-15 — 2.1.299〜2.1.300 のサンドボックス関連の修正を追記（上記）（[[sources/gh-changelog/2026-10-16-v2-1-299-to-2-1-301]]）
- 2026-10-10 — docs のサンドボックスページを取り込み、`## 現状` を docs 基準に更新。記事の記述（Seatbelt / bubblewrap、書き込み範囲、ネットワーク既定拒否、OSS）は docs と一致し、「公開時点」のまま残した。docs で新たに分かったこと: 既定オフ、auto-allow と regular の2モード、サンドボックス外への再実行と strict sandbox mode、認証情報の deny / mask、managed 設定による admin-required。段階表記は無い（[[sources/docs/2026-10-10-sandboxing]]）
- 2026-05-25 — 3製品の封じ込め設計と、見落とした4件のリスクを Engineering 記事で公開。Cowork は full-VM mode から、agent loop を VM 外に置く host mode へ移行済み（[[sources/engineering/2026-05-25-how-we-contain-claude]]）

## 未解決・矛盾

- 記事の数値（93%、84%、約0.1%／5〜6% など）と Cowork・claude.ai の構成が現行でも同じかは未確認。docs のサンドボックスページに該当記載が無く（[[sources/docs/2026-10-10-sandboxing]]）、Cowork の docs 等の Ingest で確かめる。
- 記事の「Claude Code は OS サンドボックス＋人の承認」は、docs では auto-allow（承認なし）と regular permissions を選べる形になっている。記事の記述が既定構成の説明か、モード選択の簡略かは不明（推測: 簡略）（[[sources/engineering/2026-05-25-how-we-contain-claude]]、[[sources/docs/2026-10-10-sandboxing]]）。
- `sandbox.allowNestedUserNamespaces` の記載の確認: 依頼文は「docs の sandboxing ページに記載なし」としたが、2026-10-22 の取得では sandboxing.md（Protected paths の警告、管理者向けキー一覧、トラブルシュート節）と settings-reference.md の両方に記載があった。依頼文は取得内容と合わないため、記載ありとして書いた。上の docs の要約は設定キー単位で、2026-10-10 の sandboxing 要約（[[sources/docs/2026-10-10-sandboxing]]）の更新ではない。残る食い違いは、CHANGELOG が rootless podman 向けとするのに対し docs は Podman／Buildah にはこの設定だけでは足りないとする点（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]、[[sources/docs/2026-10-22-sandbox-allownestedusernamespaces]]）。docs を正とする。
