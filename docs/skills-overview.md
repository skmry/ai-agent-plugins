# GitHub Copilot Skills 全体オーバービュー

> 参照元: `original-skills/`（62カテゴリ・133スキル）  
> 作成日: 2026-04-25  
> 対象プロジェクト: 既存製品開発（Java/Python + TypeScript/React/Next.js）・新規事業創出

---

## スキルカテゴリ一覧

### Java開発 (`java-development/`)

| スキル名 | 説明 |
|---------|------|
| `create-spring-boot-java-project` | Spring Bootプロジェクト雛形生成（Maven, Redis/PostgreSQL/MongoDB, Docker Compose） |
| `java-springboot` | Spring Bootベストプラクティス（DI, Controller/Service/Repository, JPA, Security） |
| `java-junit` | JUnit 5テストベストプラクティス（パラメータ化テスト, モック, アサーション） |
| `java-docs` | Javadocコメント標準化（@param, @return, @throws等） |

### フロントエンドWeb開発 (`frontend-web-dev/`)

| スキル名 | 説明 |
|---------|------|
| `playwright-explore-website` | Playwright MCPを使ったWebサイト探索・テスト候補発見 |
| `playwright-generate-test` | シナリオベースのPlaywrightテスト自動生成 |

### データベース管理 (`database-data-management/`)

| スキル名 | 説明 |
|---------|------|
| `postgresql-code-review` | PostgreSQL固有のコードレビュー（JSONB, 配列型, RLS, 拡張機能） |
| `postgresql-optimization` | クエリ最適化・インデックス戦略・パフォーマンスチューニング |
| `sql-code-review` | 汎用SQLコードレビュー（インジェクション対策, 権限管理, アンチパターン） |
| `sql-optimization` | 汎用SQLパフォーマンス最適化（カーソルページネーション, ウィンドウ関数） |

### プロジェクト計画 (`project-planning/`)

| スキル名 | 説明 |
|---------|------|
| `breakdown-epic-pm` | Epic PRD作成（ユーザーペルソナ, ビジネス要件, KPI, スコープ外） |
| `breakdown-epic-arch` | Epic技術アーキテクチャ設計（Mermaid図, Tシャツサイズ, 技術スタック） |
| `breakdown-feature-prd` | フィーチャーPRD（ユーザーストーリー, 受け入れ基準, 機能/非機能要件） |
| `breakdown-feature-implementation` | フィーチャー実装計画（DB設計, API設計, フロントエンドアーキテクチャ） |
| `create-implementation-plan` | AI-to-AI形式の実装計画（フェーズ分割, タスクテーブル, リスク管理） |
| `update-implementation-plan` | 既存実装計画の更新・修正 |
| `create-github-issues-feature-from-implementation-plan` | 実装計画フェーズからGitHub Issues自動生成 |
| `create-technical-spike` | タイムボックス付きスパイクドキュメント（調査計画, 意思決定記録） |

### コンテキストエンジニアリング (`context-engineering/`)

| スキル名 | 説明 |
|---------|------|
| `context-map` | 変更前のファイル影響範囲マッピング（依存関係, テスト, リスク） |
| `refactor-plan` | マルチファイルリファクタリング計画（フェーズ分割, ロールバック手順） |
| `what-context-needed` | 回答前に必要なコンテキストを特定（必須/あると良いファイル分類） |

### テクニカルスパイク (`technical-spike/`)

| スキル名 | 説明 |
|---------|------|
| `create-technical-spike` | タイムボックス付きスパイクドキュメント（`project-planning`と同一） |

### 自律実装 (`structured-autonomy/`)

| スキル名 | 説明 |
|---------|------|
| `structured-autonomy-plan` | サブエージェント連携型の開発計画立案 |
| `structured-autonomy-generate` | 実装計画ファイルからコード付き実装ドキュメント生成 |
| `structured-autonomy-implement` | 計画ファイルに基づく自律実装実行（チェックリスト形式） |

### テスト自動化 (`testing-automation/`)

| スキル名 | 説明 |
|---------|------|
| `java-junit` | JUnit 5テスト（`java-development`と同一） |
| `csharp-nunit` | NUnit 3.x テストベストプラクティス（C#向け） |
| `playwright-explore-website` | Playwrightテスト探索（`frontend-web-dev`と同一） |
| `playwright-generate-test` | Playwrightテスト生成（`frontend-web-dev`と同一） |
| `ai-prompt-engineering-safety-review` | AIプロンプトの安全性・バイアス・セキュリティレビュー |

### 品質検証 (`doublecheck/`)

| スキル名 | 説明 |
|---------|------|
| `doublecheck` | AI出力の3層検証（自己監査→ソース確認→反証レビュー）・信頼度評価 |

### セキュリティ (`security-best-practices/`)

| スキル名 | 説明 |
|---------|------|
| `ai-prompt-engineering-safety-review` | AIプロンプト安全性レビュー（`testing-automation`と同一） |

### OpenAPI→アプリ生成

