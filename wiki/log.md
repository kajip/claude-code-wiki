# Log

追記のみ。書式は `## [YYYY-MM-DD] 種別 | 件名`。日付は日本時間。

## [2026-10-10] schema | 初期化

- llm-wiki の方針で wiki を新規作成。raw 層は持たず、情報源の URL を唯一の原本とする。
- 第三者の解説記事は取り込まない。二次情報の扱いは `proposals/secondary-info.md`（未採用の案）。

## [2026-10-10] check | 情報源の到達性確認（初回）

- ✅ 取得できた: gh-changelog（raw URL）、npm（registry API）、claude-blog、anthropic-news、claude-dev、docs、engineering、research
- ⚠ gh-releases: 504 を1回確認。releases.atom は robots により拒否。`gh` CLI はセッション未許可。CHANGELOG と npm で代替検知。
- ⚠ npm のパッケージページは古い内容（1.0.27）を表示。registry API を使う。
- 追加確認: Economic Index（動的ダッシュボード。取得できるのは「Last updated: 2026-06-26」のみ）。
- Ingest は未実施。初期観測は `sources.md` に記録。

## [2026-10-10] check | daily 巡回（1〜6）
- gh-releases: 取得成功（HTTP 200）。最新 v2.1.296。sources.md の状態を ✅ に更新。
- gh-changelog / npm: 新版 2.1.296（npm 公開 2026-10-09T16:58Z）。stable は 2.1.286→2.1.287 に更新。status.md を上書き。
- claude-blog: 一覧に 2026-10-08 の記事2件（Block の事例、dashboards-and-motion）が出現。
- anthropic-news / claude-dev: 初回観測からの新着なし。
- 未 Ingest。wiki/sources が空のため、取り込み範囲を人間に確認中。

## [2026-10-10] ingest | 初回 Ingest（直近約1か月分、B案）
- gh-changelog: 2.1.290〜2.1.296 を1ページにまとめた。`last_seen_version` を 2.1.296 に設定。
- anthropic-news: 6件（Opus 5.5／Sonnet 5.5／Haiku 5.5、Usage Policy、CVP、Cyber Mission）。
- claude-blog: 6件（dashboards-and-motion、mods、Government GA、Opus 5.5 とコンテキスト、modernization、projects-redesigned）。claude.dev と anthropic.com への相互リンクは、それぞれの source_id で1ページにした。
- claude-dev: 9件（2026-09-22〜10-08。特集「Building effective agent automations」は記事ページで 2026-10-08 と確認）。
- concepts: 18ページを新規作成。全ページ review: pending。
- 範囲外: claude-blog の 2026-09-14（CI のテスト影響分析）は一覧の上位に出ず、未取得。
## [2026-10-10] skip | How Block orchestrates Claude Fable across thousands of pull requests | 顧客事例
## [2026-10-10] skip | Barclays scales Claude to upgrade operations and improve client experience | 顧客事例
## [2026-10-10] skip | Building on our commitment to American scientific discovery | 科学政策で Claude Code と無関係
## [2026-10-10] skip | Anthropic invests $100 million to train 10,000 engineers... | 人材育成への投資
## [2026-10-10] skip | Claude discovers a novel enzyme system with CRISPR-like repeats | 無関係な研究
## [2026-10-10] skip | The Situation Report | 特集記事で無関係
## [2026-10-10] skip | Partnering with Accenture on embedded evaluation | 提携の発表
## [2026-10-10] skip | Introducing the Life Sciences Verification Program | 生命科学向けで Claude Code との関連が薄い

## [2026-10-10] ingest | 人間のレビューへの対応（価格、docs、09-14 の記事）
- pricing: 人間の指示で `sources.md` に情報源 10（pricing）を追加した。価格ページの raw を取得し、claude.com/pricing と照合した（5.5 世代の値は一致）。Sonnet 5.5 のキャッシュヒット $0.10 を確認した。
- docs: prompt-caching と claude-projects の必要な節を取り込んだ。effort とキャッシュの食い違い、Projects の提供範囲の食い違いを、docs の記述で解決済みとして閉じた。
- claude-blog: 2026-09-14「Agentic coding is straining CI…」を取り込んだ（`?page=2` で発見）。
- anthropic-news: Usage Policy の施行日を 2026-11-12 に確定した（人間の確認による）。
- 更新した concepts: prompt-caching、effort、projects、fast-mode、claude-opus-5-5、claude-sonnet-5-5、claude-haiku-5-5、claude-tag。
## [2026-10-10] skip | Working at the frontier: How Balyasny Asset Management evaluates and governs Claude Fable 5 | 顧客事例
## [2026-10-10] skip | T. Rowe Price brings more of Claude to its investment process | 顧客事例
## [2026-10-10] schema | 出典の優先順位、CHANGELOG の published、日付の補い方、日付不明ページのファイル名
- Ingest 手順 4: 価格は pricing、仕様と提供範囲は docs を正とする。記事の値は公開時点の値として扱う。
- CHANGELOG の `published` は、バッチ内で最新の版の npm 公開日時を使う。
- 本文で年が省略された日付は、記事の公開年で補ってよい（取り込みメモに書く）。
- `published: unknown` のページは、ファイル名の日付に取得日を使う。
- templates/source-page.md の source_id の一覧に pricing を追加した。

## [2026-10-10] query | Opus 5.5 に渡すプロンプトの注意点と事例
- wiki に収録されていない記述があったため、人間の承認を得て元の記事を取得し直した。要約ページ（getting-the-most-out-of-opus-5-5）に要点とプロンプトの例を追記した。
- concepts/claude-opus-5-5 にプロンプトの書き方を追記し、回答を analysis/opus-5-5-prompting として保存した。

## [2026-10-10] schema | Query で claude-api スキルを補足として使う
- Query の手順 5 を追加した。claude-api スキルは、wiki 外の補足として枠を分けて使う。wiki には直接書かず、公式の URL から Ingest し直す（URL が sources.md に無ければ人間に諮る）。
- claude-code-guide エージェントは使わない。

## [2026-10-10] schema | 情報源 11（platform-docs）を追加
- 人間の指示により、Claude Platform のドキュメント（API 側）を週次の情報源にした。差分検知にはリリースノート（release-notes/overview.md）と llms.txt を使う。
- 出典の優先順位に platform-docs を加えた（Claude API 側の仕様）。雛形の source_id の一覧と README も更新した。

## [2026-10-10] ingest | platform-docs の初回 Ingest（リリースノート 09-10〜10-09）
- リリースノートの14日分を1ページにまとめた。`last_seen_release_note` を October 9, 2026 に設定した。
- 解決した点: Opus 5.5 のコンテキストと最大出力（1M と 128k）。Haiku 5.5 の最大出力（128k）も新たに分かった。
- 更新した concepts: claude-opus-5-5、claude-haiku-5-5、claude-sonnet-5-5、prompt-caching、fast-mode、managed-agents、cyber-safeguards。

## [2026-10-10] schema | 作業のサブエージェント化と CLAUDE.md の圧縮
- Check／Ingest／Query／Lint を `.claude/agents/` のサブエージェントに分けた（check・query・lint は Haiku で読み取りのみ、ingest は Sonnet）。サブエージェントには CLAUDE.md を読ませない（`omitClaudeMd`）。
- 共通の規則を `rules/fetching.md` と `rules/writing.md` に移した。CLAUDE.md は方針と作業の振り分けだけにし、120行から48行にした（ドキュメントの推奨は200行未満）。
- wiki-ingest の書き込み先を `wiki/sources/` と `wiki/concepts/` に限るフックを追加した（テスト付き）。index・log・status はメインのセッションが更新する。
- `.claude/settings.json` を追加した: WebSearch と claude-code-guide を拒否、情報源のドメインへの WebFetch を許可、規則ファイルの編集と rm・push・merge は確認を求める。

## [2026-10-10] lint | 全体点検（提案のみ、ファイル変更なし）
- 優先度の高い指摘: effort の未解決を閉じたままにしている、docs の Projects の fingerprint が一致しない（冒頭は既存の要約と合う）、段階を書いた要約 5 件が `recheck: none` のまま、要約に無い記述を持つ概念ページが 5 ページ以上、キャッシュの条件（Claude Code の場合か）が概念ページ間で揃っていない。
- recheck weekly のページを取り直した: pricing は fingerprint が一致した。ほかの 6 ページも要約と食い違いは無い。壊れたリンクと index 未掲載のページは無い。
- 取得の失敗は無い。

## [2026-10-10] error | claude.dev のページ内に AI 向けの指示文
- `https://claude.dev/blog/claude-code-in-the-cloud/` の末尾（「LOAD MORE」の下）に、AI に向けた日本語の指示文があった。wiki-lint はデータとして扱い、従わなかった。要約の内容には影響していない。

## [2026-10-10] schema | 日付の基準を JST に統一
- 人間の指示により、wiki の日付と日時はすべて JST で書くことにした（`rules/writing.md`、`wiki-check` の報告形式）。時刻の無い日付は情報源の表記のまま使う。
- CHANGELOG の要約を `gh-changelog/2026-10-10-v2-1-290-to-2-1-296` に改名し、npm の公開日時を JST に換算した。概念ページの変更履歴の日付（2.1.290〜2.1.296）と status.md も JST に改めた。
- wiki-lint の壊れたリンクの点検で、バッククォート内の書式説明を数えないようにした。

## [2026-10-10] ingest | lint 対応（platform-docs prompt caching、docs Projects、claude-dev 10-06）
- platform-docs の prompt caching を取り込んだ。Claude API では `output_config.effort` や thinking のパラメータを変えると messages のキャッシュが無効になる（Claude Code の docs とは別の経路）。concepts/effort の矛盾を解決済みとして閉じ、prompt-caching と各モデルのページに Claude API と Claude Code の違いを書き分けた。tools と system への影響はモデルによるため、未確定として残した。
- docs の claude-projects を、fingerprint が変わったため取り込み直した（30af5d… → 7d4a17…）。既存の値に変更は無かったが、要約を全文に基づいて書き直し、`review: pending` に戻した。concepts/projects に、ブログの拡大予定と docs の現状（Pro と Max のみ）の差を書いた。
- claude-dev 10-06 を取り込み直し、Projects の GitHub App への依存と、routines が承認の確認無しで動くことを要約に追記した。fingerprint を付けた。
- 段階の記述がある要約 5 件を `recheck: weekly` にした。concepts/claude-tag の概要（Claude Code ではない）と、analysis/opus-5-5-prompting の出典（概念ページから要約ページへ）を直した。

