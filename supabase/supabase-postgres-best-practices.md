# supabase-postgres-best-practices（Supabase Postgres 最佳實踐）

> **Plugin：** Supabase
> **呼叫方式：** `/supabase:supabase-postgres-best-practices` 或 `/supabase-postgres-best-practices`

## 描述功能

提供 Supabase 維護的 Postgres 效能優化完整指南，涵蓋 8 大類別的規則，依照影響程度排序，協助開發者撰寫高效能 SQL 查詢、設計合理的資料庫綱要（Schema）、管理連線池，以及確保安全的資料存取控制。

每條規則都附有詳細說明、錯誤與正確的 SQL 範例，以及 EXPLAIN 分析輸出，可作為自動化查詢優化與程式碼生成的參考依據。

## 設計理念

以「影響程度優先」為原則分層組織規則：從對效能影響最大的查詢效能與連線管理開始，逐步延伸到安全性、綱要設計、並發控制、資料存取模式、監控診斷，最後到進階功能。每個層級都有對應的規則前綴，方便定位特定規則檔案。

## 使用情境

- 撰寫或審查 SQL 查詢，想確保符合效能最佳實踐
- 設計資料庫綱要（Schema）與索引策略
- 排查 Postgres 查詢效能問題
- 設定連線池（Connection Pooling）或水平擴展規劃
- 實作或審查 Row-Level Security（RLS）政策
- 使用 Supabase 特有功能（pg_vector、pg_cron 等）前進行查詢優化

## 使用範例

### 8 大規則類別概覽

| 優先級 | 類別 | 影響程度 | 規則前綴 |
|--------|------|----------|----------|
| 1 | 查詢效能 | 關鍵 | `query-` |
| 2 | 連線管理 | 關鍵 | `conn-` |
| 3 | 安全性與 RLS | 關鍵 | `security-` |
| 4 | 綱要設計 | 高 | `schema-` |
| 5 | 並發與鎖定 | 中高 | `lock-` |
| 6 | 資料存取模式 | 中 | `data-` |
| 7 | 監控與診斷 | 低中 | `monitor-` |
| 8 | 進階功能 | 低 | `advanced-` |

### 查看特定規則（範例）

```bash
# 查閱缺少索引的規則
cat references/query-missing-indexes.md

# 查閱部分索引（Partial Index）的規則
cat references/query-partial-indexes.md

# 查看所有規則章節總覽
cat references/_sections.md
```

### 常見查詢效能問題

**缺少索引（query-missing-indexes）**

```sql
-- 錯誤：全資料表掃描
SELECT * FROM orders WHERE user_id = 123;

-- 正確：建立索引後查詢
CREATE INDEX idx_orders_user_id ON orders(user_id);
SELECT * FROM orders WHERE user_id = 123;

-- 驗證查詢計畫是否使用索引
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 123;
-- 應該看到 Index Scan 而非 Seq Scan
```

**部分索引（query-partial-indexes）**

```sql
-- 場景：只有少數訂單是「待處理」狀態，查詢這些訂單
-- 錯誤：對全表建立普通索引
CREATE INDEX idx_orders_status ON orders(status);

-- 正確：使用部分索引，只索引待處理的訂單
CREATE INDEX idx_orders_pending ON orders(created_at)
WHERE status = 'pending';

-- 部分索引更小、更快，且只在條件匹配時使用
```

### 連線管理最佳實踐

```
Supabase 連線池設定建議：

1. 使用 Supavisor（Supabase 的連線池器）
   - Session mode：適合需要完整 PostgreSQL 功能的連線
   - Transaction mode：適合無狀態的 API 服務（效率最高）

2. 設定連線數量上限：
   - 根據資料庫規格調整 max_connections
   - 預留 superuser_reserved_connections 的空間

3. 避免在 Edge Functions 中直接使用 pg 連線
   → 改用 Supabase 客戶端（透過 Supavisor 路由）
```

### RLS 安全性規則

```sql
-- 啟用 RLS（所有對外公開的資料表都必須啟用）
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- 建立符合實際存取模型的政策（避免套用相同的 auth.uid() 模板）

-- 使用者只能看自己的訂單
CREATE POLICY "users_see_own_orders"
  ON orders FOR SELECT
  USING (user_id = auth.uid());

-- 管理員可以看所有訂單（透過 app_metadata，非 user_metadata）
CREATE POLICY "admins_see_all_orders"
  ON orders FOR SELECT
  USING ((auth.jwt() -> 'app_metadata' ->> 'role') = 'admin');

-- 注意：UPDATE 政策需要同時有 SELECT 政策才能生效
-- 沒有 SELECT 政策時，UPDATE 會靜默失敗（0 rows affected）
```

### 參考資源

- Postgres 官方文件：https://www.postgresql.org/docs/current/
- Supabase 文件：https://supabase.com/docs
- PostgreSQL 效能優化 Wiki：https://wiki.postgresql.org/wiki/Performance_Optimization
- Supabase RLS 指南：https://supabase.com/docs/guides/auth/row-level-security
