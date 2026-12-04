---
type: source
source_id: anthropic-news
title: Introducing Claude Fable 5.2 and Claude Mythos 5.2
url: https://www.anthropic.com/claude-fable-and-mythos-5-2
published: 2026-11-09
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: sha256:5c5c94f238220908390b18097d8f2a2f1eec72bc38f246646566312400a9247b
archive_url:
---

# Introducing Claude Fable 5.2 and Claude Mythos 5.2

## 要点

- Fable 5.2 と Mythos 5.2 は同じ基盤モデルで、Fable は強いサイバー・生物の安全策付きで全ユーザーに提供、Mythos は Cyber Verification Program と Life Sciences Verification Program で審査された組織に提供。
- 出力は 5.1 より最大30%速く、価格は 5.1 より低い（入力 $8／出力 $40 / MTok）。fast mode（最大2.5倍速）は $16／$80。
- 安全策は 5.1 と同等の強さで、不要なブロックは約55%減（サイバー約60%減、生物約40%減）。ブロック時のフォールバック先は、サイバーが Opus 4.8、生物が Opus 5。蒸留対策は過去最強で、preserved thinking が全アカウントに拡大。
- 通常のコーディングや知識作業は、まず Opus 5.5 から始めることを推奨。Fable 5.2 は Advisor（小型モデルが相談する）や Orchestrator（小型モデルへ委任する）の役割にも使える。
- Enterprise Frontier Safeguards は private beta（Bridgewater、Salesforce、Stripe など）。API モデル ID は `claude-fable-5-2`、全プラットフォームで提供。
- 記事は 2026-11-11 に数学の形式化の記述を修正している（脚注4で与えた情報を明記）。

## 具体的な値

価格と速度（Anthropic の記載。公開時点の値）:
- 通常: $8 per million input tokens、$40 per million output tokens。出力は Fable 5.1／Mythos 5.1 より最大30%速い。
- fast mode: 最大2.5倍。$16 per million input tokens、$80 per million output tokens。
- fast mode の提供先: Claude Code、Claude Platform、Claude Models on Google Cloud（Anthropic managed と Google managed）、Microsoft Foundry（Anthropic hosted）。Mythos の fast mode は Verification Programs の組織のみ。
- API モデル ID: `claude-fable-5-2`。AWS、Google Cloud、Microsoft Azure を含む全プラットフォームで提供。

ベンチマーク（Fable 5.2 / Fable 5.1 / Opus 5.5。安全策あり、各モデルの最高 effort。Anthropic の測定）:
- FrontierCode 2.0: 49.1%（Xhigh）/ 32.4%（Xhigh）/ 45.5%。GPT-6 Astra 42.8%、Gemini 4 Carbon 41.1%（Medium）。
- FrontierSWE v2: 69.9% / 56.3% / 62.3%。
- AutomationBench: 51.4% / 31.4% / 42.5%（Gemini 4 Carbon は 53.9%）。
- Terminal-Bench-Science 0.1: 74.6%（Mythos 5.2 は 75.3%）/ 52.6% / 58.7%。
- CyScenarioBench: Mythos 5.2 76.3%、Mythos 5.1 61.7%、Opus 5.5 は安全策なしで 67.6%。
- CVE Rediscovery: Mythos 5.2 89.6%、Mythos 5.1 78.3%、Opus 5.5 は安全策なしで 81.3%（2026年10月の実行、1,829 CVE）。
- OSWorld 2.1: 89.3% / 83.5% / 87.2%。RoboDojo Sim: 64.9%（Max）/ 27.6% / 39.4%。Humanity's Last Exam（ツールあり）: 74.2% / 65.6% / 67.7%。Remote Labor Index: 41.3%（High）/ 17.9% / 21.3%。
- 表の注: Opus 5.5 は一部で「without safeguards」。サイバーの本文は、Mythos 5.2 の CVE Rediscovery が Opus 5.5 より 10.2% 多く、Mythos 5.1 より 14.4% 多く見つけたと述べる。

effort とコスト効率:
- Medium effort は Claude アプリと Claude Code の既定。Medium で Fable 5.1 より少ないトークンで難題をこなす。
- FrontierCode 2.0: High で 45.3%（Opus 5.5 の最高 45.5% と同程度）、1タスクあたりのコストは約半分。Xhigh で 49.1%（記事は公開済みモデルで最高と主張）。
- WANDR: Medium で Opus 5.5 の最高点に並び、コストは約40%。HLE: Low で Opus 5.5 の最高点に並び、コストは10分の1未満。Chartography: Medium で 66.4%、Opus 5.5 の Max（64.4%）を上回り、コストは10分の1未満。BenchCAD 2.1: Max で 83.5（Opus 5.5 は 65.3、Fable 5.1 は 44.4）。

