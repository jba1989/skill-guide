# ClickHouse IO

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:clickhouse-io`

## 描述功能

提供 ClickHouse 資料庫的設計模式、查詢最佳化、分析（analytics）和資料工程最佳實踐，專注於高效能分析工作負載。涵蓋 MergeTree 引擎選擇、分區策略、物化視圖（materialized views）、批次插入、ETL 管線，以及常用分析查詢（時間序列、留存率、漏斗、同期群）。

## 設計理念

ClickHouse 是列式儲存的 OLAP 資料庫，設計原則與 OLTP（如 PostgreSQL）截然不同：
- **查詢模式決定設計**：先確定查詢模式，再設計表格結構
- **批次插入**：單個插入效能差，應批次操作（最少 1000 筆）
- **物化視圖做即時聚合**：用 AggregatingMergeTree + 物化視圖預計算彙總
- **分區鍵以時間為主**：按月分區（`toYYYYMM(date)`）是最常見的策略
- **排序鍵（ORDER BY）影響壓縮率**：最常過濾的欄位放前面

## 使用情境

- 設計 ClickHouse 表格 schema（MergeTree 引擎選擇）
- 撰寫分析查詢（聚合、視窗函式、JOIN）
- 最佳化查詢效能（分區剪枝、投影、物化視圖）
- 大量資料攝取（批次插入、Kafka 整合）
- 從 PostgreSQL/MySQL 遷移到 ClickHouse 做分析
- 實作即時儀表板或時間序列分析

## 使用範例

**MergeTree 基本表格設計：**

```sql
CREATE TABLE markets_analytics (
    date Date,
    market_id String,
    volume UInt64,
    trades UInt32,
    avg_trade_size Float64
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (date, market_id)
SETTINGS index_granularity = 8192;
```

**AggregatingMergeTree + 物化視圖（即時彙總）：**

```sql
-- 物化視圖自動在資料插入時計算
CREATE MATERIALIZED VIEW market_stats_hourly_mv
TO market_stats_hourly
AS SELECT
    toStartOfHour(timestamp) AS hour,
    market_id,
    sumState(amount) AS total_volume,
    countState() AS total_trades,
    uniqState(user_id) AS unique_users
FROM trades
GROUP BY hour, market_id;
```

**高效過濾（索引欄位優先）：**

```sql
-- ✅ 好：先用索引欄位過濾
SELECT * FROM markets_analytics
WHERE date >= '2025-01-01' AND market_id = 'market-123'
ORDER BY date DESC LIMIT 100;

-- ❌ 差：先用非索引欄位過濾
SELECT * FROM markets_analytics
WHERE volume > 1000 AND market_name LIKE '%election%';
```

**留存率分析：**

```sql
SELECT
    signup_date,
    countIf(days_since_signup = 0) AS day_0,
    countIf(days_since_signup = 1) AS day_1,
    countIf(days_since_signup = 7) AS day_7,
    countIf(days_since_signup = 30) AS day_30
FROM (
    SELECT user_id, min(toDate(timestamp)) AS signup_date,
           dateDiff('day', signup_date, toDate(timestamp)) AS days_since_signup
    FROM events GROUP BY user_id, toDate(timestamp)
)
GROUP BY signup_date ORDER BY signup_date DESC;
```

**最佳實踐：**

| 項目 | 建議 |
|------|------|
| SELECT | 指定欄位，避免 `SELECT *` |
| 插入 | 批次插入，避免單筆頻繁插入 |
| 字串欄位 | 低基數欄位使用 `LowCardinality(String)` |
| 資料型別 | 使用最小適合的型別（`UInt32` vs `UInt64`） |
| JOIN | 盡量反正規化，減少 JOIN 次數 |
| FINAL | 避免使用，改用提前合併資料 |
