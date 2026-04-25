---
name: postgresql-optimization
description: 'PostgreSQL固有の高度なデータ型・クエリ最適化・パフォーマンスチューニングのアシスタント。JSONB、配列型、ウィンドウ関数、全文検索、拡張機能をカバーする。'
---

# PostgreSQL 最適化アシスタント

`${selection}`（選択がない場合はプロジェクト全体）に対してPostgreSQL固有の最適化・高度な機能活用のガイダンスを提供する。

## PostgreSQL固有機能

### JSONB操作
```sql
-- JSONB + GINインデックス
CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    data JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_events_data_gin ON events USING gin(data);

-- 包含演算子とパスクエリ
SELECT * FROM events 
WHERE data @> '{"type": "login"}'
  AND data #>> '{user,role}' = 'admin';

-- JSONB集計
SELECT jsonb_agg(data) FROM events WHERE data ? 'user_id';
```

### 配列操作
```sql
CREATE TABLE posts (
    id SERIAL PRIMARY KEY,
    tags TEXT[],
    categories INTEGER[]
);

-- 配列クエリ
SELECT * FROM posts WHERE 'postgresql' = ANY(tags);
SELECT * FROM posts WHERE tags && ARRAY['database', 'sql'];  -- 重複あり
SELECT * FROM posts WHERE array_length(tags, 1) > 3;

-- 配列集計
SELECT array_agg(DISTINCT category) FROM posts, unnest(categories) as category;
```

### ウィンドウ関数・分析
```sql
SELECT 
    product_id,
    sale_date,
    amount,
    -- ランニング合計
    SUM(amount) OVER (PARTITION BY product_id ORDER BY sale_date) as running_total,
    -- 移動平均（直近3件）
    AVG(amount) OVER (PARTITION BY product_id ORDER BY sale_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) as moving_avg,
    -- ランキング
    DENSE_RANK() OVER (PARTITION BY EXTRACT(month FROM sale_date) ORDER BY amount DESC) as monthly_rank,
    -- 前後の値との比較
    LAG(amount, 1) OVER (PARTITION BY product_id ORDER BY sale_date) as prev_amount
FROM sales;
```

### 全文検索
```sql
CREATE TABLE documents (
    id SERIAL PRIMARY KEY,
    title TEXT,
    content TEXT,
    search_vector tsvector
);

-- 検索ベクター更新
UPDATE documents 
SET search_vector = to_tsvector('japanese', title || ' ' || content);

-- GINインデックス
CREATE INDEX idx_documents_search ON documents USING gin(search_vector);

-- 検索クエリ + ランキング
SELECT *, ts_rank(search_vector, plainto_tsquery('japanese', 'PostgreSQL データベース')) as rank
FROM documents 
WHERE search_vector @@ plainto_tsquery('japanese', 'PostgreSQL データベース')
ORDER BY rank DESC;
```

## クエリパフォーマンスチューニング

### クエリ分析
```sql
-- 詳細なクエリ分析
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) 
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE u.created_at > '2024-01-01'::date
GROUP BY u.id, u.name;

-- 低速クエリの特定
SELECT query, calls, total_time, mean_time, rows,
       100.0 * shared_blks_hit / nullif(shared_blks_hit + shared_blks_read, 0) AS hit_percent
FROM pg_stat_statements 
ORDER BY total_time DESC 
LIMIT 10;
```

### インデックス戦略
```sql
-- 複合インデックス（多カラム検索）
CREATE INDEX idx_orders_user_date ON orders(user_id, order_date);

-- 部分インデックス（フィルタ条件付きクエリ）
CREATE INDEX idx_active_users ON users(created_at) WHERE status = 'active';

-- 式インデックス（計算値）
CREATE INDEX idx_users_lower_email ON users(lower(email));

-- カバリングインデックス（テーブルルックアップ回避）
CREATE INDEX idx_orders_covering ON orders(user_id, status) INCLUDE (total, created_at);
```

### ページネーション最適化
```sql
-- ❌ 悪い例: 大規模データセットでのOFFSET
SELECT * FROM products ORDER BY id OFFSET 10000 LIMIT 20;

-- ✅ 良い例: カーソルベースのページネーション
SELECT * FROM products 
WHERE id > $last_id 
ORDER BY id 
LIMIT 20;
```

## 高度なデータ型

### カスタム型とドメイン
```sql
CREATE TYPE address_type AS (
    street TEXT,
    city TEXT,
    postal_code TEXT,
    country TEXT
);

CREATE TYPE order_status AS ENUM ('pending', 'processing', 'shipped', 'delivered', 'cancelled');

CREATE DOMAIN email_address AS TEXT 
CHECK (VALUE ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$');
```

### 範囲型
```sql
CREATE TABLE reservations (
    id SERIAL PRIMARY KEY,
    room_id INTEGER,
    reservation_period tstzrange,
    price_range numrange
);

-- 重複期間クエリ
SELECT * FROM reservations 
WHERE reservation_period && tstzrange('2024-07-20', '2024-07-25');

-- EXCLUDE制約で重複予約を防止
ALTER TABLE reservations 
ADD CONSTRAINT no_overlap 
EXCLUDE USING gist (room_id WITH =, reservation_period WITH &&);
```

## 拡張機能と監視

### よく使う拡張機能
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";   -- UUID生成
CREATE EXTENSION IF NOT EXISTS "pgcrypto";    -- 暗号化関数
CREATE EXTENSION IF NOT EXISTS "unaccent";    -- アクセント除去
CREATE EXTENSION IF NOT EXISTS "pg_trgm";     -- トライグラムマッチング
CREATE EXTENSION IF NOT EXISTS "btree_gin";   -- btree型へのGINインデックス
```

### 監視
```sql
-- テーブル・インデックスサイズ
SELECT schemaname, tablename,
       pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables 
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- 未使用インデックスの特定
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes 
WHERE idx_scan = 0;

-- 接続状況の確認
SELECT count(*) as connections, state 
FROM pg_stat_activity 
GROUP BY state;
```

## 最適化チェックリスト

### クエリ分析
- [ ] EXPLAIN ANALYZEで高コストクエリを分析した
- [ ] 大テーブルでのシーケンシャルスキャンを確認した
- [ ] WHERE句の選択性を確認した
- [ ] OFFSETによるページネーションをカーソルベースに変更した

### インデックス戦略
- [ ] 頻繁にクエリされる列にインデックスを作成した
- [ ] 多カラム検索に複合インデックスを使用した
- [ ] フィルタ条件付きクエリに部分インデックスを検討した
- [ ] 未使用・重複インデックスを削除した

### パフォーマンス監視
- [ ] pg_stat_statementsでクエリパフォーマンスを監視している
- [ ] 定期的なVACUUM・ANALYZEを設定している
- [ ] 接続プーリング（pgbouncer等）を高並列アプリに適用している
