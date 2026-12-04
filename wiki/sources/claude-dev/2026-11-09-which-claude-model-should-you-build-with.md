---
type: source
source_id: claude-dev
title: Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku
url: https://claude.dev/blog/which-claude-model-should-you-build-with/
published: 2026-11-09
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: sha256:78aec0507b5b8b1f0c9e2e1aa346105ac33bbcadcf004a5099e6d1180e62b16f
archive_url:
---

# Which Claude model should you build with? Fable, Opus, Sonnet, or Haiku

## 要点

- 現行の一般提供モデルは Haiku 5.5、Sonnet 5.5、Opus 5.5、Fable 5.2 の4つ。Mythos 5.2 は検証プログラム経由。ほとんどの作業は Opus 5.5 を既定の effort（medium）で始める。Claude Code の既定モデルでもある。
- そこから、範囲の明確な日常作業は Sonnet 5.5、分類・ルーティング・抽出など大量処理は Haiku 5.5 へ下げ、最難関の技術案件、Opus 5.5 の high でも足りないとき、長い無人実行は Fable 5.2 へ上げる。
- モデルを変える前に effort を調整する。high を超えるなら、上のモデルを低い effort で試す。effort を上げても知識や技能は増えない。
- 性能が足りないときの順序: (1) モデルが自分で検証できるようにする、(2) effort を1段上げる、(3) 一つ上のモデルを、小さいモデルより低い effort で使う。
- モデル混在の実務（切り替えの区切り、subagent を小さいモデルに、advisor tool、安価な worker への委任）と、移行前の互換性チェック（preserved thinking、forced tool use、computer use など）を扱う。
- 著者は Addy Osmani（カテゴリは Playbooks、読了目安15分、公開日 Nov 09, 2026）。本文は「our most capable model」「Anthropic's runs」と書く。ページに所属の明記は無い。

## 具体的な値

モデル比較表（Claude API の list price。100万トークンあたり）:

| | Haiku 5.5 | Sonnet 5.5 | Opus 5.5 | Fable 5.2 |
| --- | --- | --- | --- | --- |
| 入力／出力 | $0.10／$0.50（100K 以下）、$0.50／$2.50（100K 超） | $2／$10 | $4／$20 | $8／$40 |
| キャッシュ読み取り | $0.01（100K 以下）、$0.05（超） | $0.10 | $0.20 | $0.20 |
| コンテキスト／最大出力 | 1M／128K | 1M／128K | 1M／128K | 1M／128K |
| 相対レイテンシ | 最速 | 速い | 中程度 | 中程度 |
| API の thinking | adaptive、既定で有効、オフ可 | adaptive、既定で有効。`between_tools` で最初の thinking を省略 | adaptive、常時有効 | adaptive、常時有効 |
| API の既定 effort | `medium` | `high`（Claude Code は `medium`） | `medium` | `high`（Claude Code は `medium`） |
| fast mode | なし | なし | あり | あり |

