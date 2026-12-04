---
type: concept
title: Claude Fable 5.2 と Mythos 5.2
updated: 2026-12-04
sources:
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1
  - sources/pricing/2026-11-07-pricing
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
  - sources/pricing/2026-12-04-pricing
  - sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2
---

# Claude Fable 5.2 と Mythos 5.2

## 概要

Fable 5.2 と Mythos 5.2 は、5.1 の後継で、同じ基盤モデルの安全策違い。Fable は全ユーザー向け、Mythos は審査済みの組織向け（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。5.1 は [[concepts/claude-fable-5-1]]。2026-11-09 に発表された。

## 現状（as of 2026-12-04）

- API モデル ID は `claude-fable-5-2`。AWS、Google Cloud、Microsoft Azure を含む全プラットフォームで提供（発表時点）（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- **価格ページ（2026-12-04 取得）で確認**（100万トークンあたり）: 入力 $8、5分キャッシュ書き込み $10、1時間キャッシュ書き込み $16、キャッシュヒット $0.20（入力の0.025倍）、出力 $40。Mythos 5.2 も同額（limited availability）。Batch は $4／$20。fast mode は $16／$80（[[sources/pricing/2026-12-04-pricing]]）。
- 価格（発表時点の記載）: 入力 $8、出力 $40（100万トークンあたり）。5.1 の $10／$50（[[sources/pricing/2026-11-07-pricing]]）より低い。キャッシュ書き込み・キャッシュヒットの単価は記事に無い。上の価格ページ（2026-12-04 取得）で照合済み（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 速度: 出力は 5.1 より最大30%速い。fast mode は最大2.5倍、$16／$80。Mythos の fast mode は Verification Programs の組織のみ（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/fast-mode]]
- effort: Claude アプリと Claude Code の既定は Medium（5.1 は Claude Code で High と発表されていた）。Medium で 5.1 より少ないトークンで難題をこなす。FrontierCode 2.0 は High で Opus 5.5 の Max と同程度、コストは約半分、Xhigh で 49.1%（Anthropic の測定）（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/effort]]
- 位置づけ: 通常のコーディングや知識作業は Opus 5.5 から始め、必要に応じて上（Fable、Mythos）か下（Sonnet 5.5、Haiku 5.5）へ切り替える。Fable 5.2 は Advisor や Orchestrator にもなる（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/claude-opus-5-5]]
- 安全策: 5.1 と同等の強さで、ブロックは約55%減（サイバー約60%、生物約40%）。ブロック時は、サイバーが Opus 4.8、生物が Opus 5。AI R&D の一部の能力は意図的に Opus 5.5 並みに抑制（訓練時）（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/cyber-safeguards]]
- Mythos 5.2: Cyber Verification Program と Life Sciences Verification Program 経由。5.1 のときの「米国の組織に限る」との記述は、この記事には無い（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]、[[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]）。
- 蒸留対策: preserved thinking が全アカウントに拡大（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。→ [[concepts/distillation-defenses]]
- データ保持: 発表記事（11-09）は、EFS は private beta で、対象の顧客は EFS 実装前でも ZDR で使え、それ以外は安全監視のため30日保持と述べる（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。platform-docs（正）は、thinking blocks のために30日のデータ保持が必須で、ZDR は Anthropic の明示的な許可がない限り使えないとする（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。両者は矛盾せず、記事の「対象の顧客」は Anthropic の許可を受けた顧客を指すと読める（推測）。許可の無い顧客は ZDR 不可で30日保持。→ [[concepts/enterprise-frontier-safeguards]]
- ベンチマークは Anthropic の測定。FrontierCode 2.0 は 49.1%（Xhigh）対 5.1 の 32.4%、Opus 5.5 の 45.5%。他の値は要約ページの「具体的な値」を参照（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 提供促進: 対象の有料プランに Fable の追加利用（リセット1〜3回、Pro と標準席は週間上限の最大50%まで）（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- **platform-docs のリリースノート（11-09）で照合（2026-12-04）**: モデル ID は `claude-fable-5-2` と `claude-mythos-5-2`。価格は両方とも入力 $8／出力 $40（発表記事と一致）。fast mode は Messages API・Claude API で最大2.5倍速、$16／$80、`speed: "fast"`（ベータヘッダー不要）で、これも記事と一致。Mythos 5.2 の fast mode はリリースノートに記載が無い（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- Fable 5.2 の提供先（リリースノート）: Claude API、Amazon Bedrock（`bedrock-runtime`）、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed と Google managed）、Claude in Microsoft Foundry（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- **5.1 から互換性を壊す4変更**（両モデル共通）: (1) `prefix_mismatch_behavior` 未設定で preserved thinking の prefix check に失敗すると、全アカウントで 400 エラー（`system`、`tools`、過去のメッセージを変更するコードが対象）。(2) 他のモデルは両モデルの thinking blocks を読めず、切り替えると API がエラー無しで破棄する。(3) 旧 `computer_20251124` ツールは Amazon Bedrock 以外で 400 エラー（computer use toolset へ移行）。(4) advisor tool の executor としては、advisor に Fable 5.2 か Mythos 5.2 しか使えず、他は 400 エラー（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- thinking blocks は生成したアカウントか、リンクされたアカウントでのみ有効。30日のデータ保持が必須で、ZDR は Anthropic の明示的な許可がない限り使えない（上のデータ保持の項を参照）。Dreams（Managed Agents、研究プレビュー）が Fable 5.2 に対応（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- EFS は 11-23 にベータとして提供開始（Claude Platform、Claude Platform on AWS、Google Cloud（Anthropic managed））。→ [[concepts/enterprise-frontier-safeguards]]（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）

- 大規模チームでの再現（claude.dev、2026-11-09）: Fable 5.2 の早期版で1,000エージェント（lead 1、helper 999）が Fermat の最終定理の Lean 形式化を28.7時間で再現。安全策は3層（sandbox、実行前の LLM 分類器、オフライン監視）。発表記事は同じ実験を「約30時間」と要約しており、差は丸めの違いと思われる（推測）。早期版・toy experiment。→ [[concepts/multi-agent-teams]]（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）

- モデル選択の指針（claude.dev、2026-11-09）: Fable 5.2 は最難関の技術案件（コーディング、金融、科学）、Opus 5.5 の high でも足りないとき、長い無人実行、大規模リファクタ・移行・多数の subagent の指揮の開始点。API の既定 effort は `high`、Claude Code は `medium`。単価は Opus 5.5 の2倍（$8／$40 対 $4／$20）だがキャッシュ読み取りは同じ $0.20。FrontierCode 2.0 では high が Opus 5.5 の max と同程度で、1タスクのコストは約半分。→ [[concepts/model-selection]]（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）

- **Claude Code の CHANGELOG（2.1.321）**: Fable 5.2（`claude-fable-5-2`）が Fable の既定モデルになった。1M context、$8/$40 per Mtok、cache reads $0.20/Mtok という記述で、価格ページ（2026-12-04 取得）の入力 $8、出力 $40、キャッシュヒット $0.20 と一致（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]、[[sources/pricing/2026-12-04-pricing]]）。1M context は CHANGELOG の記述で、価格ページ側の確認はこのページでは未了。
- 2.1.323 の修正: Fable の週次上限まわりで、"Now using usage credits" の通知が繰り返される問題と、リセット時刻とメニューが出ない問題（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。