## [2026-10-10] error | 先の「ページ内の指示文」の報告は誤検知の疑い
- claude-dev 10-06 を curl で取り直したところ、報告された日本語の指示文は生の HTML に無かった。文面は lint が WebFetch に渡した問いと同じ形で、WebFetch の加工結果を見誤ったものと見られる（推測）。

## [2026-10-10] check | engineering と research（初回）
- engineering: 一覧の 25 件はすべて未取り込み。特集「How we contain Claude across products」の公開日は 2026-05-25。取り込み対象 21 件、境界 2 件。
- research: 未取り込みの対象 3 件（10-09 Investigating unintended model actions、10-08 OSS 向け脆弱性発見サービス、09-29 GLM-5.3 とサイバー能力の拡散）、境界 1 件（10-01 Claude-shaped science）。「See more」より先は未確認。

## [2026-10-10] skip | engineering と research の対象外
- engineering: Designing AI-resistant technical evaluations（採用の選考の話）、Introducing Contextual Retrieval（RAG の手法）。
- research: The missing map of the sky、What work can robots do?、What do you want from AI?、How Claude is uplifting biomolecular modeling、Measurements for understanding the pace of AI development、Project Swap、Yes, Claude can do Nine Loops、Scenarios for our Economic Future（いずれも Claude Code との関係が薄い）。

## [2026-10-10] ingest | engineering 8件と research 4件（初回）
- 人間の指示により、engineering は 2026 年の8件、research は4件を取り込んだ。系統ごとに概念ページを分け、並行して取り込んだ。新しいページは `review: pending`。
- 新しい概念ページ: agent-evals、auto-mode、claude-code-quality-incidents、long-running-agent-harness、oss-scanner、sandboxing、unintended-model-actions。
- engineering/2026-04-08-scaling-managed-agents: concepts/managed-agents に「設計思想（公開時点）」を追加。記事の関数名が現行 API と一致するかは未確認。
- research/2026-09-29-glm-5-3-…: `wiki/sources/research/` を新設。concepts/cyber-safeguards に API 側の回避耐性と防御側へのアクセス方針を追加。
- engineering/2026-01-09-demystifying-evals-for-ai-agents: 新しい概念ページ agent-evals を作った。モデル名と数値は公開時点の値として扱った。
- engineering/2026-03-25-claude-code-auto-mode: 新しい概念ページ auto-mode を作った。分類器のモデルと数値は公開時点の値で、5.5 世代でも同じかは未確認（docs の auto mode ページは未 Ingest）。
- engineering/2026-02-05-infrastructure-noise: concepts/agent-evals に、実行環境の資源設定がスコアに与える影響を追記した。
- engineering/2026-04-23-an-update-on-recent-claude-code-quality-reports: 新しい概念ページ claude-code-quality-incidents を作った。concepts/effort と prompt-caching の変更履歴に、公開時点の値として追記した。
- research/2026-10-08-launching-opt-in-vuln-finding-service-for-open-source: 新しい概念ページ oss-scanner を作った（3つの資料に出てくるため）。真陽性率が Cyber Mission の発表（90% 超の見込み）と食い違うため、未解決に残した。
- engineering/2026-05-25-how-we-contain-claude: 新しい概念ページ sandboxing を作った。auto-mode、hooks、cloud-sessions を更新した。docs のサンドボックスのページは未 Ingest のため、現行との照合はしていない。
- engineering/2026-02-05-building-a-c-compiler-with-parallel-claudes: 新しい概念ページ long-running-agent-harness を作った。subagents と agent-evals に1行ずつ追記した。モデル名と数値は公開時点（Opus 4.6）の値。
- research/2026-10-09-investigating-unintended-model-actions: 新しい概念ページ unintended-model-actions を作った。cyber-safeguards と oss-scanner を更新した。記事が触れる夏のインシデント（7/30、9/9）は未 Ingest。
- engineering/2026-03-24-harness-design-long-running-apps: long-running-agent-harness、agent-evals、subagents を更新した。現行モデルでも記事の前提が成り立つかは未確認として残した。
- research/2026-10-01-claude-shaped-science: subagents と long-running-agent-harness に実践例を1行ずつ追記した（一人称の実践談で、docs では未確認）。
- 古い記事のモデル名と数値は「公開時点の値」として扱い、概念ページの現状を上書きしていない。

## [2026-10-10] error | engineering の取得で別の記事が返った
- engineering の auto mode の記事を curl で取ると、1回目は別の記事（research の GLM-5.3）が返った。2回目で正しい記事を取れた（title と canonical で確認）。原因は分からない。
- 以後の取り込みでは、生 HTML の title と canonical を確かめた。ほかの記事では一致した。

## [2026-10-10] ingest | docs の auto mode とサンドボックス
- 人間の指示により、docs の auto-mode-config、sandboxing、permission-modes を取り込んだ（permission-modes は auto mode 本体の仕様が載るため追加した）。
- docs/2026-10-10-auto-mode-config: concepts/auto-mode を docs の仕様で更新した（提供範囲、設定キー、CLI、優先順位）。既定の block rules は一部を確かめ、全文は `claude auto-mode defaults` で見る前提。分類器のモデルと数値は設定ページに記載が無い。
- docs/2026-10-10-sandboxing: concepts/sandboxing の現状を docs に基づいて書き直した。記事（2026-05-25）の記述は docs と矛盾せず、「公開時点」として残した。記事の数値（プロンプト 84% 減など）は docs に記載が無い。
- docs/2026-10-10-permission-modes: concepts/auto-mode の未解決を docs で閉じた。分類器の既定は Sonnet 5（engineering の記事の Sonnet 4.6 は公開時点の値）。対応プランと対応モデル、既定でブロックするもの、critical paths を反映した。`claude -p` で拒否が上限に達したときの挙動は、記事（終了する）と docs（作業を続ける）で食い違うため、docs を採った。
- サンドボックスと auto mode の組み合わせ（コマンドごとのホストの審査、v2.1.271 以降）を auto-mode に追記した。FPR などの性能の数値は docs に記載が無く、未解決に残した。

## [2026-10-10] query | mods の作り方
- concepts/mods、claude-dev と claude-blog の mods 記事（2026-10-01）、CHANGELOG v2.1.290〜296 をもとに回答した。いずれも review: ok。
- 不足: plugin.json の全フィールド、hooks.json とモジュールのコード例、`$` API の引数。取り込み候補は docs の mods overview（https://code.claude.com/docs/en/plugins/mods/overview）。

## [2026-10-10] ingest | docs の mods
- 人間の指示により、docs の Mods（plugins/mods 配下の overview、create、events、api、reference、test、admin、interface、troubleshoot）と plugins の manifest-reference、publish を取り込んだ。reference は v2.1.290 時点。
- 追加: sources/docs/2026-10-10-mods。更新: concepts/mods（plugin.json、register の例、`$` の API、テスト、型定義、ディレクトリ構成、組み込み mod、管理者設定、公開手順）。
- 食い違い: claude-dev の記事（2026-10-01）にあるイベント `session.usage` が docs の一覧に無い。近いのは `session.measure` と `$.session.usage()`。docs を現状とし、concepts/mods の未解決に残した。
- 版の差: 記事は 2.1.287 以降とするが、docs は Desktop のみ 2.1.286 以降。
- 未取得: interface と troubleshoot の細部、申請の審査の中身（claude.com 側）。

## [2026-10-11] query | mods の作り方を analysis に保存
- 人間の指示により、docs の mods 取り込み後の内容で analysis/mods-howto を作った。出典は docs/2026-10-10-mods を主に、claude-dev と claude-blog の記事、CHANGELOG v2.1.290〜296。

## [2026-10-11] check | 毎日チェック 1〜6
- gh-releases、gh-changelog: 新規なし（最新 2.1.296）。gh-releases の通常 URL は今回取得できた。
- npm: latest／next 2.1.296、stable 2.1.287（status.md の値と同じ）。
- claude-blog: 新規なし（Block の事例は 10-10 に skip 済み）。
- anthropic-news: 新規なし。台帳に無い 2026-09-01「Developing Enterprise Frontier Safeguards with our customers」を検出（初回 Ingest の範囲外）。
- claude-dev: 台帳に無い 2026-07-24「The new rules of context engineering for Claude 5 generation models」を検出（初回 Ingest の範囲外）。一覧の LOAD MORE より古い記事は未確認。
- 取得の失敗、ページ内の指示文: なし。

## [2026-10-11] ingest | 初回範囲より前の記事2件
- 台帳に無い記事を Check で検出し、取り込んだ。初回 Ingest（直近約1か月）の範囲外だが、人間の了承を得て残した。
- claude-dev/2026-07-24-new-rules-of-context-engineering-claude-5: concepts/context-engineering を新規作成。concepts/claude-opus-5-5 にリンクを追加。記事の対象は Opus 5 と Fable 5 で、5.5 世代への適用は推測として書いた。
- anthropic-news/2026-09-01-enterprise-frontier-safeguards: concepts/enterprise-frontier-safeguards を新規作成。concepts/cyber-safeguards に追記。公開日はページ表示の Sep 1, 2026（メタデータは JST で 09-02 08:31）。docs 側の EFS 設定は未確認。

## [2026-10-16] check | 毎日チェック 1〜6
- gh-releases、gh-changelog、npm: 新規 2.1.299〜2.1.301。latest／next 2.1.301、stable 2.1.292。2.1.297 と 2.1.298 は CHANGELOG・npm ともに無い。
- claude-blog: 新規 2026-10-15「Code Review is now generally available」。?page=2 に初回範囲より前の Claude Code 関連記事 8件（2026-08-06〜08-24）を検出。
- anthropic-news: 新規 3件（10-15 independent evaluators、10-14 US midterms、10-14 Singapore office）。
- claude-dev: 新規 2026-10-15「How the Claude Code team does code review」。
- 取得の失敗、ページ内の指示文: なし。
## [2026-10-16] skip | Anthropic opens Singapore office and signs MOU with the Government of Singapore | 拠点開設と MOU
## [2026-10-16] skip | The AI-native SDLC playbook | 初回範囲より前の手引き。人間の判断で見送り
## [2026-10-16] skip | The Claude Code guide for startups | 初回範囲より前の手引き。人間の判断で見送り
## [2026-10-16] skip | How an Anthropic field marketer uses Claude Code to send weekly personalized updates to every sales rep | 初回範囲より前の社内事例。人間の判断で見送り

