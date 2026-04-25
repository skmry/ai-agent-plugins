---
name: java-junit
description: 'JUnit 5のユニットテストベストプラクティスを提供する。データ駆動テストを含む。'
---

# JUnit 5 ベストプラクティス

JUnit 5を使って効果的なユニットテストを書くためのベストプラクティス。標準テストとデータ駆動テストの両方を対象とする。

## プロジェクトセットアップ

- 標準的なMaven/Gradleプロジェクト構成を使用する。
- テストコードは `src/test/java` に配置する。
- `junit-jupiter-api`、`junit-jupiter-engine`、パラメータ化テスト用の `junit-jupiter-params` を依存関係に追加する。
- テスト実行: `mvn test` または `gradle test`。

## テスト構成

- テストクラス名には `Test` サフィックスを付ける（例: `Calculator` → `CalculatorTest`）。
- テストメソッドには `@Test` を付ける。
- **Arrange-Act-Assert (AAA)** パターンに従う。
- テスト名は説明的な命名規則を使う（例: `メソッド名_期待する振る舞い_条件`）。
- テストごとのセットアップ・ティアダウンには `@BeforeEach` / `@AfterEach` を使う。
- クラス全体のセットアップ・ティアダウンには `@BeforeAll` / `@AfterAll`（staticメソッド必須）を使う。
- `@DisplayName` で人間が読みやすい名前を付ける。

## 標準テスト

- 1つのテストは1つの振る舞いにフォーカスする。
- 1つのテストメソッドで複数の条件を検証しない。
- テストは独立・冪等（任意の順序で実行可能）にする。
- テスト間の依存関係を避ける。

## データ駆動（パラメータ化）テスト

- `@ParameterizedTest` でパラメータ化テストを宣言する。
- `@ValueSource`: 単純なリテラル値（文字列, intなど）。
- `@MethodSource`: `Stream` や `Collection` を返すファクトリメソッドを参照。
- `@CsvSource`: インラインのCSV形式値。
- `@CsvFileSource`: クラスパス上のCSVファイル。
- `@EnumSource`: enum定数。

## アサーション

- `org.junit.jupiter.api.Assertions` の静的メソッドを使用（`assertEquals`, `assertTrue`, `assertNotNull`等）。
- より流暢で読みやすいアサーションにはAssertJ（`assertThat(...).is...`）を検討する。
- 例外テストには `assertThrows` / `assertDoesNotThrow` を使う。
- 関連するアサーションは `assertAll` でグループ化し、すべてのアサーションを確認してからテストを失敗させる。
- 失敗時に分かりやすいよう、アサーションに説明メッセージを付ける。

## モックと分離

- Mockitoで依存関係のモックオブジェクトを作成する。
- `@Mock` と `@InjectMocks` アノテーションでモック生成・注入を簡略化する。
- モックしやすくするためにインターフェースを活用する。

## テスト整理

- パッケージでテストを機能/コンポーネント単位にグループ化する。
- `@Tag` でテストを分類する（例: `@Tag("fast")`、`@Tag("integration")`）。
- 順序制御が必要な場合は `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` + `@Order` を使う。
- テストを一時的にスキップするには `@Disabled`（理由を必ず記載する）。
- 関連するテストを `@Nested` でネストして整理・構造化する。
