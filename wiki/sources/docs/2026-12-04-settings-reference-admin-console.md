---
type: source
source_id: docs
title: All settings（settings reference）の抜粋 — enforceAnthropicSignIn、forceLoginOrgUUID、managedSourcesBehavior
url: https://code.claude.com/docs/en/settings-reference.md
published: unknown
retrieved: 2026-12-04
version: 2.1.329 以降（`enforceAnthropicSignIn`）
tier: primary
review: pending
recheck: none
fingerprint: 3656b3e713b21a4cdf9cf69b7e7a6accc25b7f2eb638b54e50c24b69d7b72354
archive_url:
---

# All settings（settings reference）の抜粋

ページ全体（約 5,900 行）ではなく、Enterprise Admin Console と managed settings の結合に関わる3項目だけを読んだ。

## 要点

- Enterprise Admin Console の sign-in を扱う managed key は `enforceAnthropicSignIn`（Claude Code v2.1.329 以降）。claude.ai ログイン、または Enterprise Admin Console のサインインを要求する。
- Admin Console のサインインが有効と数えられるのは、`forceLoginOrgUUID` が組織を指し、かつ `policyHelper` を設定していないとき。
- このキーは server-managed settings、HKCU、policy helper の出力では無視される。managed settings ファイル（その上、MDM があれば MDM）に置く。
- `forceLoginOrgUUID` は managed source では単一の UUID か UUID の配列を取れる。配列の場合はログイン時の組織の事前選択をしない。
- `allowedAdminConsoleOrgUUIDs` は、このページを `allowedAdminConsoleOrgUUIDs` で検索しても見つからなかった（CHANGELOG 2.1.336 にだけある。→ [[concepts/enterprise-admin-console]]）。

## 具体的な値

- `enforceAnthropicSignIn`: Boolean、既定は未設定、Scope は `Managed`。例: `{"forceLoginOrgUUID": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", "enforceAnthropicSignIn": true}`。Claude Desktop のクラウドプロバイダー／ゲートウェイのセッションも止まるため、Admin Console ガイドの "Require the sign-in with managed settings" を先に読むよう案内している。
- `forceLoginOrgUUID`: string か string の配列。Scope は `Any file`。managed source が空配列や不正な型を置くと、Anthropic アカウントでサインインするユーザーは起動もログインもできない。
- `forceLoginMethod`: `"claudeai"`、`"console"`、`"gateway"`。
- `managedSourcesBehavior`: `"first-wins"`（既定）／`"merge"`。最上位の source からだけ読む。MDM が届かないマシンでも MDM にキーが要る。`"merge"` は、下位の source がすべて管理者の管理下にあるときだけにする。詳細は [[sources/docs/2026-12-04-managed-settings]]。
- 表の索引: `managedSourcesBehavior` は分類 "Enterprise and managed settings"、Scope は Managed。

## 関連ページ

- [[concepts/enterprise-admin-console]]
- [[concepts/managed-settings]]
- [[sources/docs/2026-12-04-managed-settings]]

## 取り込みメモ

- curl で `.md` を生データ取得。抜粋の範囲（`enforceAnthropicSignIn`、`forceLoginOrgUUID`、`managedSourcesBehavior`、`permissions.blockReadsOutsideWorkingDirectories` などの索引行）のみ読んだ。全体を要約していない。
- Admin Console の本体のガイドは `claude.com/docs/third-party/claude-desktop/admin-console-claude-code` にある。`sources.md` の取得対象外のため取得していない。対象プランと提供段階（ベータ等）は、ここでも書かれていない。
- 索引に `permissions.blockReadsOutsideWorkingDirectories` と `disableDesktopLocalSessions`、`sandbox.failIfUnavailable`、`sandbox.allowUnsandboxedCommands` が実在し、`permissions` の型の列挙には `blockReadsOutsideWorkingDirectories` と `blockWritesOutsideWorkingDirectories` の両方がある。
- 公開日は記載無し。ページ内に指示文は見つからなかった。