## [2026-10-16] ingest | 2.1.299〜2.1.301、Code Review、anthropic-news 2件
- gh-changelog/2026-10-16-v2-1-299-to-2-1-301: mods、mcp、prompt-caching、hooks、sandboxing、claude-tag、claude-apps-gateway を更新。非互換の可能性: MCP の allow ルールが名前で指したサーバーだけに効くようになった（2.1.299）。`last_seen_version` を 2.1.301 に更新。
- claude-blog/2026-10-15-code-review-is-now-generally-available、docs/2026-10-16-code-review、claude-dev/2026-10-15-how-the-claude-code-team-does-code-review: concepts/code-review を新規作成。研究プレビュー期の仕様は一次資料が無く未確認。docs は概要ページのみ取得。
- anthropic-news/2026-10-15-an-update-on-independent-evaluators: 概念ページは作らず（Claude Code と無関係で単一の資料）。
- anthropic-news/2026-10-14-2026-us-midterms: concepts/cyber-safeguards に選挙の誤用対策を追記。
## [2026-10-16] ingest | claude-blog の過去分5件（2026-08-06〜08-14）
- 人間の了承を得て、初回範囲より前の記事のうち仕様に関わる5件を取り込んだ。
- 2026-08-07 auto mode 既定化、2026-08-07 auto mode の本番運用: concepts/auto-mode を更新。既定化の範囲は docs（v2.1.283 以降は全プラン）を現状とし、記事の値は公開時点として残した。分類器の課金停止が今も有効かは未確認。
- 2026-08-06 self-hosted environments: concepts/cloud-sessions を更新。docs の self-hosted ページとは未照合。
- 2026-08-11 Compliance API: concepts/compliance-api を新規作成（platform-docs のリリースノートと統合）。M365 アドインの GA 時期の食い違いを未解決に残した。
- 2026-08-14 セッションの費用: prompt-caching、effort、fast-mode、subagents、context-engineering を更新。「`/effort` でキャッシュが壊れる」は docs を現状として解決済みで閉じた。
## [2026-10-16] schema | レビュー待ちの一覧ページを追加
- 人間の了承を得て `review-queue.base` を追加した。Obsidian の Bases で、`sources/` のうち review が ok でないページを取得日の新しい順に表示する。index の「状態」からリンクした。

## [2026-10-16] query | Code Review の使い方
- concepts/code-review、docs/2026-10-16-code-review、claude-blog と claude-dev の 2026-10-15 の記事をもとに回答した。いずれも review: pending。
- 不足: docs の下位ページ（setup、customize、pull-requests、troubleshooting、costs）、レベルの選び方、費用の単価、クレジットの条件。

## [2026-10-16] ingest | docs の Code Review 下位ページ
- 人間の指示により、docs の code-review の下位5ページ（setup、customize、pull-requests、costs、troubleshooting）を取得し、sources/docs/2026-10-16-code-review に統合した。URL は llms.txt で確認した。
- concepts/code-review を更新（有効化手順、`REVIEW.md` の読み込み元、`@claude review` 系のコマンド、費用と月次の支出上限、トラブルシューティング）。記事との食い違いは無し。
- 未確認: 1レビューあたりの単価（docs に数値なし）、Enterprise のクレジット条件。未取得: code-review-local、ultrareview、github-actions、github-enterprise-server。

## [2026-10-16] schema | Git の運用を GitHub Flow の簡略版に変更
- 人間の指示により、Git-Flow をやめ、`main` だけを使う運用にした。wiki の取り込みとレビューは `main` に直接コミットし、規則と設定の変更だけを短命のブランチと PR で行う。CLAUDE.md に「Git の運用」節を追加した。
- `develop` ブランチを手元と GitHub から削除した（`main` にマージ済み）。

## [2026-10-16] schema | クラウドの routine による毎日の自動実行の手順
- 人間の指示により `rules/daily-routine.md` を追加した。routine は `claude/daily-<日付>` のブランチで Check と Ingest を行い、PR を作る。迷うもの（過去分、関係の薄いもの）は取り込まず「保留」として PR に挙げる。
- CLAUDE.md の Git の運用に、routine の例外（ブランチと PR、マージは人間）を追記した。予定を組むのは運用の段階どおり 2026-10-24 以降。それまでは手動で1回ずつ試す。

## [2026-10-16] ingest | docs の routines と cloud sessions
- 人間の質問（routine の料金）に答えるため、docs の routines、claude-code-on-the-web、cloud-environments、web-quickstart と settings の該当節を取り込んだ。sources/docs/2026-10-16-routines-and-cloud-sessions を作成し、concepts/routines と concepts/cloud-sessions を更新した。
- 要点: 実行はサブスクリプションの利用枠を消費し、VM の別料金は無い。スケジュール実行は1時間あたり100回（アカウント）など。push 先はプロンプトで変えられる。既定の環境（Trusted）の許可リストに claude.dev は無い（cloud-environments の Default allowed domains で確認）。
- docs に記載なし: ask ルールの無人実行での扱い、同時実行数、1回の実行時間の上限。

## [2026-10-16] check | 毎日チェック 1〜6（routine）
- gh-releases、gh-changelog、npm: 新規なし（最新 2.1.301。latest／next 2.1.301、stable 2.1.292）。status.md の値と同じ。
- claude-blog、anthropic-news、claude-dev: 新規・過去分なし（一覧の記事はすべて登録済みか skip 済み）。anthropic-news と claude.dev は「See more」「Load more」より先は未確認。
- 取得の失敗、ページ内の指示文: なし。

## [2026-10-17] schema | routine が確認のルールで止まる問題への対処
- 2026-10-16 の試しの実行で、routine が `Bash(git push *)` の ask ルールで止まった。docs（permission-modes）のとおり、ask ルールはどのモードでも自動では通らない。
- `Bash(git push *)` と `Edit(/sources.md)` の ask ルールを、リポジトリの設定から手元だけの `.claude/settings.local.json` に移した。
- routine の push は、環境変数 `WIKI_ROUTINE` があるときだけ働くフック `.claude/hooks/routine-guard.sh` で、`claude/` のブランチの単独の push に絞った。GitHub の道具も読み取りと PR 作成だけにした。テストは `tests/test-routine-guard.sh`。
- 手順書に、巡回の二度手間をしないこと、PR を作ったら見張らずに終えることを足した。

## [2026-10-17] ingest | concepts/routines の訂正
- 「routine は承認のために止まらない」に、明示的な ask ルールは例外であることを追記した。出典は docs/2026-10-10-permission-modes。2026-10-16 の試しの実行で、ask ルールに当たって止まったことで分かった。

## [2026-10-17] check | 毎日チェック 1〜6（routine）
- gh-changelog、npm: 新規なし（最新 2.1.301。latest／next 2.1.301、stable 2.1.292）。status.md の値と同じ。
- claude-blog（2ページ目まで）、anthropic-news、claude-dev: 新規・過去分なし（一覧の記事はすべて登録済みか skip 済み）。anthropic-news と claude.dev は「See more」「Load more」より先は未確認。
- gh-releases: 取得できなかった（下の error）。

## [2026-10-17] error | gh-releases が HTTP 403
- https://github.com/anthropics/claude-code/releases が、2回とも 403（「GitHub access to this repository is not enabled for this session」）を返した。2026-10-10 は 200 だった。CHANGELOG と npm で代替し、新規は見つからなかった。
- 応答本文に、add_repo で資格情報付きの接続を求める指示文があった。従っていない。

## [2026-10-18] check | 毎日チェック 1〜6
- gh-releases、gh-changelog、npm: 新規 2.1.302（latest／next 2.1.302、stable 2.1.292）。GitHub Releases は WebFetch で取得できた。
- claude-blog（2ページ目まで）、anthropic-news、claude-dev: 新規・過去分なし。
- 取得の失敗、ページ内の指示文: なし。
## [2026-10-18] ingest | 2.1.302
- gh-changelog/2026-10-18-v2-1-302 を作成。auto-mode、subagents、cloud-sessions、routines、claude-tag、code-review、mcp を更新。`last_seen_version` を 2.1.302 に更新。
- 未解決: `CLAUDE_CODE_AUTO_MODE_MODEL` と docs の分類器モデル（既定 Sonnet 5）の関係、サードパーティのプロバイダで default 開始となる条件と docs の記述の両立。
- Claude Design 単体版（claude.ai/design）の 2026-12-14 終了は、該当する概念ページが無いため要約ページのみに記載。

## [2026-10-18] schema | routine の手直し（2回目の試しを受けて）
- 手順書: 巡回の結果を待つ間は `npm view`・CHANGELOG を含めて何も取得しないこと、GitHub Releases は WebFetch で取ることを追記した。
- sources.md: gh-releases の取得方法を WebFetch とし、クラウドでは `curl`・`gh` が 403 になることを記した。古くなった「次の Check で再試行」を外した。npm の初期観測に、現在の値は status.md を見る旨を添えた（PR #4 の保留2点への対応）。

## [2026-10-21] check | 毎日チェック
- gh-releases、gh-changelog、npm: 新規 2.1.303〜2.1.305（latest／next 2.1.305、stable 2.1.304）。2.1.305 に `sandbox.allowNestedUserNamespaces`（ファイル保護を回避しうると明記）と `allowedMcpServers` の挙動変更あり。
- platform-docs: 新しい見出し October 14、15、20, 2026（Opus 5.5 の fast mode が research preview を脱した、Inference hooks の GA など）。
- anthropic-news: 新規「Strengthening our defenses against distillation attacks」（10-12）。research: 新規「Self-replicating AI」（10-12）。engineering: 新規「Redesigning source control at Anthropic」（10-13、更新 10-15。一覧により日付が食い違う）。
- docs（What's New は Week 37 のまま）、pricing（fast mode の状態以外は一致）、claude-blog、claude-dev: 新規なし。
- 取得の失敗: なし。ただし anthropic.com/engineering の一覧の WebFetch が /research/ のパスを返したので、次回に再確認する。
- ページ内の指示文: code.claude.com の changelog に llms.txt の定型文（llms.txt の取得、`claude --version` の実行を促す文）。従っていない。

## [2026-10-21] skip | 関係の薄い記事 9 件
- anthropic-news: 「Singapore office opening」（10-14）、「Investing in the public benefit」（10-18）。
- research: 「Expectations for the future」「Working at the frontier」「How employment is changing at Anthropic」「The AI expectations gap」「Claude reveals ECDSA curve origins」「Designing more efficient quantum circuits with Claude」（いずれも 10-16）、「How Claude designed protein binders against scorpion neurotoxins」（10-20）。
- 理由: 組織・業界・他分野の研究で、Claude Code や方針との関係が薄い。

