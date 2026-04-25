---
name: sql-code-review
description: '汎用SQLコードレビューアシスタント。セキュリティ（SQLインジェクション対策）、パフォーマンス、保守性、コード品質をMySQL/PostgreSQL/SQL Server/Oracleを対象に総合的にレビューする。'
---

# SQL コードレビュー

`${selection}`（選択がない場合はプロジェクト全体）のSQLコードをセキュリティ・パフォーマンス・保守性・DBベストプラクティスの観点で徹底的にレビューする。

## セキュリティ分析

### SQLインジェクション対策
```sql
-- ❌ 危険: SQLインジェクション脆弱性
query = "SELECT * FROM users WHERE id = " + userInput;

-- ✅ 安全: パラメータ化クエリ
-- PostgreSQL/MySQL
PREPARE stmt FROM 'SELECT * FROM users WHERE id = ?';
EXECUTE stmt USING @user_id;

-- SQL Server
EXEC sp_executesql N'SELECT * FROM users WHERE id = @id', N'@id INT', @id = @user_id;
```

### アクセス制御と権限
- **最小権限の原則**: 必要最低限の権限のみを付与する
- **ロールベースアクセス**: ユーザーへの直接権限付与ではなくDBロールを使用する
- **スキーマセキュリティ**: 適切なスキーマ所有権とアクセス制御
- **ストアドプロシージャのセキュリティ**: DEFINER vs INVOKER権限の確認

### データ保護
- **機密データの露出防止**: 機密カラムを含むテーブルへの`SELECT *`を避ける
- **監査ログ**: 機密操作が適切にログされているか確認する
- **データマスキング**: ViewやFunctionで機密データをマスクする

## パフォーマンス最適化

### クエリ構造の分析
```sql
-- ❌ 悪い例: 非効率なクエリパターン
SELECT DISTINCT u.* 
FROM users u, orders o
WHERE u.id = o.user_id 
AND YEAR(o.order_date) = 2024;

-- ✅ 良い例: 最適化された構造
SELECT u.id, u.name, u.email
FROM users u
INNER JOIN orders o ON u.id = o.user_id
WHERE o.order_date >= '2024-01-01' 
  AND o.order_date < '2025-01-01';
```

### インデックス戦略のレビュー
- **不足インデックス**: インデックスが必要なカラムを特定する
- **過剰インデックス**: 未使用または重複したインデックスを見つける
- **複合インデックス**: 複雑なクエリのための多カラムインデックス

### JOIN最適化
- **JOIN種別**: INNER / LEFT / EXISTSの適切な使用を確認する
- **デカルト積**: JOINの結合条件の欠落を特定・修正する
- **サブクエリ vs JOIN**: より効率的なアプローチを選択する

### 集計とウィンドウ関数
```sql
-- ❌ 悪い例: 非効率な集計（N+1相当）
SELECT user_id, 
       (SELECT COUNT(*) FROM orders o2 WHERE o2.user_id = o1.user_id) as order_count
FROM orders o1
GROUP BY user_id;

-- ✅ 良い例: 効率的な集計
SELECT user_id, COUNT(*) as order_count
FROM orders
GROUP BY user_id;
```

## コード品質と保守性

### SQLスタイル・フォーマット
```sql
-- ❌ 悪い例: 読みにくいフォーマット
select u.id,u.name,o.total from users u left join orders o on u.id=o.user_id where u.status='active';

-- ✅ 良い例: 読みやすいフォーマット
SELECT u.id,
       u.name,
       o.total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.status = 'active';
```

### 命名規則
- **一貫した命名**: テーブル・カラム・制約が一貫したパターンに従っている
- **予約語の回避**: DB予約語を識別子として使用しない
- **大文字小文字の一貫性**: スキーマ全体で統一した大文字小文字を使用する

### スキーマ設計レビュー
- **正規化**: 適切な正規化レベル（過剰・不足な正規化を避ける）
- **データ型**: ストレージとパフォーマンスに最適なデータ型の選択
- **制約**: PRIMARY KEY / FOREIGN KEY / CHECK / NOT NULLの適切な使用
- **デフォルト値**: カラムの適切なデフォルト値

## DB別ベストプラクティス

### PostgreSQL（プライマリ）
```sql
-- JSONB型の使用
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    data JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_events_data ON events USING gin(data);

-- 配列型の活用
CREATE TABLE tags (post_id INT, tag_names TEXT[]);
```

### MySQL
```sql
-- 適切なストレージエンジンの使用
CREATE TABLE sessions (
    id VARCHAR(128) PRIMARY KEY,
    data TEXT,
    expires TIMESTAMP
) ENGINE=InnoDB;
```

## よくあるアンチパターン

### N+1クエリ問題
```sql
-- ❌ 悪い例: アプリコードでN+1クエリが発生
for user in users:
    orders = query("SELECT * FROM orders WHERE user_id = ?", user.id)

-- ✅ 良い例: 単一の最適化されたクエリ
SELECT u.*, o.*
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

### WHERE句での関数使用（インデックス無効化）
```sql
-- ❌ 悪い例: 関数でインデックスが使われない
SELECT * FROM orders WHERE YEAR(order_date) = 2024;

-- ✅ 良い例: 範囲条件でインデックスが使われる
SELECT * FROM orders 
WHERE order_date >= '2024-01-01' 
  AND order_date < '2025-01-01';
```

### 不必要なDISTINCT
```sql
-- ❌ 悪い例: JOINの問題をDISTINCTで隠蔽している
SELECT DISTINCT u.name 
FROM users u, orders o 
WHERE u.id = o.user_id;

-- ✅ 良い例: 適切なJOINでDISTINCT不要
SELECT u.name
FROM users u
INNER JOIN orders o ON u.id = o.user_id
GROUP BY u.name;
```

## レビューチェックリスト

### セキュリティ
- [ ] すべてのユーザー入力がパラメータ化されている
- [ ] 文字列結合による動的SQLが存在しない
- [ ] 適切なアクセス制御と権限が設定されている
- [ ] SQLインジェクション攻撃のベクターが排除されている

### パフォーマンス
- [ ] 頻繁にクエリされるカラムにインデックスがある
- [ ] 不要な`SELECT *`がない
- [ ] JOINが最適化され適切な種別を使用している
- [ ] WHERE句が選択的でインデックスを使用している

### コード品質
- [ ] 命名規則が一貫している
- [ ] 適切なフォーマットとインデントが守られている
- [ ] 適切なデータ型が使用されている

### スキーマ設計
- [ ] テーブルが適切に正規化されている
- [ ] 制約がデータ整合性を保証している
- [ ] インデックスがクエリパターンをサポートしている

## レビュー出力形式

```
## [優先度] [カテゴリ]: [簡潔な説明]

**場所**: [テーブル/ビュー/プロシージャ名と行番号]
**問題**: [問題の詳細説明]
**セキュリティリスク**: [該当する場合—インジェクションリスク、データ露出等]
**パフォーマンスへの影響**: [クエリコスト、実行時間への影響]
**推奨事項**: [コード例を含む具体的な修正方法]

**修正前**: [問題のあるSQL]
**修正後**: [改善されたSQL]
**期待される改善**: [パフォーマンス向上、セキュリティ上のメリット]
```

### 総合評価
- **セキュリティスコア**: [1〜10] — SQLインジェクション対策、アクセス制御
- **パフォーマンススコア**: [1〜10] — クエリ効率、インデックス活用
- **保守性スコア**: [1〜10] — コード品質、ドキュメント
- **スキーマ品質スコア**: [1〜10] — 設計パターン、正規化
