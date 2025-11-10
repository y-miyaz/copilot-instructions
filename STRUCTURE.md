# プロジェクト構成ガイド

## ディレクトリ構造の説明

### src/main/java/com/example/

#### Application.java
Spring Bootアプリケーションのエントリーポイント。`@SpringBootApplication`アノテーションでアプリケーションを起動します。

#### config/
アプリケーション全体の設定クラスを配置します。

**配置するクラス例**:
- `CorsConfig.java`: CORS設定
- `JacksonConfig.java`: JSON シリアライゼーション設定
- `OpenApiConfig.java`: OpenAPI/Swagger設定
- `MyBatisConfig.java`: MyBatis設定（`@MapperScan`等）

#### controller/
**Presentation層**のRESTコントローラを配置します。

**責務**:
- HTTPリクエスト/レスポンスの変換
- DTOへの変換とバリデーション
- HTTPステータスコードの決定

**禁止事項**:
- ビジネスロジックの記述
- ドメインオブジェクトの直接返却
- Infrastructure層への直接アクセス

#### dto/
リクエスト/レスポンスDTOを配置します。

**命名規則**:
- リクエストDTO: `XxxRequest.java`
- レスポンスDTO: `XxxResponse.java`

#### service/
**Application層**のアプリケーションサービスを配置します。

**責務**:
- ユースケースの調停・進行管理
- トランザクション境界の制御（`@Transactional`）
- ドメインサービスの呼び出し

**パッケージ構成**:
```
service/
├── user/
│   ├── UserApplicationService.java
│   ├── UserGetCommand.java
│   └── UserGetResult.java
└── circle/
    ├── CircleApplicationService.java
    └── CircleData.java
```

#### domain/
**Domain層**を構成します。最も重要な層であり、すべてのビジネスロジックをここに集約します。

##### domain/model/
エンティティと値オブジェクトを配置します。

**パッケージ構成**:
```
model/
├── user/
│   ├── User.java              # エンティティ（集約ルート）
│   ├── UserId.java            # 値オブジェクト
│   └── UserName.java          # 値オブジェクト
├── circle/
│   ├── Circle.java
│   ├── CircleId.java
│   └── CircleName.java
└── shared/
    └── ISpecification.java    # 共通インターフェース
```

**設計原則**:
- メソッドはパッケージプライベート（修飾子なし）
- 技術的依存を持たない（純粋なJavaコード）

##### domain/repository/
リポジトリ・ファクトリのインターフェースを配置します。

**命名規則**:
- リポジトリIF: `IUserRepository.java`
- ファクトリIF: `IUserFactory.java`

##### domain/service/
ドメインサービスを配置します。

**配置基準**:
- エンティティや値オブジェクトに帰属しないビジネスロジック
- 複数のエンティティにまたがる操作

#### infrastructure/
**Infrastructure層**を構成します。技術的な実装の詳細を提供します。

##### infrastructure/mybatis/mapper/
MyBatis Mapperインターフェースを配置します。

**例**:
```java
@Mapper
public interface UserMapper {
    User selectById(String id);
    void insert(User user);
    void update(User user);
    void delete(String id);
}
```

##### infrastructure/mybatis/repository/
ドメインリポジトリの実装クラスを配置します。

**命名規則**: `MyBatis{Domain}Repository.java`

**例**:
```java
@Repository
public class MyBatisUserRepository implements IUserRepository {
    // ...
}
```

##### infrastructure/mybatis/typehandler/
MyBatisのTypeHandlerを配置します。値オブジェクトとDBの型変換に使用します。

**例**: `UserIdTypeHandler.java`

##### infrastructure/external/
外部APIクライアントや外部サービスとの連携クラスを配置します。

**例**:
- `EmailClient.java`
- `S3Client.java`

#### exception/
共通例外クラスと例外ハンドラを配置します。

**配置するクラス例**:
- `GlobalExceptionHandler.java`: `@ControllerAdvice`でグローバル例外処理
- `BusinessException.java`: ビジネス例外の基底クラス
- `NotFoundException.java`: リソース未検出例外
- `DuplicateException.java`: 重複例外

#### util/
共通ユーティリティクラスを配置します。

**注意**: ビジネスロジックは含めず、技術的な共通機能のみを配置します。

### src/main/resources/

#### application.yml系
環境別の設定ファイル:
- `application.yml`: 基本設定
- `application-dev.yml`: 開発環境
- `application-stg.yml`: ステージング環境
- `application-prod.yml`: 本番環境

#### mybatis/mapper/
MyBatis XMLマッパーを配置します。

**命名規則**: `{Domain}Mapper.xml`

**ID命名規則**:
- `SelectUserById`
- `InsertUser`
- `UpdateUser`
- `DeleteUser`

#### db/migration/
Flywayマイグレーションスクリプトを配置します。

**命名規則**: `Vxxx__description.sql`

**例**:
- `V001__create_users_table.sql`
- `V002__create_circles_table.sql`
- `V003__add_index_to_users.sql`

### src/test/java/com/example/

テストは各層ごとに適切な戦略で実装します。

#### test/controller/
コントローラのテスト（`@WebMvcTest` + MockMvc）

#### test/service/
アプリケーションサービスのテスト（リポジトリ等をモック化）

#### test/domain/
ドメイン層のテスト（純粋な単体テスト、モック不要）

#### test/infrastructure/
インフラストラクチャ層のテスト（Testcontainersで実DB使用）

## 開発フロー

1. **ドメイン層の設計**: エンティティ、値オブジェクト、リポジトリIFを定義
2. **ドメインテストの作成**: ビジネスロジックをテストで検証
3. **インフラ層の実装**: リポジトリ実装、MyBatisマッパー、マイグレーション
4. **アプリケーション層の実装**: ユースケースの調停ロジック
5. **プレゼンテーション層の実装**: REST API、DTO、バリデーション
6. **統合テストの実施**: API全体の動作確認

## 依存関係の原則

```
Presentation → Application → Domain ← Infrastructure
```

- Presentation層はApplication層のみに依存
- Application層はDomain層のみに依存
- Infrastructure層はDomain層のインターフェースを実装
- Domain層は他の層に依存しない（純粋性を保つ）