- タスク別の開始点（記事の表）: 日常のエンジニアリング・デバッグ・複数 PR の機能は Opus 5.5（medium、次に high）。分類・ルーティング・タグ付け・大量抽出は Haiku 5.5（medium）。ファイル検索・ログ読み・要約の subagent は Haiku 5.5 か Sonnet 5.5（既定）。チャットは Sonnet 5.5（low／medium、単純な大量チャットは Haiku 5.5）。範囲の明確なコーディングは Sonnet 5.5（medium、難しければ high）。文書・スライド・表計算は Sonnet 5.5（`high` が既定、Claude Code は medium。複雑な財務モデルや大量の資料からの文書は Opus 5.5）。繰り返す agent 作業は Sonnet 5.5（medium）。computer use と vision 中心は Opus 5.5（medium）。大規模リファクタ・移行・設計・多数の subagent の指揮は Fable 5.2（medium、次に high。API 既定は high）。ディープリサーチ・科学・定量分析も Fable 5.2。迷ったら Opus 5.5。
- Claude Code は Opus 5.5 を、Pro、Max、Ultra、Team、Enterprise、Anthropic API で既定にする。
- 速度: Fable 5.2 の出力は Fable 5.1 より最大30%速い。Sonnet 5.5 は Sonnet 5 より30%速い。
- ベンチマーク（記事内では Anthropic の測定として記載）:
  - Terminal-Bench 3.0: 前の Fable 5.1 の max が 58.0%、Opus 5.5 の high が 58.9% でトークンは半分。
  - FrontierCode 2.0: Fable 5.2 の high が 45.3%、Opus 5.5 の max が 45.5%、1タスクのコストは約半分。
  - SWE-bench Pro（Opus 5.5）: medium は high より約2.5ポイント低く、コストは約70%。low は約8ポイント低く、コストは約3分の1。xhigh は約1.4ポイント高く、コストは high の2.5倍。
  - 自動チェックがあるとき、Opus 5.5 を low で走らせ失敗分だけ high で再実行すると、約97%の通過で1件あたり約 $0.17。全件 high は 95.3%で $0.29。
  - 20問の検索ベンチでは、2問が支出の43%を占めた。
- キャッシュ: 150K トークンのコンテキストでの1ターンのキャッシュ読み取りは約 $0.03、20K なら約 $0.004（Opus 5.5）。Haiku 5.5 の長いプロンプト帯は5倍の単価で、それでも Sonnet 5.5 の単価の4分の1。短いプロンプトでは Sonnet 5.5 の入力単価の20分の1。
- モデル切り替え: プロンプトキャッシュはそれを書いたモデルのもの。切り替え後の最初のターンは会話全体にキャッシュ書き込み価格がかかる。Claude Code では先に `/compact`、または短い計画で新規セッション。
- thinking block の読み取り（Claude API と Claude Models on Google Cloud（Google managed））: Opus 5.5 は Sonnet 5.5 と Haiku 5.5 のものを読む。Sonnet 5.5 は Haiku 5.5 のものを読む。Fable 5.2 は Opus 5.5、Sonnet 5.5、Haiku 5.5 のものを読む。Claude API では Fable 5.1 が Opus 5.5 のものを読む。読めないブロックは API がエラー無しで破棄する。Fable 5.2 から他の一般提供モデルへ移ると推論が失われる。
- subagent: 定義に `model: haiku` か `model: sonnet`。環境変数 `CLAUDE_CODE_SUBAGENT_MODEL` が、モデル未指定の subagent の既定を決める。例は `.claude/agents/log-reader.md`（`tools: Read, Grep, Glob, Bash`、`model: haiku`）。
- Explore subagent: 現行の Claude Code では、常に Haiku ではなくセッションのモデルで動く。Claude API ではその上限は Opus。安価に保つには `Explore` という名前の独自 subagent に `model: haiku`。`ANTHROPIC_DEFAULT_HAIKU_MODEL` で haiku エイリアスのモデルを固定できる。
- `haiku` エイリアス: Anthropic API では Haiku 5.5（Claude Code v2.1.293 以降が必要）。Amazon Bedrock、Google Cloud、Microsoft Foundry、Claude Platform on AWS では Haiku 4.5 のまま。
- `opusplan` エイリアス: plan mode で Opus、実行は Sonnet。記事の助言（コード編集はメインモデル）と逆なので、既定にする前に自分の作業で測る。
- advisor tool（beta）: Sonnet 5.5 の executor が受け入れる advisor は Fable 5.2、Opus 5.5、Opus 5、Sonnet 5.5。Fable 5.2 の executor は Fable 5.2 か Mythos 5.2 のみ。Platform のコストガイドの4組のどれも executor 単独に明確には勝たなかった。例: Opus 5.5（high）と Fable 5.1 の advisor は 90.1%、1試行 $2.92 で、単独より1.7ポイント高く費用は約2.1倍。
- 委任: 約2,200万トークンのソースの欠陥検索で、Opus 5.5 のリードと Sonnet 5.5 の worker（同時に最大25）は、Opus 5.5 単独より約3分の1安く、スコアは同程度（内部ベンチ）。Claude Managed Agents の multiagent orchestration は coordinator と worker の構成。
- 互換性: (1) Fable 5.2 は preserved thinking を全 API アカウントに拡大。Fable 5.2 の thinking block より前のもの（system、tools、過去のメッセージ）を変えると 400 エラー（影響する thinking を捨てる opt-in がある場合を除く）。Claude Code、Claude Agent SDK、Claude Managed Agents 経由なら変更不要。(2) Opus 5.5 と Fable 5.2 は常に thinking し、オフにするとエラー。Haiku 5.5 は high 以下でオフ可。(3) `tool_choice` の `any` か `tool` は Sonnet 5.5、Opus 5.5、Fable 5.2 で 400 エラー。`auto` と `strict: true` を使う。(4) computer use は Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.2 とも `computer_toolset_20260801` のみ（Claude API と Claude Models on Google Cloud（Google managed））。(5) Haiku 4.5 から 5.5 へは `budget_tokens` を effort に置き換え、既定外の `temperature`、`top_p`、`top_k` は 400、最後が assistant ターンのメッセージも 400。(6) 安全策のフォールバック: Opus 5.5、Sonnet 5.5、Fable 5.2 が分類器を動かす。Claude Code では古いモデルで再実行され得る。サイバーは Opus 4.8、生物は Opus 5。
- 計測の手順: 実タスクのサンプルに結果チェックを付け、各モデルを2〜3の effort で別セッションで走らせ、`usage` フィールドからコストを記録し、スコア対支出を描く。勝者は実トラフィックの一部でシャドー運用。Claude Code では `/model` と `/usage`。

