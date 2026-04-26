# product-discovery — プロダクトディスカバリースキル集

漠然としたアイデアを、動くモックアップとして形にするためのスキル群。  
「何を作るか」ではなく「何を証明するか（仮説）」を起点に、最小限の計画で最速で動かすことを設計思想とする。

---

## スキル一覧

| スキル名 | 目的 | 対象ユーザー |
|---------|------|------------|
| [`mockup-discovery`](./skills/mockup-discovery/SKILL.md) | 壁打ち→仮説合意→スコープ→スタック→ビルドリストを一気通貫でガイドする（計画フェーズ） | 非技術者・事業担当者・技術者 |
| [`build-mockup`](./skills/build-mockup/SKILL.md) | `mockup-discovery` の出力をもとにモックアップを実際に実装する（実装フェーズ・コードスタック用） | 技術者・Claude と一緒に実装する人 |
| [`user-interview-designer`](./skills/user-interview-designer/SKILL.md) | hypothesis.md の仮説をもとにインタビュースクリプトを設計し、収集したフィードバックを分析する（検証フェーズ） | 事業担当者・ユーザーリサーチャー |

---

## 開発サイクルとスキルの対応

CLAUDE.md に定義された4フェーズとの対応:

```
【フェーズ1: 要件具体化】
  ↓ mockup-discovery (Step 1〜3)
  ・壁打ちでアイデアを構造化
  ・「何を証明するか」という仮説を1文で合意
  ・仮説から逆算してスコープを決定（作る / 作らない / 後で決める）

【フェーズ2: 技術検証】
  ↓ mockup-discovery (Step 4)
  ・SaaS制約・チームスキルを確認してスタック選定
  ・重大なリスクがある場合のみ → create-technical-spike

【フェーズ3: モックアップ開発】
  ↓ mockup-discovery (Step 5) → build-mockup
  ・仮説検証に必要な順番でビルドリストを生成
  ・build-mockup がビルドリストを読み込んでスキャフォールド・実装を実行

【フェーズ4: 検証・改善】
  ↓ user-interview-designer（フェーズA）
  ・hypothesis.md を読み込んでインタビュースクリプトを設計
  ・interview-script.md を出力

  ↓ user-interview-designer（フェーズB・インタビュー後）
  ・フィードバックを仮説の成功判断基準に照らして分析
  ・次のアクション（製品化 / 仮説修正 / ピボット）を提案
```

---

## 使い方

### 基本フロー

```
【計画フェーズ: mockup-discovery】
1. Claude Code を開き「mockup-discovery を使って」と入力する
2. 既存資料があれば Step 0 で共有する（任意）
   ├─ チャットに直接貼り付け（短いブリーフ・メモ）
   └─ ファイルパスを指定（長い文書・調査レポート）
3. Claude が Q&A を始めるので、未回答の項目だけ答えていく
4. 各ステップで「OK」または修正コメントを返す
5. hypothesis.md と build-plan.md が生成される

【実装フェーズ: build-mockup】
6. 「build-mockup を使って」と入力する
    → Claude がスキャフォールドとビルドリスト実装を実行する
7. プロジェクト名を伝える
```

### 出力されるドキュメント

| ドキュメント | パス | 内容 |
|------------|------|------|
| 仮説カード | `docs/mockups/{project-name}/hypothesis.md` | 仮説・スコープ（作る/作らない/後で決める） |
| ビルドリスト | `docs/mockups/{project-name}/build-plan.md` | 技術スタック・実装チェックリスト |
| インタビュースクリプト | `docs/mockups/{project-name}/interview-script.md` | 仮説検証用の質問一覧・インタビュアー注意事項 |
| インタビュー分析 | `docs/mockups/{project-name}/interview-analysis.md` | 成功判断基準への合否・次のアクション |

---

## 既存スキルとの使い分け

フェーズが進んだ後、または技術者が個別に使う場合:

| タイミング | 使うスキル |
|----------|----------|
| 技術的なリスクを深掘りしたい | `create-technical-spike` |
| モックアップ検証後、次のフィーチャーを正式に定義する | `breakdown-feature-prd` |
| 本格開発（既存製品への組み込み）の実装計画が必要 | `breakdown-feature-implementation` |
| 正式なEpic PRDが必要（ステークホルダー向け） | `breakdown-epic-pm` |
| 仮説確定後に画面設計が必要（コーダーと設計者が分かれている場合など） | Claude for Design（`hypothesis.md` をブリーフとして渡す） |
| デザインが先行していて仮説・スコープを言語化したい | `mockup-discovery`（Step 0 にデザイン成果物を渡す） |

---

## IDP化の記録ポイント

複数のモックアップ開発を通じて「また同じものを作った」と感じたら、以下に記録する:

```
docs/ways-of-work/idp-candidates.md
```

記録フォーマット:
```markdown
## {共通化候補の名前}
- 発見日: {YYYY-MM-DD}
- 発見したプロジェクト: {project-name}
- 概要: {何を共通化できるか}
- 再利用頻度: {何回目に気づいたか}
```

3回以上登場したものを優先してIDP化する。
