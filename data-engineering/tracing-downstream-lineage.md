# 追蹤下游資料血緣

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:tracing-downstream-lineage`

## 描述功能

分析資料的下游依賴關係，回答「如果我修改了這個資料表，什麼東西會受到影響？」這個關鍵問題。在對資料表或 DAG 進行任何更動前，提供影響範圍評估（爆炸半徑分析）和風險評估。

## 設計理念

- **變更前先評估**：在進行任何修改前，先用此技能了解下游影響範圍
- **依嚴重性分類**：將下游依賴分為關鍵（Critical）、高（High）、中（Medium）、低（Low）四個層級
- **Astro 視覺化**：在 Astronomer Astro 平台上，Lineage 分頁提供視覺化的依賴關係圖，大幅加速分析
- **利害關係人識別**：識別受影響資產的負責人，確保變更前能提前溝通

## 使用情境

- 修改或刪除資料表前，確認影響範圍
- 評估重命名欄位的風險
- 排程資料表維護或遷移前的影響評估
- 確認哪些 BI 儀表板依賴某個特定資料表

## 使用範例

### Step 1：找出直接下游消費者

**對於資料表：**
```bash
# 找出所有引用此資料表的 DAG
af dags list
af dags source <dag_id>  # 在 DAG 原始碼中搜尋 FROM <target_table>
```

**查找依賴視圖（Snowflake）：**
```sql
SELECT * FROM information_schema.view_table_usage
WHERE table_name = 'orders'
```

**在 Astro 平台：**
```
1. 開啟 Astro UI
2. 前往 Lineage 分頁
3. 搜尋目標資料表
4. 查看「Downstream」視圖
```

### Step 2：建立完整依賴樹

視覺化下游影響鏈：

```
來源：fct.orders
    │
    ├── 資料表：agg.daily_sales
    │       └── 儀表板：主管 KPI（每日查看）
    │           └── 自動報告：月報
    │
    ├── 資料表：ml.order_features
    │       └── 模型：需求預測（每週重訓）
    │
    └── 直接：Looker 儀表板「銷售概覽」
```

### Step 3：依嚴重性分類影響

| 嚴重性 | 定義 | 範例 |
|--------|------|------|
| **關鍵** | 破壞生產環境 | 生產儀表板、客戶端應用、法規報告 |
| **高** | 造成重大問題 | 內部運營儀表板、分析師工作流 |
| **中** | 造成不便 | 臨時分析資料表、測試副本 |
| **低** | 最小影響 | 已棄用資料表、未使用資料集 |

### Step 4：評估變更風險

**Schema 變更（新增/刪除/重命名欄位）：**

| 變更類型 | 風險 | 緩解措施 |
|---------|------|---------|
| 新增欄位 | 低 | 通常不需要特別處理 |
| 重命名欄位 | 高 | 需更新所有引用此欄位的 DAG 和儀表板 |
| 刪除欄位 | 關鍵 | 需完整遷移計劃 |
| 變更資料類型 | 中 | 測試下游聚合是否仍正確 |

### Step 5：輸出影響報告

```
=== 影響分析報告 ===

目標：fct.orders

摘要：此次修改將影響 3 個資料表、2 個 DAG、1 個儀表板。

依賴圖：
                    +--> [agg.daily_sales] --> [主管儀表板]
                    |
[fct.orders] -------+--> [rpt.order_details] --> [營運團隊郵件]
                    |
                    +--> [ml.features] --> [需求預測模型]

詳細影響：

| 下游資產 | 類型 | 嚴重性 | 負責人 | 備注 |
|---------|------|--------|--------|------|
| agg.daily_sales | 資料表 | 關鍵 | data-eng | 每小時更新 |
| 主管儀表板 | 儀表板 | 關鍵 | analytics | CEO 每日查看 |
| ml.order_features | 資料表 | 高 | ml-team | 每週重訓 |

風險評估：
- 新增欄位：低風險，無需特別處理
- 重命名欄位：高風險，需更新 3 個 DAG、2 個儀表板
- 刪除欄位：關鍵風險，需完整遷移計劃

建議行動：
1. 通知負責人：@data-eng、@analytics、@ml-team
2. 在低流量時段執行變更
3. 準備回滾計劃
```

## 相關技術

- `af` CLI（`af dags list`、`af dags source`）
- SQL `INFORMATION_SCHEMA.VIEW_TABLE_USAGE`（找出視圖依賴）
- Astronomer Astro Lineage Tab（視覺化下游依賴圖）
- 相關技能：`tracing-upstream-lineage`（追蹤資料來源）、`checking-freshness`（確認下游資料新鮮度）、`debugging-dags`（修復受影響的 DAG）、`annotating-task-lineage`、`creating-openlineage-extractors`