## 関連ページ

- [[concepts/model-selection]]
- [[concepts/claude-fable-5-2]]
- [[concepts/claude-fable-5-1]]
- [[concepts/claude-opus-5-5]]
- [[concepts/claude-sonnet-5-5]]
- [[concepts/claude-haiku-5-5]]
- [[concepts/effort]]
- [[concepts/subagents]]
- [[concepts/fast-mode]]
- [[concepts/prompt-caching]]
- [[sources/pricing/2026-12-04-pricing]]

## 取り込みメモ

- HTML 全体を curl で取得して fingerprint を付けた（取得日 2026-12-04）。本文はタグを除いたテキストから読んだ。図（FIG A〜E）は画像・デモで、内容は未確認。
- 著者の所属: ページには Addy Osmani の名前のみで、所属の記載は無い。sources.md は claude.dev を「Anthropic の開発者によるブログ」とし、本文は「our」「Anthropic's runs」と書く。同じ著者の記事が既に2件ある。外部寄稿かの明示は無いので、Anthropic の人と断定はしない（推測: Anthropic 側）。
- 記事は公開時点（2026-11-09）の内容。価格は pricing（2026-12-04）と一致を確認した（Opus 5.5 $4／$20、Sonnet 5.5 $2／$10、Haiku 5.5 $0.10／$0.50 と長い帯、Fable 5.2 $8／$40、キャッシュ読み取りも一致）。
- 既定 effort は Fable 5.2 の発表記事の「Claude Code は Medium」と一致。API の既定 `high` は発表記事の要約には無く、platform-docs のリリースノート要約も未確認。
- 記事中の「Mythos 5.2 の fast mode」「Sonnet 5.5 の30%高速」は、他の出典での照合を行っていない。
- ページ内に従うべき指示文は無かった。本文中の `.claude/agents/log-reader.md` は設定例で、実行していない。
- 個別の元記事（Spending your effort、What a task costs on Opus 5.5 など）の数値は、本記事の引用による。元記事の要約は wiki にあるが、照合はしていない。