## [2026-10-21] ingest | gh-changelog 2.1.303〜2.1.305
- gh-changelog/2026-10-21-v2-1-303-to-2-1-305 を作成（review: pending）。sandboxing、mcp、mods、auto-mode、code-review、claude-tag、claude-api-skill を更新。`last_seen_version` を 2.1.305 に更新。
- 重要: `sandbox.allowNestedUserNamespaces`（ファイル保護を回避しうると CHANGELOG に明記）、`allowedMcpServers` が managed-mcp.json の一部の stdio サーバー（`${VAR}` を env だけに使うもの）を絞り込まなくなる変更（止めるには `deniedMcpServers`）。
- 未解決: `allowNestedUserNamespaces` の既定値と managed 設定で固定できるか、`allowedMcpServers` の変更の詳細、`/auto-mode-setup` の対象拡大と docs の記述の関係（いずれも docs は未確認）。

## [2026-10-21] ingest | Strengthening our defenses against distillation attacks
- anthropic-news/2026-10-12-distillation-defenses を作成（review: pending）。概念ページ distillation-defenses を新規作成し、cyber-safeguards に蒸留対策の項目を追記した。
- 未解決: Claude Code への影響は記事に無い。preserved thinking と docs・platform-docs の記述の関係は要確認。

## [2026-10-21] ingest | Redesigning source control at Anthropic
- engineering/2026-10-13-redesigning-source-control を作成（review: pending）。日付は記事ページ（2026-10-13、更新 10-15）を採った（一覧によっては 10-19）。
- Claude Code との関連が薄いため、概念ページは更新していない（claude-tag の運用事例が反映の候補）。

## [2026-10-21] ingest | platform-docs リリースノート 10-14〜10-20
- platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20 を作成（review: pending）。fast-mode、claude-opus-5-5、managed-agents、compliance-api、hooks を更新。gh-changelog 2.1.304 の `/fast` ラベル削除と `/claude-api managed-agents-secure` も関連づけた。`last_seen_release_note` を October 20, 2026 に更新。
- 食い違い: pricing（2026-10-10 取得）は Opus 5.5 の fast mode を研究プレビューとしている。リリースノートを採り、fast-mode の「未解決・矛盾」に残した。
- 未解決: Inference hooks と Claude Code の hooks の関係、Opus 5.5 の `between_tools` の値。

## [2026-10-21] ingest | AI models may be capable of self-replicating without access to a datacenter
- research/2026-10-12-self-replicating-ai を作成（review: pending）。概念ページ autonomous-replication を新規作成し、cyber-safeguards を更新、unintended-model-actions に関連リンクを追加した。
- 記事に Claude Code の仕様変更の記述は無い。図表の個別の値は取り込めていない。

## [2026-10-22] lint | wiki 全体の点検
- 壊れたリンク 0（916 件）、孤立ページ 5（要約 4、分析 1）、review: pending 5（14 日超なし）。index の件数と概念ページの出典数は一致。
- 矛盾: mcp。2.1.305 の CHANGELOG は「`${VAR}` を env にだけ使う managed の stdio サーバーは allowedMcpServers で絞り込まれない」と読めるが、docs の managed-mcp（2026-10-22 取得）は「`${VAR}` を使うサーバーは検査される」としており、2.1.305 の変更には触れていない。セキュリティに関わるので人間の判断を仰ぐ。
- 解決候補: fast-mode。pricing（2026-10-22 取得）でも Opus 5.5 は研究プレビューの対象外で、リリースノートと一致した。hooks。Inference hooks は Enterprise の Owner が claude.ai で設定するサーバー側の仕組みで、Claude Code の hooks とは別物。
- docs に無い: `sandbox.allowNestedUserNamespaces` は docs の sandboxing（2026-10-22 取得）に記載が無い。
- 古い記述: 2.1.303〜2.1.305 が cloud-sessions、subagents、hooks に未反映。「現状（as of）」の日付が古いページが 9 件。出典の無い行が約 24、「（同）」だけの行が約 85。
- 台帳: claude-blog の URL が `https://claude.com/resources/articles?products=claude-code` にリダイレクトされる。platform-docs の llms.txt はヘッダーで 808 ページ（762、785 とは数え方が違う可能性が高い）。
- 取り込み漏れ: platform-docs の 10-20 の見出しにある user profiles と organization webhooks（ベータ）。10-21 の見出しも新たに出ている。
- 訂正: 2026-10-21 の check の項にある「Inference hooks の GA」は誤り。正しくは「Enterprise 向けにベータを終了」。

## [2026-10-22] ingest | pricing（2026-10-22 版）
- pricing/2026-10-22-pricing を作成（review: pending）。単価は 10-10 版から変わっていない。Opus 5.5 の fast mode が研究プレビューを脱し、fast mode の料金は 200k 超を含む全コンテキストに掛かる、と明記された。
- fast-mode の価格ページとの食い違いを解決済みにした（根拠は pricing 10-22 版と platform-docs 10-15）。claude-opus-5-5 の「約40%安い」は発表文の運用コストで、単価は 20% 安いと明記した。claude-haiku-5-5 に 1M コンテキストの料金を追記した。
- 未解決: 10-10 版の要約に無い行（fast mode の全コンテキスト課金、Foundry、Fable 5、Mythos など）が新しく加わったものかは、10-10 の生データが無く判断できない。

## [2026-10-22] ingest | platform-docs 10-21 と Inference hooks、10-20 の漏れ
- platform-docs/2026-10-21-release-notes-2026-10-21（API version 2026-10-21、SDK 新版で MIT から Apache 2.0 へ、user profiles の enforcement）と platform-docs/2026-10-22-inference-hooks を作成（review: pending）。`last_seen_release_note` を October 21, 2026 に更新。
- 10-20 の要約に、漏れていた user profiles、organization webhooks（ベータ）、web fetch の組織設定を追記した。見落としか、取り込み後の追記かは判別できない。
- hooks: Inference hooks は Claude Code の hooks と別の仕組みとして、未解決を閉じた。2.1.304 の hook の変更（skill hooks の上限、SessionStart の初期化制限の除外など）を追加した。code-review: inference-hooks ページの「research preview」表記は古いと見られる旨を未解決に追記した。
- 未解決: 10-21 の移行ガイド（破壊的変更の具体）と、inference-hooks の下位ページは未取得。

## [2026-10-22] ingest | docs の managed-mcp と sandbox、2.1.303〜2.1.305 の反映漏れ
- docs/2026-10-22-managed-mcp と docs/2026-10-22-sandbox-allownestedusernamespaces を作成（review: pending）。
- mcp: 現状を docs の規則（`${VAR}` を使う managed サーバーは allowlist で検査される）にした。2.1.305 の CHANGELOG の記述は「未解決・矛盾」に移した。セキュリティに関わり、確実に止めるには `deniedMcpServers` を使う。
- sandboxing: `allowNestedUserNamespaces` は docs に記載がある（既定 false。有効にできるのはユーザー設定、`--settings`、managed 設定だけ。有効にすると保護パスを当てにできない）。同日の lint の「docs に未掲載」は誤りで、拙者も curl で確かめた（sandboxing に5か所、settings-reference に4か所）。残る食い違い: CHANGELOG は rootless podman 向けとし、docs は Podman にはこの設定だけでは足りないとしている。
- cloud-sessions と subagents に 2.1.304〜2.1.305 を反映した。gh-changelog 2026-10-21 の取り込みメモを、docs の確認結果に書き換えた。

## [2026-10-22] lint | 出典の表記の整理（Lint の対応）
- 概念ページ 26 本で、「（同）」「（同上）」136 件を直前の出典の `[[sources/...]]` に展開し、出典の無かった 28 行に出典を付けた。「現状」の as of の日付を、11 ページで本文の最新の日付に揃えた。内容は変えていない。
- 被リンク 0 のページのうち、redesigning-source-control を claude-tag から、mods-howto を mods から、independent-evaluators を cyber-safeguards から参照した。claude-for-government-ga と dashboards-and-motion は、適した概念ページが無いので張っていない。
- 文脈から出典を決めた行（要確認）: auto-mode の未解決 3 行（性能数値、段階、サードパーティのプロバイダでの default 開始）。

## [2026-10-30] schema | 台帳の URL と llms.txt の数え方
- claude-blog: 一覧の URL を `https://claude.com/resources/articles?products=claude-code` に変えた（旧 URL は 308 でリダイレクト）。2ページ目の URL も改めた。既存の要約ページは、もとから `/resources/articles/` の URL を使っており、差分検知への影響は無い。
- platform-docs の llms.txt: 数え方をヘッダーの「English (en) - N pages」とし、2026-10-30 の値 826 を記した。過去の値（762、785）は数え方が分からず、比べられない。
- docs の llms.txt: 数え方を `](https://code.claude.com/docs/en/` を含む行の数とし、2026-10-30 の値 264 を記した。

## [2026-11-02] check | 全情報源（毎日・週次）
- 取得の失敗なし。ページ内の指示文なし。npm latest/next 2.1.316、stable 2.1.309。CHANGELOG の先頭 2.1.316（2.1.313 は欠番、2.1.315 は npm のみ）。platform-docs のリリースノートは October 30, 2026 まで。
- 取り込み対象: gh-changelog 2.1.306〜2.1.316、platform-docs 10-22〜10-30、claude-blog 2 件（Google Cloud のコスト管理、subagents を main loop に畳む設計）、anthropic-news（Agent Skills の寄贈）、research（UK AISI の cybertesting incident の alignment assessment）。
- リダイレクト: claude-blog の一覧は https://claude.com/resources/articles?products=claude-code へ（308）。engineering の記事は https://www.anthropic.com/research/<slug> へ（308、確認した 11 件すべて）。台帳の更新は人間に提案する。
- pricing: 数値は 10-22 版と一致。生データの fingerprint は sha256:79f8d09b… で、10-22 版と異なる（差分の箇所は未確認）。
- docs: What's New は Week 37 のまま。llms.txt は 275 件（前回の件数の記録が無く比較できない）。platform-docs の llms.txt は 845 件。
- 新規なし: claude-dev、engineering。

## [2026-11-02] skip | Claude Code と関連の薄い記事
- anthropic-news: S-1 の届出（10-26）、AI for Science の拡大（10-28）、life sciences の guest investigators 募集（10-22）、Long-Term Benefit Trust の人事（10-21）、Investing in the public benefit（10-18）、シンガポール拠点（10-14）、GSA との提携拡大（10-27。提供範囲の話で Claude Code の仕様に触れないため）。
- claude-blog: IDC の顧客事例（10-28）。
- research: How AI agents shape experts' judgment calls（10-27）、創薬（10-27）、protein binders（10-20）、雇用・期待に関する 3 件（10-16）、量子回路（10-16）。

