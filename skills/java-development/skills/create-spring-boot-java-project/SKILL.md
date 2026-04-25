---
name: create-spring-boot-java-project
description: 'Spring Boot Javaプロジェクトの雛形を生成する。PostgreSQL, Redis, Docker Compose設定を含む。'
---

# Spring Boot Javaプロジェクト雛形の作成

## 前提条件

以下のソフトウェアがシステムにインストールされていること：
- Java 21
- Docker
- Docker Compose

プロジェクト名を変更する場合は、下記コマンドの `artifactId` と `packageName` を変更する。  
Spring Bootバージョンを変更する場合は `bootVersion` を変更する。

## Javaバージョンの確認

```shell
java -version
```

## Spring Bootプロジェクトテンプレートのダウンロード

```shell
curl https://start.spring.io/starter.zip \
  -d artifactId=${input:projectName:demo-java} \
  -d bootVersion=3.4.5 \
  -d dependencies=lombok,configuration-processor,web,data-jpa,postgresql,data-redis,validation,cache,testcontainers \
  -d javaVersion=21 \
  -d packageName=com.example \
  -d packaging=jar \
  -d type=maven-project \
  -o starter.zip
```

## ZIPファイルの展開

```shell
unzip starter.zip -d ./${input:projectName:demo-java}
```

## ダウンロードしたZIPファイルの削除

```shell
rm -f starter.zip
```

## プロジェクトルートへの移動

```shell
cd ${input:projectName:demo-java}
```

## 追加依存関係の追加

`pom.xml` に以下の依存関係を追加する：

```xml
<!-- OpenAPI/Swagger UI -->
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
  <version>2.8.6</version>
</dependency>
<!-- アーキテクチャテスト -->
<dependency>
  <groupId>com.tngtech.archunit</groupId>
  <artifactId>archunit-junit5</artifactId>
  <version>1.2.1</version>
  <scope>test</scope>
</dependency>
```

## `application.properties` の設定追加

### SpringDoc（Swagger UI）設定
```properties
springdoc.swagger-ui.doc-expansion=none
springdoc.swagger-ui.operations-sorter=alpha
springdoc.swagger-ui.tags-sorter=alpha
```

### Redis設定
```properties
spring.data.redis.host=localhost
spring.data.redis.port=6379
spring.data.redis.password=rootroot
```

### JPA / PostgreSQL設定
```properties
spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres
spring.datasource.username=postgres
spring.datasource.password=rootroot
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

## `docker-compose.yaml` の作成

プロジェクトルートに `docker-compose.yaml` を作成し、PostgreSQL と Redis のサービスを定義する：

- **redis**: イメージ `redis:6`、ポート `6379:6379`、パスワード `rootroot`、ボリューム `./redis_data:/data`
- **postgresql**: イメージ `postgres:17`、ポート `5432:5432`、パスワード `rootroot`、ボリューム `./postgres_data:/var/lib/postgresql/data`

## `.gitignore` の更新

`.gitignore` に以下のディレクトリを追加する：
```
redis_data/
postgres_data/
```

## Mavenテストの実行（動作確認）

```shell
./mvnw clean test
```

## アプリケーションの起動（オプション）

```shell
# サービスの起動
docker-compose up -d

# Spring Bootアプリの起動
./mvnw spring-boot:run

# サービスの停止
docker-compose rm -sf
```

以上の手順をステップバイステップで実行する。
