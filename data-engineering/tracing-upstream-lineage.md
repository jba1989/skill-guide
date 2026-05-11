# 追蹤上游資料血緣

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:tracing-upstream-lineage`

## 描述功能

追蹤資料的來源，回答「這個資料表的資料從哪裡來？」這個問題。透過分析 Airflow DAG 原始碼，建立從外部資料來源到目標資料表的完整血緣鏈，並檢查各個上游資料來源的健康狀況。

## 設計理念

- **由果溯因**：從目標資料表出發，逆向追蹤到最原始的資料來源
- **遞迴追蹤**：對每個上游資料表再次執行同樣的追蹤流程，直到找到外部資料來源（API、資料庫等）
- **Astro 視覺化**：在 Astronomer Astro 上，Lineage 分頁提供視覺化的跨 DAG 依賴關係圖
- **健康狀況聯結**：找到上游來源後，檢查其新鮮度和 DAG 執行狀態

## 使用情境

- 資料品質異常時，找出問題的源頭
- 了解報告數字的計算邏輯和資料來源
- 在修改資料表前，了解它依賴哪些上游資料
- 進行資料審計，確認資料處理的完整鏈路

## 使用範例

### Step 1：識別目標類型

確定追蹤的對象：
- **資料表**：追蹤是哪個 DAG 填入此資料表
- **欄位**：追蹤特定欄位的來源（更細粒度）
- **DAG**：追蹤此 DAG 從哪些資料來源讀取

### Step 2：找到負責填入的 DAG

```bash
# 列出所有 DAG，尋找名稱與資料表相關的 DAG
af dags list

# 查看 DAG 原始碼，尋找 INSERT、MERGE、CREATE TABLE 語句
af dags source load_orders

# 查看 DAG 的任務列表
af tasks list load_orders
```

常見的 DAG 命名模式：
- `load_customers` → `customers` 資料表
- `etl_daily_orders` → `orders` 資料表
- `ingest_salesforce_data` → Salesforce 來源

### Step 3：從 DAG 原始碼識別上游來源

在 DAG 原始碼中尋找：

**SQL 資料來源（FROM 子句）：**
```python
# DAG 程式碼中的 SQL 查詢
SELECT * FROM source_schema.source_table  # <- 這是上游來源
JOIN another_schema.dim_table ON ...     # <- 這也是上游來源
```

**外部資料來源（操作員類型）：**
```
S3Operator    → S3 Bucket 資料來源
PostgresOperator → PostgreSQL 資料庫
SalesforceOperator → Salesforce API
HttpOperator  → REST API
SFTPOperator  → SFTP 伺服器
```

### Step 4：建立完整血緣鏈

遞迴追蹤每個上游來源：

```
目標：analytics.orders_daily
    ^
    │ 由 DAG：etl_daily_orders 填入
    │
    ├── 上游：raw.orders（資料表）
    │       ^
    │       │ 由 DAG：ingest_orders 填入
    │       │
    │       └── 來源：Salesforce API（外部系統）
    │
    └── 上游：dim.customers（資料表）
            ^
            │ 由 DAG：load_customers 填入
            │
            └── 來源：PostgreSQL 客戶資料庫（外部 DB）
```

### Step 5：確認上游來源健康狀況

```bash
# 確認上游 DAG 的執行狀態
af dags stats

# 若上游資料表有問題，確認其 DAG 最近是否正常
af runs list --dag-id ingest_orders

# 檢查上游資料的新鮮度（搭配 checking-freshness 技能）
# 查詢 MAX(_loaded_at) 確認最後更新時間
```

### 輸出：血緣報告格式

```
=== 上游血緣報告 ===

目標：analytics.orders_daily

摘要：此資料表由 DAG etl_daily_orders 填入，
      資料來自 Salesforce API 和 PostgreSQL 客戶資料庫。

血緣圖：
[Salesforce API] --> [raw.orders]      --> [analytics.orders_daily]
                           ↑                       ↑
                   DAG: ingest_orders    DAG: etl_daily_orders
[PostgreSQL DB]  --> [dim.customers]   /
                           ↑
                   DAG: load_customers

來源詳情：

| 來源 | 類型 | 連線 | 新鮮度 | 負責人 |
|------|------|------|--------|--------|
| raw.orders | 資料表 | 內部 | 2 小時前 | data-team |
| Salesforce API | 外部 API | salesforce_conn | 即時同步 | sales-ops |
| dim.customers | 資料表 | 內部 | 1 小時前 | data-team |
| PostgreSQL | 外部 DB | postgres_crm | 批次同步 | it-ops |

轉換鏈說明：
1. Salesforce 訂單資料透過 API 同步至 raw.orders（每 15 分鐘）
2. DAG etl_daily_orders 清理 raw.orders 並去重，寫入 stg.orders
3. 同一 DAG 將 stg.orders 與 dim.customers JOIN 後寫入 analytics.orders_daily

資料品質隱憂：
- Salesforce API 偶爾延遲，可能導致 raw.orders 有 15-30 分鐘的落後
- PostgreSQL 批次同步是每日凌晨 2 點，若在此之前查詢可能看到昨天的客戶資料
```

### 欄位層級追蹤

當需要追蹤特定欄位的來源：

```bash
# 在 DAG 原始碼中搜尋欄位名稱
af dags source etl_daily_orders
# 查找：total_amount 欄位如何計算？
# 可能發現：SUM(li.price * li.quantity) AS total_amount
#           └── 上游：line_items.price 和 line_items.quantity
```

## 相關技術

- `af` CLI（`af dags list`、`af dags source`、`af tasks list`）
- Airflow Operators（S3、Postgres、Salesforce、HTTP 等）
- Astronomer Astro Lineage Tab（視覺化上游血緣圖）
- SQL 分析（FROM 子句、JOIN 識別）
- 相關技能：`checking-freshness`（確認上游資料新鮮度）、`debugging-dags`（排查上游 DAG 失敗）、`tracing-downstream-lineage`（分析下游影響）、`annotating-task-lineage`、`creating-openlineage-extractors`
