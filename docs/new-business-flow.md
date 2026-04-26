# アイデアから製品化までのフロー

> 対象: 新規事業アイデアを持ち、モックアップ検証を経て製品化を目指したい人  
> スコープ: アイデア → 仮説検証 → モックアップ実装 → フィードバック → 製品化

---

## 全体フロー

```
アイデア
  │
  ▼
[フェーズ1] 仮説・スコープ定義
  mockup-discovery（+ competitor-researcher / the-fool / positioning-icp で補強）
  │
  ▼
[フェーズ2] モックアップ実装
  build-mockup
  │
  ▼
[フェーズ3] フィードバック収集・仮説検証
  user-interview-designer（フェーズA: スクリプト設計 → フェーズB: 分析）
  │
  ├─ 継続判断 ──────────────▶ [フェーズ4] 製品化（本格開発）
  │
  └─ パターン検出 ──────────▶ [IDP化] 共通基盤の整備
```

---

## フェーズ1: 仮説・スコープ定義

漠然としたアイデアを「誰の・どんな問題を・何で証明するか」という仮説に変え、  
モックアップのスコープ・スタック・ビルドリストを決定する。

**中心スキル: `mockup-discovery`（このリポジトリ）**

| 補助スキル / エージェント | ソース | 使うタイミング |
|------------------------|-------|--------------|
| `competitor-researcher` | このリポジトリ | 仮説定義の前後に競合の価格・機能・強みを調査してギャップを把握したい |
| `the-fool` | TLC | 仮説合意の前後に反証・プレモータムをかけたい |
| `positioning-icp` | TLC | ICP（理想顧客像）・ポジショニング・PMF仮説を深掘りしたい |
| `create-technical-spike` | AC | Step 4 でスタックの技術的リスクが見つかり、着手前に深掘りが必要 |

### 推奨の使い方

1. `mockup-discovery` を起動して Step 0〜5 を進める
2. Step 3（仮説合意）の前後に `the-fool` を使って反証を試みる
3. ターゲットユーザーがまだ曖昧なら `positioning-icp` で ICP を定義する
4. Step 5 完了後、`hypothesis.md`（仮説カード）と `build-plan.md`（ビルドリスト）が生成される

---

## フェーズ2: モックアップ実装

`build-plan.md` を入力として、コードまたは AIコード生成ツールでモックアップを実装する。

**スキル: `build-mockup`（このリポジトリ）**

### サブエージェント活用

実装中に専門性が必要な場合、サブエージェントを委譲先として使える。

| サブエージェント | ソース | 使うタイミング |
|--------------|-------|--------------|
| `fullstack-developer` | VoltAgent | DB・API・フロントエンドをまたぐ機能をまとめて実装したい |
| `debugger` | VoltAgent | バグの根本原因を特定・修正したい |
| `code-reviewer` | VoltAgent | 実装後にセキュリティ・品質の観点でレビューしたい |

---

## フェーズ3: フィードバック収集・仮説検証

モックアップを実際のユーザーに触ってもらい、仮説カードの「検証基準」を満たしたか確認する。

**スキル: `user-interview-designer`（このリポジトリ）**

| フェーズ | 操作 | 出力 |
|---------|------|------|
| インタビュー前 | `user-interview-designer を使って`（フェーズA） | `interview-script.md`（質問一覧・注意事項） |
| インタビュー後 | `user-interview-designer を使って`（フェーズB） | `interview-analysis.md`（合否・次のアクション） |

フェーズB の分析結果から次のアクションを判断する:

- **製品化に進む** → フェーズ4へ
- **仮説を修正して再検証** → `mockup-discovery` から Step 2 以降をやり直す
- **ピボット** → `mockup-discovery` を最初からやり直す

### 確認観点

- `hypothesis.md` の検証基準を満たしたか
- ユーザーが迷わず主要機能を使えるか
- 想定外の使われ方・ニーズが現れたか
- 仮説を修正すべきか、続行できるか

### 継続 or ピボットの判断

