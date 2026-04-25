# My Skills — カスタマイズ済みスキル集

> GitHub Copilot の `original-skills` から選定し、日本語・プロジェクト固有の技術スタック向けにカスタマイズしたスキル集。  
> 技術スタック: Java/Python バックエンド + TypeScript/React/Next.js フロントエンド + PostgreSQL

全体オーバービューは [`docs/skills-overview.md`](../docs/skills-overview.md) を参照。

---

## 既存製品開発向けスキル

### Java開発

| スキル | パス | 用途 |
|-------|-----|------|
| `java-springboot` | `java-development/skills/java-springboot/` | Spring Bootベストプラクティス |
| `java-junit` | `java-development/skills/java-junit/` | JUnit 5テスト |
| `java-docs` | `java-development/skills/java-docs/` | Javadocコメント標準 |

### フロントエンド（React/Next.js）

| スキル | パス | 用途 |
|-------|-----|------|
| `playwright-explore-website` | `frontend-web-dev/skills/playwright-explore-website/` | E2Eテスト探索 |
| `playwright-generate-test` | `frontend-web-dev/skills/playwright-generate-test/` | E2Eテスト自動生成 |

### データベース（PostgreSQL）

| スキル | パス | 用途 |
|-------|-----|------|
| `postgresql-code-review` | `database-data-management/skills/postgresql-code-review/` | PostgreSQLコードレビュー |
| `postgresql-optimization` | `database-data-management/skills/postgresql-optimization/` | クエリ最適化 |

### コンテキスト管理

| スキル | パス | 用途 |
|-------|-----|------|
| `context-map` | `context-engineering/skills/context-map/` | 変更前の影響範囲マッピング |
| `refactor-plan` | `context-engineering/skills/refactor-plan/` | リファクタリング計画 |

---

## プロダクトディスカバリー向けスキル

### プロジェクト計画

| スキル | パス | 用途 |
|-------|-----|------|
| `breakdown-epic-pm` | `project-planning/skills/breakdown-epic-pm/` | Epic PRD作成 |
| `breakdown-epic-arch` | `project-planning/skills/breakdown-epic-arch/` | Epic技術アーキテクチャ設計 |
| `breakdown-feature-prd` | `project-planning/skills/breakdown-feature-prd/` | フィーチャーPRD |
| `breakdown-feature-implementation` | `project-planning/skills/breakdown-feature-implementation/` | フィーチャー実装計画 |
| `create-technical-spike` | `technical-spike/skills/create-technical-spike/` | スパイク調査ドキュメント |

### 実装管理

| スキル | パス | 用途 |
|-------|-----|------|
| `create-implementation-plan` | `project-planning/skills/create-implementation-plan/` | AI向け実装計画作成 |
| `create-github-issues` | `project-planning/skills/create-github-issues-feature-from-implementation-plan/` | 実装計画→GitHub Issues |

---

## MEDIUMスキル（状況に応じて活用）

### アプリ雛形生成

| スキル | パス | 用途 |
|-------|-----|------|
| `create-spring-boot-java-project` | `java-development/skills/create-spring-boot-java-project/` | Spring Bootプロジェクト雛形生成 |
| `openapi-to-application-code`（Java） | `openapi-to-application-java-spring-boot/skills/openapi-to-application-code/` | OpenAPI→Spring Bootアプリ生成 |
| `openapi-to-application-code`（Python） | `openapi-to-application-python-fastapi/skills/openapi-to-application-code/` | OpenAPI→FastAPIアプリ生成 |

### データベース

| スキル | パス | 用途 |
|-------|-----|------|
| `sql-code-review` | `database-data-management/skills/sql-code-review/` | 汎用SQLコードレビュー |

### コンテキスト管理

| スキル | パス | 用途 |
|-------|-----|------|
| `what-context-needed` | `context-engineering/skills/what-context-needed/` | 回答前に必要コンテキストを特定 |

### 自律実装

| スキル | パス | 用途 |
|-------|-----|------|
| `structured-autonomy-plan` | `structured-autonomy/skills/structured-autonomy-plan/` | サブエージェント連携型の開発計画 |
| `structured-autonomy-generate` | `structured-autonomy/skills/structured-autonomy-generate/` | 実装ドキュメント生成 |
| `structured-autonomy-implement` | `structured-autonomy/skills/structured-autonomy-implement/` | 計画通りの自律実装 |

### 品質検証

| スキル | パス | 用途 |
|-------|-----|------|
| `doublecheck` | `doublecheck/skills/doublecheck/` | AI出力の3層検証（ハルシネーション検出） |