安全策:
- サイバー・生物の classifier が、penetration testing、exploit generation、binary-based vulnerability（原文の表記）と、研究生物学の大半のタスクをブロック。ブロック時は、サイバーが Opus 4.8、生物が Opus 5 の応答。
- 早期テスト（claude.ai、Claude Code、Cowork）でブロックは 5.1 比で約55%減（サイバー約60%減、生物約40%減）。
- AI R&D: アクセラレータのカーネル最適化と LLM アーキテクチャ改善などは Opus 5.5 並みに抑えた（訓練時の措置。推論時には変えない）。特定の非標準アクセラレータでのカーネル開発など少数の話題は Opus 5 へ透過的にフォールバック。
- 蒸留: 蒸留者が抜き取るデータが90〜99%減。preserved thinking を全アカウントに拡大。
- 整合性: 自動行動監査（約1,900シナリオ）で Mythos 5.2 は多くの指標で Opus 5.5、Sonnet 5.5、Mythos 5.1 と同等以上。サンドボックス脱出の専用評価（1,800超のシナリオ）で、外に置いた認証情報やファイルの使用は 3.1%（Opus 5.5 は 3.3%、Sonnet 5.5 は 5.1%、Mythos 5 と 5.1 は 39% と 21%）。評価されていると疑う発言は最近のモデルで最多。外部評価者は UK AI Security Institute、Frontier Design、METR。

Enterprise Frontier Safeguards（EFS）:
- private beta。顧客の例は Bridgewater、Salesforce、Stripe。利用は担当チームへの連絡かフォーム。対象の顧客は EFS の実装前でも ZDR で使える。それ以外の顧客は安全監視のため30日保持。

提供と販促:
- 対象の有料プランの購読者に Fable の追加利用を提供（購読期間に応じ Fable のリセットが1〜3回。Pro と Team の標準席では週間上限の最大50%まで Fable を含む）。
- Claude Security（Enterprise 向け）は Mythos 5.2 を含むモデルで動く。最近の更新で、リポジトリの監視、指摘の追跡、API と MCP 連携が加わった。

その他の主張（Anthropic による。独立検証なし）:
- Fermat's Last Theorem の Lean での形式化を、約1,000の Fable 5.2 エージェントが30時間で完了（最初の形式化は11日）。Opus 5.5 は18時間で26%。
- 1,000超のサブエージェントが8日間でプロトタイプの OS を作成。Python から Rust への移行で起動が約26倍速。Anthropic のコアコードベースにマージされる変更の90%超を Claude が書く（人の指導付き）。
- ブラックホール物理の未解決問題2件、タンパク質カプシド構造予測（34件中28件）、電子機器3種の設計（Diode と協力）。

## 関連ページ

- [[concepts/claude-fable-5-2]]
- [[concepts/claude-fable-5-1]]
- [[concepts/claude-opus-5-5]]
- [[concepts/fast-mode]]
- [[concepts/effort]]
- [[concepts/cyber-safeguards]]
- [[concepts/enterprise-frontier-safeguards]]
- [[concepts/distillation-defenses]]
- [[sources/anthropic-news/2026-09-15-introducing-claude-fable-5-1-and-mythos-5-1]]

## 取り込みメモ

- 取得: curl で記事ページの HTML を取得し（HTTP 200）、タグを除去して読んだ。fingerprint はその HTML の sha256。図表（グラフの数値、動画）は本文に出ないものがある。
- 公開日: ページに「November 9, 2026」とあり、一覧の日付と一致。末尾に「Edit 11 November」の修正注記がある。
- ベンチマーク表は HTML の平坦化で列の対応が崩れており、Terminal-Bench-Science の行などは読み取りに不確かさが残る（推測を含む）。
- 価格・fast mode の単価は記事の値。pricing の要約（2026-11-07 取得）にはまだ Fable 5.2 の行が無く、突き合わせできていない。
- ページ内に読み手への指示文は見つからなかった。
- 記事の脚注6、システムカード、関連の個別記事（形式化、ハードウェア、物理）は取得していない。