## 変更履歴

- 2026-12-04 — Lint: (1) ZDR の条件を platform-docs に合わせて整理（「許可を受けた顧客のみ」、発表記事の「対象の顧客」と同じ趣旨と読む（推測））。(2) 速度、effort、蒸留、データ保持の行に出典を付与。(3) 1,000エージェントの Lean 形式化の再現を追記（発表記事の約30時間との差は丸めと思われる（推測））（[[sources/claude-dev/2026-11-09-safely-scaling-multi-agent-teams-with-fable-5-2]]）。(4) 経過だった「pricing の要約（2026-11-07 取得）は発表前の版で、Fable 5.2 の行が無く価格は未照合」の記述を現状から外した（価格は 12-04 の価格ページで照合済み。[[sources/pricing/2026-12-04-pricing]]）
- 2026-12-04 — Claude Code の CHANGELOG（2.1.321、2.1.323）を反映: Fable の既定モデルが 5.2 に、価格は価格ページと一致、週次上限まわりの修正（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）
- 2026-12-04 — claude.dev のモデル選択記事を反映（API 既定 effort が high、価格・キャッシュ読み取りは価格ページと一致）（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）
- 2026-12-04 — 価格ページ（2026-12-04 取得）で Fable 5.2／Mythos 5.2 の価格を照合: 入力 $8、5分書き込み $10、1時間書き込み $16、キャッシュヒット $0.20（0.025倍）、出力 $40、Batch $4／$20、fast mode $16／$80。発表記事・リリースノートと一致（[[sources/pricing/2026-12-04-pricing]]）
- 2026-12-04 — platform-docs のリリースノート（11-09 の項）で、モデル ID、価格、fast mode の単価、互換性を壊す4変更を確認（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-12-04 — 発表記事（2026-11-09）を取り込み、このページを新規作成（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）

