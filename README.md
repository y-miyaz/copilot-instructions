# Backend API - Spring Boot + MyBatis プロジェクト

## 概要

このプロジェクトは、ドメイン駆動設計（DDD）とレイヤードアーキテクチャに基づいた、Spring BootとMyBatisを使用したバックエンドAPIのテンプレートです。

## 技術スタック

- **Java**: 21
- **Spring Boot**: 3.2.0
- **MyBatis**: 3.0.3
- **Database**: PostgreSQL（本番）/ H2（開発）
- **Build Tool**: Maven
- **API Documentation**: springdoc-openapi (Swagger UI)

## クイックスタート

### 前提条件

- Java 21以上がインストールされていること
- Mavenがインストールされていること（または`mvnw`を使用）

### アプリケーションの起動

```bash
# H2インメモリDBで起動（デフォルト）
mvn spring-boot:run

# または開発プロファイルで起動
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

### アクセス

起動後、以下のURLにアクセスできます：

- **API Base URL**: http://localhost:8080
- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **H2 Console**: http://localhost:8080/h2-console
  - JDBC URL: `jdbc:h2:mem:testdb`
  - Username: `sa`
  - Password: （空欄）

## データベース設定

### 開発環境（H2）

デフォルトでH2インメモリデータベースを使用します。アプリケーション再起動時にデータは消去されます。

### 本番環境（PostgreSQL）

PostgreSQLを使用する場合は、以下の設定を行います：

1. **PostgreSQLのセットアップ**:
```bash
# PostgreSQLのインストール（macOS）
brew install postgresql@15

# データベースとユーザーの作成
createdb mydb
createuser -s myuser
```

2. **application-prod.ymlの設定**:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/mydb
    username: myuser
    password: your_password
  flyway:
    enabled: true
```

3. **プロファイルを指定して起動**:
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=prod
```

## プロジェクト構造

詳細な構造については[STRUCTURE.md](STRUCTURE.md)を参照してください。

```
src/main/java/com/example/
├── Application.java          # エントリーポイント
├── controller/              # REST API (Presentation層)
├── service/                 # ビジネスロジック調停 (Application層)
├── domain/                  # ドメインモデル (Domain層)
│   ├── model/              # エンティティ・値オブジェクト
│   ├── repository/         # リポジトリインターフェース
│   └── service/            # ドメインサービス
├── infrastructure/         # 技術的実装 (Infrastructure層)
│   ├── mybatis/           # MyBatis実装
│   └── external/          # 外部API連携
├── dto/                    # リクエスト/レスポンスDTO
├── exception/              # 例外処理
└── config/                 # 設定クラス
```

## 開発フロー

1. **ドメイン層の設計**: エンティティ、値オブジェクト、リポジトリインターフェースを定義
2. **テストの作成**: ビジネスロジックをテストで検証
3. **インフラ層の実装**: リポジトリ実装、MyBatisマッパー
4. **アプリケーション層の実装**: ユースケースの調停ロジック
5. **プレゼンテーション層の実装**: REST API、DTO

## テスト実行

```bash
# 全テスト実行
mvn test

# 特定のテストクラスのみ
mvn test -Dtest=UserTest

# カバレッジレポート生成（設定が必要）
mvn verify
```

## マイグレーション

Flywayを使用してデータベースマイグレーションを管理します。

1. **マイグレーションファイルの作成**:
```
src/main/resources/db/migration/V001__create_users_table.sql
```

2. **Flywayの有効化**:
```yaml
# application.ymlで
spring:
  flyway:
    enabled: true
```

3. **マイグレーション実行**:
アプリケーション起動時に自動実行されます。

## ビルド

```bash
# JARファイルの作成
mvn clean package

# 実行
java -jar target/backend-api-0.0.1-SNAPSHOT.jar
```

## トラブルシューティング

### Java 21のエラー

```
エラー: リリース・バージョン21はサポートされていません
```

→ Java 21がインストールされているか確認:
```bash
java -version
mvn -version
```

### データベース接続エラー

```
FATAL: role "myuser" does not exist
```

→ デフォルトのH2データベースを使用するか、PostgreSQLの設定を確認してください。

## ドキュメント

- [プロジェクト構造の詳細](STRUCTURE.md)
- [アーキテクチャガイドライン](.github/instructions/general.instructions.md)

## ライセンス

このプロジェクトはテンプレートです。自由に使用してください。
