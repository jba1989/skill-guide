# DAG 失敗診斷

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:debugging-dags`

## 描述功能

對失敗的 Airflow DAG 進行系統性的根本原因分析，提供結構化的診斷流程、影響評估、立即修復方案和預防建議。適用於需要深度調查的複雜除錯需求（如「診斷並修復管道」、「完整根本原因分析」）。

## 設計理念

- **系統性診斷**：按步驟進行——識別失敗 → 取得錯誤詳情 → 查看上下文 → 提供可行輸出
- **分類錯誤類型**：資料問題、程式碼問題、基礎設施問題、依賴問題，每種類型有不同的處理策略
- **可行動輸出**：提供根本原因、影響評估、立即修復步驟和預防措施，而不只是描述問題
- **Astro 增強**：在 Astronomer Astro 上，額外使用部署活動日誌和觀測儀表板輔助診斷

## 使用情境

- DAG 執行失敗，需要找出真正的根本原因
- 不知道是哪個任務失敗及為什麼失敗
- 需要評估失敗對下游資料和業務流程的影響
- 希望在修復後能預防相同問題再次發生

## 使用範例

### 完整診斷流程

**Step 1：識別失敗**
```bash
# 若有指定 DAG
af runs diagnose my_dag manual__2024-01-15T10:00:00+00:00

# 若未指定，先查找最近的失敗
af health
af dags errors
af dags stats  # 找出有失敗紀錄的 DAG
```

**Step 2：取得錯誤詳情**
```bash
# 取得失敗任務的日誌
af tasks logs my_dag manual__2024-01-15T10:00:00+00:00 extract_data

# 特定重試次數的日誌
af tasks logs my_dag manual__2024-01-15T10:00:00+00:00 extract_data --try 2
```

**Step 3：查看上下文**
```bash
# 比較失敗執行與近期成功執行
af runs get my_dag manual__2024-01-15T10:00:00+00:00

# 查看 DAG 的整體統計
af dags stats

# 確認連線設定是否正常
af config connections
```

**Step 4：修復後重新執行**
```bash
# 清除並重試整個執行
af runs clear my_dag manual__2024-01-15T10:00:00+00:00

# 清除並重試特定失敗的任務
af tasks clear my_dag manual__2024-01-15T10:00:00+00:00 extract_data -D

# 刪除卡住的執行
af runs delete my_dag manual__2024-01-15T10:00:00+00:00
```

### 錯誤類型分類和處理

| 錯誤類型 | 常見症狀 | 處理方向 |
|---------|---------|---------|
| 資料問題 | NULL 值、結構變更、約束違規 | 修復源資料或新增資料品質檢查 |
| 程式碼問題 | 語法錯誤、匯入失敗、類型錯誤 | 修復程式碼，確認依賴套件 |
| 基礎設施問題 | 連線逾時、資源耗盡、權限拒絕 | 聯繫基礎設施團隊，或調整資源配置 |
| 依賴問題 | 上游失敗、外部 API 停機、速率限制 | 新增重試邏輯或等待上游修復 |

### 在 Astro 平台上的額外診斷

```
Astro UI 輔助工具：
- 部署活動日誌：查看最近的部署紀錄，確認是否是新部署導致問題
- Astro 警示：設定 DAG 失敗、任務持續時間、SLA 未達成的通知
- 觀測儀表板：追蹤 DAG 健康趨勢，找出反覆出現的問題
```

### 輸出格式範例

```
=== 根本原因 ===
任務 extract_data 失敗，因為 Snowflake 連線 snowflake_prod 的密碼過期。
錯誤：Authentication failed for user 'etl_user' - Incorrect username or password was specified.

=== 影響評估 ===
受影響的資料表：analytics.orders（未更新）
阻塞的下游流程：dashboard_refresh、weekly_report
是否影響生產儀表板：是（每小時刷新已停止）

=== 立即修復 ===
1. 更新 Snowflake 連線的密碼：
   Airflow UI → Admin → Connections → snowflake_prod → 編輯密碼
2. 清除執行並重試：
   af runs clear my_dag manual__2024-01-15T10:00:00+00:00

=== 預防措施 ===
- 設定密碼到期前的警示（建議提前 7 天）
- 考慮使用 Snowflake Key Pair 認證（無需定期更換密碼）
```

## 相關技術

- `af` CLI（`uvx --from astro-airflow-mcp af`）
- Airflow REST API v2
- Astronomer Astro（部署活動日誌、觀測儀表板、SLA 警示）
- Airflow Connections（認證管理）
- `jq`（日誌 JSON 過濾）
- 相關技能：`testing-dags`（簡單的觸發和測試）、`airflow`（一般操作）、`checking-freshness`（確認資料新鮮度）
