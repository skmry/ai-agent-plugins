---
name: openapi-to-application-code
description: 'OpenAPI仕様から完全な本番対応FastAPIアプリケーションを生成する。'
---

# OpenAPI仕様からFastAPIアプリケーションを生成する

OpenAPI仕様をもとに、FastAPIのベストプラクティスに従った完全なPythonアプリケーションを生成する。

## インプット要件

1. **OpenAPI仕様**: 以下のいずれかで提供する：
   - OpenAPI仕様のURL（例: `https://api.example.com/openapi.json`）
   - ローカルファイルパス
   - OpenAPI仕様の内容を直接貼り付け

2. **プロジェクト詳細**（仕様に含まれない場合）:
   - プロジェクト名と説明
   - Pythonバージョン（推奨: 3.11以上）
   - 認証方式（OpenAPIで未指定の場合）

## 生成プロセス

### ステップ1: OpenAPI仕様の分析
- OpenAPI仕様の完全性・正確性を検証する
- 全エンドポイント、HTTPメソッド、リクエスト/レスポンススキーマを特定する
- 認証要件とセキュリティスキームを抽出する
- データモデルの関係と制約を把握する
- 曖昧または不完全な定義にフラグを立てる

### ステップ2: アプリケーションアーキテクチャの設計
- FastAPI標準のディレクトリ構成を計画する
- リソース/ドメイン単位でRouterをグループ化する
- ビジネスロジックのServiceレイヤー構成を設計する
- Pydanticモデルとエンティティ関係を設計する
- 設定と初期化戦略（`lifespan`等）を設計する

### ステップ3: アプリケーションコードの生成
- `pyproject.toml`（Poetry）または`requirements.txt`を含むプロジェクト構成を作成する
- OpenAPIスキーマからPydanticモデル（スキーマ）を生成する
- APIRouterを使ったエンドポイントを生成する
- ビジネスロジックを含むServiceレイヤーを生成する
- SQLAlchemy（非同期: `asyncpg`）を使ったRepositoryレイヤーを生成する
- エラーハンドリング（`exception_handler`）、バリデーション、ロギングを追加する
- 設定ファイル（`config.py` / `.env`）と起動コードを生成する

### ステップ4: サポートファイルの追加
- RouterとServiceのpytestユニットテストを生成する
- セットアップ・実行手順を含むREADMEを作成する
- `.gitignore`と`.env.example`（環境変数テンプレート）を追加する
- FastAPI組み込みのSwagger UIとOpenAPIドキュメントを設定する
- Alembicマイグレーション設定を追加する

## 出力構成

```
{project-name}/
├── README.md
├── pyproject.toml                 # Poetry設定
├── docker-compose.yml             # PostgreSQL + Redis等
├── .gitignore
├── .env.example
├── alembic/                       # DBマイグレーション
└── app/
    ├── main.py                    # FastAPIアプリエントリポイント
    ├── config.py                  # 設定（pydantic-settings）
    ├── database.py                # DBセッション管理
    ├── routers/                   # APIRouter（エンドポイント）
    ├── services/                  # ビジネスロジック
    ├── repositories/              # データアクセス（SQLAlchemy）
    ├── models/                    # SQLAlchemyモデル
    ├── schemas/                   # Pydanticスキーマ（リクエスト/レスポンス）
    ├── exceptions/                # カスタム例外
    └── dependencies.py            # FastAPI依存性注入
tests/
    ├── conftest.py                # テストフィクスチャ
    ├── routers/                   # ルーターテスト
    └── services/                  # サービステスト
```

## 適用するベストプラクティス

- **フレームワーク規約**: FastAPI命名・構成・パターンに従う
- **関心の分離**: Router / Service / Repository の明確なレイヤー
- **エラーハンドリング**: `HTTPException` + カスタム `exception_handler` による一貫したエラーレスポンス
- **バリデーション**: Pydanticによる自動的な入力検証と型安全性
- **非同期処理**: `async/await` による高パフォーマンスなエンドポイント
- **ロギング**: Python標準ロギング + 構造化ログ
- **テスト**: `pytest` + `httpx.AsyncClient` + `pytest-asyncio`
- **セキュリティ**: OpenAPI仕様の認証・認可を実装（JWT + OAuth2 PasswordBearer）

## 生成後のステップ

1. 生成されたコード構成を確認し、必要に応じてカスタマイズする
2. `poetry install` で依存関係をインストールする
3. 環境変数（`.env`ファイル）とDBコネクションを設定する
4. `alembic upgrade head` でDBマイグレーションを実行する
5. `pytest` でテストを実行して検証する
6. `uvicorn app.main:app --reload` で開発サーバーを起動する

## 確認が必要な質問

- DBセットアップ（SQLAlchemy + PostgreSQL）を含めるか、インメモリのみでよいか？
- 非同期DB（asyncpg）と同期DB（psycopg2）のどちらを使用するか？
- Docker設定（docker-compose.yml）は必要か？
- 認証方式はJWT、OAuth2、APIキー、Basic認証のどれか？
- 統合テストとユニットテストのどちら、または両方が必要か？
