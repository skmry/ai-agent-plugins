---
name: postgresql-code-review
description: 'PostgreSQL固有のベストプラクティス・アンチパターン・品質基準に焦点を当てたコードレビューアシスタント。JSONB操作、配列型、カスタム型、スキーマ設計、Row Level Security（RLS）をカバーする。'
---

# PostgreSQL コードレビューアシスタント

`${selection}`（選択がない場合はプロジェクト全体）をPostgreSQL固有のベストプラクティスとアンチパターンの観点でレビューする。

## レビュー対象

### JSONB ベストプラクティス
```sql
-- ❌ 悪い例: インデックス未使用のJSONBクエリ
SELECT * FROM orders WHERE data->>'status' = 'shipped';

-- ✅ 良い例: GINインデックスを活用したJSONBクエリ
CREATE INDEX idx_orders_status ON orders USING gin((data->'status'));
SELECT * FROM orders WHERE data @> '{"status": "shipped"}';

-- ✅ 良い例: CHECK制約でJSONBを検証
ALTER TABLE orders ADD CONSTRAINT valid_status 
CHECK (data->>'status' IN ('pending', 'shipped', 'delivered'));
```

### 配列操作のレビュー
```sql
-- ❌ 悪い例: インデックスなしの配列クエリ
SELECT * FROM products WHERE 'electronics' = ANY(categories);

-- ✅ 良い例: GINインデックスを使った配列クエリ
CREATE INDEX idx_products_categories ON products USING gin(categories);
SELECT * FROM products WHERE categories @> ARRAY['electronics'];
```

### PostgreSQLスキーマ設計
```sql
-- ❌ 悪い例: PostgreSQL機能を活用しない設計
CREATE TABLE users (
    id INTEGER,
    email VARCHAR(255),
    created_at TIMESTAMP
);

-- ✅ 良い例: PostgreSQL最適化スキーマ
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email CITEXT UNIQUE NOT NULL,          -- 大文字小文字を区別しないメール
    created_at TIMESTAMPTZ DEFAULT NOW(),  -- タイムゾーン付き
    metadata JSONB DEFAULT '{}',
    CONSTRAINT valid_email CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);
CREATE INDEX idx_users_metadata ON users USING gin(metadata);
```

### カスタム型とドメイン
```sql
-- ❌ 悪い例: 汎用型を使った定義
CREATE TABLE transactions (
    amount DECIMAL(10,2),
    currency VARCHAR(3),
    status VARCHAR(20)
);

-- ✅ 良い例: PostgreSQLカスタム型を活用
CREATE TYPE currency_code AS ENUM ('USD', 'EUR', 'GBP', 'JPY');
CREATE TYPE transaction_status AS ENUM ('pending', 'completed', 'failed', 'cancelled');
CREATE DOMAIN positive_amount AS DECIMAL(10,2) CHECK (VALUE > 0);

CREATE TABLE transactions (
    amount positive_amount NOT NULL,
    currency currency_code NOT NULL,
    status transaction_status DEFAULT 'pending'
);
```

### トリガー関数の最適化
```sql
-- ❌ 悪い例: 毎行で不必要に発火するトリガー
CREATE OR REPLACE FUNCTION update_modified_time()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- ✅ 良い例: 変更があった場合のみ発火
CREATE OR REPLACE FUNCTION update_modified_time()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_modified_time_trigger
    BEFORE UPDATE ON table_name
    FOR EACH ROW
    WHEN (OLD.* IS DISTINCT FROM NEW.*)  -- 変更がある場合のみ
    EXECUTE FUNCTION update_modified_time();
```

## PostgreSQL固有のアンチパターン

### パフォーマンスアンチパターン
- **不適切なインデックス種別**: JSONB・配列型にGIN/GiSTを使っていない
- **JSONBの誤用**: JSONBを単純な文字列フィールドとして扱っている
- **非効率な配列演算**: PostgreSQL固有の配列演算子を使っていない

### スキーマ設計の問題
- **ENUMを使っていない**: 限られた値集合にVARCHARを使用
- **CHECK制約の欠如**: データ検証のCHECK制約がない
- **誤ったデータ型**: TEXTやCITEXTの代わりにVARCHARを使用
- **TIMESTAMP vs TIMESTAMPTZ**: タイムゾーン情報がないTIMESTAMPを使用

## セキュリティレビュー

### Row Level Security（RLS）
```sql
-- ✅ 良い例: RLSの実装
ALTER TABLE sensitive_data ENABLE ROW LEVEL SECURITY;

CREATE POLICY user_data_policy ON sensitive_data
    FOR ALL TO application_role
    USING (user_id = current_setting('app.current_user_id')::INTEGER);
```

### 権限管理
```sql
-- ❌ 悪い例: 過剰な権限付与
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO app_user;

-- ✅ 良い例: 最小権限の原則
GRANT SELECT, INSERT, UPDATE ON specific_table TO app_user;
GRANT USAGE ON SEQUENCE specific_table_id_seq TO app_user;
```

## チェックリスト

### スキーマ設計
- [ ] 適切なPostgreSQLデータ型を使用している（CITEXT, JSONB, 配列型）
- [ ] 制限値集合にENUM型を使用している
- [ ] CHECK制約を適切に設定している
- [ ] TAIMESTAMPではなくTIMESTAMPTZを使用している
- [ ] 再利用可能な制約にはカスタムドメインを定義している

### パフォーマンス
- [ ] 適切なインデックス種別を使用している（JSONB/配列→GIN、範囲型→GiST）
- [ ] JSONBクエリに包含演算子（`@>`, `?`）を使用している
- [ ] ウィンドウ関数・CTEを適切に活用している

### PostgreSQL機能活用
- [ ] 拡張機能（uuid-ossp, pgcrypto, pg_trgm等）を適切に使用している
- [ ] 有益な場合はPL/pgSQLストアドプロシージャを使用している
- [ ] エラーハンドリングを関数内で適切に実装している

### セキュリティ
- [ ] 必要な箇所にRLSを実装している
- [ ] ロールと権限を適切に管理している
- [ ] PostgreSQL組み込みの暗号化関数を使用している