| 結果 | 次のアクション |
|-----|--------------|
| 仮説が概ね検証できた | フェーズ4（製品化）へ |
| 仮説を修正すべき | フェーズ1に戻り `mockup-discovery` から再実施 |
| 共通パターンが見えた | IDP化パスへ |

---

## フェーズ4: 製品化（本格開発）

モックアップで仮説が検証できたら、本格的なプロダクト開発に移行する。

### 要件・設計フェーズ

| ステップ | スキル | ソース |
|---------|-------|-------|
| 次フィーチャーの正式定義 | `breakdown-feature-prd` | AC |
| Epic PRD（ステークホルダー向け） | `breakdown-epic-pm` | AC |
| 技術アーキテクチャ設計 | `breakdown-epic-arch` | AC |
| アーキテクチャ決定記録（ADR） | `create-adr` | TLC |
| 技術設計ドキュメント | `create-technical-design-doc` | TLC |

### 実装フェーズ

| ステップ | スキル | ソース |
|---------|-------|-------|
| AI実行向け実装計画 | `create-implementation-plan` | AC |
| 本格開発の自律実装 | `tlc-spec-driven` | TLC |
| GitHub Issues 自動生成 | `create-github-issues-feature-from-implementation-plan` | AC |
| 変更影響範囲のマッピング | `context-map` | AC |
| リファクタリング計画 | `refactor-plan` | AC |

### ローンチフェーズ

| ステップ | スキル | ソース |
|---------|-------|-------|
| Product Hunt・マルチチャネルのローンチ戦略 | `multi-platform-launch` | TLC |

---

## IDP化パス

モックアップ開発を繰り返すうちに「毎回やっていること」が見えてくる。  
そのパターンを IDP（Internal Developer Platform）候補として記録・整備する。

### IDP候補の見つけ方

繰り返しの中で以下のような気づきが現れたら記録するタイミング:

- 毎回 Auth + DB のセットアップをゼロからやっている
- 同じ API 設計パターンを使い回している
- 同じ CI/CD 設定を毎回コピーしている

スキルを使って能動的に探す場合は目的に応じて以下を使い分ける。

| スキル/サブエージェント | ソース | 役割 |
|-------------------|-------|------|
| `component-common-domain-detection` | TLC | 複数プロジェクト間でコードレベルの重複ロジックを検出・統合候補を特定（IDP検出に最も直結） |
| `codenavi` | TLC | 複数プロジェクトを横断して探索・`.notebook/` にパターンを蓄積。コード以外の観察（設定・構成・ワークフロー）にも有効 |
| `refactoring-specialist` | VoltAgent | 重複が特定された後、共通化できる部分を整理・抽出する |
| `context-map` | AC | 共通する依存関係・構成を可視化 |

`component-common-domain-detection` と合わせて使える関連スキル（同じ TLC architecture カテゴリ）:

| スキル | 使うタイミング |
|-------|--------------|
| `domain-analysis` | ドメイン境界を整理してIDP化の単位を明確にしたい |
| `decomposition-planning-roadmap` | 統合・分離のロードマップを具体的に作成したい |

### 記録・整備の流れ

```
codenavi で複数プロジェクトを探索（任意）
  │
  ▼
パターン検出（気づきベース または codenavi の観察から）
  │
  ▼
docs/ways-of-work/idp-candidates.md にパターン・頻度・再利用可能性を記録
  │
  ▼
テンプレート化・スキャフォールドスクリプト化を検討
  │
  ▼
次の新規事業の mockup-discovery → build-mockup に横展開
```

### 記録フォーマット（idp-candidates.md）

```markdown
## {パターン名}

- **観測頻度**: 週1回 / 3プロジェクト中2回 など
- **内容**: 何を毎回やっているか
- **IDP化候補**: テンプレート / スクリプト / スキル化 のどれが適切か
- **優先度**: 高 / 中 / 低
```

---

## スキル・サブエージェントの取得先

スキルの取得先・カタログは [`docs/upstream-skills.md`](upstream-skills.md)・[`docs/upstream-subagents.md`](upstream-subagents.md) を参照。
