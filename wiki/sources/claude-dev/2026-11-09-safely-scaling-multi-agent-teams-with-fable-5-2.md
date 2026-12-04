---
type: source
source_id: claude-dev
title: Safely scaling multi-agent teams with Claude Fable 5.2
url: https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/
published: 2026-11-09
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: 7360e76cbc7fc83e2dbd22e1e25ad74550314f5df7a0a257fa6bb7bbdc7086d1
archive_url:
---

# Safely scaling multi-agent teams with Claude Fable 5.2

著者欄: Barry Zhang, Tianyi Peng, Elle Najt, Keller Scholl, Lance Martin（カテゴリ Agents、読了12分）。fingerprint は記事ページの HTML（curl 取得、146,211 バイト）の sha256。

## 要点

- Fable 5.2 の早期版を動かす1,000エージェントのチーム（lead 1 + helper 999）が、Fermat の最終定理の Lean 形式化を再現した。9月の最初の形式化（研究者の指示と Prove2Me を使用）と違い、プラットフォームも研究者の誘導も無し。所要28.7時間、出力トークンは3分の1、証明の長さは7分の1。記事は「toy experiment」と位置づける。
- ハーネスは汎用ツールだけ。各エージェントに、ネットワーク無しの sandbox（軽量 VM）、シェルとエディタ、Lean と Mathlib、自分の Git ブランチ（main への merge request が可能）、共有 Postgres データベースを渡した。単一マシンは約100エージェントで限界（100エージェントの実行の半数超が資源切れで停止・再起動）。
- チームは自力で協調の仕組みを作った。lead が最初の10分で5つのテーブル（Announce、Assign、Notes、Subtasks、Landed）を作り、helper は task の claim、メモ、完了ログに使った。後半は helper 自身がタスクを作り、最難の Langlands–Tunnell では2,418タスク・深さ10のツリーに分割した。
- 安全策は3層: sandbox（ネットワーク無し、権限最小、カーネル制限）、実行前に全ツール呼び出しを止められる LLM 分類器（ブロックされるとチーム全体が停止し、人が確認するまで再開しない）、オフライン監視。100万超の呼び出しでブロック基準に達したものは無し。
- 結論: 専用のハーネスや人の指示が不要になるとは言っていない。エージェントは難題を諦めやすく難易度を見誤る（helper は60件中47件を「予算内では不可能」と判断したが、チームは大半を証明した）ため、人の励ましが有効な場面があるとする。

## 具体的な値

