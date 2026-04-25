# スキル追加ガイド

`skills/` に新しいスキルを追加する手順。

---

## SKILL.md の形式

すべてのスキルは以下のフロントマターを持つ `SKILL.md` ファイルとして定義する:

```markdown
---
name: スキル名（スラッシュコマンド名と一致させる）
description: '1〜2文でスキルの目的を説明する。Claude Code がスキル選択の判断に使う。'
---

# スキルタイトル

スキルの概要説明。

## セクション1

...
```

**フロントマターのルール:**
- `name`: スラッシュコマンドで呼び出す際の識別子（例: `java-springboot`）
- `description`: Claude Code がコンテキストに応じてスキルを自動選択する際に参照するため、具体的に書く

---

## ディレクトリ構造

```
skills/
└── {カテゴリ名}/
    ├── README.md            # カテゴリの説明・スキル一覧（任意）
    └── skills/
        └── {スキル名}/
            └── SKILL.md     # スキル本体
```

**例: 新しい `python-fastapi` スキルを追加する場合:**

```
skills/
└── backend-python/
    └── skills/
        └── python-fastapi/
            └── SKILL.md
```

---

## 手順

### 1. カテゴリディレクトリを決める

既存のカテゴリに収まる場合はそのまま使う。新しいカテゴリが必要な場合は新規ディレクトリを作る。

既存カテゴリ:

| ディレクトリ | 用途 |
|-----------|------|
| `java-development/` | Java / Spring Boot 関連 |
| `frontend-web-dev/` | TypeScript / React / Next.js 関連 |
| `database-data-management/` | PostgreSQL / SQL 関連 |
| `context-engineering/` | コンテキスト管理・リファクタリング |
| `project-planning/` | Epic / Feature PRD・実装計画 |
| `structured-autonomy/` | 自律実装ワークフロー |
| `technical-spike/` | 技術調査ドキュメント |
| `product-discovery/` | プロダクトディスカバリー・モックアップ開発 |

### 2. SKILL.md を作成する

```bash
mkdir -p skills/{カテゴリ名}/skills/{スキル名}
touch skills/{カテゴリ名}/skills/{スキル名}/SKILL.md
```

フロントマターと本文を記載する（下記テンプレート参照）。

### 3. skills/README.md を更新する

`skills/README.md` のスキル一覧テーブルに追加したスキルの行を追記する。

### 4. docs/skills-overview.md を更新する（任意）

`docs/skills-overview.md` の該当カテゴリテーブルにも追記する。

---

## SKILL.md テンプレート

```markdown
---
name: your-skill-name
description: 'このスキルが何をするかを1〜2文で説明する。どんな状況で使うかを含めると精度が上がる。'
---

# スキルタイトル

スキルの概要。このスキルで何を達成するか。

## 前提条件（あれば）

- 必要なツール・設定
- 必要な入力情報

## 手順

### ステップ 1: ...

説明。

### ステップ 2: ...

説明。

## 出力

このスキルが生成するもの（ファイル・コマンド・ドキュメント等）。

## 注意事項（あれば）

- 制限・注意点
```

---

## 良いスキルの書き方

- **description は具体的に**: 「コードを書く」より「Spring Boot の Controller/Service/Repository 層のベストプラクティスに従いコードを生成する」の方が Claude が適切なタイミングで選択しやすい
- **手順は明確に**: AskUserQuestion を使うべきステップと、自律的に進めるステップを区別する
- **出力を明記する**: スキル実行後に何が生成されるかを書くと、使う側の期待値が合う
- **日本語で書く**: このリポジトリのスキルは日本語入力を前提とするため、スキル内の指示も日本語で書く
