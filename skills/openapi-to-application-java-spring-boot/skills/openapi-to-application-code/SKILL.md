---
name: openapi-to-application-code
description: 'OpenAPI仕様から完全な本番対応Spring Bootアプリケーションを生成する。'
---

# OpenAPI仕様からSpring Bootアプリケーションを生成する

OpenAPI仕様をもとに、Spring Bootのベストプラクティスに従った完全なアプリケーションを生成する。

## インプット要件

1. **OpenAPI仕様**: 以下のいずれかで提供する：
   - OpenAPI仕様のURL（例: `https://api.example.com/openapi.json`）
   - ローカルファイルパス
   - OpenAPI仕様の内容を直接貼り付け

2. **プロジェクト詳細**（仕様に含まれない場合）:
   - プロジェクト名と説明
   - Spring Bootバージョン
   - パッケージ命名規則（例: `com.example.app`）
   - 認証方式（OpenAPIで未指定の場合）

## 生成プロセス

### ステップ1: OpenAPI仕様の分析
- OpenAPI仕様の完全性・正確性を検証する
- 全エンドポイント、HTTPメソッド、リクエスト/レスポンススキーマを特定する
- 認証要件とセキュリティスキームを抽出する
- データモデルの関係と制約を把握する
- 曖昧または不完全な定義にフラグを立てる

### ステップ2: アプリケーションアーキテクチャの設計
- Spring Boot標準のディレクトリ構成を計画する
- リソース/ドメイン単位でControllerをグループ化する
- ビジネスロジックのServiceレイヤー構成を設計する
- データモデルとエンティティ関係を設計する
- 設定と初期化戦略を設計する

### ステップ3: アプリケーションコードの生成
- `pom.xml`（Maven）または`build.gradle`（Gradle）を含むプロジェクト構成を作成する
- OpenAPIスキーマからモデル/DTOを生成する
- ルートマッピングを含むRestControllerを生成する
- ビジネスロジックを含むServiceレイヤーを生成する
- Spring Data JPAを使ったRepositoryレイヤーを生成する
- エラーハンドリング（`@ControllerAdvice`）、バリデーション、ロギングを追加する
- 設定ファイル（`application.yml`）とスタートアップコードを生成する

### ステップ4: サポートファイルの追加
- ServiceとControllerの適切なJUnit 5ユニットテストを生成する
- セットアップ・実行手順を含むREADMEを作成する
- `.gitignore`と`.env.example`（環境変数テンプレート）を追加する
- Swagger UI設定（springdoc-openapi）を追加する
- サンプルリクエスト/統合テストを作成する

## 出力構成

```
{project-name}/
├── README.md
├── pom.xml                        # Maven設定
├── docker-compose.yml             # PostgreSQL + Redis等
├── .gitignore
├── .env.example
└── src/
    ├── main/
    │   ├── java/com/example/{app}/
    │   │   ├── controller/        # RestController
    │   │   ├── service/           # ビジネスロジック
    │   │   ├── repository/        # Spring Data JPA
    │   │   ├── model/             # エンティティ
    │   │   ├── dto/               # リクエスト/レスポンスDTO
    │   │   ├── exception/         # カスタム例外 + ControllerAdvice
    │   │   └── config/            # セキュリティ・Bean設定
    │   └── resources/
    │       └── application.yml
    └── test/
        └── java/com/example/{app}/
            ├── controller/        # @WebMvcTest
            └── service/           # Mockitoを使ったユニットテスト
```

## 適用するベストプラクティス

- **フレームワーク規約**: Spring Boot命名・構成・パターンに従う
- **関心の分離**: Controller / Service / Repository の明確なレイヤー
- **エラーハンドリング**: `@ControllerAdvice` による一貫したエラーレスポンス
- **バリデーション**: Bean Validation（`@Valid`, `@NotNull`等）による入力検証
- **ロギング**: SLF4Jによる構造化ロギング
- **テスト**: `@WebMvcTest`, `@DataJpaTest`, Mockitoを活用
- **セキュリティ**: OpenAPI仕様の認証・認可を実装（Spring Security + JWT）

## 生成後のステップ

1. 生成されたコード構成を確認し、必要に応じてカスタマイズする
2. `./mvnw install` で依存関係をインストールする
3. 環境変数とDBコネクションを設定する
4. `./mvnw test` でテストを実行して検証する
5. `./mvnw spring-boot:run` で開発サーバーを起動する

## 確認が必要な質問

- DBセットアップ（JPA + PostgreSQL）を含めるか、インメモリ（H2）のみでよいか？
- Docker設定（docker-compose.yml）は必要か？
- 認証方式はJWT、OAuth2、APIキー、Basic認証のどれか？
- 統合テストとユニットテストのどちら、または両方が必要か？
- ページネーション・フィルタリング・ソートのサンプルAPIは必要か？
