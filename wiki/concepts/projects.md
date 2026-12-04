---
type: concept
title: Projects（作り直された Projects）
updated: 2026-12-04
sources:
  - sources/docs/2026-12-04-claude-projects
  - sources/docs/2026-11-07-claude-projects
  - sources/docs/2026-10-10-claude-projects
  - sources/claude-blog/2026-09-17-projects-redesigned
  - sources/claude-dev/2026-10-06-claude-code-in-the-cloud
  - sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03
---

# Projects

## 概要

コーディネーターのチャットが作業をスレッドに振り分け、各スレッドが作業を進める仕組み。各スレッドは、専用のブランチを持つ Claude Code の cloud session として動く（[[sources/claude-blog/2026-09-17-projects-redesigned]]）。

## 現状（as of 2026-12-04）

- **Pro、Max、Ultra、Team、Enterprise でパブリックベータ**（2026-12-04 再取得の docs）。Pro／Max／Ultra は段階展開中で、サイドバーに無ければ More の下を探し、無ければ waitlist がある。Team／Enterprise は Owner が組織で有効化する（Cloud sessions、Chat and Cowork unified、Project coordinator の3設定。coordinator は Beta 表示）。Enterprise は Lite 以外のシートが必要で、Standard／Chat シートは Code タブ無しで claude.ai から使う（[[sources/docs/2026-12-04-claude-projects]]）。
- 新しいスレッドの1日200という上限は、**現行の docs（2026-12-04 取得）には記載が無い**。2026-10-10 の docs 要約と claude-dev（10-06）にはあった（公開時点の値として扱う）。同時に走らせる本数は会話で指示する形で、保存されるが強制されないと docs にある（[[sources/docs/2026-12-04-claude-projects]]、[[sources/docs/2026-10-10-claude-projects]]、[[sources/claude-dev/2026-10-06-claude-code-in-the-cloud]]）。
- スレッドは通常は cloud session。Remote Control を通じて自分のコンピューターでも動かせる。そのコンピューターには v2.1.302 以降が必要（2026-12-04 の docs。2026-10-10 の要約は v2.1.280 以降）（[[sources/docs/2026-12-04-claude-projects]]、[[sources/docs/2026-10-10-claude-projects]]）。
- project は1人の利用者のもので、共有できない（[[sources/docs/2026-12-04-claude-projects]]）。2026-10-10 の要約にあった「組織単位の制御は無い」は古い。現在は Owner が組織で Projects のオン／オフを制御し、カスタムロールには権限が要る（[[sources/docs/2026-12-04-claude-projects]]）。
- 使うには Claude GitHub App が必要（[[sources/claude-dev/2026-10-06-claude-code-in-the-cloud]]）。docs では、コードを扱う project の前提として github.com 上のリポジトリ、push 権限、Claude GitHub App を挙げている。`/web-setup` のトークンだけでは足りない（[[sources/docs/2026-10-10-claude-projects]]）。
- 提供面は claude.ai/code、デスクトップの Code タブ、モバイルアプリ。ターミナル CLI、VS Code、JetBrains、Bedrock などでは使えない（[[sources/docs/2026-12-04-claude-projects]]、[[sources/docs/2026-10-10-claude-projects]]）。
- 既定では、スレッドは Opus・high effort、コーディネーターは Opus・low effort。project instructions は最大16,000文字（[[sources/docs/2026-10-10-claude-projects]]）。
- 使用量は他の Claude Code セッションと同じプラン上限に数えられる（[[sources/docs/2026-10-10-claude-projects]]）。
- Claude Enterprise 向けの projects の新しい体験（ベータ）が、Analytics API（`GET /v1/organizations/analytics/projects`）と Compliance API（`is_coordinated: true`、`chan_` 始まりの ID）の対象になった（11-30）。docs の 2026-12-04 取得で Team／Enterprise が対象に入っており、整合する（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。

## 変更履歴

