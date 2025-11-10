# Copilot Instructions — Java Coding Rules (based on Google Java Style)

> 目的: 迷わず一貫性のあるコードを生成するために、Copilot が参照する最小十分なルールを示す。
> 対象: Java 17+, Spring Boot, MyBatis を含む一般的な業務アプリ。
> 原典: Google Java Style Guide（冗長箇所は簡略化、欠落は可能な限り補完）。

## 1. 基本フォーマット

* 文字コード: UTF-8（BOMなし）。
* 改行: LF。
* 1インデント = 2スペース。タブ禁止。
* 行の最大長: 100列（超える場合は適切に改行）。
* 末尾スペース禁止。最終行は改行で終える。
* カンマ・セミコロンの後ろは1スペース。二項演算子の前後に1スペース。
* 括弧と制御構文: `if (condition) { ... }`（K&R/1TBS。開き波括弧は同じ行）。

```java
if (isOk) {
  doWork();
} else {
  handleError();
}
```

## 2. ファイル構成

* 順序: ライセンスヘッダ → `package` → `import` → 型定義。
* 1ファイル1トップレベル公開クラス。内部クラスは最小限。
* `package` は小文字ドット区切り。例: `com.example.order.api`
* `import` は完全修飾で記述。ワイルドカード禁止。未使用import禁止。

## 3. 命名規則

* クラス/インターフェース/Enum: `UpperCamelCase`。名詞中心。
* メソッド/フィールド/変数: `lowerCamelCase`。
* 定数（true定数のみ）: `UPPER_SNAKE_CASE`（`static final` かつ不変）。
* パッケージ: 全小文字、短く簡潔に。
* 型引数: 単一大文字（`T`, `E`, `K`, `V`, `R` など）。
* テストメソッドは「対象_条件_期待」を `lowerCamelCase` で短く。例: `createOrder_whenStockEnough_returnsCreated()`
* SpringのBean名はクラスからの `lowerCamelCase` を基本に自動命名（明示時も踏襲）。

## 4. コメントとドキュメンテーション

* 公開API・公開クラス/メソッドにはJavadocを付与。
* 明確な意図・契約・前提・副作用・例外を記載。実装詳細の重複は避ける。
* コメントはコードの「なぜ」を補う。自明な「何を」は書かない。
* TODOは `// TODO(username): 説明` 形式で期限/目的を明確化。放置禁止。

```java
/**
 * Calculates total price with tax.
 * @param items non-null, size >= 0
 * @return non-negative total
 * @throws IllegalArgumentException if items contain negative price
 */
```

## 5. 余白と改行

* メンバー間は1空行で区切る（関連が強いフィールドはまとまりで連続可）。
* メソッド内の論理ブロックは空行で区切る。
* 流し込み改行（wrap）は「演算子前」「カンマ後」「ドット前」で可読重視。

## 6. アノテーション

* 単行で付与可能なものは宣言前の行にまとめる。
* 標準: `@Override`, `@Deprecated`, `@FunctionalInterface` は適切に使用。
* Spring: `@Service`, `@Component`, `@Repository`, `@Configuration`, `@Bean` を正確に。
* Null性アノテーション（`@Nullable`, `@NonNull` 等）は使用する場合は一貫して採用。

```java
@Override
public String toString() { ... }
```

## 7. 修飾子の順序

* 標準順: `public` → `protected` → `private` → `abstract` → `static` → `final` → `transient` → `volatile` → `synchronized` → `native` → `strictfp`
* クラスメンバーの順序（推奨）:

  1. 定数
  2. フィールド
  3. コンストラクタ
  4. パブリックメソッド
  5. プロテクテッド/パッケージ/プライベート
  6. ヘルパー（private）

## 8. 例外設計

* 例外は例外的事象に限定。通常制御に使わない。
* チェック例外は「呼び出し側で回復可能」な場合に限定。
* 例外メッセージは具体的・診断可能に（値/状態を含める）。
* 例外の丸呑み禁止。最低限ログ＆文脈付加。
* Guard節で早期リターンを用い、ネストを浅く保つ。

```java
if (amount < 0) {
  throw new IllegalArgumentException("amount must be >= 0: " + amount);
}
```

## 9. Null/Optional

* 可能な限り引数で `null` を受け取らない。受ける場合はJavadocに明記。
* 戻り値に `null` を返さない。代わりに `Optional<T>`。
* コレクションを返す場合は空コレクションを返す。
* `Objects.requireNonNull()` を適切に使用。

## 10. コレクション/ジェネリクス

* 右辺はダイヤモンド演算子。例: `new ArrayList<>()`
* コレクション型はインターフェースで宣言（`List`, `Map`）。
* 初期容量は見積もり可能なら指定して再アロケーションを抑制。
* 可変/不変を明確化（`List.copyOf`, `Collections.unmodifiableList`）。