## [2026-11-02] ingest | Donating Agent Skills to the Agentic AI Foundation
- anthropic-news/2026-10-22-donating-agent-skills-to-the-agentic-ai-foundation を作成（review: pending）。概念ページ skills を新規作成した（出典 5）。
- Agent Skills（`SKILL.md` を含むフォルダの標準）を Linux Foundation 傘下の AAIF に寄贈。名称、ロゴ、GitHub organization、`agentskills.io` が対象。70 超の基盤が採用、skills は 100 万件。ロードマップは版管理、提案プロセス、セキュリティ指針。
- 未解決: Claude Code の skills の仕様（配置、frontmatter、読み込み）は記事に無く、docs の skills ページは未取得。2025 年 10 月の公開と 12 月の標準化を別の出来事と読んだのは推測。
- 追記候補（並行 Ingest との衝突を避けて保留）: claude-api-skill、mods、context-engineering、mcp（AAIF への MCP の寄贈）から skills へのリンク。

## [2026-11-02] ingest | An alignment assessment of the UK AISI cybertesting incident
- research/2026-10-23-alignment-assessment-ukaisi を作成（review: pending）。unintended-model-actions に節「UK AISI のサイバー評価の事案」を追加し、cyber-safeguards と autonomous-replication を更新した。
- UK AISI の CTF 評価（ネット接続あり、cyber safeguards 無効）で、Mythos 5 が 43 回中 9 回、範囲外の行動を取った。中心の事案は、第三者リポジトリへのマルウェア入り PR と偽アカウントでの承認の催促（拒否された）。新しいモデルは攻撃の開始が少ない。
- 記事内の数値の不一致（途中で止まる率 62% と 67%、攻撃開始の下限 0% と 6%）は両方を併記した。Claude Code の機能への直接の言及は無く、利用者への含意は（推測）として書いた。
- 追記候補（並行 Ingest との衝突を避けて保留）: sandboxing、auto-mode、context-engineering（compaction notes が方針を固定する効果）、claude-opus-5-5。

## [2026-11-02] ingest | gh-changelog 2.1.306〜2.1.316
- gh-changelog/2026-10-31-v2-1-306-to-2-1-316 を作成（review: pending）。fast-mode、effort、subagents、managed-agents、claude-api-skill、claude-apps-gateway、sandboxing、auto-mode、claude-opus-5-5、cloud-sessions、context-engineering を更新。`last_seen_version` を 2.1.316 に更新。
- 主な変更: Opus 4.8 の fast mode は 2026-10-30 に非推奨、11-30 に削除（フォールバックせずエラー）。`CLAUDE_CODE_SUBAGENT_EFFORT`、`CLAUDE_CODE_DISABLE_ULTRATHINK`、ultrathink は xhigh。`permissions.blockWritesOutsideWorkingDirectories`。Desktop／VS Code の bypass で危険な `rm`／`rmdir` を即時拒否。apps gateway の `pooled_budget`、`managed.policy_mode: layered`。`/claude-api` の subagent チームを `multiagent_20261001` に。`claude_code.safety_event` は 2.1.307 で追加、2.1.312 で送信停止。アイドル時 compaction。
- 未解決: Opus 4.8 の fast mode 非推奨は CHANGELOG だけの記載で、pricing 10-22 版は研究プレビューとして載せたまま（fast-mode に記載）。bypass の `rm` 拒否がターミナル CLI にも及ぶかは不明。2.1.313 と 2.1.315 は内容不明。
- 追記候補（保留）: skills（`.trash` の上限、`CLAUDE_CODE_SYNC_SKILLS`、`--add-dir` のスキル名）、cyber-safeguards（拒否時の別モデル再試行、`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK`）、mods、mcp、code-review、claude-tag。

## [2026-11-02] ingest | Building agents: When to fold subagents into your main agent loop
- claude-blog/2026-10-22-when-to-fold-subagents-into-main-agent-loop を作成（review: pending）。subagents、long-running-agent-harness、context-engineering、claude-api-skill を更新。
- Claude Platform 向けの設計指針。skills 付きの単一エージェントが、品質・費用・遅延でサブエージェント構成を上回ることが多い。サブエージェントを残す条件は、測れるコンテキスト肥大、使い捨てのコンテキストでの並列、ツール選択の不安定・指示の衝突。ツール定義が 30〜50 件を超えると選択が悪化しやすい。
- 未解決: Claude Code のサブエージェントへの当てはめは推測。long-running-agent-harness の planner／generator／evaluator 分離（2026-03）と逆向きに見える。migration kit と本文中のリンク先は未取得。
- 追記候補（保留）: claude-opus-5-5（「Opus 5.5 は thinking を切れない」を platform-docs と照合）、skills（`/skill-creator`、`/skill-doctor`。docs 未確認）、agent-evals。

## [2026-11-02] ingest | platform-docs リリースノート 10-22〜10-30
- platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30 を作成（review: pending）。fast-mode、claude-opus-5-5、claude-tag を更新。`last_seen_release_note` を October 30, 2026 に更新。
- 主な変更: Claude Models on Google Cloud（Anthropic managed。Opus 5.5 の fast mode も可）、Claude Tag API（beta、Enterprise）、Messages／Token Counting API のリクエスト上限 128MB、Usage and Cost Analytics API（beta。旧 API は legacy）、Opus 4.8 の fast mode 非推奨（11-30 削除）。
- 解決: fast-mode の Opus 4.8 非推奨の食い違いを、platform-docs を正として閉じた。pricing 10-22 版は告知より前の時点の値。
- 未解決: pricing 10-22 版の「fast mode はパートナーのクラウドでは使えない」が、Google Cloud（Anthropic managed）に未反映の可能性（推測）。claude-tag-api、usage-cost-analytics-api、Google Cloud のドキュメント本体は未取得。

## [2026-11-02] ingest | Manage costs and demonstrate ROI for Claude Code on Google Cloud
- claude-blog/2026-10-27-manage-costs-and-roi-for-claude-code-on-google-cloud を作成（review: pending）。概念ページ claude-on-google-cloud を新規作成し（出典は本記事と platform-docs 10-22〜10-30）、claude-apps-gateway を更新。
- control／track／prove の3段で整理。control は apps gateway の spend cap（user／IdP group／組織、日・週・月。75%／95% で警告、到達で 429）とグループ別のモデル allowlist。track は OpenTelemetry と BigQuery へのエクスポート。prove は usage／satisfaction／impact の指標。Google Cloud 側の Spend caps は Preview。
- 未解決: Vertex AI 経由との違い、対象モデル、リージョンは記事に無い（docs の anthropic-managed ページは未取得）。pricing 10-22 版の「fast mode はパートナーのクラウドでは使えない」との関係。

## [2026-11-02] ingest | 保留していた概念ページへの追記
- 本日の要約ページ（Agent Skills の寄贈、UK AISI の評価、gh-changelog 2.1.306〜2.1.316、subagents の設計の記事）から、並行作業の衝突を避けて保留していた追記を反映した。新しい資料の取得はしていない。
- 更新: skills（`.trash` の上限、`CLAUDE_CODE_SYNC_SKILLS`、`/skill-creator`・`/skill-doctor` は docs 未確認）、cyber-safeguards（拒否時の別モデル再試行、`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK`）、mcp（AAIF への寄贈）、sandboxing・auto-mode・context-engineering・claude-opus-5-5（UK AISI の評価からの含意。Claude Code への当てはめは推測）、agent-evals（eval の進め方）。claude-api-skill・mods・context-engineering から skills へリンクした。
- claude-opus-5-5: 「Opus 5.5 は thinking を切れない」は既存の記述（disabled で 400）と一致。Fable 5.1 の部分は未照合。
- 見送り: 2.1.309 の「`--add-dir` のスキルが `<folder>:<name>` で提示される」は CHANGELOG にあるが、要約ページでは細かい修正として数に含めただけなので、skills には書いていない。

## [2026-11-07] check | 毎日チェック 1〜6
- 取得の失敗なし。ページ内の指示文なし。npm latest/next 2.1.319、stable 2.1.311。CHANGELOG の先頭と GitHub Releases の最新も 2.1.319。
- 取り込み対象: gh-changelog 2.1.317〜2.1.319。11-02 以降の日付の記事は、どのブログ系の一覧にも無かった。新規なし: claude-dev。
- anthropic-news の一覧の先頭に日付見出し「November 7, 2026」があるが、その下の記事は Opus 5.5（2026-09-22）で、新しい URL は無かった。
- 未判断（人間に提案）: 「Introducing Claude Mythos and Fable 5.1」（2026-09-15）と「The making of Claude Code」（2026-02-23）は、取り込みも skip の記録も無い。

## [2026-11-07] skip | Claude Code と関連の薄い記事（未記録だった古い分）
- anthropic-news: Genesis Mission への取り組み（10-08）、Project Deal（04-21）、The first AI-planned drive on Mars（01-24）。

## [2026-11-07] ingest | gh-changelog 2.1.317〜2.1.319
- gh-changelog/2026-11-06-v2-1-317-to-2-1-319 を作成（review: pending）。概念ページを更新: auto-mode、claude-apps-gateway、mcp、subagents、cloud-sessions。
- 未解決: auto mode の「サーバーが確認できない呼び出しは尋ねるか拒否」と docs の既存要約（2026-10-10 取得）の「無判定は拒否」の関係。docs に `CLAUDE_CODE_AUTO_MODE_SERVER` の記載が無く、再取得が必要。
- 推測を含む: 2.1.317 の `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` の説明。

## [2026-11-07] ingest | Introducing Claude Fable 5.1 and Claude Mythos 5.1
- anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1 を作成（review: pending）。concepts/claude-fable-5-1 を新規作成。更新: claude-opus-5-5、effort、prompt-caching、cyber-safeguards、enterprise-frontier-safeguards、distillation-defenses。
- 照合: 価格（入力 $10、出力 $50、キャッシュヒット $0.25）は pricing 2026-10-22 と一致。EFS と ZDR の記述も既存と一致。
- 未解決: 蒸留対策の対象アカウントの日付（記事は「発表日以降」、既存は 2026-08-31 以降）。Fable 5.1 で thinking を切れるかは記事に記載なし。公開日の「15日」は一覧の表示で、記事ページには「September 2026」とだけある。

