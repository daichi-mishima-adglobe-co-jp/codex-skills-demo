---
name: create-pull-request
description: GitHub のプルリクエストを現在ブランチから作成するスキル。`/create-pull-request`、`PR を作って`、`gh pr create` の代行、差分要約からタイトルと本文の生成、既存 PR の重複確認、`.github/pull_request_template.md` の反映が必要なときに使う。
---

# Create Pull Request

## Overview

現在の Git ブランチを点検し、比較先ブランチの特定、差分の要約、PR タイトルと本文の生成、既存 PR の確認、`gh pr create` の実行までを一貫して進める。
本文は `.github/pull_request_template.md` があればそれを優先し、無い場合は標準フォーマットにフォールバックする。

## Workflow

### 1. 前提確認

以下を確認する。

- Git 管理下にいること。
- 現在ブランチ名を `git branch --show-current` で取得すること。
- 現在ブランチが `main`、`master`、`develop` の場合は、そのまま PR を作らずユーザーに確認すること。
- `git status --short` に未コミット差分がある場合は、PR 対象に含まれない可能性があるため続行可否を確認すること。

### 2. 比較先ブランチを決める

比較先ブランチは次の優先順で決める。

1. ユーザーが明示したベースブランチ
2. `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` で取得できるデフォルトブランチ
3. ローカルに存在する候補ブランチ
   - `origin/develop`
   - `origin/main`
   - `origin/master`
   - `develop`
   - `main`
   - `master`

どれも見つからない場合は、ベースブランチ名を決めずに進めない。

### 3. 差分を確認する

まずは軽い情報から読む。

- `git diff --stat <base>...HEAD`
- `git diff --name-only <base>...HEAD`
- `git log --oneline <base>..HEAD`

必要な場合だけ `git diff <base>...HEAD` を読む。
要約では次を明確にする。

- 何を解決する変更か
- 主な変更点 2-5 件
- テストや確認結果
- 影響範囲やリスク

テスト結果が不明な場合は推測せず、`未実施` または `未確認` と書く。

### 4. 既存 PR を確認する

同じ head ブランチの PR が既に存在するか確認する。

- `gh pr list --head <current-branch> --state open --json number,title,url`

既存 PR がある場合は新規作成しない。URL を返し、必要なら本文更新や追記に切り替える。

### 5. PR 本文を作る

`.github/pull_request_template.md` が存在する場合は、その見出しと順序を維持して埋める。
存在しない場合は以下の構成を使う。

```md
## Summary
- ...

## Changes
- ...

## Test
- ...

## Risks
- ...

## Screenshot
- N/A
```

本文では以下を守る。

- 差分から分かる事実を優先し、推測は書かない。
- 変更点は利用者がレビューしやすい粒度に分ける。
- UI 変更が見当たらない場合、Screenshot は `N/A` または `なし` とする。
- `docs/` や設定変更を含む場合は、それも変更点に含める。

### 6. PR タイトルを決める

タイトルはブランチ名ではなく変更内容ベースで作る。
可能なら Conventional Commits に寄せ、難しい場合でも短く具体的にする。

良い例:

- `fix: handle missing CMS image alt text`
- `feat: add WMJ header navigation component`
- `chore: add Codex skill for pull request creation`

### 7. PR を作成する

`gh` が使える場合は本文を一時ファイルに書いて作成する。

```bash
gh pr create --base "<base>" --head "<current-branch>" --title "<title>" --body-file "<tmpfile>"
```

head ブランチに upstream が無い場合は、必要に応じて先に以下を実行する。

```bash
git push -u origin "<current-branch>"
```

`gh` が未導入、未認証、または失敗した場合は、タイトルと本文をそのままユーザーに返し、手動実行用コマンドも添える。

### 8. 完了報告

最後に以下を簡潔に共有する。

- 作成した PR URL
- ベースブランチ
- タイトル
- 本文に入れたテスト状況
- 未解決の注意点