| カテゴリ | スキル名 | 説明 |
|---------|---------|------|
| `openapi-to-application-java-spring-boot` | `openapi-to-application-code` | OpenAPI仕様→Spring Bootアプリ生成 |
| `openapi-to-application-python-fastapi` | `openapi-to-application-code` | OpenAPI仕様→FastAPIアプリ生成 |
| `openapi-to-application-go` | `openapi-to-application-code` | OpenAPI仕様→Goアプリ生成 |
| `openapi-to-application-nodejs-nestjs` | `openapi-to-application-code` | OpenAPI仕様→NestJSアプリ生成 |
| `openapi-to-application-csharp-dotnet` | `openapi-to-application-code` | OpenAPI仕様→C#/.NETアプリ生成 |

### MCP開発（言語別）

| カテゴリ | 説明 |
|---------|------|
| `python-mcp-development` | Python MCPサーバー生成 |
| `typescript-mcp-development` | TypeScript MCPサーバー生成 |
| `go-mcp-development` | Go MCPサーバー生成 |
| `kotlin-mcp-development` | Kotlin MCPサーバー生成 |
| `rust-mcp-development` | Rust MCPサーバー生成 |
| `php-mcp-development` | PHP MCPサーバー生成 |
| `ruby-mcp-development` | Ruby MCPサーバー生成 |
| `swift-mcp-development` | Swift MCPサーバー生成 |

### プロダクトディスカバリー (`product-discovery/`)

| スキル名 | 説明 |
|---------|------|
| `mockup-discovery` | アイデア段階から壁打ち→仮説合意→スコープ→スタック選定→ビルドリスト生成を AskUserQuestion で完走する（計画フェーズ）。コードは生成しない |
| `build-mockup` | `mockup-discovery` が生成した `build-plan.md` を読み込み、コードスタックをスキャフォールドしてビルドリスト順に実装する（実装フェーズ・コードスタック専用） |

> フェーズ1〜3の計画: `mockup-discovery` → 実装: `build-mockup`（コードスタック）

### このプロジェクトでは使用しないカテゴリ

| カテゴリ | 理由 |
|---------|------|
| `azure-cloud-development` | Azure非使用 |
| `devops-oncall` | Azure依存 |
| `power-platform-*` | Microsoft Power Platform非使用 |
| `salesforce-development` | Salesforce非使用 |
| `csharp-dotnet-development` / `csharp-mcp-development` | 使用言語外（C#） |
| `react18-upgrade` / `react19-upgrade` | 現時点で既存製品のバージョンアップ不要 |
| `oracle-to-postgres-migration-expert` | オラクルDB非使用 |
| `arize-*` | LLMモニタリング専用（現時点で不要） |
| `winui3-development` | Windows UI非使用 |
| `clojure-interactive-programming` | Clojure非使用 |
| `ember` / `phoenix` | 使用フレームワーク外 |

---

## このプロジェクトでの優先度まとめ

### HIGH優先度（`my-skills/` に採用済み）

| スキル | カテゴリ | 主な用途 |
|-------|---------|---------|
| `java-springboot` | 既存製品開発 | Spring Bootベストプラクティス |
| `java-junit` | 既存製品開発 | JUnit 5テスト |
| `java-docs` | 既存製品開発 | Javadocコメント |
| `postgresql-code-review` | 既存製品開発 | DBコードレビュー |
| `postgresql-optimization` | 既存製品開発 | DBパフォーマンス |
| `playwright-explore-website` | 既存製品開発 | E2Eテスト探索 |
| `playwright-generate-test` | 既存製品開発 | E2Eテスト生成 |
| `context-map` | 既存製品開発 | 変更影響マッピング |
| `refactor-plan` | 既存製品開発 | リファクタリング計画 |
| `mockup-discovery` | 新規事業創出 | アイデア段階から仮説・スコープ・ビルドリストまで（計画フェーズ） |
| `build-mockup` | 新規事業創出 | ビルドリストをもとにモックアップを実装（実装フェーズ・コードスタック） |
| `breakdown-epic-pm` | 新規事業創出 | Epic PRD（技術者・PM向け個別利用） |
| `breakdown-epic-arch` | 新規事業創出 | Epic技術設計 |
| `breakdown-feature-prd` | 新規事業創出 | フィーチャーPRD（個別利用） |
| `breakdown-feature-implementation` | 新規事業創出 | フィーチャー実装計画（既存製品向け） |
| `create-technical-spike` | 新規事業創出 | スパイク調査（本格調査が必要な場合） |
| `create-implementation-plan` | 共通 | 実装計画（AI向け） |
| `create-github-issues-feature-from-implementation-plan` | 共通 | GitHub Issues生成 |

### MEDIUM優先度（必要に応じて追加）

`openapi-to-application-java-spring-boot`, `openapi-to-application-python-fastapi`, `sql-code-review`, `create-spring-boot-java-project`, `structured-autonomy-*`, `doublecheck`, `what-context-needed`
