---
type: source
source_id: claude-dev
title: How the Claude Code team thinks about verification
url: https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/
published: 2026-11-16
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: a007095d305b02be40e7e4914baa0659fbe71430150f8fcbd70996e5b332098b
archive_url:
---

# How the Claude Code team thinks about verification

著者は Addy Osmani（カテゴリは Engineering、読了目安10分）。fingerprint は取得した HTML 全体（curl）の sha256。

## 要点

- Claude Code チームでは、コードの約90%を Claude が書いてレビューする。そのため、エージェントが証拠つきで自分の作業を検証できる仕組みが重要になる。検証ループがあれば、同時に動かせる Claude の数を1〜2から数十〜数百に増やせる、という主張。
- 投資する価値があるテストは3種類。E2E テスト（1つだけ選ぶならこれ）、property テスト（エージェントと偏りが違う入力で穴を探す）、differential テスト（移行時に旧システムを正解（oracle）として新旧を比べる）。
- テストが flaky だとエージェントは直さず再実行し、遅いとテスト回数が減る。重いテストはコミット前に回す。
- 社内の運用: アプリを実際に動かして確かめることがテストより重要。`verify` skill で起動と操作を定型化する。失敗が3回続けば人に引き継ぐ。コードの所有者がチェックを書く。diff から発火する39項目の信頼性チェックリスト。
- 検証を守る原則: 変更自身が、その変更を判定するチェックを書き換えられないようにする（`REVIEW.md` は base／既定ブランチから読む）。新しいゲートは observe モードから始める。レビュアー自体を過去のインシデントで評価する。見逃しはルールに変え、ルールも定期的に整理する。

## 具体的な値

数値と名称はすべて記事の値（公開時点、社内運用）。

- 社内の検証実験（構造化ファイル生成）: 別の grader が rubric で Claude の出力を確認すると、通常のプロンプトのループより、タスク成功率が最大10ポイント上がった。最も難しい問題で効果が大きい。母数と条件は記載なし。
- property テストのライブラリ: fast-check（JS/TS）、Hypothesis（Python）、proptest（Rust）。性質の型は、round-trip、invariants、idempotency、equivalence（最適化版と素朴な正解版の一致）。
- differential テストのコツ: ランダム生成した入力か本番トラフィックのサンプルを使い、空白などの無関係な差は正規化し、承認済みの差分リストを持つ。
- E2E では、skill でアプリを起動・操作・検査し、CDP、シミュレータ、API ハーネスなどを使う。Web は Claude Chrome extension、モバイルは iOS／Android の MCP、デスクトップは computer use、バックエンドはローカル起動、と例示している。
- `verify` という名前の skill を、リポジトリの `.claude/skills/` の下の、対象コードにできるだけ近い場所に置く（複数可）。記事は「Claude はコミット前に verify skill を使うと知っている」と書く。
- 失敗するチェックが3ラウンド後も直らなければ、Claude は止まって人を呼ぶ。
- 信頼性チェックリストは39項目。各項目は「diff から読み取れるトリガー、チェック、元のインシデントや PR」から成る。例は "--resume loads old transcripts"。Claude は diff を読み、トリガーが合う項目だけ（通常3〜10件）確認する。
- `REVIEW.md`: Code Review は base または既定ブランチから読み、PR の変更からは読まない。
- レビュー対象はコミット単位で、レビュー中に push があれば古いコミットへの合格は無意味。Claude は PR を開く前に tests、build、linter を回す。強制の手段として、Claude の終了時にテストを走らせる hook か、テストスイートが通ることを目標にする `/goal` を挙げている。
- コミットのスタンプ: 各コミットに検証の方法を記録し、"none" も記録して未検証のコミットを検索できるようにする。
- commit gate: セッションに `/code-review` か `/verify` が含まれないとコミットをブロックできる。モードは off、observe、enforce。observe は「ブロックされたはずのもの」をログに残して誤検知を確認する。enforce ではコミットメッセージに未検証の理由を書けば通せる。同一セッションで2回ブロックされたら3回目は通す。
- レビュアーの評価指標: マージ後に revert された変更の数、マージ前にメンテナーが却下した変更の数、サイズを合わせた「クリーンなまま」の変更のサブセット。
- 評価セット（Code Review チームの方式として言及）: 過去のインシデントと revert から作り、各例でレビュー時点のリポジトリ状態を再現し、バグの1文の正解を付ける。正解を正しく述べた指摘だけが得点。マージ済みで安定した変更を対照に使い、チューニング用セットと固定のテストセットを分ける。raw findings、検証後、最終レビューの再現率を別々に測る。
- 重要度のタグ: Important、Nit、Pre-existing。
- 見逃しをルールにする方法1: 人のレビューコメントと PR の revert からパターンを抽出。2件以上の PR で現れ、diff から判別できるものが候補。3つのエージェントが反証を試み、人が PR で承認する。
- 方法2: 既知のインシデントに紐づく PR に対し、3つのバグ検出エージェントを再実行。2つ以上が見つければ「検出可能」。小さな diff で見逃すなら、`REVIEW.md` のルールにする価値がある。
- flaky テスト: Claude はスキップ、sleep の追加、通るまでの再試行をしてはいけない。根本原因が分からなければテストを削除し、理由を書き残す。
- 再現率は、次の改善が「バグを見つける」ではなく「評価セットへの過剰適合」になる手前まで上げる。
- 単一のレビュアーを複数ラウンドで回し、各ラウンドに過去のラウンドの文脈と失敗を渡す方が、2人目の高価なレビュアーを重ねるより良いとしている。
- 失敗の記録（例: ログにユーザーデータが出ていないか検査するテストが繰り返し落ちる）は、hook か CLAUDE.md のより明確なルールにして再発を減らす（「ほぼ」止まる、と記事は書く）。

## 関連ページ

- [[concepts/agent-verification]]
- [[concepts/code-review]]
- [[concepts/agent-evals]]
- [[concepts/long-running-agent-harness]]
- [[sources/claude-dev/2026-10-15-how-the-claude-code-team-does-code-review]]

## 取り込みメモ

- 記事ページ本体を curl で取得（HTTP 200）。本文は HTML から抽出した。図（FIG A など）の画像は見ていない。
- 公開日は記事の表記 "Nov 16, 2026"（依頼の一覧上の日付と一致）。
- 著者の所属: 本文に所属の明記は無い。ページの埋め込みデータでは役職が "Member of Technical Staff" で、本文は「On the Claude Code team」「we」で社内の運用を述べる。claude.dev は sources.md で「Anthropic の開発者によるブログ」。以上から Anthropic 側の記事と判断した（推測を含む。著者の所属を明記した記述は確認できていない）。
- 数値（約90%、最大10ポイント、39項目など）は自己申告で、測定方法の記載は無い。
- `/verify`、`/goal`、commit gate、`verify` skill の具体的な仕様は、記事の記述のみ。Claude Code の docs の要約ページには `/verify` と `/goal` の記載が見つからず、docs での確認は未了（commit gate は社内運用で、製品機能かは不明）。
- ページ内に取り込み担当への指示文は見当たらなかった。
- 前半（3種のテスト）は一般的な助言、後半は Claude Code チームの社内運用。両者は分けて書いた。
