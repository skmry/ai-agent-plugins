---
name: playwright-generate-test
description: 'シナリオに基づきPlaywright MCPを使ってTypeScriptテストを自動生成する。React/Next.js向け。'
---

# Playwrightテスト生成（Playwright MCP使用）

提供されたシナリオに基づき、すべての手順を実行した上でPlaywrightテストを生成する。

## 手順

- シナリオが提供されていない場合はユーザーに確認する。
- 手順をすべて実行する前にテストコードを生成しない。
- Playwright MCPが提供するツールを使って手順を一つずつ実行する。
- すべての手順完了後に、メッセージ履歴に基づいた `@playwright/test` を使うTypeScriptテストを生成する。
- 生成したテストファイルは `tests/` ディレクトリに保存する。
- テストを実行し、パスするまで修正を繰り返す。

## React/Next.js向けのポイント

- ロケーターは `getByRole`、`getByLabel`、`getByTestId` を優先する。
- App Routerのナビゲーション（`page.goto()` + `page.waitForURL()`）を考慮する。
- `expect(page).toHaveURL()` でルーティングを検証する。
- Server Componentsの初期レンダリングを待つため `page.waitForLoadState('networkidle')` を必要に応じて使用する。
