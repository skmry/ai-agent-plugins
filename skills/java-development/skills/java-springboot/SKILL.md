---
name: java-springboot
description: 'Spring Bootアプリケーション開発のベストプラクティスを提供する。'
---

# Spring Boot ベストプラクティス

Spring Bootで高品質なアプリケーションを開発するためのベストプラクティスに従ってコードを書く。

## プロジェクト構成

- **ビルドツール**: MavenまたはGradleを使用する（`pom.xml` / `build.gradle`）。
- **スターター**: `spring-boot-starter-web`、`spring-boot-starter-data-jpa`等のSpring Bootスターターで依存関係を簡潔に管理する。
- **パッケージ構成**: レイヤー単位（controller/service/repository）ではなく、**ドメイン/機能単位**（`com.example.app.order`、`com.example.app.user`）で整理する。

## 依存性注入とコンポーネント

- **コンストラクタインジェクション**: 必須依存はコンストラクタで注入する。テスタビリティと依存の明示性が上がる。
- **イミュータビリティ**: 依存フィールドは `private final` で宣言する。
- **ステレオタイプ注釈**: `@Component`、`@Service`、`@Repository`、`@Controller`/`@RestController` を適切に使い分ける。

## 設定管理

- **外部化設定**: `application.yml`（または`application.properties`）で設定を管理する。YAMLは階層構造が読みやすく推奨。
- **型安全プロパティ**: `@ConfigurationProperties` で設定を強型付けのJavaオブジェクトにバインドする。
- **プロファイル**: `application-dev.yml`、`application-prod.yml` 等でプロファイルを分離する。
- **シークレット管理**: 秘密情報をハードコードしない。環境変数またはHashiCorp Vault等のシークレット管理ツールを使用する。

## Webレイヤー（Controller）

- **RESTful API**: 明確で一貫性のあるRESTfulエンドポイントを設計する。
- **DTO（データ転送オブジェクト）**: APIレイヤーではDTOを使用する。JPAエンティティをそのままクライアントに公開しない。
- **バリデーション**: DTOに `@Valid`、`@NotNull`、`@Size` 等のBean Validation（JSR 380）アノテーションを付けてリクエストを検証する。
- **エラーハンドリング**: `@ControllerAdvice` + `@ExceptionHandler` でグローバル例外ハンドラーを実装し、一貫したエラーレスポンスを返す。

## サービスレイヤー

- **ビジネスロジック**: すべてのビジネスロジックは `@Service` クラスにカプセル化する。
- **ステートレス**: サービスはステートレスに保つ。
- **トランザクション管理**: `@Transactional` をサービスメソッドに付けてDBトランザクションを宣言的に管理する。必要な最小スコープに適用する。

## データレイヤー（Repository）

- **Spring Data JPA**: `JpaRepository` または `CrudRepository` を継承してリポジトリを作成する。
- **カスタムクエリ**: 複雑なクエリは `@Query` またはJPA Criteria APIを使用する。
- **プロジェクション**: DTOプロジェクションで必要なデータのみ取得する。

## ロギング

- **SLF4J**: ロギングAPIとしてSLF4Jを使用する。
- **ロガー宣言**: `private static final Logger logger = LoggerFactory.getLogger(MyClass.class);`
- **パラメータ化ログ**: 文字列結合ではなくパラメータ化メッセージを使用する（例: `logger.info("ユーザー{}を処理中", userId);`）。

## テスト

- **ユニットテスト**: JUnit 5 + Mockitoでサービス・コンポーネントのユニットテストを書く。
- **統合テスト**: `@SpringBootTest` でSpringアプリケーションコンテキストをロードした統合テストを行う。
- **テストスライス**: `@WebMvcTest`（Controller用）、`@DataJpaTest`（Repository用）で対象を絞ったテストを行う。
- **Testcontainers**: 実DBやメッセージブローカーを使った信頼性の高い統合テストにはTestcontainersを検討する。

## セキュリティ

- **Spring Security**: 認証・認可にはSpring Securityを使用する。
- **パスワードエンコーディング**: BCrypt等の強力なハッシュアルゴリズムでパスワードを必ずハッシュ化する。
- **インジェクション対策**: Spring Data JPAまたはパラメータ化クエリでSQLインジェクションを防止する。出力を適切にエスケープしてXSSを防ぐ。