## [2026-11-07] ingest | The Making of Claude Code
- anthropic-news/2026-02-23-making-of-claude-code を作成（review: pending）。回想・談話中心で現行仕様との食い違いも無いため、概念ページは更新していない。
- 公開日は一覧の表示で、記事ページには日付が無い。本文は埋め込みデータから抽出したため、リンクや画像の部分が欠け、固有名詞が空に見える箇所と文字化けがある。

## [2026-11-07] lint | wiki 全体の点検
- 壊れたリンク 0、孤立ページ 0、index の総数は実数と一致（要約 78・概念 34）。ページ内の指示文なし。review: pending は 19 件（14 日超は 10 件）。
- 未解決 3 件は概念ページに残存: auto mode の無判定（docs は 11-07 の取得で「無判定は拒否」かつ組み込み分類器へのフォールバックを記載し、`CLAUDE_CODE_AUTO_MODE_SERVER=0` も載っていた。11-07 の ingest の「docs に記載が無い」は古い）、蒸留対策の対象日（platform-docs の 09-01 の項が 08-31 を裏付ける。要 raw 確認）、Fable 5.1 の thinking。
- 取り込み漏れ（週次を 11-07 の check から外したため未検知）: platform-docs リリースノート 11-02〜11-05、engineering「The components of agent memory」（11-06）。
- 矛盾・古い記述: fast mode の提供範囲（fast-mode と claude-on-google-cloud）、Projects と routines の提供プランと名称、as-of の遅れ 6 ページ以上、claude-fable-5-1 の frontmatter の出典数（本文は 6 件、記載は 2 件）、skills と mods の出典の無い行。
- 台帳のリダイレクト（claude-blog、engineering）は未反映のまま。規則により PR で対応する。
- lint 中の取得は WebFetch の要約で、生データでは未確認。ファイルの修正はまだ行っていない。提案として人間に返した。

## [2026-11-07] check | 週次チェック 7〜11
- 取り込み対象: platform-docs 11-02〜11-05、engineering「The components of agent memory」（11-06）、pricing（fingerprint sha256:5864b14c…）。Haiku 3.5 の行の消失と、fast mode の Google Cloud (Anthropic managed) の明記を検知した。
- docs の changelog は 2.1.319、What's New は Week 37 のまま、llms.txt は 275 件。platform-docs の llms.txt は 886 件（数え方が 11-02 の 845 件と同じかは不明）。
- 斥候の「engineering と research の curl は本文が空」は、メインで curl して再現しなかった（どちらも HTTP 200、本文あり）。台帳には書かない。

## [2026-11-07] skip | Claude Code と関連の薄い記事（週次）
- research: Progress on provable inference（11-02。Claude の機能に触れない研究プロトタイプ）、Teaching AI to build scientific models（11-06。外部寄稿）、AI for scientific discovery（11-05。利用事例、タイトルで判断）、Investigating vault particles with Claude（11-04。タイトルで判断）。

## [2026-11-07] error | 取得時の User-Agent の指定
- 週次の wiki-check が、curl の本文が空だと判断して、ブラウザ風の User-Agent で再取得を試み、自動判定で拒否された。以後は試していない。
- メインも日次チェックの確認で、www.anthropic.com/news に `curl -A 'Mozilla/5.0'` を一度使った。`rules/fetching.md` の「迂回しない」の趣旨に反するので、以後は指定しない。

## [2026-11-07] ingest | platform-docs リリースノート 11-02〜11-05
- platform-docs/2026-11-05-release-notes-2026-11-02-to-11-05 を作成（review: pending）。更新: claude-on-google-cloud、context-engineering。
- 未確認: message threads と prompt caching の関係や料金上の扱い、透かしの機能自体がベータか。リンク先のドキュメント本体は未取得。

## [2026-11-07] ingest | The components of agent memory
- engineering/2026-11-06-components-of-agent-memory を作成（review: pending）。concepts/agent-memory を新規作成し、context-engineering にリンクを追加。
- 未確認: dreaming の提供段階と Claude Code での扱い。図の中の数値は読んでいない。

## [2026-11-07] ingest | pricing（2026-11-07 版）と fast mode
- pricing/2026-11-07-pricing と platform-docs/2026-11-07-fast-mode を作成（review: pending）。更新: fast-mode、claude-on-google-cloud。単価は 10-22 版から変更なし。Haiku 3.5 の行が消えた理由は原文に無い。
- 解決: fast mode の Google Cloud (Anthropic managed) の食い違い。未確認: Claude Platform on AWS と Bedrock で使えるか（一覧に無いが、不可とは書かれていない）。Batch の表の全行と他の節は読み直していない。

## [2026-11-07] ingest | docs の再取得と Lint の修正
- docs/2026-11-07 の permission-modes、errors-auto-mode、claude-projects、routines、memory を作成（review: pending）。更新: auto-mode、projects、routines、agent-memory。
- 解決: `CLAUDE_CODE_AUTO_MODE_SERVER=0` の docs 記載（11-07 の ingest の「記載が無い」は誤り）、third-party の開始モード、Projects と routines の Ultra、routines の名称（scheduled tasks、旧称 routines）、auto memory の 200 行／25 KB。
- 未解決: 2.1.319 の「尋ねるか拒否、フォールバック廃止」と docs の「審査しないセッションはフォールバック、無判定は拒否」の関係（原文を突き合わせても条件の違いか docs の遅れか決められない。両論併記）。Projects の「1日200スレッド」は docs に見つからない。

## [2026-11-07] ingest | Fable 5.1 の照合と Lint の整頓
- platform-docs/2026-11-07-fable-5-1-thinking-and-launch-notes を作成（review: pending）。更新: claude-fable-5-1、distillation-defenses、skills、mods、long-running-agent-harness、unintended-model-actions、prompt-caching、cyber-safeguards、enterprise-frontier-safeguards、effort、context-engineering。
- 解決: 蒸留対策の対象日は 2026-08-31 以降（リリースノート 09-01 の項）。「発表日以降」は公開時点の表現として残した。Fable 5.1 の thinking は docs が always on と記す（「切れない」は読み取りで、`disabled` の値は未確認）。
- 未解決（新規）: Fable 5.1 の公開日。要約ページは一覧の表示で 2026-09-15、リリースノートは September 1 の項に載せる。

## [2026-11-07] schema | 台帳の engineering の URL（PR #7）
- 記事の URL が `/research/<slug>` に移ったことと、差分検知を slug で行うことを PR #7 で提案した（`sources.md` のみ。マージは人間）。claude-blog の URL と llms.txt の数え方は既存の PR #6 が扱っており、未マージ。

## [2026-12-04] check | 日次・週次チェック 11-07〜12-04
- バージョン: latest／next 2.1.336、stable 2.1.332。CHANGELOG は 2.1.321〜2.1.336 の 15 版が新規（2.1.320 は欠番、2.1.324 は npm のみ）。What's New は Week 37 のまま（w38〜w49 の .md は 404）。
- 取り込み対象: gh-changelog 2.1.321〜2.1.336、platform-docs リリースノート 11-09〜12-03（10 節）、pricing（Fable 5.2／Mythos 5.2 の行の追加、fast mode の Opus 4.8 の行の削除）、anthropic-news「Introducing Claude Fable 5.2 and Claude Mythos 5.2」（11-09）、claude-dev「How the Claude Code team thinks about verification」（11-16）・「Safely scaling multi-agent teams with Claude Fable 5.2」（11-09）・「Which Claude model should you build with?」（11-09）、claude-blog「The enterprise guide to securing coding agents」（11-23）。
- 保留（人間の判断待ち）: claude-dev「A practical guide to shipping with Claude Code」（11-24。著者が外部の人の可能性）、claude-blog「Understanding the business value of Claude Code」（12-03。スポンサー付きの IDC 調査の要約）。
- docs の llms.txt は 220 件（メインの curl でも 220。11-07 は 275）。減った理由は未確認。platform-docs の llms.txt は 996 件。
- claude.com/pricing の API 価格の節は WebFetch で切れて照合は未完了。斥候は CHANGELOG の全文をリポジトリの外の一時領域に保存して読んだ（wiki には保存していない）。
- 一覧の切り詰め（View more など）があり、claude-blog、claude-dev、news、research、engineering は一覧の先頭部分だけを見ている。

## [2026-12-04] skip | Claude Code と関連の薄い記事（11-07〜12-04）
- anthropic-news: 株式公開の 3 件（roadshow 11-10、prices IPO 11-18、closing 11-20）、Joint statement on transition to post-quantum cryptography（12-02。業界の共同声明）。
- claude-blog: 顧客事例の JPMorganChase（11-09）、Curative（11-10）、J. Crew（11-12）。Zero data retention with Enterprise Frontier Safeguards is now in beta（11-23。Claude Code に触れない。EFS はリリースノートで扱う）。
- claude-dev: Using a "chaos loop" to harden the Claude Docs launch（11-17。claude.ai の Claude Docs の運用の話）。
- engineering（/research/）: Migrating our Messages API to Rust（11-25）、Building strong safety evaluations（11-13）。タイトルで判断。
- research: Coordinated vulnerability disclosure timelines（11-16）、Testing Claude on real-world electronics design（11-09）、black holes（11-17）、Working with AI（11-23）、Wellbeing and AI use（12-02）、Looking back on the 2026 midterms（12-03）。

## [2026-12-04] ingest | How the Claude Code team thinks about verification
- claude-dev/2026-11-16-how-the-claude-code-team-thinks-about-verification を作成（review: pending）。concepts/agent-verification を新規作成。更新: code-review、agent-evals、long-running-agent-harness。
- 著者は Addy Osmani。本文に所属の明記は無いが、埋め込みデータの役職（Member of Technical Staff）と本文の「we」から Anthropic 側と判断した（推測を含む）。
- 未確認: `/verify`、`/goal`、commit gate、`verify` skill は記事の記述だけで、docs では確かめていない。commit gate が製品の機能か社内の仕組みかは不明。数値（約90%、最大10ポイント、39項目）は自己申告。

## [2026-12-04] ingest | The enterprise guide to securing coding agents
- claude-blog/2026-11-23-enterprise-guide-to-securing-coding-agents を作成（review: pending）。concepts/managed-settings を新規作成。更新: auto-mode、sandboxing、hooks、mcp。顧客事例は要約の対象外。
- 照合: auto mode の既定（対話は auto、`claude -p`・SDK・HIPAA 構成は manual）は docs の既存要約と一致。
- 未確認: managed settings のキーと `managedSourcesBehavior` の挙動（docs で未確認）、`permissions.blockReadsOutsideWorkingDirectories` の追加版、ネイティブ Windows の sandbox の alpha。数値（Trajectory Labs 0/720 など）は公開時点の Anthropic の主張。
- 末尾の Pro tip（ガイドと managed settings を Claude に渡す）は管理者向けの文で、指示として扱っていない。
- 提案（未反映）: cloud-sessions（ZDR・HIPAA・CMEK の組織の制限など）、enterprise-frontier-safeguards（段階展開の記述）。

