# upstream サブエージェントカタログ

> サブエージェントはスキル（SKILL.md）とは異なる形式です。独立したコンテキストで動作する専門エージェントとして定義されます。  
> 管理方針は [`docs/skills-overview.md`](skills-overview.md) を参照。フロー別の使いどころは [`docs/new-business-flow.md`](new-business-flow.md) を参照。

---

## スキルとサブエージェントの違い

| 比較軸 | スキル（SKILL.md） | サブエージェント（.md） |
|-------|-----------------|---------------------|
| 動作 | Claude の行動指針を変える | 独立したコンテキストで動く別エージェント |
| 呼び出し | 「〇〇スキルを使って」と指示 | `new_task` で委譲、または「〇〇エージェントを使って」 |
| 用途 | 特定の作業フロー・ドキュメント生成 | 深い専門性が必要な長いタスク |
| インストール | `.claude/skills/` に配置 | `.claude/agents/` に配置 |

---

## 発見ツール

スキル・サブエージェント・フック・コマンド・プラグインを横断的に探したい場合:

- **[hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** — Claude Code の全リソースを網羅するキュレーションリスト（1,145+ コミット、活発に更新）

---

## 参照元リポジトリ

| ソースID | リポジトリ | 備考 |
|---------|-----------|------|
| `VA` | [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 131+ サブエージェント、カテゴリ別バンドルでインストール可能 |

**カテゴリ別一括インストール:**
```
/install-github VoltAgent/awesome-claude-code-subagents/categories/01-core-development
/install-github VoltAgent/awesome-claude-code-subagents/categories/04-quality-security
```

---

## product-discovery フロー別ガイド

### 実装フェーズ全般（build-mockup 中・本格開発移行後）

| サブエージェント | ソース | 使うタイミング |
|---------------|-------|--------------|
| `fullstack-developer` | `VA` | DB・API・フロントエンドをまたぐ機能をまとめて実装したい |
| `refactoring-specialist` | `VA` | 既存コードを動作を壊さず整理・クリーンアップしたい |
| `debugger` | `VA` | バグの根本原因を特定・修正したい |
| `documentation-engineer` | `VA` | API docs・チュートリアル・ガイドを体系的に整備したい |

### 品質・セキュリティ

| サブエージェント | ソース | 使うタイミング |
|---------------|-------|--------------|
| `code-reviewer` | `VA` | セキュリティ・品質・ベストプラクティスの観点でコードをレビューしたい |
| `qa-expert` | `VA` | テスト戦略・テストケース設計・QA プロセスを整備したい |
| `security-auditor` | `VA` | セキュリティ脆弱性を網羅的に調査・報告したい |

### AI 製品開発

| サブエージェント | ソース | 使うタイミング |
|---------------|-------|--------------|
| `prompt-engineer` | `VA` | LLM プロンプトの設計・最適化・評価をしたい |

---

## 全サブエージェント一覧（推奨のみ）

VoltAgent の全 131+ サブエージェントのうち、汎用的に使えるものを抜粋。  
言語・フレームワーク固有のもの（spring-boot-engineer・nextjs-developer 等）はカテゴリページで確認する。

### コア開発（category 01）

| サブエージェント | 用途 | upstream リンク |
|---------------|------|----------------|
| `fullstack-developer` | DB・API・フロントエンドをまとめて実装 | [01-core-development](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/01-core-development) |
| `backend-developer` | バックエンド API・データ層の実装 | [01-core-development](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/01-core-development) |
| `frontend-developer` | フロントエンド UI・コンポーネントの実装 | [01-core-development](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/01-core-development) |
| `api-designer` | API 設計・OpenAPI 仕様の作成 | [01-core-development](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/01-core-development) |

### 品質・セキュリティ（category 04）

| サブエージェント | 用途 | upstream リンク |
|---------------|------|----------------|
| `code-reviewer` | セキュリティ・品質・ベストプラクティスのコードレビュー | [04-quality-security](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/04-quality-security) |
| `debugger` | バグの根本原因調査・修正 | [04-quality-security](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/04-quality-security) |
| `qa-expert` | テスト戦略・QA プロセスの設計 | [04-quality-security](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/04-quality-security) |
| `security-auditor` | セキュリティ脆弱性の網羅的な調査 | [04-quality-security](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/04-quality-security) |
| `test-automator` | 自動テストの設計・実装 | [04-quality-security](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/04-quality-security) |

### データ・AI（category 05）

| サブエージェント | 用途 | upstream リンク |
|---------------|------|----------------|
| `prompt-engineer` | LLM プロンプトの設計・最適化・評価 | [05-data-ai](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/05-data-ai) |
| `data-analyst` | データ分析・可視化・インサイト抽出 | [05-data-ai](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/05-data-ai) |

### 開発体験（category 06）

| サブエージェント | 用途 | upstream リンク |
|---------------|------|----------------|
| `refactoring-specialist` | 既存コードのクリーンアップ・整理 | [06-developer-experience](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/06-developer-experience) |
| `documentation-engineer` | API docs・ガイド・README の体系的な整備 | [06-developer-experience](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/06-developer-experience) |
| `git-workflow-manager` | Git ワークフロー・ブランチ戦略の管理 | [06-developer-experience](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/06-developer-experience) |
| `legacy-modernizer` | レガシーコードの現代化・移行 | [06-developer-experience](https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/06-developer-experience) |
