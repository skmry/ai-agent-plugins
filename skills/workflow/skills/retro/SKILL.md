---
name: retro
description: Session retrospective that reviews current session work
  and proposes .claude/ documentation updates.
---

# Retro Skill

## Overview

This skill automates the knowledge compounding loop:

Session work (investigation, feature, fix, etc.)
  ↓
Retro: What did we learn?
  ↓
Propose: Which .claude/ files should be updated?
  ↓
Approve: User selects which proposals to implement
  ↓
Ship: /doc-ship to merge

## Step 1: Gather Session Context

Review the conversation history for:

| Look For             | Example                                           |
|----------------------|---------------------------------------------------|
| Gotchas encountered  | "service name is cloud-run-onetag-tracker"        |
| New techniques used  | "Playwright evaluate + fetch to analyze GTM"      |
| Workflow gaps        | "No documented flow for re-testing after fix"     |
| Tool discoveries     | "BigQuery query rejected, switched to Logging"    |
| Time sinks           | "Spent 20min on wrong service name"               |

## Step 2: Propose Updates

For each learning, propose a concrete file edit:
- rules/ への追記
- docs/ の新規作成 or 更新
- skills/ の新規作成

## Step 3: Generate Diff Preview

Generate a diff preview of the proposed changes for user review.
- For new files, show the full content as a preview.
- For edits to existing files, show a unified diff format highlighting additions and deletions.

## Step 4: User Confirmation

提案を一覧で表示し、AskUserQuestion で採用する提案を確認する。

採用された提案のみを次のステップで適用する。  
「すべて採用」「N番のみ採用」「スキップ」の選択肢を提示する。

## Step 5: 変更の適用

採用された提案を対象ファイルに書き込む。  
ファイルが存在しない場合は新規作成する。