## 11. イミュータビリティ

* DTO/値オブジェクトは不変を優先（`final` フィールド、コンストラクタ完全初期化）。
* 可変が必要な場合はミューテータを最小化し、不変ビューを公開。
* 公開フィールド禁止。アクセサを介す。

## 12. 等価性と順序付け

* 値オブジェクトは `equals` / `hashCode` / `toString` を実装（IDE生成可）。
* コレクションのキー/要素に使う型は一貫した等価性を保証。
* `compareTo` 実装時は `Comparator` 利用・ヌル/逆順の明示。

## 13. 文字列

* 連結は `StringBuilder`（ループ内）か `String.format`。テンプレは `MessageFormat` も可。
* 文字列リテラル内の改行は `"""`（テキストブロック、Java 15+）を適切に使用。
* 外部化可能テキストはメッセージリソースに分離（i18n）。

## 14. ロギング

* 標準：SLF4J API（Spring Boot既定）を利用。
* レベル指針：`ERROR`（復旧に人手が要る）、`WARN`（異常兆候）、`INFO`（重要事実）、`DEBUG`（開発/詳細）。
* 文字列連結せずプレースホルダを使用。PII・秘密情報を出さない。

```java
log.info("Order created: id={}, user={}", orderId, userId);
```

```java
@GetMapping("/orders/{id}")
public ResponseEntity<OrderView> get(@PathVariable String id) { ... }
```

## 15. 並行処理

* 共有可変状態を避ける。`final` 不変/スレッド安全コレクションを優先。
* `Executor`, `CompletableFuture` を適切に使用。直接の `Thread` 生成は避ける。
* 同期は最小限・スコープ限定。デッドロックの回避順序を設計で明確化。

## 16. ループ・制御構造

* 早期リターン推奨。深いネスト禁止。
* 三項演算子は短くシンプルな場合のみ。入れ子三項は禁止。
* `switch` は列挙 or シールドインターフェースで分岐。defaultは原則必須。

## 17. メソッド設計

* 1メソッドは1責務、行数は概ね ~50行以内を目安。
* 引数は3個以内を目安。増える場合はパラメータオブジェクト化。
* 可視性は最小（`private` 優先）。過度な `public` 提供は禁止。
* オーバーロードは引数の意味を明確に（曖昧な同型は避ける）。

## 18. クラス設計

* 「高凝集・低結合」。ユーティリティは `final` + private コンストラクタ。
* 継承よりコンポジションを優先。
* データクラスは `record`（Java 16+）の活用を検討。
* equals可能な型は不変を基本とする。

## 19. API設計の原則

* 破壊的変更を避ける。バージョニング方針を持つ（URI/ヘッダ/パッケージ）。
* 例外/戻り値/検証の契約をJavadocに明記。
* 内部APIは `internal` パッケージに隔離。公開最小化。

## 20. セキュリティ

* 入力検証（サイズ・形式・許容値）。ホワイトリスト方式を優先。
* 出力エスケープ（HTML/SQL/ログ）。
* 機密情報はクラウドサービスを利用できる場合は各クラウドのマネージド・シークレット管理サービスに保管する。それができない場合はSpringの暗号化機能で暗号化/復号化して扱う。コードへの直書き、Git へのコミット、コンテナイメージへの埋め込み、ログ出力は全面禁止。
* CSRF/CORS/認可はSpring Security設定で集中管理。

## 21. テスト

* フレームワーク: JUnit 5, AssertJ, Mockito。
* テスト命名: 振る舞いベース。Given/When/Thenコメント可。
* 単体テストは副作用隔離。DBはTestcontainers or H2（互換注意）。
* テストデータはBuilder/Fixtureを用いて重複排除。
* スプリングテスト：`@SpringBootTest` は重い。可能な限りスライステスト（`@WebMvcTest`, `@DataJdbcTest`, `@MybatisTest`）を使う。
* テストもプロダクションと同じフォーマット規約に従う。

```java
@Test
void createOrder_whenStockEnough_returnsCreated() {
  // Given
  // When
  // Then
}
```

## 22. 生成コード/自動整形

* 生成物（OpenAPI/QueryDSL等）は別モジュールまたはパッケージに隔離。
* フォーマッタ適用をCIで強制（PRで差分不整合を弾く）。

## 23. マジックナンバー/定数

* 意味を持つ値は定数化。単位は名前に含める（例: `TIMEOUT_MILLIS`）。
* ローカル限定ならローカル定数で閉じる。

## 24. 互換性/警告

* `@SuppressWarnings` はピンポイント指定・理由コメント必須。
* Deprecated API 使用は避け、代替を明示。
