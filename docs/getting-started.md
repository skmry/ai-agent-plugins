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

Claude Code は `.claude/skills/` または `my-skills/`（プロジェクト設定による）に配置したスキルを読み込む。

```bash
# 例: Java 開発スキルを導入する
mkdir -p your-project/.claude/skills
cp -r ai-harness/skills/java-development your-project/.claude/skills/

# 例: 複数カテゴリを一括導入
cp -r ai-harness/skills/java-development your-project/.claude/skills/
cp -r ai-harness/skills/database-data-management your-project/.claude/skills/
cp -r ai-harness/skills/context-engineering your-project/.claude/skills/
```

### 4. 動作確認

Claude Code を起動してプロジェクトを開き、スラッシュコマンドが使えることを確認する:

```
/java-springboot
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

### 3. 動作確認

VS Code で GitHub Copilot Chat を開き、プロジェクト固有の指示が反映されていることを確認する。

---

## 推奨スキルセット（技術スタック別）

### Java フルスタック（Spring Boot + TypeScript/React + PostgreSQL）

```
skills/java-development/          # Spring Boot, JUnit, Javadoc
skills/frontend-web-dev/          # Playwright
skills/database-data-management/  # PostgreSQL レビュー・最適化
skills/context-engineering/       # context-map, refactor-plan
skills/project-planning/          # Epic/Feature PRD, 実装計画
```

### Python フルスタック（FastAPI + TypeScript/React + PostgreSQL）

```
skills/openapi-to-application-python-fastapi/  # OpenAPI → FastAPI 生成
skills/frontend-web-dev/                       # Playwright
skills/database-data-management/               # PostgreSQL レビュー・最適化
skills/context-engineering/                    # context-map, refactor-plan
skills/project-planning/                       # Epic/Feature PRD, 実装計画
```

### 新規事業モックアップ開発

```
skills/product-discovery/   # mockup-discovery（壁打ち〜ビルドリスト）+ build-mockup（実装）
skills/technical-spike/     # create-technical-spike（技術的な不確実性の調査）
skills/project-planning/    # breakdown-feature-prd（次のイテレーション）
```

---

## スキルのカスタマイズ

スキルを追加・変更したい場合は [`docs/how-to-add-skill.md`](how-to-add-skill.md) を参照。
