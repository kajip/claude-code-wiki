# 状態スナップショット

毎回の Check で上書きする。出典と取得日を必ず添える。

## Claude Code のバージョン

- 取得日: 2026-12-04
- 出典: npm registry（https://registry.npmjs.org/@anthropic-ai/claude-code/latest ほか、`npm view` の `dist-tags` と `time`）

| タグ | バージョン | 公開日時（JST） |
| --- | --- | --- |
| latest | 2.1.336 | 2026-12-04 03:09 |
| next | 2.1.336 | 2026-12-04 03:09 |
| stable | 2.1.332 | 2026-11-25 07:06 |

- 公開日時は版の公開時刻（`time`）で、stable タグが移った時刻ではない。
- CHANGELOG.md の先頭は 2.1.336（一致。取得日 2026-12-04）。
- 欠番・不一致: 2.1.320 は npm にも CHANGELOG にも無い。2.1.324 は npm に公開されている（2026-11-14 03:42）が、CHANGELOG に無い。以前からの欠番: 2.1.313（npm・CHANGELOG とも無し）、2.1.315（npm のみ）、2.1.297 と 2.1.298（npm に無い）。
- GitHub Releases の最新は v2.1.336（https://github.com/anthropics/claude-code/releases 、取得日 2026-12-04。WebFetch で取得）。
- docs の changelog（https://code.claude.com/docs/en/changelog.md）の最新は 2.1.336（2026-12-03）で、CHANGELOG.md と一致（取得日 2026-12-04）。
- docs の What's New の最新は Week 37（2026-09-07〜11）のまま（取得日 2026-12-04）。

## ドキュメントのページ数（llms.txt）

- 取得日: 2026-12-04
- docs（https://code.claude.com/docs/llms.txt）: 220 件。数え方は `](https://code.claude.com/docs/en/` を含む行の数。同じ数え方の 10-30 は 264 件。11-07 の記録の 275 件は数え方を確かめられない。What's New の節が一覧から外れた（ページ自体は残っている）ことが減少の主因と推測（2026-12-04 の Lint）。
- platform-docs（https://platform.claude.com/llms.txt）: 996 件。数え方は先頭のヘッダーの「English (en) - N pages」。