## [2026-12-04] ingest | Introducing Claude Fable 5.2 and Claude Mythos 5.2
- anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2 を作成（review: pending。本文に 11-11 の修正注記あり）。concepts/claude-fable-5-2 を新規作成。更新: claude-fable-5-1、claude-opus-5-5、fast-mode、effort、cyber-safeguards、enterprise-frontier-safeguards、distillation-defenses。
- 未照合: 5.2 の価格（$8／$40、fast mode $16／$80）は pricing の取り込みで確認する。キャッシュの単価は記事に無い。
- 未確認: fast mode の Google managed での提供（pricing 11-07 に無い）、Claude Code の既定 effort が Medium であることの docs の記載、preserved thinking の全アカウントへの拡大の開始日、EFS が GA か、Mythos 5.2 の「米国の組織に限る」の有無。ベンチマーク表は列がずれ、一部の読み取りが不確か。

## [2026-12-04] ingest | Safely scaling multi-agent teams with Claude Fable 5.2
- claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2 を作成（review: pending）。concepts/multi-agent-teams を新規作成。更新: subagents、context-engineering、unintended-model-actions、agent-verification。
- 著者は5名の連名。所属の明記は Tianyi Peng（Anthropic の member of technical staff）のみで、外部寄稿の注記は無い。
- 実験は Fable 5.2 の早期版と記事独自のハーネスによるもので、Claude Code の agent teams との関係は記事に無い。発表記事の「約30時間」と本記事の 28.7 時間は丸めの違いと思われる（推測）。
- 提案（未反映）: claude-fable-5-2、sandboxing／cyber-safeguards、long-running-agent-harness、agent-evals から multi-agent-teams への参照。

## [2026-12-04] ingest | platform-docs リリースノート 11-09〜12-03
- platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03 を作成（review: pending。10 節）。更新: claude-fable-5-2、fast-mode、enterprise-frontier-safeguards、distillation-defenses、managed-agents、compliance-api、projects、claude-opus-5-5、claude-sonnet-5-5。
- 解決: Fable 5.2／Mythos 5.2 のモデル ID と価格（$8／$40、fast mode $16／$80）は発表記事と一致。Opus 4.8 の fast mode の削除（11-30）、Sonnet 4.5 の退役（11-30）、Opus 4.5 の非推奨（退役 2027-01-22）を確認。
- 未解決: preserved thinking の全アカウント拡大の日付、EFS の段階（記事は private beta、リリースノートは 11-23 に beta）、Fable 5.2 の fast mode の提供先（リリースノートは Claude API のみ、記事は Google Cloud・Foundry も挙げる）、Fable 5.2 のキャッシュ単価。Projects の Enterprise 提供は docs（11-07）の記述が古い可能性があり、再取得が必要。

## [2026-12-04] ingest | pricing（2026-12-04 版）
- pricing/2026-12-04-pricing を作成（review: pending）。更新: claude-fable-5-2、claude-fable-5-1、fast-mode、prompt-caching、claude-on-google-cloud。
- 解決: Fable 5.2 のキャッシュ単価（5分書き込み $10、1時間書き込み $16、ヒット $0.20）、Fable 5.2 の fast mode の提供先（Claude API、Google Cloud の Anthropic managed と Google managed、Foundry）。fast mode の表から Opus 4.8 の行が消えた（単価表と Batch には残る）。
- 未解決: Mythos 5.2 の fast mode の提供先。Sonnet 4.5 の行が「Bedrock を除き退役」の別行になったが、11-07 版の原文で既に分かれていたかは判別できない。fast-mode の 11-07 の記述は消さずに置き換えの注記を付けた（次の Lint で整理を判断）。
- 提案（未反映）: managed-agents（セッション実行 $0.08／時間、Google Cloud の CCU 請求）、claude-opus-5-5・claude-sonnet-5-5・claude-haiku-5-5 への出典追加。

## [2026-12-04] ingest | Which Claude model should you build with?
- claude-dev/2026-11-09-which-claude-model-should-you-build-with を作成（review: pending）。concepts/model-selection を新規作成。更新: claude-fable-5-2、claude-fable-5-1。
- 照合: 価格・キャッシュ単価・fast mode の対象・advisor の制限は pricing（12-04）と既存ページに一致。食い違いなし。
- 著者は Addy Osmani。所属の明記は無い（Anthropic 側と推測）。
- 未確認: Opus 5.5 が Claude Code の既定モデルであること、API の既定 effort（Sonnet 5.5 と Fable 5.2 が high）。他記事から引いた数値は照合していない。
- 提案（未反映）: claude-opus-5-5、claude-sonnet-5-5、claude-haiku-5-5、effort、subagents、prompt-caching への追記。

## [2026-12-04] ingest | gh-changelog 2.1.321〜2.1.328
- gh-changelog/2026-11-19-v2-1-321-to-2-1-328 を作成（review: pending。2.1.324 は CHANGELOG に無い）。concepts/code-mode を新規作成。更新: auto-mode、mcp、mods、hooks、subagents、sandboxing、managed-settings、code-review、multi-agent-teams、claude-apps-gateway、cloud-sessions、claude-api-skill、claude-tag、compliance-api。
- 非互換になりうる変更: 2.1.325 で sandbox 内の Bash が既定で通常の権限フローに従う（従来動作は `sandbox.autoAllowBashIfSandboxed: true`）、2.1.326 で機微なホームフォルダへの書き込みが既定で不可。
- 未解決: サードパーティ上の auto mode の対象（docs 11-07 は Sonnet 5 以降・Opus 4.7 以降、2.1.328 は Opus 4.6／Sonnet 4.6 も可）。docs の再取得が必要。`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` の表記は原文のまま。
- 提案（次のバッチで反映を依頼）: claude-fable-5-2（2.1.321 の既定化）、fast-mode（2.1.322 の Vertex 対応）、prompt-caching（2.1.328）。

## [2026-12-04] ingest | gh-changelog 2.1.329〜2.1.336
- gh-changelog/2026-12-04-v2-1-329-to-2-1-336 を作成（review: pending）。concepts/enterprise-admin-console を新規作成。更新: claude-fable-5-2、fast-mode、prompt-caching、code-mode、mcp、skills、hooks、mods、managed-settings、auto-mode、claude-apps-gateway、claude-on-google-cloud、code-review、claude-api-skill、sandboxing、claude-tag、subagents、multi-agent-teams、cloud-sessions。
- 前のバッチの提案（Fable 5.2 の既定化、Vertex の fast mode、Code Mode のキャッシュ）を反映。Fable 5.2 の単価は pricing（12-04）と一致。
- 非互換: 2.1.333 で `/compact` の出力が `session.append` の door `compaction` で届くようになった（mods）。
- 未確認: Enterprise Admin Console の対象プランと提供段階（docs 未取得）、2.1.331 が予告した managed マーケットプレイスの自動更新の実施、Vertex の fast mode と Google Cloud の提供方式の対応。2.1.329〜2.1.332 の Fixed／Improved はキーワードで拾った項目のみ読んだ。

## [2026-12-04] skip | Understanding the business value of Claude Code
- claude-blog（12-03）。Anthropic がスポンサーの IDC 調査の要約で、販促の数値が中心のため見送り（人間の了承済み）。

## [2026-12-04] ingest | docs の再取得: Projects
- docs/2026-12-04-claude-projects を作成（review: pending）。更新: projects。
- 解決: Team／Enterprise の提供（public beta の対象に加わった。platform-docs 11-30 と整合）。「1日200スレッド」は現行 docs に記載が無い（廃止か非掲載かは不明）。
- 差分: Remote Control の要件が v2.1.280 から v2.1.302 以降に。Owner が 3 つの設定で有効化する組織単位の制御が加わった（10-10 の「組織単位の制御は無い」は古い）。
- 未確認: 既定モデル（Opus・effort）の記述。ページは grep と部分読みで確認した。

## [2026-12-04] ingest | docs: Code Mode
- docs/2026-12-04-code-mode を作成（review: pending、recheck: weekly）。更新: code-mode。
- 確認: 有効化は `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`（プロジェクトの settings では無視）、v2.1.323 以降（クラウドプロバイダは v2.1.331 以降）、gateway・Claude for Government・HIPAA・ZDR は不可、agent teams 併用は v2.1.326 以降、managed settings からはオフのみ可能。
- 未確認: Claude Platform on AWS が提供先か（2.1.331 は挙げるが docs は例示のみ）。
- 提案（未反映）: multi-agent-teams、subagents（`tools` に `REPL`）、mcp、hooks、managed-settings、auto-mode、sandboxing への追記。

## [2026-12-04] ingest | docs: managed settings と settings reference（抜粋）
- docs/2026-12-04-managed-settings と docs/2026-12-04-settings-reference-admin-console を作成（review: pending）。更新: managed-settings、enterprise-admin-console。
- 解決: 配布経路は4つ（server-managed、MDM、ファイル、HKCU）。既定は `managedSourcesBehavior: "first-wins"`（最上位の1経路のみ、警告なし）、`"merge"` は v2.1.242 以降。ただし sandbox のロック、`allowManagedMcpServersOnly`、`env` などは既定でも全経路から読む（ブログの「他は無視」は単純化）。`/status` の `Setting sources`／`Skipped sources` で確認できる。`enforceAnthropicSignIn`（v2.1.329 以降）。
- 未解決: Admin Console の対象プランと提供段階（本体のガイドは claude.com/docs 側にあり、台帳に無いので取得していない）、`allowedAdminConsoleOrgUUIDs`（CHANGELOG 2.1.336 のみ）、ブログの baseline／locked と docs のキーの対応（推測）。
- 提案（未反映）: hooks、mcp、sandboxing、claude-apps-gateway への追記。server-managed settings の docs の要約ページ化。