- 2026-12-04 — docs を再取得。**Team と Enterprise が対象に加わった**（Owner の有効化が前提）。1日200スレッドの記述は見当たらない。Remote Control の要件は v2.1.302 以降。組織単位の制御（Owner の設定、カスタムロール権限）が記載されている（[[sources/docs/2026-12-04-claude-projects]]）
- 2026-11-30 — Analytics API と Compliance API が新しい projects の体験（Enterprise のベータ）を対象に追加（[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）
- 2026-11-07 — docs を再取得（Lint の指摘対応）。提供プランは Pro、Max、**Ultra**（以前の要約は Ultra が抜けていた）。段階は引き続き public beta、Team／Enterprise は未提供。1日200スレッドの記述は再取得分で見つからず、未解決に記録した（[[sources/docs/2026-11-07-claude-projects]]）
- 2026-10-10 — docs を取り込み直した（fingerprint が 30af5d… から 7d4a17… に変わった）。提供範囲（Pro／Max でパブリックベータ、Team／Enterprise は未提供）や上限値に、記述の変更は見つからなかった。取り込みの範囲を全文に広げ、現状に提供面・既定モデル・instructions の上限などを追加した（[[sources/docs/2026-10-10-claude-projects]]）
- 2026-10-10 時点 — ドキュメントでは、Remote Control を通じた自分のコンピューターでのスレッド実行が記載されている（09-17 の発表では「近日」）（[[sources/docs/2026-10-10-claude-projects]]）。いつ提供が始まったかは不明
- 2026-09-17 — 作り直した Projects をベータで提供開始（[[sources/claude-blog/2026-09-17-projects-redesigned]]）。ブログの予定は、最初は一部の Pro／Max、翌週に Pro／Max の利用者へ、その後 Team／Enterprise を含む全プランへ拡大というものだった。2026-10-10 時点の docs では、提供はまだ Pro と Max で、順次展開中、Team と Enterprise は未提供のまま（[[sources/docs/2026-10-10-claude-projects]]）。「全プランへ」はまだ実現しておらず、「翌週」の Pro／Max 全体への拡大が済んだかどうかは docs からは分からない（waitlist があり、段階的展開と書かれている）。提供範囲は docs を正とする

## 未解決・矛盾

- 解決済み（2026-12-04）: Team／Enterprise での提供。docs の 2026-11-07 取得は「未提供」、platform-docs の 11-30 は Enterprise に新しい体験をベータで提供と、食い違っていた。2026-12-04 の docs が Team と Enterprise を対象に含めたため、docs を正として採用した。11-07 の記述は更新前の値（[[sources/docs/2026-12-04-claude-projects]]、[[sources/docs/2026-11-07-claude-projects]]、[[sources/platform-docs/2026-12-03-release-notes-2026-11-09-to-12-03]]）。
- 解決済み（2026-12-04、削除と判断）: 「新しいスレッドは1日200まで」は、現行 docs のページ本体に記載が無い（"200" は "200 ms" の例のみ）。10-10 の docs と claude-dev にはあった。上限が廃止されたのか別ページに移ったのかは未確認（推測: 廃止または非掲載）。現状の上限は不明として扱う（[[sources/docs/2026-12-04-claude-projects]]、[[sources/docs/2026-10-10-claude-projects]]）。
- 解決済み（2026-10-10）: 提供範囲の表現が、09-17 の記事（[[sources/claude-blog/2026-09-17-projects-redesigned]]）と 10-06 の記事（[[sources/claude-dev/2026-10-06-claude-code-in-the-cloud]]）で違っていた。ドキュメントの記述（Pro／Max でパブリックベータ、順次展開、Team／Enterprise は未提供）を採用した（[[sources/docs/2026-10-10-claude-projects]]）。後に Team／Enterprise は対象に加わった（上記）。
- 未確認: 既定モデル（スレッド Opus・high effort、コーディネーター Opus・low effort）は、2026-12-04 の docs で確認していない（[[sources/docs/2026-12-04-claude-projects]]）。
