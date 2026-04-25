# プロジェクト設定

## このリポジトリについて

Claude Code と GitHub Copilot 向けの AI ハーネスファイル（スキル・設定テンプレート・ドキュメント）を管理するリポジトリ。

他のプロジェクトに導入するための素材集として機能する。

---

## ディレクトリ構成

```
agent-plugins/
├── skills/              # Claude Code スキル集（SKILL.md 形式）
├── harness-templates/   # CLAUDE.md / copilot-instructions.md テンプレート
└── docs/                # 使い方・カスタマイズガイド
```

---

## 作業の種類と指針

### スキルの追加・編集（`skills/`）

- スキルは `skills/{カテゴリ}/skills/{スキル名}/SKILL.md` に配置する
- フロントマターに `name` と `description` を必ず記載する
- スキル内の指示・説明は**日本語**で書く（日本語入力を前提とするため）
- 追加・変更後は `skills/README.md` と `docs/skills-overview.md` の一覧を更新する
- 詳細な手順は [`docs/how-to-add-skill.md`](docs/how-to-add-skill.md) を参照

### テンプレートの追加・編集（`harness-templates/`）

- `harness-templates/claude/` には CLAUDE.md テンプレートを置く
- `harness-templates/copilot/` には copilot-instructions.md テンプレートを置く
- `full` と `light` の2バリアントを維持する（詳細 vs 軽量）
- テンプレートを変更したら `harness-templates/README.md` の説明も確認する

### ドキュメントの更新（`docs/`）

- スキルを追加した場合は `docs/skills-overview.md` のカタログを更新する
- 導入手順の変更があれば `docs/getting-started.md` を更新する

---

## 原則

- アウトプットや会話は**日本語**で行う
- スキル・テンプレートはコピーして使う素材なので、プロジェクト固有の内容を混ぜない
- 既存スキルのパターンに合わせて一貫性を保つ
