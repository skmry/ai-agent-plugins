# upstream スキルカタログ

> 管理方針: このリポジトリではスキルファイルを管理しない。プロジェクトに導入する際は upstream から直接取得する。  
> 新しいソースを追加する場合は「参照元リポジトリ」テーブルに行を追記し、スキルを「全スキル一覧」に追加する。

---

## 参照元リポジトリ

| ソースID | リポジトリ | スキル一覧 | 備考 |
|---------|-----------|-----------|------|
| `AC` | [github/awesome-copilot](https://github.com/github/awesome-copilot) | [skills/](https://github.com/github/awesome-copilot/tree/main/skills) | GitHub 公式スキル集（Claude Code・Copilot 両対応） |
| `TLC` | [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) | [skills-catalog/](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills) | Tech Leads Club 製。MCP サーバーあり（事前インストール不要でオンデマンド利用可） |

---

## product-discovery フロー別ガイド

`mockup-discovery` → `build-mockup` のフロー前後で使えるスキルをフェーズごとに示す。  
スキルファイルの取得先は「全スキル一覧」のソース列を参照。

### フェーズ1〜3 の補助（mockup-discovery 中）

| スキル | ソース | 使うタイミング |
|-------|-------|--------------|
| `what-context-needed` | `AC` | 既存コードベースに対してモックアップを作る前に、確認すべきファイルを整理したい |
| `create-technical-spike` | `AC` | Step 4 で技術的リスクが見つかり、着手前に深掘りが必要な場合 |
| `the-fool` | `TLC` | 仮説・計画・決定に反証・プレモータムをかけたい（仮説合意前の壁打ちに有効） |
| `positioning-icp` | `TLC` | ICP・ポジショニング・PMF を定義・検証したい（ターゲットユーザー深掘り） |

### フェーズ4以降（モックアップ検証後）

| スキル | ソース | 使うタイミング |
|-------|-------|--------------|
| `breakdown-feature-prd` | `AC` | フィードバックを受けて次のフィーチャーを正式に定義する |
| `breakdown-feature-implementation` | `AC` | 既存製品へ組み込む実装計画が必要 |
| `breakdown-epic-pm` | `AC` | ステークホルダー向けの正式な Epic PRD が必要 |
| `breakdown-epic-arch` | `AC` | 技術アーキテクチャを詳細に設計する |
| `create-implementation-plan` | `AC` | AI 実行向けの精密な実装計画を作る |
| `create-github-issues-feature-from-implementation-plan` | `AC` | 実装計画から GitHub Issues を自動生成する |
| `create-adr` | `TLC` | アーキテクチャ決定（なぜこの設計にしたか）を ADR として記録する |
| `create-rfc` | `TLC` | 大きな変更・提案をステークホルダーに示す RFC を作成する |
| `create-technical-design-doc` | `TLC` | 実装前に技術設計ドキュメント（TDD）を対話形式で作成する |
| `tlc-spec-driven` | `TLC` | Specify→Design→Tasks→Execute の4フェーズで本格開発を進める |
| `multi-platform-launch` | `TLC` | Product Hunt・ウェイトリスト・マルチチャネルのローンチ戦略を立てる |

### 実装フェーズ全般（build-mockup 中・本格開発移行後）

| スキル | ソース | 使うタイミング |
|-------|-------|--------------|
| `context-map` | `AC` | 変更前にファイル影響範囲とリスクを把握したい |
| `refactor-plan` | `AC` | 既存コードのリファクタリング計画が必要 |
| `structured-autonomy-plan` | `AC` | 複数ファイルにまたがる実装をサブエージェントに委譲して進めたい |
| `structured-autonomy-implement` | `AC` | 計画ファイルに従って自律的に実装を進めたい |
| `doublecheck` | `AC` | AI が生成したコードや文書の品質を検証したい |
| `codenavi` | `TLC` | 未知のコードベースを探索し、.notebook/ に知識を蓄積しながら実装する |
| `docs-writer` | `TLC` | README・ガイド・ドキュメントを一貫したトーンで作成・編集する |
| `gh-address-comments` | `TLC` | 現在ブランチの PR レビューコメントを gh CLI 経由で対応する |
| `gh-fix-ci` | `TLC` | 失敗している GitHub Actions を調査・修正する |
| `mermaid-studio` | `TLC` | アーキテクチャ図・ER図・シーケンス図等を Mermaid で生成する |
| `skill-architect` | `TLC` | 新しい SKILL.md を設計・作成したい（このリポジトリ自体の開発に有用） |

> 言語・フレームワーク・DB 固有のスキル（java-springboot・postgresql-code-review 等）は「全スキル一覧」を参照。

---

## 全スキル一覧

### Java 開発

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `java-springboot` | `AC` | Spring Boot ベストプラクティス（DI・Controller/Service/Repository・JPA・Security） | [java-development](https://github.com/github/awesome-copilot/tree/main/skills/java-development) |
| `java-junit` | `AC` | JUnit 5 テスト（パラメータ化テスト・モック・アサーション） | [java-development](https://github.com/github/awesome-copilot/tree/main/skills/java-development) |
| `java-docs` | `AC` | Javadoc コメント標準化（@param・@return・@throws） | [java-development](https://github.com/github/awesome-copilot/tree/main/skills/java-development) |
| `create-spring-boot-java-project` | `AC` | Spring Boot プロジェクト雛形生成（Maven・Redis/PostgreSQL/MongoDB・Docker Compose） | [java-development](https://github.com/github/awesome-copilot/tree/main/skills/java-development) |

### フロントエンド Web 開発

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `playwright-explore-website` | `AC` | Playwright MCP を使った Web サイト探索・テスト候補発見 | [frontend-web-dev](https://github.com/github/awesome-copilot/tree/main/skills/frontend-web-dev) |
| `playwright-generate-test` | `AC` | シナリオベースの Playwright テスト自動生成 | [frontend-web-dev](https://github.com/github/awesome-copilot/tree/main/skills/frontend-web-dev) |

### データベース

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `postgresql-code-review` | `AC` | PostgreSQL 固有のコードレビュー（JSONB・配列型・RLS・拡張機能） | [database-data-management](https://github.com/github/awesome-copilot/tree/main/skills/database-data-management) |
| `postgresql-optimization` | `AC` | クエリ最適化・インデックス戦略・パフォーマンスチューニング | [database-data-management](https://github.com/github/awesome-copilot/tree/main/skills/database-data-management) |
| `sql-code-review` | `AC` | 汎用 SQL コードレビュー（インジェクション対策・権限管理・アンチパターン） | [database-data-management](https://github.com/github/awesome-copilot/tree/main/skills/database-data-management) |
| `sql-optimization` | `AC` | 汎用 SQL パフォーマンス最適化（カーソルページネーション・ウィンドウ関数） | [database-data-management](https://github.com/github/awesome-copilot/tree/main/skills/database-data-management) |

### プロジェクト計画

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `breakdown-epic-pm` | `AC` | Epic PRD 作成（ユーザーペルソナ・ビジネス要件・KPI・スコープ外） | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `breakdown-epic-arch` | `AC` | Epic 技術アーキテクチャ設計（Mermaid 図・T シャツサイズ・技術スタック） | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `breakdown-feature-prd` | `AC` | フィーチャー PRD（ユーザーストーリー・受け入れ基準・機能/非機能要件） | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `breakdown-feature-implementation` | `AC` | フィーチャー実装計画（DB 設計・API 設計・フロントエンドアーキテクチャ） | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `create-implementation-plan` | `AC` | AI-to-AI 形式の実装計画（フェーズ分割・タスクテーブル・リスク管理） | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `update-implementation-plan` | `AC` | 既存実装計画の更新・修正 | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `create-github-issues-feature-from-implementation-plan` | `AC` | 実装計画フェーズから GitHub Issues 自動生成 | [project-planning](https://github.com/github/awesome-copilot/tree/main/skills/project-planning) |
| `create-technical-spike` | `AC` | タイムボックス付きスパイクドキュメント（調査計画・意思決定記録） | [technical-spike](https://github.com/github/awesome-copilot/tree/main/skills/technical-spike) |

### コンテキストエンジニアリング

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `context-map` | `AC` | 変更前のファイル影響範囲マッピング（依存関係・テスト・リスク） | [context-engineering](https://github.com/github/awesome-copilot/tree/main/skills/context-engineering) |
| `refactor-plan` | `AC` | マルチファイルリファクタリング計画（フェーズ分割・ロールバック手順） | [context-engineering](https://github.com/github/awesome-copilot/tree/main/skills/context-engineering) |
| `what-context-needed` | `AC` | 回答前に必要なコンテキストを特定（必須/あると良いファイル分類） | [context-engineering](https://github.com/github/awesome-copilot/tree/main/skills/context-engineering) |

### 自律実装

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `structured-autonomy-plan` | `AC` | サブエージェント連携型の開発計画立案 | [structured-autonomy](https://github.com/github/awesome-copilot/tree/main/skills/structured-autonomy) |
| `structured-autonomy-generate` | `AC` | 実装計画ファイルからコード付き実装ドキュメント生成 | [structured-autonomy](https://github.com/github/awesome-copilot/tree/main/skills/structured-autonomy) |
| `structured-autonomy-implement` | `AC` | 計画ファイルに基づく自律実装実行（チェックリスト形式） | [structured-autonomy](https://github.com/github/awesome-copilot/tree/main/skills/structured-autonomy) |

### 品質・セキュリティ

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `doublecheck` | `AC` | AI 出力の3層検証（自己監査→ソース確認→反証レビュー）・信頼度評価 | [doublecheck](https://github.com/github/awesome-copilot/tree/main/skills/doublecheck) |
| `ai-prompt-engineering-safety-review` | `AC` | AI プロンプトの安全性・バイアス・セキュリティレビュー | [security-best-practices](https://github.com/github/awesome-copilot/tree/main/skills/security-best-practices) |

### OpenAPI → アプリ生成

| スキル | ソース | 用途 | upstream リンク |
|-------|-------|------|----------------|
| `openapi-to-application-code`（Spring Boot） | `AC` | OpenAPI 仕様 → Spring Boot アプリ生成 | [openapi-to-application-java-spring-boot](https://github.com/github/awesome-copilot/tree/main/skills/openapi-to-application-java-spring-boot) |
| `openapi-to-application-code`（FastAPI） | `AC` | OpenAPI 仕様 → FastAPI アプリ生成 | [openapi-to-application-python-fastapi](https://github.com/github/awesome-copilot/tree/main/skills/openapi-to-application-python-fastapi) |
| `openapi-to-application-code`（Go） | `AC` | OpenAPI 仕様 → Go アプリ生成 | [openapi-to-application-go](https://github.com/github/awesome-copilot/tree/main/skills/openapi-to-application-go) |
| `openapi-to-application-code`（NestJS） | `AC` | OpenAPI 仕様 → NestJS アプリ生成 | [openapi-to-application-nodejs-nestjs](https://github.com/github/awesome-copilot/tree/main/skills/openapi-to-application-nodejs-nestjs) |
| `openapi-to-application-code`（C#/.NET） | `AC` | OpenAPI 仕様 → C#/.NET アプリ生成 | [openapi-to-application-csharp-dotnet](https://github.com/github/awesome-copilot/tree/main/skills/openapi-to-application-csharp-dotnet) |

---

## TLC スキル一覧

### ドキュメント作成

| スキル | 用途 | upstream リンク |
|-------|------|----------------|
| `create-adr` | アーキテクチャ決定記録（ADR）の作成。決定済みの設計の「なぜ」を残す | [(creation)/create-adr](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(creation)/create-adr) |
| `create-rfc` | 大きな変更・提案を RFC 形式でドキュメント化。決定前の合意形成に使う | [(creation)/create-rfc](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(creation)/create-rfc) |
| `create-technical-design-doc` | 実装前に技術設計ドキュメント（TDD）を対話形式で作成 | [(creation)/create-technical-design-doc](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(creation)/create-technical-design-doc) |
| `docs-writer` | README・ガイド・ドキュメントを一貫したトーンで作成・編集 | [(development)/docs-writer](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(development)/docs-writer) |
| `mermaid-studio` | 20以上の Mermaid 図タイプ（C4・ER・シーケンス・フローチャート等）を生成・検証 | [(tooling)/mermaid-studio](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(tooling)/mermaid-studio) |

### 開発ワークフロー

| スキル | 用途 | upstream リンク |
|-------|------|----------------|
| `tlc-spec-driven` | Specify→Design→Tasks→Execute の4フェーズ。複雑度に応じて自動サイズ調整 | [(development)/tlc-spec-driven](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(development)/tlc-spec-driven) |
| `codenavi` | 未知コードベースの探索・実装。.notebook/ に知識を蓄積してセッション間で継続 | [(development)/codenavi](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(development)/codenavi) |
| `gh-address-comments` | 現在ブランチの PR レビューコメントを gh CLI 経由で一括対応 | [(development)/gh-address-comments](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(development)/gh-address-comments) |
| `gh-fix-ci` | 失敗している GitHub Actions を調査・修正 | [(tooling)/gh-fix-ci](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(tooling)/gh-fix-ci) |

### 意思決定・批評

| スキル | 用途 | upstream リンク |
|-------|------|----------------|
| `the-fool` | 仮説・計画・決定への反証・悪魔の代弁者・プレモータム実行 | [(decision-making)/the-fool](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(decision-making)/the-fool) |

### 新規事業・GTM

| スキル | 用途 | upstream リンク |
|-------|------|----------------|
| `positioning-icp` | ICP 定義・ポジショニング・PMF 検証（AI ネイティブ製品向け） | [(gtm)/positioning-icp](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(gtm)/positioning-icp) |
| `multi-platform-launch` | Product Hunt・ウェイトリスト・マルチチャネルのローンチ戦略 | [(gtm)/multi-platform-launch](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(gtm)/multi-platform-launch) |

### スキル開発

| スキル | 用途 | upstream リンク |
|-------|------|----------------|
| `skill-architect` | 新しい SKILL.md を設計・作成するためのガイド | [(creation)/skill-architect](https://github.com/tech-leads-club/agent-skills/tree/main/packages/skills-catalog/skills/(creation)/skill-architect) |
