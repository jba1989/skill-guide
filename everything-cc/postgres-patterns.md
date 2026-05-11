# PostgreSQL 模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:postgres-patterns`

## 描述功能

PostgreSQL 資料庫最佳實踐的快速參考，涵蓋查詢優化、Schema 設計、索引策略、Row Level Security（RLS）和連線池設定。基於 Supabase 最佳實踐。

## 設計理念

- 索引策略依查詢模式選擇最適合的類型（B-tree、GIN、BRIN）
- 使用正確的資料型別（避免 `varchar(255)`，改用 `text`）
- 始終使用 `timestamptz` 而非 `timestamp`
- RLS 政策使用 `(SELECT auth.uid())` 包裝以優化效能
- 分頁使用游標分頁（Cursor Pagination），避免 OFFSET

## 使用情境

- 撰寫 SQL 查詢或資料庫遷移
- 設計資料庫 Schema
- 排查緩慢查詢
- 實作 Row Level Security
- 設定連線池

## 使用範例

### 索引速查表

| 查詢模式 | 索引類型 | 範例 |
|---------|---------|------|
| `WHERE col = value` | B-tree（預設）| `CREATE INDEX idx ON t (col)` |
| `WHERE a = x AND b > y` | 複合索引 | `CREATE INDEX idx ON t (a, b)` |
| `WHERE jsonb @> '{}'` | GIN | `CREATE INDEX idx ON t USING gin (col)` |
| 時間序列範圍 | BRIN | `CREATE INDEX idx ON t USING brin (col)` |

### 常見模式

```sql
-- 覆蓋索引（避免回表查詢）
CREATE INDEX idx ON users (email) INCLUDE (name, created_at);

-- 部分索引（只索引活躍資料）
CREATE INDEX idx ON users (email) WHERE deleted_at IS NULL;

-- 優化 RLS 政策（用 SELECT 包裝）
CREATE POLICY policy ON orders
  USING ((SELECT auth.uid()) = user_id);

-- UPSERT
INSERT INTO settings (user_id, key, value)
VALUES (123, 'theme', 'dark')
ON CONFLICT (user_id, key)
DO UPDATE SET value = EXCLUDED.value;

-- 游標分頁（O(1) 效能）
SELECT * FROM products WHERE id > $last_id ORDER BY id LIMIT 20;

-- 佇列處理（防止競爭條件）
UPDATE jobs SET status = 'processing'
WHERE id = (
  SELECT id FROM jobs WHERE status = 'pending'
  ORDER BY created_at LIMIT 1
  FOR UPDATE SKIP LOCKED
) RETURNING *;
```

### 效能診斷

```sql
-- 找出未索引的外鍵
SELECT conrelid::regclass, a.attname
FROM pg_constraint c
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = ANY(c.conkey)
WHERE c.contype = 'f'
  AND NOT EXISTS (
    SELECT 1 FROM pg_index i
    WHERE i.indrelid = c.conrelid AND a.attnum = ANY(i.indkey)
  );

-- 找出緩慢查詢
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE mean_exec_time > 100
ORDER BY mean_exec_time DESC;
```

### 資料型別建議

| 用途 | 正確型別 | 避免使用 |
|------|---------|---------|
| ID | `bigint` | `int`、隨機 UUID |
| 字串 | `text` | `varchar(255)` |
| 時間戳記 | `timestamptz` | `timestamp` |
| 金額 | `numeric(10,2)` | `float` |
| 布林旗標 | `boolean` | `varchar`、`int` |
