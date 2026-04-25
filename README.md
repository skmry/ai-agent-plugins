# AI ハーネス テンプレート集

Claude Code と GitHub Copilot で使える AI ハーネスファイルのテンプレート・スキル集。

---

## このリポジトリについて

AIによる開発支援を最大化するための設定ファイル・スキル・ドキュメントをまとめたリポジトリ。
新規プロジェクトへの導入手順は [`docs/getting-started.md`](docs/getting-started.md) を参照。

---

## ディレクトリ構成

```
agent-plugins/
├── skills/              # Claude Code スキル集（カテゴリ別 SKILL.md）
├── harness-templates/   # AI 設定ファイルのテンプレート（Claude / GitHub Copilot）
└── docs/                # 使い方・カスタマイズガイド
```

---

## skills/ — Claude Code スキル集

`skills/` 以下は Claude Code の `/skill-name` スラッシュコマンドとして呼び出せるスキル集。
カテゴリ別に整理されており、必要なカテゴリだけをプロジェクトへ配置できる。

全スキルの一覧と詳細は [`docs/skills-overview.md`](docs/skills-overview.md) を参照。

| カテゴリ | パス | 主なスキル |
|--------|-----|----------|
| Java 開発 | `skills/java-development/` | java-springboot, java-junit, java-docs |
| フロントエンド | `skills/frontend-web-dev/` | playwright-explore-website, playwright-generate-test |
| データベース | `skills/database-data-management/` | postgresql-code-review, postgresql-optimization |
| コンテキスト管理 | `skills/context-engineering/` | context-map, refactor-plan |
| プロジェクト計画 | `skills/project-planning/` | breakdown-epic-*, create-implementation-plan |
| 自律実装 | `skills/structured-autonomy/` | structured-autonomy-plan/generate/implement |
| プロダクトディスカバリー | `skills/product-discovery/` | idea-to-mockup |

---

## harness-templates/ — AI 設定ファイルテンプレート

| テンプレート | 対象ツール | 用途 |
|-----------|----------|------|
| `harness-templates/claude/CLAUDE-full.md` | Claude Code | 全機能版（自律バグ修正・詳細ワークフロー含む） |
| `harness-templates/claude/CLAUDE-light.md` | Claude Code | 軽量版（基本ワークフローのみ） |
| `harness-templates/copilot/copilot-instructions-full.md` | GitHub Copilot | 全機能版（スタック別ベストプラクティス含む） |
| `harness-templates/copilot/copilot-instructions-light.md` | GitHub Copilot | 軽量版（コーディングスタイル・言語設定のみ） |

テンプレートの選び方は [`harness-templates/README.md`](harness-templates/README.md) を参照。

---

## クイックスタート

### Claude Code を使う場合

```bash
# 1. このリポジトリをクローン
git clone <repo-url> ai-harness

# 2. テンプレートをプロジェクトへコピー（full / light を選択）
cp ai-harness/harness-templates/claude/CLAUDE-full.md your-project/CLAUDE.md

# 3. 使いたいスキルカテゴリをプロジェクトへコピー
cp -r ai-harness/skills/java-development your-project/.claude/skills/
```

### GitHub Copilot を使う場合

```bash
# 1. このリポジトリをクローン
git clone <repo-url> ai-harness

# 2. テンプレートをプロジェクトへコピー（full / light を選択）
cp ai-harness/harness-templates/copilot/copilot-instructions-full.md your-project/.github/copilot-instructions.md
```

詳細な導入手順は [`docs/getting-started.md`](docs/getting-started.md) を参照。

---

## ドキュメント

| ドキュメント | 内容 |
|-----------|------|
| [`docs/getting-started.md`](docs/getting-started.md) | 新規プロジェクトへの導入手順 |
| [`docs/skills-overview.md`](docs/skills-overview.md) | 全スキルカタログ |
| [`docs/how-to-add-skill.md`](docs/how-to-add-skill.md) | スキル追加の手引き |
| [`docs/product-discovery-guide.md`](docs/product-discovery-guide.md) | 新規事業モックアップ開発プロセスガイド |

---

## ライセンス・出典

このリポジトリは [MIT License](LICENSE) で公開しています。

`skills/` 以下のスキル（`skills/product-discovery/` を除く）は
[github/awesome-copilot](https://github.com/github/awesome-copilot)（MIT License, Copyright GitHub, Inc.）
を元に日本語化・カスタマイズしたものです。詳細は [NOTICE](NOTICE) を参照してください。

`skills/product-discovery/`（`idea-to-mockup` 含む）はオリジナルの著作物です。
