# 資料新鮮度檢查

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:checking-freshness`

## 描述功能

快速確認資料是否夠新鮮（Fresh）可以使用。透過查詢資料表的時間戳記欄位，計算資料最後更新時間，並以標準化的新鮮度狀態回報結果。若資料過期，會進一步連結到 Airflow 診斷流程。

## 設計理念

- **快速判斷**：提供清晰的新鮮度狀態分級（Fresh / Stale / Very Stale / Unknown）
- **情境聯結**：若資料過期，自動引導使用者查找對應的 Airflow DAG 和失敗原因
- **Astro 整合**：在 Astronomer Astro 平台上，可使用 Astro UI 的 DAG 歷史紀錄和警示功能進行監控

## 使用情境

- 分析師在使用資料前確認資料是否是最新的
- 在重要會議或報告前確認資料可用性
- 監控 ETL 管道是否按時完成
- 排查資料管道可能的延遲或失敗

## 使用範例

### 新鮮度查詢 SQL

```sql
-- 查詢最後更新時間
SELECT
    MAX(_loaded_at) as last_update,
    CURRENT_TIMESTAMP() as current_time,
    TIMESTAMPDIFF('hour', MAX(_loaded_at), CURRENT_TIMESTAMP()) as hours_ago,
    TIMESTAMPDIFF('minute', MAX(_loaded_at), CURRENT_TIMESTAMP()) as minutes_ago
FROM analytics.orders
```

### 查詢最近幾天的更新量（確認規律性）

```sql
SELECT
    DATE_TRUNC('day', _loaded_at) as day,
    COUNT(*) as row_count
FROM analytics.orders
WHERE _loaded_at >= DATEADD('day', -7, CURRENT_DATE())
GROUP BY 1
ORDER BY 1 DESC
```

### 常見時間戳記欄位名稱

| 類型 | 常見欄位名稱 |
|------|------------|
| ETL 模式 | `_loaded_at`, `_updated_at`, `_created_at` |
| 應用程式時間戳 | `updated_at`, `created_at`, `modified_at` |
| 業務日期 | `date`, `event_date`, `transaction_date` |
| ETL 工具 | `load_date`, `etl_timestamp`, `ingestion_time` |

### 若資料過期，診斷對應 DAG

```bash
# 找到負責更新此資料表的 DAG
af dags list

# 確認 DAG 是否暫停
af dags get orders_daily_etl

# 查看近期執行狀態
af dags stats

# 若 DAG 失敗，進一步診斷
af runs diagnose orders_daily_etl <run_id>
```

### 新鮮度報告格式

```
FRESHNESS REPORT
================

TABLE: analytics.orders
最後更新：2024-01-15 14:32:00 UTC
距今：2 小時 15 分鐘
狀態：Fresh（新鮮）

TABLE: analytics.customers
最後更新：2024-01-14 03:00:00 UTC
距今：37 小時
狀態：Very Stale（非常過期）
來源 DAG：daily_customers_etl（FAILED）
建議：使用 debugging-dags 技能進行診斷
```

### 新鮮度判斷標準

| 狀態 | 資料年齡 | 意義 |
|------|---------|------|
| Fresh（新鮮） | < 4 小時 | 資料是最新的 |
| Stale（過期） | 4-24 小時 | 可能不是最新，確認是否正常 |
| Very Stale（非常過期） | > 24 小時 | 可能有問題，除非是批次作業 |
| Unknown（未知） | 無時間戳 | 無法判斷新鮮度 |

## 相關技術

- SQL 時間函式（`TIMESTAMPDIFF`、`DATEADD`、`DATE_TRUNC`）
- `INFORMATION_SCHEMA.COLUMNS`（探索時間戳記欄位）
- Airflow `af` CLI（`af dags get`、`af dags stats`、`af runs diagnose`）
- Astronomer Astro UI（DAG 執行歷史、SLA 警示）
- 相關技能：`debugging-dags`（若資料過期時診斷 DAG）、`tracing-upstream-lineage`（追蹤資料來源）
