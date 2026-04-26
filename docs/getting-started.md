# 導入ガイド — 新規プロジェクトへの設定手順

このリポジトリのテンプレート・スキルを新規プロジェクトに導入する手順。

---

## ステップ 0: このリポジトリをクローン

```bash
git clone <repo-url> ai-harness
```

以降のコマンドは `your-project/` をプロジェクトルートとして説明する。

---

## Claude Code を使う場合

### 1. CLAUDE.md テンプレートを選択してコピー

| バリアント | 内容 | 推奨ケース |
|---------|------|----------|
| `CLAUDE-full.md` | 自律バグ修正・詳細ワークフロー・AskUserQuestion 指示含む | チーム開発・複数 AI ツール併用 |
| `CLAUDE-light.md` | 基本ワークフロー・タスク管理・原則のみ | 個人開発・シンプルな用途 |

```bash
# full 版を使う場合
cp ai-harness/harness-templates/claude/CLAUDE-full.md your-project/CLAUDE.md

# light 版を使う場合
cp ai-harness/harness-templates/claude/CLAUDE-light.md your-project/CLAUDE.md
```

### 2. プロジェクト固有の情報を追記

コピーした `CLAUDE.md` を開き、以下をプロジェクトに合わせて追記・修正する:

- 技術スタックの詳細（バージョン・使用フレームワーク等）
- プロジェクト固有のコーディング規約
- 開発環境のセットアップ手順（あれば）

### 3. 使いたいスキルをプロジェクトへ配置

SKILL.md は [Agent Skills 仕様](https://agentskills.io/specification) 準拠のオープンスタンダード。`.claude/skills/` に配置したスキルは GitHub Copilot・Cursor 等でも利用できる。

スキルには2種類の取得元がある:

**A. このリポジトリのスキル（product-discovery）**

```bash
mkdir -p your-project/.claude/skills
cp -r ai-harness/skills/product-discovery your-project/.claude/skills/
```

**B. upstream スキル（awesome-copilot・Tech Leads Club 等）**

upstream スキルはこのリポジトリで管理していない。  
[`docs/upstream-skills.md`](upstream-skills.md) でスキルを選び、upstream から直接取得する:

```bash
# 例: awesome-copilot から context-map を取得する場合
# https://github.com/github/awesome-copilot/tree/main/skills/context-engineering
# からSKILL.mdをダウンロードして配置する

mkdir -p your-project/.claude/skills/context-engineering/skills/context-map
# SKILL.md を配置
```

または TLC MCP サーバーを設定すれば、インストールなしでオンデマンドに利用できる:

```bash
# TLC MCP をプロジェクトに追加（Node.js v18+ 必要）
# .claude/settings.json に追記:
# { "mcpServers": { "agent-skills": { "command": "npx", "args": ["@tech-leads-club/agent-skills-mcp"] } } }
```

### 4. サブエージェントをプロジェクトへ配置（任意）

サブエージェントはスキルとは異なり、独立したコンテキストで動く専門エージェント。`.claude/agents/` に配置する。

**A. このリポジトリのサブエージェント**

```bash
mkdir -p your-project/.claude/agents
# 例: tech-spec-scout（技術仕様調査エージェント）を配置
cp ai-harness/agents/development/tech-spec-scout.md your-project/.claude/agents/
```

**B. upstream サブエージェント**

[`docs/upstream-subagents.md`](upstream-subagents.md) でエージェントを選び、upstream から直接取得する。

### 5. 動作確認

Claude Code を起動してプロジェクトを開き、スキルが使えることを確認する:

```
mockup-discovery を使って
```

---

## GitHub Copilot を使う場合

### 1. copilot-instructions.md テンプレートを選択してコピー

| バリアント | 内容 | 推奨ケース |
|---------|------|----------|
| `copilot-instructions-full.md` | スタック別ベストプラクティス・禁止パターン含む | Java/Python/TypeScript を使うプロジェクト |
| `copilot-instructions-light.md` | 言語設定・基本スタイルのみ | 技術スタックが異なる・軽く使いたい場合 |

```bash
mkdir -p your-project/.github
cp ai-harness/harness-templates/copilot/copilot-instructions-full.md your-project/.github/copilot-instructions.md
```

### 2. プロジェクト固有の情報を追記

コピーした `.github/copilot-instructions.md` を開き、技術スタック・フレームワークのバージョン等をプロジェクトに合わせて修正する。

### 3. スキルについて

SKILL.md は [Agent Skills 仕様](https://agentskills.io/specification) 準拠のオープンスタンダードで、GitHub Copilot、Claude Code、Cursor、Gemini CLI 等 30+ ツールが対応している。

GitHub Copilot は `.github/skills/`・`.claude/skills/` の両方を参照するため、Claude Code 向けに配置したスキルはそのまま Copilot でも使える。Copilot 専用に配置したい場合は `.github/skills/` を使う。

スキルの選び方・取得先は [`docs/upstream-skills.md`](upstream-skills.md) を参照。

### 4. 動作確認

VS Code で GitHub Copilot Chat を開き、プロジェクト固有の指示とスキルが反映されていることを確認する。

---

## フローとスキルの選び方

フェーズ別のスキル選択は [`docs/new-business-flow.md`](new-business-flow.md) を参照。

---

## スキルのカスタマイズ・追加

スキルを追加・変更したい場合は [`docs/how-to-add-skill.md`](how-to-add-skill.md) を参照。  
利用可能な upstream スキルの一覧は [`docs/upstream-skills.md`](upstream-skills.md) を参照。  
サブエージェントの一覧は [`docs/upstream-subagents.md`](upstream-subagents.md) を参照。
