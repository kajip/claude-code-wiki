---
type: source
source_id: claude-dev
title: A practical guide to shipping with Claude Code
url: https://claude.dev/blog/the-work-after-you-open-a-pr/
published: 2026-11-24
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: weekly
fingerprint: sha256:0a0d5c14ff64f60126644a44c203a3358f57684665ddab25e55995347d7d76d7
archive_url:
---

# A practical guide to shipping with Claude Code

著者 Addy Osmani、カテゴリ Playbooks、読了 16 分。URL のスラッグは `the-work-after-you-open-a-pr`、ページ上のタイトルは上記。fingerprint は取得した HTML 全体（生データ）の sha256。

## 要点

- PR を開いた後の作業（CI 失敗、レビューコメント、main とのコンフリクト）をエージェントに任せる方法の手引き。Claude Code チームでは、エージェントが指摘を拾って直すので、著者が戻るときには PR が一度更新済みになっているという（社内運用の自己申告）。
- 記事は「Claude Ship」の新機能を前提にする。Claude Ship は3つのエージェント、Code Review（GA）、PR Steward（beta）、Claude Approvals（beta）。手元で試すコマンドが `/code-review`、`/ship`、`/steward`。管理者権限が無くても自分の PR で今日から始められ、チームで自動化するときだけ管理者（Owner）が要る。
- `/ship` は、未コミットの変更のコミット、push、PR 作成、`/code-review`、最大7日間の PR の見張り（watch）までを自分のセッションで行う。`/steward` は watch だけを既存 PR に対して行う。watch は自分の権限・自分のマシン・自分の利用枠で動き、信頼できるリポジトリでだけ使うよう強く注意している。
- 繰り返す指摘や手順はファイルに書く。規約は CLAUDE.md、レビュー専用のルールは REVIEW.md、アプリの起動と確認は `verify` skill、PR の世話の流儀は `steward` skill。「2 件以上の PR で繰り返したものだけをルール化し、人が承認する」を基準にする。
- チーム展開は、1つのリポジトリで、既定ブランチの保護、Code Review の有効化、PR Steward を Manual モード、`.claude/approvals.yml` の observe モードの順に試し、1〜2 週間観察してから enforce に進める。
- 責任は PR を呼び出した人にある。AI は見逃すので、既存のテスト、スキャナ、レビュアーは残す。

## 具体的な値

**コマンド（すべて記事の表記）**

- `/code-review`（ブランチのコミットと未コミットの変更を正しさのバグについてレビュー）。`/code-review high 1234`（PR 1234 を high で）、`/code-review --fix`（指摘を作業ツリーに適用）、`/code-review --comment 1234`（指摘を PR に投稿）、`/code-review ultra`（クラウドでより深く。claude.ai へのログインが要り、プランとは別に課金されうる。記事は ultrareview の docs を読むよう勧める）。
- effort は low から max。low は確度の高い指摘のみ。最後に使ったレベルを覚える。`--fix` の編集は、バックグラウンドのレビュー中は `/rewind` で戻せないことがある（先にコミット）。
- `/ship`、`/ship high`、`/ship 41`（PR #41）、`/ship +my-lint-bot`（その bot のコメントも読む。コメントは「コードに照らして確かめる主張」として扱う）、`/ship stop`、`/ship terms`（watch の利用条件）。
- `/steward 41`、`/steward`（現在のブランチの PR）、`/steward stop`。
- `@claude steward`（write 権限のあるユーザーが PR Steward を起動）、`@claude stop`、`@claude approve`、`@claude approvals rerun`。

**`/ship` の動作と制限**

