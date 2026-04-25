# harness-templates — AI 設定ファイルテンプレート集

プロジェクトの `CLAUDE.md`（Claude Code）または `.github/copilot-instructions.md`（GitHub Copilot）の出発点として使うテンプレート集。

---

## テンプレートの選び方

### AI ツール別

| ツール | ディレクトリ | 設置先 |
|------|-----------|------|
| Claude Code | `claude/` | プロジェクトルートの `CLAUDE.md` |
| GitHub Copilot | `copilot/` | プロジェクトの `.github/copilot-instructions.md` |

### full vs light

| バリアント | 内容 | 向いているケース |
|---------|------|--------------|
| `*-full` | 全機能版。ワークフロー・スタック別ベストプラクティス・禁止パターン等を含む | チーム開発・複数の AI ツールを使う中〜大規模プロジェクト |
| `*-light` | 軽量版。基本ルールのみ | 個人開発・スモールチーム・既存の指示書と組み合わせる場合 |

---

## Claude Code テンプレート（`claude/`）

### CLAUDE-full.md

含む内容:
- Workflow Orchestration（計画モード・サブエージェント戦略・自己改善ループ・完了前検証・優雅さの要求・自律的バグ修正）
- Task Management
- 根本原則
- 全般（AskUserQuestion 活用・日本語出力）

### CLAUDE-light.md

含む内容:
- Workflow Orchestration（基本5項目、自律的バグ修正は除く）
- Task Management
- 根本原則
- 全般（日本語出力のみ）

---

## GitHub Copilot テンプレート（`copilot/`）

### copilot-instructions-full.md

含む内容:
- 出力言語・コーディングスタイル（日本語コメント）
- 技術スタック優先度（Java / Python / TypeScript / React / Next.js / PostgreSQL）
- フレームワーク別ベストプラクティス（Spring Boot, JPA, React Hooks 等）
- テスト方針（JUnit 5 / Playwright）
- コードレビュー観点（セキュリティ・パフォーマンス・可読性）
- 禁止パターン（ハードコードシークレット・N+1 クエリ等）

### copilot-instructions-light.md

含む内容:
- 出力言語・コーディングスタイル（日本語コメント）
- 技術スタック・言語設定のみ

---

## 使い方

```bash
# Claude Code 向け（full版）
cp harness-templates/claude/CLAUDE-full.md your-project/CLAUDE.md

# GitHub Copilot 向け（full版）
mkdir -p your-project/.github
cp harness-templates/copilot/copilot-instructions-full.md your-project/.github/copilot-instructions.md
```

コピー後、プロジェクト固有の情報（技術スタック・チームルール等）を追記してカスタマイズする。
