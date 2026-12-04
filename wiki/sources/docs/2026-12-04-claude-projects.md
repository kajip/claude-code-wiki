---
type: source
source_id: docs
title: Let Claude coordinate ongoing work with Projects
url: https://code.claude.com/docs/en/claude-projects.md
published: unknown
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: weekly
fingerprint: 82e0ba713b65e7435b82ebcd49c1657362331adc2dcd015c6ceef36870a44fa9
---

# Let Claude coordinate ongoing work with Projects（2026-12-04 再取得）

## 要点

- 段階は引き続き **public beta**。対象プランは **Pro、Max、Ultra、Team、Enterprise**（11-07 は Pro／Max／Ultra のみで「Team と Enterprise は未提供」だった）。
- Pro／Max／Ultra は段階的に展開中で、サイドバーに無ければ waitlist がある。Team／Enterprise は、Owner が組織で Projects を有効にする必要がある（**Cloud sessions**、**Chat and Cowork unified**、**Project coordinator** の3設定をこの順にオン。Project coordinator は Beta 表示）。
- Enterprise は **Lite** 以外のシートが必要。Standard と Chat シートは claude.ai のサイドバーから使えるが、Claude Code は含まれず Code タブは使えない。カスタム保持期間など、組織によっては使えない場合がある。
- 「新しいスレッドは1日200まで」の記述は、このページに見当たらない（下の取り込みメモ）。スレッド数は、会話の中でユーザーが「同時に何本走らせるか」を指示する形で、上限は書かれていない。そうした指示は project memory に保存されるが、強制される設定ではなく、ハードな上限ではないと明記。
- Team／Enterprise では、セッションのメニューに **Continue in project** は出ない。**Move to project** は Pro と Max で段階展開中。

## 具体的な値

- 原文（注記）: "Projects are in public beta on Pro, Max, Ultra, Team, and Enterprise plans."
- Remote Control で自分のコンピューターを使うには Claude Code **v2.1.302** 以降（11-07 要約は v2.1.280。後述）。
- project instructions は最大 16,000 文字（変更なし）。コンテキストに置ける上限: フォルダと Google Drive フォルダの合計で10個まで。
- 提供面: claude.ai/code、デスクトップの Code タブ、モバイルアプリ（iOS／Android）。ターミナル CLI、VS Code、JetBrains、Amazon Bedrock、Google Cloud の Agent Platform、Microsoft Foundry では使えない。
- 設定: **Project settings > General** の Threads（スレッドのモデルと effort）と Coordinator、**Continue threads automatically when usage limits reset**（既定でオン）。**Pause** は会話と実行中の cloud thread を止め、新規スレッドや予定タスクも止める。
- 制限: project は1人のもので共有不可。スレッドは1つの project に属し、移動・コピー不可。
- Team／Enterprise 向けの Help Center 記事: "Turn on the new version of projects for your Team or Enterprise organization"。
- 使用量はプラン上限に数える。project は単独セッションより上限に早く達しうる（特に Pro）。
- classic project（claude.ai チャットと Cowork の従来型）は別物で、スレッドを持たない。Projects をオンにしてもメンバーの classic project は残り、作成者はアップグレードできる。

## 関連ページ

- [[concepts/projects]]
- [[sources/docs/2026-11-07-claude-projects]]
- [[sources/docs/2026-10-10-claude-projects]]
- [[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]

## 取り込みメモ

- 生データを curl で取得（HTTP 200、69,206 バイト）。ページ全体を grep と部分読みで確認した（逐語の通読ではない）。
- 1日200スレッドの確認: "200" の検索は "200 ms"（例文）にしか当たらず、"a day"、"per day"、"concurrent" などでも上限の記述は無かった。ページ内の記述が削除された可能性が高いが、別ページにあるかは未確認。10-10 の要約にあった「同時に走るスレッド数に固定の数は無い」にあたる文も、今回は同じ形では見つからなかった。
- 前回（11-07）との差分: (a) Team／Enterprise が提供対象に（組織の Owner による有効化が前提）。(b) Remote Control の要件が v2.1.280 から v2.1.302 に変わった。11-07 の要約は v2.1.280 としたが、今回の原文は v2.1.302（複数箇所）。いつ変わったかは不明。(c) 10-10 要約の「ベータの間は組織単位の制御は無い」に対し、今回のページには Owner が組織で Projects を有効化／無効化する設定（Keep disabled など）、カスタムロールの権限がある。
- 既定モデル（Opus・high／low effort）の記述は今回の grep では確認できなかった（設定画面での選択のみ確認）。変わったとは断定しない。
- ページ内に読み手への指示文は見つからなかった。