## 未解決・矛盾

- 解決済み（2026-12-04、部分）: effort の既定。発表記事は Claude アプリと Claude Code が Medium、claude.dev の記事は API が `high`、Claude Code が `medium` で、矛盾しない。API の `high` は platform-docs 側で未確認（[[sources/claude-dev/2026-11-09-which-claude-model-should-you-build-with]]）。
- 価格: 記事は入力 $8／出力 $40（fast mode $16／$80）。pricing の要約（2026-11-07 取得）は 5.2 の行が無いため、価格ページでの確認は未了。次の pricing 取り込みで確認する。→ 解決済み（2026-12-04）: 価格ページで入力 $8／出力 $40、fast mode $16／$80 を確認（[[sources/pricing/2026-12-04-pricing]]）。
- 5.1 のキャッシュヒット単価が $0.25 だった（[[sources/pricing/2026-11-07-pricing]]）のに対し、5.2 のキャッシュ単価は未確認。
- 5.1 の「新規アカウントのみ preserved thinking」から「全アカウント」への拡大は、platform-docs 側の記載を未確認（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。
- 記事の脚注と個別記事（形式化、ハードウェア、物理）、システムカードは未取得。
- 解決済み（2026-12-04、部分）: モデル ID と価格（$8／$40）、fast mode の単価（$16／$80）は、platform-docs のリリースノートが記事と一致して確認（pricing のページ自体は未再取得）（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- 未解決（更新）: preserved thinking の「全アカウント」への拡大の日付。リリースノートは 5.2 の項（11-09）で「全アカウントで 400 エラー」と述べるのみで、5.1 時点の「2026-08-31 以降の新規アカウント」からいつ拡大したかは書かれていない。5.2 の提供開始（11-09）時点から適用されたと読めるが、既存モデルにも及ぶかは不明（推測）。
- 未解決（更新）: キャッシュ単価は、リリースノートにも無い。pricing の次回取り込みで確認する。→ 解決済み（2026-12-04）: 価格ページで 5分書き込み $10、1時間書き込み $16、キャッシュヒット $0.20 を確認（[[sources/pricing/2026-12-04-pricing]]）。
- 解決済み（2026-12-04）: 価格ページ（12-04 取得）が Fable 5.2／Mythos 5.2 の行（$8／$40、キャッシュヒット $0.20、Batch $4／$20、fast mode $16／$80）を載せ、価格は記事・リリースノートと一致（[[sources/pricing/2026-12-04-pricing]]）。

