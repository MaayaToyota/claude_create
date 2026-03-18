---
name: create-issue
description: Create a GitHub issue from a free-form text memo. Use this skill whenever the user wants to convert a memo, note, or rough description into a properly formatted GitHub issue. Triggers on phrases like "issueを作って", "このメモをissueに", "create issue from", "メモからissueを起票".
version: 1.0.0
---

# Create Issue from Memo

**Memo:** "$ARGUMENTS"

## Workflow

### Step 1: 入力バリデーション

`$ARGUMENTS` が空の場合は使い方を表示して終了:

```
Usage: /create-issue <メモテキスト>

例:
  /create-issue ログイン機能の改善
  背景: セッション切れが多い
  目的: UX改善
```

メモが 10 文字未満の場合は「内容が少ない可能性があります。続けますか？[y/N]」と確認。

### Step 2: Issue テンプレートを検出

```bash
ls .github/ISSUE_TEMPLATE/ 2>/dev/null
```

| 結果 | 動作 |
|---|---|
| ディレクトリなし / 空 | `"none"` としてフォーマッターに渡す |
| ファイル 1 件 | 自動選択、内容を読み込む |
| ファイル複数 | 番号付きメニューを表示してユーザーに選択させる |

`.yml` 形式のテンプレートの場合は `description:` と `labels:` フィールドを抽出して渡す。

### Step 3: memo-formatter エージェントを起動

以下のプロンプトで `memo-formatter` サブエージェントを起動:

```
Memo:
<$ARGUMENTS の全テキスト>

Template:
<テンプレートファイルの内容、または "none">
```

エージェントが返す JSON:
```json
{"title": "...", "body": "...", "labels": ["..."]}
```

### Step 4: プレビューと確認

```
--- ISSUE PREVIEW ---
Title: <title>

<body>
---------------------
Create this issue? [y/N/edit]
```

- `y` → Step 5 へ
- `N` / 空 → キャンセル
- `edit` → 修正内容を聞いてインラインで適用後、プレビューを再表示

### Step 5: Issue を作成

```bash
gh issue create \
  --title "<title>" \
  --body "<body>" \
  [--label "<label>" ...]
```

成功したら URL を出力:
```
Issue created: https://github.com/owner/repo/issues/NNN
```
