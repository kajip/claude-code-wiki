---
type: concept
title: Code Review（GitHub App による PR 自動レビュー）
updated: 2026-12-04
sources:
  - sources/claude-blog/2026-10-15-code-review-is-now-generally-available
  - sources/docs/2026-10-16-code-review
  - sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review
  - sources/gh-changelog/2026-10-18-v2-1-302
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/platform-docs/2026-10-22-inference-hooks
  - sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
  - sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code
---

# Code Review

## 概要

Claude が GitHub の PR を自動でレビューする機能。複数エージェントが差分と周辺コードを調べ、検証を経た指摘をインラインコメントとチェックランで返す（[[sources/docs/2026-10-16-code-review]]）。2026-10-15 に研究プレビューから GA になった（[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。

## 現状（as of 2026-12-04）

- 段階: 一般提供（GA）。研究プレビューは終了（[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。
- 提供プラン: Team と Enterprise。GitHub のリポジトリ（GitHub Enterprise Server、データレジデンシー付き Enterprise Cloud を含む）が対象（[[sources/docs/2026-10-16-code-review]]）。
- 非対応: Zero Data Retention、HIPAA 構成、CMEK 利用の組織。BAA の対象外（[[sources/docs/2026-10-16-code-review]]）。
- モード（レビューレベル）: Quick（最速・最安）/ Standard（既定）/ Deep（最も徹底）。Owner が組織の既定を選び、リポジトリごとに上書きできる。モデルの選択肢は無い（[[sources/docs/2026-10-16-code-review]]、[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。
- 有効化: 管理者（docs では Owner）が設定で有効にし、GitHub App を入れてリポジトリを選ぶ。開発者側の設定は不要（[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。
- 動作: PR を承認もブロックもしない。チェックラン名は Claude Code Review。リポジトリアクセスは読み取り専用で、コードは実行しない。`@claude review` コメントで手動開始できる（[[sources/docs/2026-10-16-code-review]]）。
- 調整: `REVIEW.md` と `CLAUDE.md`（[[sources/docs/2026-10-16-code-review]]）。
- 有効化の手順（docs）: Owner が Admin settings > Claude Code の **Allow code review** をオンにし、GitHub 連携、Claude GitHub App の導入、リポジトリ選択、**Finish**、テスト PR での確認の順に進む。GitHub 組織の Owner と各リポジトリの write 権限も要る。新規リポジトリの初期値は **After every push**（[[sources/docs/2026-10-16-code-review]]）。
- 実行タイミング（Review runs）: Once after PR creation / After every push / Manual (@claude review)。リポジトリごとに設定。GitHub 組織全体を一括でカバーする設定もあるが、github.com 上の組織で月次支出上限の設定が必須（[[sources/docs/2026-10-16-code-review]]）。
- PR 上の動作: 指摘は 🔴 Important / 🟡 Nit / 🟣 Pre-existing。却下はスレッドの resolve のみ（返信だけでは却下にならない）。チェックランは neutral か skipped で失敗にならない。コマンドは `@claude review`（1回）、`@claude review always`（push 購読）、`@claude review once`。write 権限が必要。ドラフトとフォークは自動対象外（[[sources/docs/2026-10-16-code-review]]）。
- `REVIEW.md` / `CLAUDE.md`: サービスは両方を読む。手元の `/code-review` は、2.1.333 以降は既定ブランチの `REVIEW.md` にも従う（CHANGELOG、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。docs（10-16 取得）と 11-24 の記事は `CLAUDE.md` のみと記す（取得・公開時点の記述）。`REVIEW.md` は PR 自身ではなく base または既定ブランチから読む。保護された既定ブランチのルートファイルでは、重大度の引き下げ、除外、nit の上限が有効。サブディレクトリの `REVIEW.md` は保護条件を満たすときのみ。書式は自由な Markdown（Important の定義、nit の上限、対象外、必ず確認する項目の見出し例が docs にある）（[[sources/docs/2026-10-16-code-review]]）。
- 費用: 定額の1レビュー価格は無く、トークン使用量に応じて usage credits から組織に課金される。docs に単価の数値は無い。月次の支出上限は claude.ai/admin-settings/usage で設定し、Code Review の上限、組織の上限、クレジット残高のいずれかが尽きるとスキップされ、PR に "⚠️ Code review skipped" で始まるコメントが付く。使用量は claude.ai/analytics/code-review（[[sources/docs/2026-10-16-code-review]]）。
- トラブルシューティング: まず **Claude Code Review** チェックランのタイトルを見る（queued / in progress / found no issues / skipped — no new changes / failed / timed out / declined）。失敗は `@claude review` か Re-run で再実行（[[sources/docs/2026-10-16-code-review]]）。
- GA 時点の改善（公開時点の値）: レビュー時間は約20分から6〜10分へ（約3倍速）（[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。
- Enterprise 向けに $10,000 以上のクレジット（2027-01-15 までに申請、30日で失効、条件あり）（[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。
- 代替手段: `/code-review`（任意のプラン）、Ultrareview、GitHub Actions / GitLab CI/CD（[[sources/docs/2026-10-16-code-review]]）。
- 社内運用の事例（記事の値、公開時点）: Claude Code チームは、ほとんどの PR を人間最大1人でマージしつつ revert とインシデントを増やさない方針。6〜9月にマージ済み PR は2倍超、差し戻し割合は40%超減少。プレビュー開始時、社内 PR の実質的な指摘付き割合は16%から54%（[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- 社内のレビュー構成: 指摘は複数エージェントが探し、別グループの投票で残ったものだけ投稿。Important / Nit / Pre-existing のタグ付き。未解決の指摘（バグ・セキュリティ）があるとマージ不可。承認はリスク分類器で不要・1人・2人に分け、エージェントの承認は人間の承認に数えない（[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- 収束対策（社内値）: 3回で打ち切り、数回後は差分のみ再レビュー。通るまでの平均レビュー回数は2.08から1.32、5回以上かかる割合は8.9%から1.5%（[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- レビュアーの評価: 過去のインシデントと revert を評価セットにして毎日採点し、ノイズは指摘への反応で計測する（[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- `REVIEW.md` の書き方（短く、失敗の定義、nit の上限、スキップするパス、ファイルと行の根拠）と導入手順は同記事に詳しい（[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- 社内の検証運用（2026-11-16 の記事、公開時点）: レビューは主レビュアーを調整し、2人目の高価なレビュアーは重ねない。各ラウンドに過去の文脈を渡す。レビューはコミット単位で、古いコミットへの合格は無意味。レビュアーの評価は、revert 数、マージ前の却下数、クリーンな変更との比較で行う。詳細は [[concepts/agent-verification]]（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。
- `REVIEW.md` の読み込み元（base／既定ブランチ）は、docs の記載（上記）と記事で一致している（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）。

- 2.1.302（2026-10-17）: セットアップの途中で GitHub 接続のために離れた後、管理設定のリポジトリ選択の画面から再開するよう修正（[[sources/gh-changelog/2026-10-18-v2-1-302]]）。

**2.1.304〜2.1.305 の CHANGELOG（公開時点の記述）**

- review levels（2.1.304）: Owner が組織に Quick、Standard（既定）、Deep を選び、リポジトリごとに別のレベルも設定できる。管理設定に、GitHub 組織の全リポジトリ（後から追加も含む）をレビューする選択肢が加わった。有効化から 1〜2 分以内に開かれた PR が黙ってスキップされる問題は、再試行して解消（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- 複数の push が重なると最新のコミットをレビューしないことがある問題を修正。再レビューは、以前のブロッキング指摘が未解決の間は LGTM で始めない（2.1.305）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- `/code-review` の変更（2.1.328、11-19 JST 公開）: ほとんどのモデルで、バグと CLAUDE.md 違反のみ報告する（再利用・簡素化・効率化は `/simplify`）。各指摘に Important、Pre-existing、Nit を付け、要約の最後に修正案を添える。問題なしの場合は "Code review found no issues."（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- Code Review の管理設定に Download CSV（リポジトリ別・月／週／日のレビューコスト。1リポジトリ、1 GitHub 組織、全体）を追加（2.1.323）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 2.1.329〜2.1.336 の CHANGELOG（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）:
  - 2.1.329: 対象なしの `/code-review`（ほとんどのモデル）は、ブランチ全体を既定ブランチと比べてレビュー（複数コミットのブランチで diff を失う問題も修正）。`/code-review <pr number> --fix` と PR URL は、`gh pr diff` が拒否・失敗したらレビューせず停止。
  - **REVIEW.md（ローカルレビュー）**: 2.1.333 でリポジトリの既定ブランチのルートの REVIEW.md に従う。2.1.334 でコミットされた変更より上位のフォルダの REVIEW.md にも従う。2.1.335 で、変更のないフォルダだけに REVIEW.md があるリポジトリで "REVIEW.md wasn't followed" と出る問題を修正。
  - 2.1.334: [Code Review] 設定の "Add a repository" ダイアログで、GitHub 名に大文字のある登録済みリポジトリを選べてしまう問題の修正と、Repositories 表に GitHub 組織経由のレビューレベルの表示（管理画面）。
- 手元の `/code-review` の使い方（記事の値、公開 2026-11-24）: `/code-review high 1234`、`--fix`、`--comment 1234`、`ultra`（クラウド。claude.ai のログインが要り、プランと別課金の可能性）。effort は low から max で、low は確度の高い指摘のみ。最後に使ったレベルを覚える。`--fix` の編集は、バックグラウンドのレビュー中は `/rewind` で戻せないことがある。`/ship` は PR 作成時に `/code-review` を呼ぶ（Code Review で済みなら省略）。これらの引数と `ultra` は記事にしか無く、docs の要約には無い（`code-review-local` は未取得）（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- 記事の REVIEW.md の運用: Code Review は PR 自身の REVIEW.md を読まず、パスの除外や nit の上限は既定ブランチが保護されているときだけ有効（docs と一致）。記事は「ローカル `/code-review` は REVIEW.md を読まない」と書くが、2.1.333 以降は読む（時系列の違い。未解決・矛盾の「解決済み」を参照）。ルール化の基準は「2 件以上の PR で繰り返したもの＋人の承認」（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。
- 承認や PR のフォローアップ（PR Steward、Claude Approvals、`/ship`）は [[concepts/pr-follow-up-and-approvals]] に分けた（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）。

## 変更履歴

- 2026-12-04 — Lint 対応: ローカル `/code-review` の REVIEW.md の記述の矛盾（現状の節）を直し、「食い違いは無し」を「解決済み（時系列の違い）」に書き換えた（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]、[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）
- 2026-11-24 — claude.dev が `/code-review` の手元での使い方と REVIEW.md の運用を公開。取り込みは 2026-12-04（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]）
- 2026-12-04 — 2.1.329〜2.1.335 の `/code-review`（既定ブランチ比較、REVIEW.md 対応）を追記（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-11-19 — 2.1.328: `/code-review` が報告範囲をバグと CLAUDE.md 違反に絞り、重要度を付ける。2.1.323: 管理設定に Download CSV（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-11-16 — claude.dev が検証の記事を公開。主レビュアーの調整、コミット単位のレビュー、レビュアー評価の指標を追記（[[sources/claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification]]）
- 2026-10-22 出典の表記を整理（Lint）: 「現状」の as of を 2026-10-22 に更新。内容の変更なし
- 2026-10-20〜10-21 — 2.1.304: review levels を CHANGELOG に追加、組織の全リポジトリ選択、有効化直後の PR の取りこぼし修正。2.1.305: 最新コミットの取りこぼしと再レビューの LGTM を修正（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-17 — 2.1.302: セットアップが GitHub 接続後にリポジトリ選択から再開するよう修正（[[sources/gh-changelog/2026-10-18-v2-1-302]]）
- 2026-10-16 — docs の下位ページ（setup / customize / pull-requests / costs / troubleshooting）を取り込み、有効化手順、`REVIEW.md` の読み込み元、コマンド、費用の仕組み、トラブルシューティングを追記（[[sources/docs/2026-10-16-code-review]]）。
- 2026-10-15 — claude.dev が社内のレビュー運用を公開（[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- 2026-10-15 — 研究プレビューから GA へ。Team / Enterprise に提供。Quick / Standard / Deep をリポジトリ単位で選べるようにし、速度を約3倍にした（[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]）。

## 未解決・矛盾

- 解決済み（時系列の違い、2026-12-04）: ローカル `/code-review` と REVIEW.md。記事（2026-11-24）は「読まない」、gh-changelog は 2.1.333（2026-12-01 JST）で既定ブランチのルートの REVIEW.md に従い、2.1.334 で上位フォルダにも従うと記す。時系列の違いと読めるため、現状は gh-changelog 側（2.1.333 以降は REVIEW.md も読む）。docs（10-16 取得）と記事は古い時点の記述。記事が後に更新されたかは未確認（[[sources/claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。
- 研究プレビュー期の仕様・提供範囲・料金は、wiki に一次資料が無く未確認（プレビュー時の対象プランなど）。
- 解決済み: 費用の仕組み（docs の code-review-costs）は取得した（2026-10-16）。残り: Enterprise クレジットの詳細条件、および1レビューあたりの金額の数値は docs に無く未確認。
- 解決済み（時系列の違い、2026-12-04）: 食い違いは、ローカル `/code-review` の REVIEW.md の扱いだけ。docs（10-16）と記事（11-24）は読まないと書き、2.1.333 の CHANGELOG（12-01 JST）以降は読む。それ以外は docs 下位ページ取得後も記事と docs の値の食い違いは見つからず、docs が記事より詳しい点は上記の現状に反映した。ブログは「Admins」、docs は「Owner」と表記（同じ役割を指すと推測）。
- 解決済み: claude.dev「How the Claude Code team does code review」を追記した（2026-10-16、[[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]）。
- 記事の社内値（revert 率40%超減、16%から54% など）は自己申告で、母数・測定方法が不明。製品の効果としては断定しない。
- 記事は「Admins が Quick / Standard / Deep を設定」と書き、docs は Owner と表記。同じ役割と推測（上記と同様）。docs の setup は Owner ロール（Claude 組織）と明記しており、docs を現状とする。
- 記事は「PR を承認しない」製品と、社内で低リスク変更を自動チェックのみでマージする運用を区別している。後者は社内運用で、製品機能ではない。
- platform-docs の inference-hooks ページ（2026-10-22 取得）は Code Review を「research preview」と書くが、GA 記事（2026-10-15）と Claude Code の docs では GA。古い記載と見られる。GA 側を現状とする（[[sources/platform-docs/2026-10-22-inference-hooks]]、[[sources/claude-blog/2026-10-15-code-review-is-now-generally-available]]、[[sources/docs/2026-10-16-code-review]]）。同ページは、Code Review の Anthropic 側レビュー実行は Inference hooks の対象外（ユーザーがローカルで `/code-review` を動かす分は対象）とも書く。