- PR が無いとき: `git add -A` 相当でコミット（`.gitignore` は尊重。必要ならブランチ作成。コミットメッセージはセッションで作成。コミット前に通知され Esc で中止）、自分の名義で push と PR 作成、`/code-review`（すでに Code Review でレビュー済みなら省略。妥当と判断した指摘は修正）、PR を最大7日間 watch（マージかクローズで終了）。
- シークレットらしい名前のファイル、CLAUDE.md、REVIEW.md、`.claude/` と `.github/` 配下のファイルはコミットしない（手動でコミットする）。公開リポジトリでは未コミットの変更を一切コミットしない。
- watch の既定の読み手: 自分、write 権限を持つ人、Claude GitHub App のコメント。
- watch の条件: 自分のマシンで自分の枠を使う。ノートPCを閉じると止まる。`gh auth login` が必要。自分が開いた PR のみ。auto mode 以外ではプロンプトごとに止まる。bypass-permissions モードでは動かない。Windows では PR 作成とレビューまでで watch は始まらない。ブランチを checkout したままにするため、別作業は別 worktree で。リポジトリの `.claude/settings.json` に Bash 向けの PreToolUse か PermissionRequest hook があると watch は始まらない（レビューは行う）。watch の間もモデルのターンを消費する。
- 安全面: 基底ブランチをマージしてテスト等を実行するため、基底ブランチに変更を入れられる人は watch 中に自分のマシンでコマンドを走らせられる。Claude は PR をマージしないよう指示され、unattended のターンでは `gh` と `git` が制限される（直接のマージや force-push を防ぐ）。watch のコミットは `.github/`、CODEOWNERS、CLAUDE.md、`.claude/`、git hooks などを含まない。ただし、テストスクリプトは自分の資格情報で動く、ターン中にメッセージを入力すると制約が外れる、auto-merge があると watch の修正がマージの決め手になりうる、watch のコミットと push はリポジトリの git hooks の対象外、と限界を挙げる。
- 同一ブランチの PR に Steward ラベルが付いていると、ローカル watch は走らない。1セッションで watch は1つ（新規開始で前のものが終了）。小さな変更だけを行い、設計変更の要望や解決できないセキュリティ問題は人にエスカレーション。同じ問題への push は最大3回で、試した内容を報告して止まる。

**ファイルと読み手の対応（記事の表）**

| 内容 | 置き場所 | 読む側 |
|---|---|---|
| コードが従う規約 | `CLAUDE.md` | Claude Code、ローカル `/code-review`、Code Review、PR Steward |
| PR のレビュー規則 | `REVIEW.md` | Code Review、PR Steward（ローカル `/code-review` は読まない） |
| アプリの起動と確認 | `.claude/skills/verify/SKILL.md` | 変更を検証するときの Claude Code |
| PR の面倒の見方 | `.claude/skills/steward/SKILL.md` | `/ship`、`/steward`、PR Steward |

- REVIEW.md の例の見出し: `# Review instructions`、`## What Important means here`、`## Always check`、`## Keep it quiet`（Nit は最大5件、生成ファイルとロックファイルは除外、挙動の主張にはファイルと行）。Code Review は PR 自身の REVIEW.md を読まない。パスの除外や nit の上限などは既定ブランチが保護されているときだけ有効。
- `verify` skill の例（フロントマター `name: verify`、`description`）。手順は、スタック起動、`/healthz` が 200 になるまで待つ、テストアカウントでサインイン、変更したフローをブラウザで操作してスクリーンショット、実行した手順と見たものを報告、という形。
- `steward` skill の例: フロントマターに `user-invocable: false` と `disable-model-invocation: true`（`/` メニューと Claude 自身の選択から外す）。ローカル watch は作業ディレクトリの SKILL.md を、PR Steward は既定ブランチのものを読む。このファイルは watch の制限を変えられない。マージできる人は誰でも編集できるので CI と同じ厳しさでレビューする。

**チーム展開の手順（管理者が関わる部分）**

