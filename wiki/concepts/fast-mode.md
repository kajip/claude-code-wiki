---
type: concept
title: fast mode
updated: 2026-12-04
sources:
  - sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2
  - sources/pricing/2026-11-07-pricing
  - sources/platform-docs/2026-12-04-fast-mode
  - sources/platform-docs/2026-11-07-fast-mode
  - sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions
  - sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09
  - sources/pricing/2026-10-10-pricing
  - sources/pricing/2026-10-22-pricing
  - sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5
  - sources/claude-dev/2026-09-22-getting-the-most-out-of-opus-5-5
  - sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5
  - sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5
  - sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296
  - sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20
  - sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305
  - sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316
  - sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
  - sources/pricing/2026-12-04-pricing
  - sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328
  - sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336
---

# fast mode

## 概要

同じモデルのまま出力を速く返すモード。Opus 5.5 では最大2.5倍速く、単価は高くなる（[[sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5]]）。

## 現状（as of 2026-12-04）

- **platform-docs の fast mode ページ（2026-12-04 取得）が提供範囲の正**: 対象は Fable 5.2、Mythos 5.2、Opus 5.5（Available）と Opus 5（研究プレビュー）で、Opus 4.8 の行は無い。Fable 5.2 と Mythos 5.2 は Claude API、Google Cloud の Anthropic managed と Google managed、Foundry（Anthropic ホスト）。Opus 5.5 は Claude API、Google Cloud（Anthropic managed）、Foundry（Azure ホスト）。Opus 5 は Claude API のみ。Claude Platform on AWS と Bedrock は表に無い。Foundry は `-fast` 付きの専用モデル ID（`claude-fable-5-2-fast` など）を使い `speed` は付けない。ベータヘッダー `fast-mode-2026-02-01` は表の上では Opus 5 のみ必要。Batch API と Priority Tier とは併用不可（[[sources/platform-docs/2026-12-04-fast-mode]]）。
- 価格ページ（2026-12-04 取得）の fast mode の節は上と一致: 入力／出力は Fable 5.2 と Mythos 5.2 が $16／$80、Opus 5.5 が $8／$40、Opus 5 が $10／$50。研究プレビューは Opus 5 のみ。全コンテキスト（200k 超を含む）に適用、キャッシュとデータ所在地の倍率は重なる。Google managed の価格は Google Cloud が決める。Mythos 5.2 の提供先は fast mode ページを参照とだけ書く（[[sources/pricing/2026-12-04-pricing]]）。platform-docs の fast mode ページも同額（[[sources/platform-docs/2026-12-04-fast-mode]]）。
- **置き換えの注記**: 以下の 11-07 取得の2行（価格ページ・fast mode ページ）は当時の値で、Opus 4.8 の行と提供先の列挙は上の 12-04 版が置き換える。単価と Opus 5.5 の提供先は変わっていない。
- 価格ページ（2026-11-07 取得）は、Opus 5 と Opus 4.8 の fast mode だけを研究プレビューとし、Opus 5.5 は外れている。fast mode の価格は 200k 入力トークン超を含む**全コンテキスト**に掛かる。入力／出力は Opus 5.5 が $8／$40、Opus 5 と Opus 4.8 が $10／$50。提供先は Claude API（first-party）と、Opus 5.5 に限り Claude Models on Google Cloud（Anthropic managed）および Microsoft Foundry（Azure ホスト）。Batch API では使えない。キャッシュとデータ所在地の倍率は重ねて掛かる（[[sources/pricing/2026-11-07-pricing]]）。
- platform-docs の fast mode ページ（2026-11-07 取得）の対応表も同じ: Opus 5.5 は Claude API、Claude Models on Google Cloud（Anthropic managed）、Microsoft Foundry（Azure ホスト）で「Available」。Opus 5 と Opus 4.8 は Claude API のみで研究プレビュー。Opus 5 を使うには担当者への連絡かウェイトリストが必要。Priority Tier の契約とは併用できず、Batch API でも使えない。Opus 4.8 の fast mode は 2026-11-30 に削除（[[sources/platform-docs/2026-11-07-fast-mode]]）。
- **Claude Platform on AWS と Bedrock での扱い**: 価格ページの提供先にも、fast mode ページの対応プラットフォーム（Claude API、Google Cloud（Anthropic managed）、Foundry）にも載っていない。「使えない」と明言した記述は見つからず、載っていないだけなので、使えるかどうかは**未確認**（[[sources/pricing/2026-11-07-pricing]]、[[sources/platform-docs/2026-11-07-fast-mode]]）。
- **Opus 5.5 の fast mode は 2026-10-15 に研究プレビューを脱した**。アクセス申請は不要で、`fast-mode-2026-02-01` ベータヘッダーも不要（付けても動く）。Start／Build／Scale の usage tier に既定のレート制限が付く。Opus 5 と Opus 4.8 は研究プレビューのままで、ヘッダーが必要（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- Claude in Microsoft Foundry（Azure ホスト）でも Opus 5.5 の fast mode が使える（10-15）（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- Claude Code の `/fast` ダイアログから、Opus 5.5 の "(research preview)" ラベルが消えた（2.1.304）（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）。
- 以下の「研究プレビュー」の記述は、Opus 5.5 については 10-15 より前の状態（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- Opus 5.5 の fast mode: 入力 $8、出力 $40（100万トークンあたり）。Claude Code と Claude Platform で使える（[[sources/anthropic-news/2026-09-22-introducing-claude-opus-5-5]]、[[sources/pricing/2026-10-10-pricing]]）。
- 価格ページの **2026-10-10 の値（更新前）**: **研究プレビュー**。対象は Opus 5.5、Opus 5、Opus 4.8。API では Claude API（first-party）だけで使え、Batch API では使えない（[[sources/pricing/2026-10-10-pricing]]）。
- Opus 5.5 の公開時点では**研究プレビュー**。extra usage を有効にしておく必要がある。Claude Code では `/fast` で有効にする（[[sources/claude-dev/2026-09-22-getting-the-most-out-of-opus-5-5]]）。
- キャッシュを保つため、セッションの最初に有効にすることを推奨（[[sources/claude-dev/2026-09-25-what-a-task-costs-on-opus-5-5]]）。
- （公開時点 2026-08-14 の説明）fast mode はキャッシュのキーに含まれ、途中で有効にすると再処理が fast mode の価格で行われる。有効にするなら最初に。無効に戻すときはキャッシュ上の費用は無い（[[sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions]]）。
- Sonnet 5.5 には fast mode が無い（[[sources/claude-dev/2026-09-28-building-with-claude-sonnet-5-5]]）。
- Claude Tag（Slack）でも `!fast`／`!fast off` で切り替えられる（2.1.290）（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）。
- Claude Code の CHANGELOG は、**Opus 4.8 の fast mode を 2026-10-30 付けで非推奨**とし、**2026-11-30 に削除**すると記載（2.1.316）。削除後、Opus 4.8 の fast mode リクエストはエラーになり、標準の Opus 4.8 にはフォールバックしない。Opus 5.5 への移行で高速化を維持できる（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）。
- **Claude Platform のリリースノート（10-30）が Opus 4.8 の fast mode の非推奨を確認**。2026-11-30 に削除し、以降 `claude-opus-4-8` への `speed: "fast"` はエラーを返す。移行先は Opus 5.5（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）。
- Claude Models on Google Cloud（Anthropic managed）でも Opus 5.5 の fast mode が使える（10-22）（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）。価格ページの 10-22 取得版は「パートナーのクラウドでは使えない」としていたが、11-07 取得版で明記された（下の未解決を参照）。
- Fable 5.2 と Mythos 5.2（2026-11-09）にも fast mode がある（最大2.5倍速、入力 $16／出力 $80）。提供先は Claude Code、Claude Platform、Claude Models on Google Cloud（Anthropic managed と Google managed）、Microsoft Foundry（Anthropic hosted）。Mythos の fast mode は Verification Programs の組織のみ（発表時点の記載。platform-docs の 12-04 版の表に Mythos 5.2 の提供先と単価はあるが、この組織限定の条件は載っておらず未確認）。提供先と単価は 12-04 版 platform-docs の表と一致（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]、[[sources/platform-docs/2026-12-04-fast-mode]]）。→ [[concepts/claude-fable-5-2]]
- **Opus 4.8 の fast mode は 2026-11-30 に削除された**（リリースノート 11-30、完了形）。`claude-opus-4-8` への `speed: "fast"` はエラーを返し、Opus 4.8 自体は使える。続けるには `speed` を外す。fast mode を使い続けるには Opus 5.5 に移行して `speed: "fast"` を維持。Managed Agents の agent で `speed: "fast"` の Opus 4.8 を使っている場合は、`speed` を除いた `model` オブジェクトで更新する（新しい agent version ができる）。fast mode から Opus 4.8 へのフォールバックを使っているなら、refusals-and-fallback の該当節で `speed` の設定を確認（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- **Fable 5.2 の fast mode**（11-09、リリースノート）: Messages API、Claude API で最大2.5倍の出力トークン毎秒、入力 $16／出力 $80、`speed: "fast"`、ベータヘッダー不要。発表記事の値と一致。リリースノートの「Claude API のみ」は発表時（11-09）の記述で、現在の提供先は platform-docs の fast mode ページ 12-04 版が正（Google Cloud と Foundry も含む）（[[sources/platform-docs/2026-12-04-fast-mode]]、[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。

- **Vertex の fast mode（Claude Code 2.1.322）**: global、us、eu リージョンで使える。Vertex が拒否した場合は標準速度にフォールバックする。同じ版で、`/fast on|off` が Vertex で plugin の `config.set` hook に尋ねない問題も修正（2.1.323）（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。価格ページと fast mode ページの提供先の列挙（Claude Models on Google Cloud の Anthropic managed と Google managed、Foundry など）には、「Vertex」の語での記載が無く、Google Cloud のどの提供形態に当たるかは未確認（推測を避けた）。
- 2.1.330 の修正: Google Cloud の Agent Platform 上の `claude -p` が、モデルを `ANTHROPIC_MODEL` か settings ファイルから取る場合に `--settings '{"fastMode":true}'` を無視していた問題。この種の実行は fast mode の価格で課金される（[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）。

## 変更履歴

- 2026-12-04 — platform-docs の fast mode ページを再取得: 対象が Fable 5.2／Mythos 5.2／Opus 5.5／Opus 5 になり Opus 4.8 の行が消えた。Fable 5.2／Mythos 5.2 は Claude API、Google Cloud（Anthropic managed と Google managed）、Foundry（Anthropic ホスト）。提供範囲の正をこの版に更新し、11-07 版の記述は置き換え（古い記述は現状に注記として残した）（[[sources/platform-docs/2026-12-04-fast-mode]]）
- 2026-12-04 — Claude Code の CHANGELOG を反映: 2.1.322 の Vertex の fast mode、2.1.330 の Agent Platform での `fastMode` 設定の修正（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]、[[sources/gh-changelog/2026-12-04-v2-1-329-to-2-1-336]]）
- 2026-12-04 — 価格ページ（12-04 取得）の fast mode の表: Opus 4.8 の行が消え、Fable 5.2／Mythos 5.2（$16／$80）が加わった。Fable 5.2 の提供先に Google Cloud（Anthropic managed と Google managed）と Foundry（Anthropic ホスト）を明記（[[sources/pricing/2026-12-04-pricing]]）
- 2026-11-30 — Opus 4.8 の fast mode を削除。2026-11-09 — Fable 5.2 の fast mode（$16／$80）を Claude API で提供（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-12-04 — Fable 5.2／Mythos 5.2 の fast mode（$16／$80、最大2.5倍速）が発表された（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）
- 2026-11-07 — 価格ページと fast mode ページを再取得。提供先に Claude Models on Google Cloud（Anthropic managed）の Opus 5.5 が明記された。10-22 版の要約にあった「Claude Platform on AWS とパートナーのクラウドでは使えず」は原文の言い切りではなかったため、「一覧に載っていない。AWS は未確認」に修正した（古い記述は上の現状から差し替え、ここに記録）。単価は変更なし。価格ページの Haiku 3.5 の行は消えた（[[sources/pricing/2026-11-07-pricing]]、[[sources/platform-docs/2026-11-07-fast-mode]]）
- 2026-10-30 — Opus 4.8 の fast mode を非推奨、2026-11-30 に削除（platform-docs で確認）（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）
- 2026-10-22 — Claude Models on Google Cloud（Anthropic managed）で Opus 5.5 の fast mode が使えるように（[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）
- 2026-10-31 — 2.1.316: Opus 4.8 の fast mode を非推奨（2026-10-30 付け）、削除は 2026-11-30 と発表（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]）
- 2026-10-22 出典の表記を整理（Lint）: 「（同）」「（同上）」1 件を直前の出典のリンクに展開、出典の無かった 1 行に出典を付与。内容の変更なし
- 2026-10-22 — 価格ページが更新され、Opus 5.5 の fast mode が研究プレビューから外れた（Opus 5 と Opus 4.8 は研究プレビューのまま）。全コンテキストに fast mode の料金が掛かる旨も明記（[[sources/pricing/2026-10-22-pricing]]）
- 2026-10-20 — 2.1.304: `/fast` ダイアログの Opus 5.5 から "(research preview)" を削除（[[sources/gh-changelog/2026-10-21-v2-1-303-to-2-1-305]]）
- 2026-10-15 — Opus 5.5 の fast mode が研究プレビューを脱し、申請とベータヘッダーが不要に。Microsoft Foundry でも提供（[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）
- 2026-08-14 — （公開時点）キャッシュと fast mode の関係を説明する記事が公開された（[[sources/claude-blog/2026-08-14-maximizing-the-value-of-your-claude-code-sessions]]）
- 2026-09-22 — Claude API で Opus 5.5 の fast mode を研究プレビューとして提供開始（[[sources/platform-docs/2026-10-09-release-notes-2026-09-10-to-10-09]]）
- 2026-10-06 — 2.1.290: Claude Tag で fast mode に対応（[[sources/gh-changelog/2026-10-10-v2-1-290-to-2-1-296]]）

## 未解決・矛盾

- 解決（2026-12-04、platform-docs 12-04 版を採用）: Fable 5.2 の fast mode の提供先について、記事（Google managed と Foundry を含む）と、リリースノート 12-03 の「Claude API のみ」の食い違い → platform-docs の fast mode ページ 12-04 版の表が記事と一致（Claude API、Google Cloud の Anthropic managed と Google managed、Foundry（Anthropic ホスト））。リリースノートの記述は発表時の記載として扱う。価格ページ 12-04 版も一致するが、提供範囲の正は platform-docs（[[sources/platform-docs/2026-12-04-fast-mode]]、[[sources/pricing/2026-12-04-pricing]]、[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- 解決済み（2026-12-04）: pricing の Opus 4.8 の fast mode の行 → 12-04 取得版で消えた（[[sources/pricing/2026-12-04-pricing]]）。
- 解決（2026-12-04、platform-docs 12-04 版を採用）: Mythos 5.2 の fast mode の提供先 → Fable 5.2 と同じ（Claude API、Google Cloud の Anthropic managed と Google managed、Foundry（Anthropic ホスト））（[[sources/platform-docs/2026-12-04-fast-mode]]）。
- 未確認（2026-12-04）: Mythos 5.2 の fast mode が Verification Programs の組織のみ、という発表記事の条件。platform-docs の 12-04 版の表と価格ページには記載が無い（[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]、[[sources/platform-docs/2026-12-04-fast-mode]]）。
- 解決済み（2026-11-07）: 価格ページ 10-22 版の「fast mode はパートナーのクラウドでは使えない」と、10-22 のリリースノートの「Google Cloud（Anthropic managed）で Opus 5.5 の fast mode が使える」の食い違い → 価格ページ 11-07 版と fast mode ページが Google Cloud（Anthropic managed）での提供を明記し、解消。Anthropic 運営のクラウド（Google Cloud (Anthropic managed)、Foundry）と、パートナー運営（Google managed、Bedrock）は価格ページで区別されている（[[sources/pricing/2026-11-07-pricing]]、[[sources/platform-docs/2026-11-07-fast-mode]]）。
- 未確認（2026-12-04）: Vertex の fast mode（2.1.322）の対象モデル。CHANGELOG はモデル名を書いていない。価格ページの提供先（Fable 5.2 は Google Cloud の Anthropic managed と Google managed）との対応は不明（[[sources/gh-changelog/2026-11-19-v2-1-321-to-2-1-328]]）。
- 未確認: Claude Platform on AWS と Bedrock で fast mode が使えるか。価格ページにも fast mode ページ（12-04 版でも）にも載っておらず、不可とも書かれていない（[[sources/platform-docs/2026-12-04-fast-mode]]）。
- 解決済み（2026-10-22）: 価格ページ（2026-10-10 取得）は Opus 5.5 の fast mode を研究プレビューとしていたが、10-15 のリリースノートで脱していた。価格ページの 10-22 版が更新され、Opus 5.5 は研究プレビューから外れて食い違いは無くなった（[[sources/pricing/2026-10-10-pricing]]、[[sources/pricing/2026-10-22-pricing]]、[[sources/platform-docs/2026-10-20-release-notes-2026-10-14-to-10-20]]）。
- 解決済み（2026-10-10）: 研究プレビューを終えたかどうか → 価格ページでは研究プレビューのまま（[[sources/pricing/2026-10-10-pricing]]）。
- 解決済み（2026-11-02）: Opus 4.8 の fast mode の非推奨・削除は CHANGELOG のみの記載で、価格ページ（10-22 取得）は Opus 4.8 を研究プレビューの対象に載せたままだった。platform-docs のリリースノート 10-30 が非推奨と 2026-11-30 の削除を確認したため、platform-docs を正として閉じる。価格ページは 10-22 取得で 10-30 より前の版（時点の差）。次回の pricing 取り込みで Opus 4.8 の行が更新されるか確認する（[[sources/gh-changelog/2026-10-31-v2-1-306-to-2-1-316]]、[[sources/pricing/2026-10-22-pricing]]、[[sources/platform-docs/2026-10-30-release-notes-2026-10-22-to-10-30]]）。
- 解決（2026-12-04、platform-docs 12-04 版を採用）: 記事が挙げる Fable 5.2 の Google managed を、価格ページ 11-07 取得版は載せていなかった → 時点の差。12-04 版の platform-docs と価格ページの両方が載せている（[[sources/platform-docs/2026-12-04-fast-mode]]、[[sources/pricing/2026-12-04-pricing]]、[[sources/pricing/2026-11-07-pricing]]）。
- 解決済み（2026-12-04）: Opus 4.8 の fast mode の削除は、予告どおり 2026-11-30 に実施（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。pricing の Opus 4.8 の行は 12-04 取得版で消え、platform-docs の 12-04 版にも無い（上の解決済みを参照）。
- 解決（2026-12-04、platform-docs 12-04 版を採用）: Fable 5.2 の fast mode の単価はリリースノートが記事と一致。提供先の差（リリースノートは Claude API のみ）は、12-04 版の fast mode ページが Google Cloud と Foundry を含めて記事と一致し、解消。リリースノートは発表時の記述（[[sources/platform-docs/2026-12-04-fast-mode]]、[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]、[[sources/anthropic-news/2026-11-09-introducing-claude-fable-5-2-and-mythos-5-2]]）。

