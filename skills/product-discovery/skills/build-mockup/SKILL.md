---
name: build-mockup
description: 'mockup-discovery が生成した build-plan.md と hypothesis.md を読み込み、モックアップを実際に実装するスキル。コードスタックはスキャフォールドからビルドリスト順に実装する。AIコード生成ツール（Lovable等）向けには最適化プロンプトを生成する（SaaS利用可かつ非技術者向けの例外ルート）。'
---

# build-mockup

`mockup-discovery` が生成した計画をもとに、モックアップを実際に作成するスキル。

---

## 起動・早期分岐

スキル起動直後に以下を順番に実行し、**最初に実行ルートを確定してから先に進む**。

1. AskUserQuestion でプロジェクト名を確認する
2. `docs/mockups/{project-name}/build-plan.md` を読み込む
3. `docs/mockups/{project-name}/hypothesis.md` を読み込む
4. `build-plan.md` の「環境制約」と「技術スタック」から実行ルートを判定する:

```
判定ロジック:
  SaaS利用 = 不可（オンプレ必須）
    → Category B（コードスタック）へ ※ Category A は参照しない

  スタック = Lovable / bolt.new / v0
  かつ SaaS利用 = 可
    → Category A（AIツールプロンプト生成）へ

  上記以外（大多数）
    → Category B（コードスタック）へ ※ Category A は参照しない
```

ルートが確定したら、対応するセクションのみを参照して実行する。

---

## Category B: コードスタック実装（主経路）

### 対象

`build-plan.md` に記載されたコードスタック全般。固定リストではなく記載内容から柔軟に対応する。

- **既知スタック**: Next.js, Streamlit, FastAPI, React Native, Django, Rails, SvelteKit, Remix 等 → 最適なスキャフォールドコマンドと構成を適用する
- **未知・珍しいスタック**: 公式ドキュメントをベースに、hypothesis.md のスコープに合わせて構成する

### SaaS / オンプレの切り替え（build-plan.md の環境制約を参照）

| 項目 | SaaS可 | オンプレ必須 |
|-----|-------|------------|
| データベース | Supabase Cloud / 外部マネージドDB | PostgreSQL（Docker Compose）/ SQLite |
| 認証 | Supabase Auth / 外部認証サービス | Auth.js / Lucia Auth / セッション認証 |
| デプロイ | Vercel / Railway / Render | Docker Compose ローカル起動 / 社内サーバー |

### 実装の進め方

**Step B-1: スキャフォールド**

スタックに応じたプロジェクト生成コマンドを実行し、基本ディレクトリ構造・依存パッケージをセットアップする。

代表的なスキャフォールドコマンド（参考）:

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

**Step B-2: ビルドリストを順番に実装**

`build-plan.md` の「ビルドリスト（この順番で作る）」を上から1項目ずつ実装する。

- 各項目を実装したらチェックリストのチェックを入れてから次へ進む
- 「やらないこと」に記載された項目はコメントなしでスキップする
- 実装中に `build-plan.md` に記載のない変更が必要になった場合は AskUserQuestion で確認してから進む

**Step B-3: 動作確認・デプロイ**

ビルドリストの最後の項目（動作確認・デプロイ）を実行する。

- SaaS可の場合: 該当サービス（Vercel / Railway 等）のデプロイ手順を案内する
- オンプレ必須の場合: ローカル起動コマンドを案内する（`docker compose up` 等）

デプロイ完了後、`build-plan.md` の「デプロイ先」欄のURLを更新する。

---

## Category A: AIコード生成ツール向けプロンプト生成（例外ルート）

**利用条件:** `build-plan.md` の SaaS利用 = 可 かつ スタック = Lovable / bolt.new / v0

**注意:** これらは外部クラウドサービスのため、オンプレ必須・IP情報を外部に出せない制約がある場合は使用しない。

### 生成内容

`docs/mockups/{project-name}/ai-tool-prompt.md` を生成する:

```markdown
# {ToolName} 用プロンプト: {project-name}

## アプリの目的
{hypothesis.md の仮説文から導出}

## ターゲットユーザー
{hypothesis.md のターゲットユーザーより}

## 作るもの（優先順）
{スコープの ✅ 作るもの を番号付きリストに変換}

## 作らないもの
{スコープの ❌ 作らないもの}

## 認証要件
{build-plan.md の認証設定より。なければ「認証なし」}
```

生成後、以下を案内する:

```
【次のステップ】
1. 上記プロンプトをコピーする
2. {ToolName}（{URL}）を開いて新規プロジェクトを作成する
3. プロンプトを貼り付けて生成を実行する
4. 生成されたアプリのURLを docs/mockups/{project-name}/build-plan.md の
   「デプロイ先」欄に記入する
```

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

■ フィードバックセッションで確認すること
1. 説明なしで操作できるか（最初の画面から迷わずたどり着けるか）
2. 「これがあれば使いたい」という言葉が出るか（価値の確認）
3. 「でもこれがないと困る」という不満が出るか（次のスコープのヒント）
```