- 予算を先に合意。既定ブランチを保護（最新の push に対する承認を要求し、Claude GitHub App を bypass リストに入れない）。Owner（Claude 組織の管理者ロール）が Code Review を有効化。同じ Owner が PR Steward を Manual モードで有効化。observe モードの承認ポリシーを作る（このファイルのマージがリポジトリの Approvals を有効にするので、Owner と調整）。
- PR Steward は承認もマージもしない設計なので、必要な承認はブランチ保護で要求する。レビュアーのコメントを読んで動くため、信頼できる協力者のリポジトリでだけ使い、信頼できないユーザーのコメントに基づく変更は確認する。
- Claude Approvals は既定ブランチの `.claude/approvals.yml` を読む。記事の例は `version: 1`、`mode: observe`、`rules`（`purpose`、`paths`、`verdict: { claude: comments, seats: 2 }`、`advisory: [claude/code_review]`、`nested: inherit`）。`seats` は承認が要る人数で、作者が1席を占められる。strictest rule が勝つ。`claude: comments` では Claude は承認しない。
- `advisory` 行を消すと、ポリシーが既定ブランチに入った後は、Code Review を名指しする rule に一致する PR にしか自動レビューが走らない。Code Review を名指しするポリシーは、Code Review をオフにしたリポジトリでも課金されるレビューを始めうる。
- `override: - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }` は、レビューが通れば1席と Claude の承認で足りるようにする。PR 内のテキストが Claude のレビューを動かしうるので、この override は要件を下げる。常に人が要るパスには override の無い rule を置く（例: `seats: [{ count: 1, from: [humans, "!pr/authors"] }]`）。
- カスタム分類器は既定ブランチの `.claude/classifiers/<name>/def.yml`。実行ごとに課金される（observe モードでも）。
- マージ直後の merge commit には作者の席に座る人がいないため、作者は `@claude approve` とコメントする。
- observe から enforce へ: 1〜2 週間後、マージ済み PR で「ポリシーの判定」と「レビュアーの実際の行動」を比べる（表あり）。`mode: observe` を外してマージ、約5分後に `@claude approvals rerun`（分類器は再課金されうる）、リポジトリ管理者に Claude Approvals チェックを必須にし、ソースに Claude app を選んでもらう。Claude の承認は GitHub 上で本物の承認に数えられるため、1承認で足りる ruleset では Claude 単独でも足りうる。auto-merge と作者だけで満たせるポリシーが重なると、誰も触らないままマージされうる。
- 社内の commit gate（observe で判定を記録してから強制）に言及。数値の根拠は無し。

## 関連ページ

- [[concepts/code-review]]
- [[concepts/agent-verification]]
- [[concepts/context-engineering]]
- [[concepts/long-running-agent-harness]]
- [[concepts/pr-follow-up-and-approvals]]
- [[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]
- [[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]
- [[sources/docs/2026-10-16-code-review]]
- [[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]

## 取り込みメモ

- 記事のページ本体を curl で取得し、HTML から本文を抽出して読んだ。コードブロックの改行は抽出で崩れており、YAML のインデントは記事の例から復元した。表（ファイルと読み手、判定とレビュアーの対応）も平文で読んだ。
- ページの中に、読み手への指示文は見つからなかった。
- **記事にしか無いもの**（既存の wiki の gh-changelog と docs の要約に記載なし）: `/ship`、`/steward`、Claude Ship という括り、PR Steward（beta）、Claude Approvals（beta）、`.claude/approvals.yml`、`.claude/classifiers/`、`@claude steward` 等のコメント、`/code-review` の `--comment`・`ultra`・effort 引数、`steward` skill。docs の要約（`sources/docs/2026-10-16-code-review`）は、`code-review-local`（`/code-review`）と `ultrareview` を「未取得」としている。gh-changelog 2.1.329〜2.1.336 のバッチは一部をキーワードで拾っただけなので、そこに無いことは「存在しない」の証拠にならない。docs での確認が必要。
- **wiki と一致するもの**: `/code-review` が CLAUDE.md を読む。REVIEW.md を PR 自身ではなく既定ブランチから読む（[[sources/docs/2026-10-16-code-review]]）。Important / Nit の重みづけ（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。`/ultrareview` が存在する（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。3回で止めるという考え方（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- **食い違い**: 記事（11-24）はローカル `/code-review` が REVIEW.md を読まないと書くが、gh-changelog は 2.1.333（12-01 JST 公開）で、ローカルレビューが既定ブランチのルートの REVIEW.md に従い、2.1.334 で上位フォルダの REVIEW.md にも従うと記す（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。記事の公開後に変わったと読めるが、記事側が更新されたかは未確認。
- `/code-review` の対象は、記事が「ブランチのコミットと未コミットの変更」、gh-changelog 2.1.329 が「ブランチ全体を既定ブランチと比べる」。矛盾とは言えないが、同じ範囲かは確認していない。
- ベータ（PR Steward、Claude Approvals）は、記事の公開時点の段階。提供プラン、料金、GA の時期は記事に無い（`recheck: weekly`）。
- 数値は watch の7日間、3回の push のみ。社内効果の数値は無い。
- 「Claude Ship launch」の公式発表は未取得（claude-blog や anthropic-news に該当記事があるかは未確認）。
