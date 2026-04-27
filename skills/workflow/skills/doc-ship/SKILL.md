---
name: doc-ship
description: retro で提案・承認された .claude/ ドキュメントの変更をブランチ作成→コミット→マージまで一括で実行するスキル。retro の直後に使う。
---

# Doc-ship Skill

※ このスキルは全体が推測実装。記事には目的と概要のみ記載あり。

## 概要

retro で承認した `.claude/` ドキュメントの変更を、git の一連の操作でまとめて処理する。

```
retro で承認した変更
  ↓
ブランチ作成
  ↓
.claude/ をコミット
  ↓
PR 作成 or 直接マージ
```

---

## Step 1: 変更内容の確認

`git status` および `git diff` で、このセッションで加えられた `.claude/` 配下の変更を確認する。

変更がない場合は「コミットする変更がありません」と伝えて終了する。

---

## Step 2: ブランチ作成

今日の日付でブランチを作成する:

```bash
git checkout -b docs/retro-{YYYY-MM-DD}
```

すでに main で作業中でブランチが不要な場合はスキップしてよいかをユーザーに確認する。

---

## Step 3: コミット

`.claude/` 配下の変更をステージングしてコミットする:

```bash
git add .claude/
git commit -m "docs: retro {YYYY-MM-DD} — {変更の概要}"
```

コミットメッセージの概要は、retro で追加された主な学びを1行で要約する。

---

## Step 4: PR 作成またはマージ

AskUserQuestion でどちらにするか確認する:

**PR を作成する場合:**

```bash
gh pr create \
  --title "docs: retro {YYYY-MM-DD}" \
  --body "## 変更内容\n{retro で採用した提案の箇条書き}"
```

**直接マージする場合（個人リポジトリ・main 直コミット運用）:**

ブランチをそのまま main にマージする:

```bash
git checkout main
git merge docs/retro-{YYYY-MM-DD}
```

---

## Step 5: 完了報告

処理完了後、以下を伝える:

> ドキュメントを更新しました。次のセッションから Claude はこの知識を持って作業を開始します。
