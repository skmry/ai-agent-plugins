# スキル全体オーバービュー

> 作成日: 2026-04-25  
> 更新日: 2026-04-26

---

## 管理方針

| 種別 | 管理場所 |
|------|---------|
| 独自開発スキル | `skills/`（このリポジトリで管理） |
| 独自開発サブエージェント | `agents/`（このリポジトリで管理） |
| upstream スキル | [`docs/upstream-skills.md`](./upstream-skills.md)（カタログのみ・ファイルは管理しない） |
| upstream サブエージェント | [`docs/upstream-subagents.md`](./upstream-subagents.md)（カタログのみ・ファイルは管理しない） |

スキル・サブエージェントはプロジェクトに導入する際に upstream から直接取得する。  
独自開発のものはこのリポジトリからコピーして使う（`.claude/agents/` または `.claude/skills/`）。

---

## 独自開発スキル（`skills/`）

### product-discovery

| スキル | 用途 |
|-------|------|
| `mockup-discovery` | 壁打ち→仮説合意→スコープ→スタック→ビルドリスト生成（計画フェーズ） |
| `build-mockup` | ビルドリストをもとにコードスタックでモックアップを実装（実装フェーズ） |
| `user-interview-designer` | インタビュースクリプト設計（フェーズA）とフィードバック分析（フェーズB）（検証フェーズ） |

### workflow

| スキル | 用途 |
|-------|------|
| `retro` | セッション終了時に学び・落とし穴・ワークフロー改善を整理し .claude/ への更新を提案する |
| `doc-ship` | retro で承認した .claude/ の変更をブランチ→コミット→PR まで一括実行する |

---

## 独自開発サブエージェント（`agents/`）

### development

| エージェント | 用途 |
|------------|------|
| `tech-spec-scout` | 実装前にライブラリ・フレームワークの最新仕様をレジストリ・公式ドキュメントから調査。AIの古い学習データによる設定ミスを防ぐ |

### product-discovery

| エージェント | 用途 |
|------------|------|
| `competitor-researcher` | hypothesis.md を読み込み競合の価格・機能・強みを調査してギャップを分析する（仮説定義フェーズ前後） |

---

## upstream スキル（カタログ）

詳細は [`docs/upstream-skills.md`](./upstream-skills.md) を参照。

### よく使うもの

| スキル | カテゴリ | 用途 |
|-------|---------|------|
| `breakdown-epic-pm` | project-planning | Epic PRD 作成 |
| `breakdown-epic-arch` | project-planning | Epic 技術アーキテクチャ設計 |
| `breakdown-feature-prd` | project-planning | フィーチャー PRD |
| `breakdown-feature-implementation` | project-planning | フィーチャー実装計画 |
| `create-implementation-plan` | project-planning | AI 向け実装計画 |
| `create-github-issues-feature-from-implementation-plan` | project-planning | GitHub Issues 生成 |
| `create-technical-spike` | technical-spike | スパイク調査 |
| `context-map` | context-engineering | 変更影響マッピング |
| `refactor-plan` | context-engineering | リファクタリング計画 |
| `what-context-needed` | context-engineering | 回答前に必要コンテキストを特定 |
| `doublecheck` | doublecheck | AI 出力の品質検証 |
| `structured-autonomy-plan` | structured-autonomy | サブエージェント連携型の開発計画 |
| `structured-autonomy-implement` | structured-autonomy | 計画通りの自律実装 |
