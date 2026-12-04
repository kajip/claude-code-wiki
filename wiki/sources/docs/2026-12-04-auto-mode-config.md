---
type: source
source_id: docs
title: Configure auto mode
url: https://code.claude.com/docs/en/auto-mode-config.md
published: unknown
retrieved: 2026-12-04
version:
tier: primary
review: pending
recheck: none
fingerprint: d02a6413c8e4d74eda49ea148c20fdfda7ef6557c3cae351fb7d304cad5ddcd8
archive_url:
---

# Configure auto mode（2026-12-04 再取得）

## 要点

- 設定リファレンスの骨格は 2026-10-10 取得分と同じ。`autoMode.environment` / `allow` / `soft_deny` / `hard_deny` / `classifyAllShell`、優先順位 4 段、`autoMode` を読むスコープ（ユーザー、managed、`--settings`／Agent SDK。プロジェクトの `.claude/settings*.json` は読まない）。
- 提供範囲の記述は変わらず「全ユーザー、全プロバイダ」。サポートモデルは Permission modes ページを参照、と案内する。段階（プレビュー等）の記載は無い。
- 変わった点（2026-10-10 の wiki 要約と照合できた範囲）: `/auto-mode-setup` の対象プランが Pro、Max、Ultra、Team、Enterprise、Claude Console API key に広がっている。拒否の記録タブが **Recently blocked**。サーバー側分類器の政策名による拒否の節が追加されている。`autoMode.classifyAllShell` が plan モード（分類器がコマンドを審査する間）にも及ぶ。
- 2.1.319 のフォールバック廃止、サードパーティの対応モデル、HIPAA に関する記述はこのページには無い。

## 具体的な値

**`/auto-mode-setup`**
- 対象: Pro、Max、Ultra、Team、Enterprise、Claude Console API key。Pro／Max／Ultra／Team は v2.1.228 以降（ネイティブ Windows は v2.1.233 以降）、Enterprise と Console API key は v2.1.283 以降。
- 既存の `~/.claude/settings.json` に `autoMode` があれば、環境リストへの追加か置換かをまず聞く。ドラフトは丸ごと承認か破棄。承認後、`Bash(*)` など auto mode が無視する `permissions.allow` の削除を提案する。
- 「Unknown command」になる原因: インストール／更新後の最初のセッション、古いバージョン、feature-flag 取得がオフのセッション（telemetry オフ、サードパーティ、Claude apps gateway）で v2.1.304 より前。cloud session では `/auto-mode-setup isn't available in this environment.`。
- 無効化は `skillOverrides: {"auto-mode-setup": "off"}`。`disableBundledSkills` は効かない（組み込みコマンドのため）。

**ルールと優先順位**
- 優先順位は `hard_deny`、`soft_deny`、`allow`（soft_deny の例外）、明示的なユーザーの意図の 4 段。「clean up the repo」は force push の許可にならないが、「force-push this branch」は許可になる。
- 各セクションは独立に評価される（`environment` だけ設定しても他の既定は残る）。リストごとに `"$defaults"` を入れる。
- Code Mode のセッションでは、分類器は `hard_deny` と `soft_deny` をコード全体に実行前に適用する。個別のツール呼び出しを止めるには `permissions.deny`。
- `autoMode.classifyAllShell: true`: auto mode と、plan モードで分類器がコマンドを審査している間、Bash と PowerShell の allow ルールを停止。Code Mode ではこの設定でもコードを審査する。
- 管理側の項目は開発者が消せない。ただし開発者の `allow` が組織の `soft_deny` を上書きしうるので、厳格な境界ではない。

**境界の選び方（表）**
- `permissions.ask`（内容指定のルール）: プロンプトを出し、分類器は自動承認できない。例 `Bash(git push *)`、`Bash(gh pr create *)`。`git -C <dir> push` のような書き方は一致しない（full command を見るなら PreToolUse hook）。
- `permissions.deny`: 分類器の前に効く。ユーザーの意図でも上書きできない。
- 会話での境界: 圧縮で失われうる。

**CLI**
- `claude auto-mode defaults`（`--label`）、`config`、`critique`、`reset`（`--yes`）。`Auto mode server` が `Enabled` の間は、サーバーの組み込みルールが `defaults` の出力と異なりうる。どの `claude auto-mode` サブコマンドもそれを出力しない。

**拒否の確認**
- **Recently blocked** タブ（`/permissions`）で行を選び `r` で承認、`Esc` で反映、`Enter` で後回し、`Ctrl+C` 2 回で破棄。承認は permission rule を追加しない。再試行はもう一度チェックされ、再度ブロックされうる。デスクトップアプリには **Recently blocked** タブも **Auto mode** タブも無い。
- 通知の例: `bash blocked by auto mode · /permissions · Auto mode: [Data Exfiltration]`。`PermissionDenied` hook の `reason` には `Auto mode:` の接頭辞が付かない。
- 判定なしの表示: `Not run · auto mode's check had no usable answer`、`Auto mode could not evaluate this action`。行が無い場合は errors の「Auto mode cannot determine the safety of an action」または「The server returned no safety verdict」を参照。
- サーバー側分類器が広い政策名で拒否する場合の名称: `[Destructive or Unwanted Actions]`、`[Sensitive Information Leakage]`、`[Unauthorized Access]`、`[Undermining Oversight]`、`[Unsanctioned Communication]`。これらの文言は `claude auto-mode defaults` に載らない。対処は、その 1 回なら対象を名指しして指示、信頼する宛先なら `autoMode.environment`、継続なら `autoMode.allow`。

**環境スロット**
- context / trust / sensitivity の 3 種。スロットの一覧は 2026-10-10 取得分と同じ（Host containment は v2.1.257 以降。名前を挙げるまでホスト自身の認証情報の要求はブロック）。`prod`／`production` が単語として名前に含まれるホスト・namespace が sensitive remote target 既定（`prod-db` は該当、`webprod01` は非該当）。
- `/permissions` の **Auto mode** タブは v2.1.246 以降で、auto mode が使えるセッションにのみ表示。managed／`--settings` の項目は読み取り専用。

## 関連ページ

- [[concepts/auto-mode]]
- [[sources/docs/2026-10-10-auto-mode-config]]
- [[sources/docs/2026-12-04-permission-modes]]

## 取り込みメモ

- ページは約 440 行。全体を読んだ。2026-10-10 の要約との差分は要約同士の比較による。取得時の原文が無いため、「新しい」と書いた箇所は、過去の要約に記載が無かったという意味で、実際には以前から原文にあった可能性がある（推測）。
- サンドボックスとの関係は、per-command allowed domains への言及と `classifyAllShell`（Code Mode）のみ。
- ページ内に読み手への指示文は無い（冒頭の Documentation Index の案内のみ。従っていない）。
- 取得は curl。fingerprint は生データの sha256。
