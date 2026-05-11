# 資料表深度剖析

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:profiling-tables`

## 描述功能

對指定資料表進行全面的資料剖析（Data Profiling），生成完整的資料品質報告，包含欄位統計、基數分析（Cardinality）、資料品質評分和建議查詢。輸出格式讓新進團隊成員能快速了解資料表的內容和特性。

## 設計理念

- **全面剖析**：從基本元資料、大小形狀，到欄位統計、基數分析、資料品質，逐步深入
- **類型感知**：根據欄位資料類型（數值、字串、日期）選擇適合的統計方法
- **品質量化**：以完整性、唯一性、新鮮度、有效性等維度為資料品質評分
- **可行洞察**：不只描述資料現況，還指出潛在問題和建議的查詢

## 使用情境

- 加入新專案時，快速了解關鍵資料表的結構和內容
- 在使用資料前確認資料品質是否符合需求
- 為資料品質監控建立基準線
- 進行資料模型設計前的探索性分析

## 使用範例

### Step 1：基本元資料查詢

```sql
-- 查詢欄位名稱、類型和注解
SELECT COLUMN_NAME, DATA_TYPE, COMMENT
FROM <database>.INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_SCHEMA = '<schema>' AND TABLE_NAME = '<table>'
ORDER BY ORDINAL_POSITION
```

若資料表名稱不完整，先搜尋位置：
```sql
SELECT TABLE_SCHEMA, TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_NAME LIKE '%orders%'
```

### Step 2：大小和形狀

```sql
SELECT
    COUNT(*) as total_rows,
    COUNT(*) / 1000000.0 as millions_of_rows
FROM <table>
```

### Step 3：欄位層級統計

**數值欄位：**
```sql
SELECT
    MIN(amount) as min_val,
    MAX(amount) as max_val,
    AVG(amount) as avg_val,
    STDDEV(amount) as std_dev,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY amount) as median,
    SUM(CASE WHEN amount IS NULL THEN 1 ELSE 0 END) as null_count,
    COUNT(DISTINCT amount) as distinct_count
FROM <table>
```

**字串欄位：**
```sql
SELECT
    MIN(LEN(name)) as min_length,
    MAX(LEN(name)) as max_length,
    AVG(LEN(name)) as avg_length,
    SUM(CASE WHEN name IS NULL OR name = '' THEN 1 ELSE 0 END) as empty_count,
    COUNT(DISTINCT name) as distinct_count
FROM <table>
```

**日期/時間欄位：**
```sql
SELECT
    MIN(created_at) as earliest,
    MAX(created_at) as latest,
    DATEDIFF('day', MIN(created_at), MAX(created_at)) as date_range_days,
    SUM(CASE WHEN created_at IS NULL THEN 1 ELSE 0 END) as null_count
FROM <table>
```

### Step 4：基數分析（類別欄位）

```sql
SELECT
    status,
    COUNT(*) as frequency,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) as percentage
FROM <table>
GROUP BY status
ORDER BY frequency DESC
LIMIT 20
```

分析結果解讀：
- 高基數欄位：可能是 ID 或唯一值
- 低基數欄位：可能是類別或狀態欄位
- 偏斜分布：某個值佔大多數，可能需要特別處理

### Step 5：抽樣資料

```sql
SELECT * FROM <table> LIMIT 10
```

### 輸出格式範例

```
## 資料表概覽
此表記錄電商平台的訂單資料，由 orders_etl DAG 每日更新，
包含 2022 年至今的訂單記錄，供財務和業務分析使用。

## Schema

| 欄位 | 類型 | 空值率 | 唯一數 | 說明 |
|------|------|--------|--------|------|
| order_id | VARCHAR | 0% | 1,000,000 | 訂單唯一識別碼 |
| customer_id | INT | 0% | 50,000 | 客戶 ID（外鍵） |
| status | VARCHAR | 0.1% | 5 | 訂單狀態（pending/confirmed/shipped/delivered/cancelled） |
| amount | DECIMAL | 2% | 8,432 | 訂單金額（美元） |

## 關鍵統計
- 總行數：1,000,000
- 日期範圍：2022-01-01 至 2024-01-15
- 最後更新：2024-01-15 06:00:00 UTC

## 資料品質評分
- 完整性：8/10（amount 欄位有 2% 空值）
- 唯一性：10/10（order_id 無重複）
- 新鮮度：9/10（昨天更新）
- 整體：9/10

## 潛在問題
- amount 欄位有 20,000 筆空值，可能是未完成的訂單
- customer_id 有 150 個孤立外鍵（對應不到客戶）

## 建議查詢
1. 按狀態統計訂單數量：SELECT status, COUNT(*) FROM orders GROUP BY status
2. 月收入趨勢：SELECT DATE_TRUNC('month', created_at), SUM(amount) FROM orders GROUP BY 1
```

## 相關技術

- SQL 統計函式（`MIN`、`MAX`、`AVG`、`STDDEV`、`PERCENTILE_CONT`）
- `INFORMATION_SCHEMA`（元資料查詢）
- Snowflake / BigQuery / Redshift（各平台語法可能略有差異）
- `run_sql()`（analyzing-data 技能的查詢函式）
- 相關技能：`analyzing-data`（一般資料查詢）、`checking-freshness`（資料新鮮度）、`warehouse-init`（初始化倉儲探索）