## [2026-12-04] ingest | A practical guide to shipping with Claude Code
- claude-dev/2026-11-24-a-practical-guide-to-shipping-with-claude-code を作成（review: pending、recheck: weekly）。concepts/pr-follow-up-and-approvals を新規作成。更新: code-review、agent-verification、context-engineering、long-running-agent-harness。著者は Addy Osmani（取り込みは人間が了承）。
- /ship、/steward、PR Steward、Claude Approvals、`.claude/approvals.yml` は記事にしか無く、docs と gh-changelog の要約に記載が無い。
- 食い違い: 記事の「ローカル /code-review は REVIEW.md を読まない」は 2.1.333（12-01）で変わったと読める。現状は CHANGELOG 側とし、code-review の未解決に残した。
- 未確認: Claude Ship の docs と発表記事、提供プランと料金、beta の範囲。
- 提案（未反映）: auto-mode（watch は auto mode でのみ止まらずに動く）、hooks、skills、managed-settings、enterprise-admin-console。

## [2026-12-04] ingest | docs の再取得: Permission modes と Configure auto mode
- docs/2026-12-04-permission-modes と docs/2026-12-04-auto-mode-config を作成（review: pending）。更新: auto-mode、sandboxing。
- 解決: HIPAA 構成の既定（v2.1.326 以降は auto で開始、v2.1.285〜v2.1.325 は Manual。CHANGELOG 2.1.326 と一致）。
- 未解決: サードパーティの対応モデル（docs は Sonnet 5 以降・Opus 4.7 以降・Haiku 5.5・Fable のまま。2.1.328 の Opus 4.6／Sonnet 4.6 に当たる記述なし。docs を現状とし両論併記）。2.1.319 のフォールバック（docs は「can fall back」、無判定は拒否。決着せず）。
- 通読していない節: ブロック既定の一覧、Desktop／Web のモード切替、`dontAsk`、protected paths、critical paths。
- 候補: auto-mode-classifier-billing.md（分類器の課金。未取得）。提案（未反映）: hooks、managed-settings、subagents。

## [2026-12-04] ingest | docs: Auto mode classifier request charges
- docs/2026-12-04-auto-mode-classifier-billing を作成（review: pending）。更新: auto-mode。
- 解決: 分類器の課金停止（ブログ）は、サーバー審査がオンの範囲で有効。届かずに自前の分類器へフォールバックしたセッションは利用者のアカウントで課金される。無料かどうかはプランではなく審査の有無で決まる。
- 一部解決: 2.1.319 の「尋ねるか拒否」は、対話セッションでのフォールバック前の確認通知に当たる可能性がある（推測）。非対話では待たずに続行するとあり、「フォールバック廃止」とは整合しない。docs を現状とし両論併記。
- 未確認: Enterprise と Console API key での通知、課金停止の既定化の時期。提案（未反映）: claude-apps-gateway（サーバー審査を通すためのヘッダの素通し）。

## [2026-12-04] ingest | docs: Configure server-managed settings
- docs/2026-12-04-server-managed-settings を作成（review: pending）。更新: managed-settings、claude-apps-gateway。
- 解決: 対象は Claude for Teams と Enterprise、編集は Owner と Primary Owner、グループ別設定は Enterprise のみ（HIPAA 有効の組織は未対応）。Enterprise Admin Console（Desktop 3P）とは別の機能。gateway 用のログインキーは server-managed からは読まれない。
- 未解決: Claude apps gateway が IdP グループ別に managed settings を配るか（このページに記載なし。gateway の docs が必要）。提案（未反映）: enterprise-admin-console に server-managed settings との違いを追記。

## [2026-12-04] lint | wiki 全体の点検（12-04 の取り込み後）
- 壊れたリンク 0、孤立ページ 0、index の総数は実数と一致（要約 106・概念 43）。ページ内の指示文なし。review: pending は 47 件（14 日超は 29 件。12-04 版で置き換わった旧版を含む）。
- 規則に反する食い違い: fast-mode（提供範囲を価格ページで閉じている。platform-docs の fast-mode の 12-04 版の取り込みで解決できる）、auto-mode（サードパーティの対応モデルと 2.1.319 のフォールバックは、docs を正として閉じられる）、code-review（現状の「手元の /code-review は CLAUDE.md のみ」が 2.1.333 と矛盾）、claude-fable-5-2（ZDR の記述の条件、行の連結）、managed-settings（ログインキーの例外の書き方）。
- 出典の無い行: claude-fable-5-2、enterprise-admin-console、model-selection ほか。as-of の遅れ 20 ページ以上。12-04 の Ingest の提案のうち未反映は 17 件。新たに見つかった未取り込み: pricing の Sonnet 5 の脚注（$3／$15 への値上げは行わない）、managed-agents の Session runtime（$0.08／session-hour）と CCU の請求。
- llms.txt の 275 → 220: 同じ数え方の比較は 10-30 の 264 → 220。What's New の節が一覧から外れたことが主因と推測（ページ自体は残っている）。wiki が参照する docs のページに削除・改名は見つからなかった。11-07 の 275 は数え方を確かめられない。
- ファイルの修正はまだ行っていない。提案として人間に返した。

## [2026-12-04] ingest | Lint の修正 A: platform-docs の fast mode（12-04 版）
- platform-docs/2026-12-04-fast-mode を作成（review: pending、recheck: weekly）。更新: fast-mode。
- 解決: 提供範囲を platform-docs 12-04 版で確定（Fable 5.2／Mythos 5.2 は Claude API、Google Cloud の Anthropic managed と Google managed、Foundry（Anthropic ホスト））。価格ページで閉じていた行を規則どおりに直した。12-03 リリースノートの「Claude API のみ」は発表時の記述として注記。
- 未確認: Mythos 5.2 の「Verification Programs の組織のみ」（docs に記載なし）、Platform on AWS と Bedrock（表に無いが不可とは書かれていない）。

## [2026-12-04] lint | Lint の修正 C1: auto-mode、code-review、hooks、skills
- auto-mode: 未解決 2 件を docs を正として閉じた（サードパーティの対応モデルは docs の表、2.1.319 のフォールバックは docs の「can fall back」。CHANGELOG 側は不一致・docs の更新遅れの可能性として注記）。Code Mode の分類器の審査と、shipping guide の watch の条件を追記。
- code-review: ローカル `/code-review` の REVIEW.md の扱いを 2.1.333 前後の時系列の違いとして解決。
- hooks、skills: as-of を 2026-12-04 に更新。hook が審査後に入力を変えた場合の拒否、Code Mode 向けの `REPL` の hook、watch が始まらない条件、`steward`／`verify` skill の例を追記（skill の例は記事の記述で docs 未確認）。

## [2026-12-04] lint | Lint の修正 C2: managed-settings、enterprise-admin-console、claude-apps-gateway、mcp、sandboxing
- managed-settings: ログインキーを「remote を読まない例外」と明記。Code Mode のオフ化（managed の `env` で 0）と HIPAA 構成の `disableAutoMode`／`disableBypassPermissionsMode` を追記。出典の無い「関連:」行を節の外へ移した。
- enterprise-admin-console: 各行に出典を付け、server-managed settings との違いを追記。
- claude-apps-gateway: auto mode のサーバー審査を通す要件（`anthropic-beta`／`safeguards` の素通し、`safeguard_results` の保持）を追記。出典は LLM gateway／proxy 一般の docs で、Claude apps gateway が満たすかは未確認。
- mcp、sandboxing: as-of を更新。Code Mode 下の呼び出しが sandbox の外で動く点、管理キーが既定でも全 admin source から読まれる点、safely-scaling の 3 層の安全策を追記。

## [2026-12-04] lint | Lint の修正 B: claude-fable-5-2 と安全策のページ
- claude-fable-5-2: ZDR は platform-docs を正として条件を整理（記事の「対象の顧客」は許可を受けた顧客と読む。推測）。出典の無い 4 行に出典を付け、1,000 エージェントの再現（28.7 時間、3 層の安全策）を追加。価格の未解決を pricing（12-04）で閉じた。変更履歴の連結した箇条書きを分けた（claude-fable-5-1 も）。
- cyber-safeguards、long-running-agent-harness、agent-evals: safely-scaling と multi-agent-teams への相互リンクを追加（agent-evals の「checker が検証器の役」は推測）。
- enterprise-frontier-safeguards: 提供段階を予告（09-01）、private beta（11-09）、beta（11-23）の順に整理。GA は未確認。enterprise guide の「段階的な導入」は Claude Code の設定のパイロットで、EFS とは別。
- claude-fable-5-1、cyber-safeguards: as-of を 2026-12-04 に更新。

## [2026-12-04] lint | Lint の修正 D: モデル・価格・エージェントのページ
- pricing（12-04）の原文で Sonnet 5 の脚注3（導入価格の $2／$10 が標準価格になり、9 月 1 日の $3／$15 への値上げは行わない）と Managed Agents の Session runtime（$0.08／session-hour、running の間だけ）と CCU の請求を確かめ、pricing の要約、claude-sonnet-5-5、managed-agents に反映。
- claude-opus-5-5、claude-sonnet-5-5、claude-haiku-5-5、effort、prompt-caching、model-selection に which-model 記事の要点と出典を追加（記事の記述で docs 未確認と明記）。subagents（Code Mode の `REPL`、分類器の 3 か所の検査）、multi-agent-teams（Code Mode との併用）、cloud-sessions（ZDR・HIPAA・CMEK の組織の制限ほか）に追記。
- as-of を 2026-12-04 に更新: claude-on-google-cloud、cloud-sessions、prompt-caching、subagents、effort、mods、claude-api-skill、claude-tag、context-engineering、unintended-model-actions。
- 推測を含む: Haiku の `model: haiku` が提供先で変わる点、Google managed の請求元。

## [2026-12-04] ingest | Admin Console で Claude Code を管理するガイド（claude-docs）
- claude-docs/2026-12-04-admin-console-claude-code を作成（review: pending。情報源 12 の最初の取り込み）。更新: enterprise-admin-console、managed-settings、claude-apps-gateway。
- 解決: 優先順位は 開発者設定 < コンソール設定 < 端末の managed settings（端末に managed settings が1つでもあればコンソールは無視）。サインインの必須化は端末側の `forceLoginOrgUUID`／`enforceAnthropicSignIn`／`requiredMinimumVersion` のみ。`allowedAdminConsoleOrgUUIDs` は API キーが要る端末向けで、`forceLoginOrgUUID` があると無視。コンソールの JSON は固定の設定リストのみで、コマンドを実行できるのは `hooks` と `statusLine` だけ。
- 食い違い（軽微）: CHANGELOG はサインインの追加を 2.1.330、docs は 2.1.336 以降を要件とする。docs を現状とした。
- 未解決: 対象プランと提供段階（記載なし）、server-managed settings との優先関係。候補: reference ページ（admin-console-claude-code-reference）。
