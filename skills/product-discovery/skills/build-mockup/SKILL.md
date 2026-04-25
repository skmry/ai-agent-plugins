---
name: build-mockup
description: 'mockup-discovery が生成した build-plan.md と hypothesis.md を読み込み、コードスタックをスキャフォールドしてビルドリスト順に実装するスキル。AIコード生成ツール（Lovable等）の場合は mockup-prompt-gen を使う。'
---

# build-mockup

## 起動・早期分岐

1. AskUserQuestion でプロジェクト名を確認する
2. `docs/mockups/{project-name}/build-plan.md` と `hypothesis.md` を読み込む
3. 以下の判定ロジックで実行ルートを確定する:

```
スタック = Lovable / bolt.new / v0 の場合:
  → このスキルではなく `mockup-prompt-gen` を使う旨を伝えて終了する

上記以外（コードスタック・大多数）:
  → Category B（コードスタック実装）へ進む
```

---

## Category B: コードスタック実装

`build-plan.md` に記載されたコードスタックを柔軟に対応する（固定リストなし）。

### SaaS / オンプレの切り替え

スタック名に Supabase・Vercel 等が含まれる場合はそのまま使用する。PostgreSQL（Docker）・ローカル起動が指定されている場合はオンプレ構成として扱う。

### Step B-1: スキャフォールド

スタックに応じたプロジェクト生成コマンドを実行する:

```bash
# Next.js
npx create-next-app@latest {project-name} --typescript --tailwind --app

# Streamlit
mkdir {project-name} && cd {project-name} && python -m venv .venv && pip install streamlit

# FastAPI
mkdir {project-name} && cd {project-name} && python -m venv .venv && pip install fastapi uvicorn

# React Native (Expo)
npx create-expo-app {project-name} --template blank-typescript

# Django
django-admin startproject {project-name}
```

オンプレ必須の場合は `docker-compose.yml` と `.env.example` を同時に生成する。

### Step B-2: ビルドリストを順番に実装

`build-plan.md` のチェックリストを上から1項目ずつ実装する。各項目完了後にチェックを入れてから次へ進む。「やらないこと」に記載された項目はスキップする。`build-plan.md` に記載のない変更が必要になった場合は AskUserQuestion で確認してから進む。

### Step B-3: 動作確認・デプロイ

- SaaS可: 該当サービス（Vercel / Railway 等）のデプロイ手順を案内する
- オンプレ必須: ローカル起動コマンドを案内する（`docker compose up` 等）

デプロイ完了後、`build-plan.md` の「デプロイ先」欄の URL を更新する。

---

## 完了後のサマリー提示

```
【build-mockup 完了】

■ 実装したもの
- プロジェクト: {project-name}
- スタック: {技術スタック}
- デプロイ先: {URL または「ローカル起動」}

■ 次のアクション
1. フィードバックセッションを実施する（仮説の検証）
2. フィードバックを受けたら「フェーズ4: 検証・改善」に進む
3. 次のフィーチャーを正式に定義する場合は `breakdown-feature-prd` を使う
4. 技術的な課題が出た場合は `create-technical-spike` を使う

```