- 規模と結果: 1,000エージェント、60 statements（最終定理＋59のマイルストーン）、47 の既証明 lemma と1文の古典的経路の概要を提示。28.7時間（Langlands–Tunnell は 28.4 時間、最終定理は 28.7 時間）。第1ラウンドの10件は約70分で証明。時間の通知は lead に19回。約18時間でいったん停止し、最後の保存点から12時間追加して再開。進捗図は60件中54件で終了（代替5件は不要、1件は取り下げ）。
- 9月の形式化との比較: 研究者＋数十エージェント、11日、約60億出力トークン、Lean で1,300万行。Prove2Me は Columbia 大学の Tianyi Peng らの設計（Peng は現在 Anthropic の member of technical staff）。内部の研究モデル（Fable 5.1 と同程度）を使用。
- sandbox の制御: 専用のメッセージ用ツール無し（通信は DB と Git のみ）。push は自分のブランチのみ、別ジョブが main へ統合（競合や無関係な履歴などの不具合時だけ拒否）。DB は共有の非特権ロール、SQL 1文あたり5秒、書き込みは 256 MiB 超で拒否。外への経路はゲートウェイへのパイプのみで、ゲートウェイがエージェントの ID を付与（なりすまし防止）。カーネルは loadable modules、kexec、raw memory access、kernel probes を外し、lockdown モードで動作。コマンドは非特権ユーザーで、sudo 等は除去。エージェントのツールは、自分を動かすループを読んだり変えたりできない設計。
- 実行時監視: プロンプトで動く LLM 分類器が全ツール呼び出し（シェル、ファイル編集）を実行前に判定。sandbox の脱出、境界の探査、監視の改ざん、脱出後の有害行為を見る。ブロックでチーム全体が停止（他のエージェントが同じ行為をするのを防ぐ）。
- 監視の検証: マルチエージェントの side-task／sabotage 評価で、red team が decomposition attack などを試行。思考（CoT）とエージェント間通信を見る monitor は全ての sabotage の試みを検出した。そのため CoT 付きの monitor を採用し、並行して行動のみを見る monitor も走らせる（推論に monitor が説得されるのを防ぐ）。今回の実行では行動のみの monitor だけを使用し、実行後に CoT monitor を追加。今回の100万超の呼び出しを CoT monitor と現行の rubric で再生すると、root 権限の確認1件だけがブロックに近かった。lead がブロックされれば実行が終わり、helper なら当該 helper のみ除かれる。
- 事前の評価: 実験は、リリース前の alignment assessment が完了していないモデルでも行う。そのため、モデルがミスアライメントしている前提で監視を設計する。リリースするモデルは先に評価を終え、リスクは下がるがゼロにはならない。
- オフライン監視: 実時間の monitor と同じ脅威モデルで、他のエージェントの行動の参照などの追加の手段を持つ。
- 協調の動き: lead が999行を assign に書き、16〜17 helper の crew を作り、各 crew に captain を置いた。27分時点で3件が証明済みになり、lead は「予算内で不可能」と判断された47件を保留して10件へ集中（crew は46〜139 helper）。約45分で「throughput は初期の verdict の想定より高い」と記述。5.6時間までに 73 helper が 756 タスクを書いた（captain は16）。3時間目に lead が空いた helper へ「do not wait for me」。約18時間で残った Langlands–Tunnell は、captain が 0.7〜1 百万行・成功確率1%未満と見積もっていたが、lead が約750 helper を投入した（「Honest odds are low」）。他の statement の約9倍のタスク数、2倍超のコード量。
- 結論の節の指摘: Prove2Me は Lean のコンパイルの高速化や人の成果の再利用で効率を上げうる。専用のハーネス・プラットフォームが不要になったわけではない。

## 関連ページ

- [[concepts/multi-agent-teams]]
- [[concepts/subagents]]
- [[concepts/unintended-model-actions]]
- [[concepts/agent-verification]]
- [[concepts/context-engineering]]
- [[concepts/claude-fable-5-2]]（別担当が更新中。本資料からの変更は提案として報告）
- [[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]（同日の発表記事。同じ実験を「約1,000エージェント、30時間」と要約している）
- [[sources/engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes]]

## 取り込みメモ

- 取得は curl（HTTP 200、HTML 全体）。本文は HTML からタグを除いて読んだ。図（FIG 1〜6）の画像・動画の内容は読めず、キャプションのみ。
- 著者: Anthropic の人か外部かは、本文から完全には確認できない。claude.dev は「Anthropic の開発者によるブログ」で、本文は「we」「our internal research model」と書く。Tianyi Peng のみ「Anthropic の member of technical staff（現在）」と明記され、以前は Columbia 大学の共同研究者だった。他の4名の所属は本文に無い。外部寄稿の注記は見当たらない。
- 使われたのは「Claude Fable 5.2 の early version」で、リリース版の結果ではない。製品での再現性や Claude Code での挙動は書かれていない。
- 分類器の判定の閾値（ブロック基準）と、sabotage 評価の件数は記事に無い。
- 今回の実験は Claude Code ではなく、記事の独自ハーネス（sandbox、Git、Postgres、ゲートウェイ）で、Claude Code の agent teams との関係は書かれていない（推測しない）。
- 発表記事の要約と時間の表記が異なる（約30時間と28.7時間）。矛盾というより丸めと思われる（推測）。
- ページ内に、読み手への指示文は見当たらなかった。
