# 測試 Airflow DAG

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:testing-dags`

## 描述功能

提供複雜的 DAG 測試工作流程，涵蓋觸發執行、解析失敗原因、修復問題，以及重新測試的完整迭代循環。適用於需要多步驟「測試 → 除錯 → 修復 → 重新測試」的情境。

核心哲學：**先觸發，失敗後再除錯。** 不做無謂的前置檢查，直接執行 DAG，根據實際結果決定後續行動。

## 設計理念

- **觸發優先**：測試 DAG 的第一個動作永遠是 `af runs trigger-wait`，不需要先做任何前置檢查
- **失敗驅動除錯**：只有在 DAG 失敗時才進行除錯，避免浪費時間在可能通過的 DAG 上
- **快速驗證路徑**：提供 `astro dev parse` 和 `astro dev pytest` 作為不需要執行環境的快速驗證選項
- **迭代循環**：觸發 → 分析結果 → 修復 → 重新觸發，直到成功

## 使用情境

- 撰寫新 DAG 後驗證其正確性
- 確認修改後的 DAG 是否如預期執行
- 對失敗的 DAG 執行「測試並自動修復」的完整流程
- 針對長時間執行的 DAG 進行監控和等待

## 使用範例

### 快速驗證（不需執行環境）

```bash
# 解析 DAG 檔案，檢查匯入錯誤和語法問題
astro dev parse

# 執行 tests/ 目錄中的 pytest 測試
astro dev pytest
```

### 核心測試流程

**Phase 1：觸發並等待**

```bash
# 最基本的測試命令（直接執行，不做前置檢查）
af runs trigger-wait my_dag

# 帶逾時設定
af runs trigger-wait my_dag --timeout 300

# 帶自訂設定觸發
af runs trigger-wait my_dag --conf '{"env": "staging", "batch_size": 100}' --timeout 600

# 長時間執行的 DAG（等待最多 1 小時）
af runs trigger-wait my_dag --timeout 3600
```

**回應解讀：**

```json
// 成功
{
  "dag_run": { "state": "success" },
  "timed_out": false,
  "elapsed_seconds": 45.2
}

// 失敗（進入 Phase 2 除錯）
{
  "dag_run": { "state": "failed" },
  "failed_tasks": [{ "task_id": "extract_data", "state": "failed" }]
}

// 逾時（DAG 仍在執行）
{
  "state": "running",
  "timed_out": true,
  "message": "Timed out after 300 seconds."
}
```

**Phase 2：除錯失敗（僅在 DAG 失敗時）**

```bash
# 取得全面的診斷資訊
af runs diagnose my_dag manual__2025-01-14T...

# 取得失敗任務的日誌
af tasks logs my_dag manual__2025-01-14T... extract_data

# 特定重試次數的日誌
af tasks logs my_dag manual__2025-01-14T... extract_data --try 2

# 若 DAG 無法載入，檢查匯入錯誤
af dags errors
```

**Phase 3：修復並重新測試**

| 問題類型 | 修復方式 |
|---------|---------|
| 缺少匯入 | 新增到 DAG 檔案 |
| 缺少套件 | 新增到 `requirements.txt` |
| 連線錯誤 | `af config connections` 確認，更新憑證 |
| 缺少變數 | `af config variables` 確認，建立所需變數 |
| 任務逾時 | 增加任務 `execution_timeout`，或優化查詢 |
| 權限拒絕 | 確認連線中的憑證是否有足夠權限 |

修復後重新觸發：
```bash
af runs trigger-wait my_dag
```

### 完整測試情境範例

**情境 1：新 DAG 第一次測試**
```bash
# 直接觸發，不做前置檢查
af runs trigger-wait my_new_dag
# 成功！完成。

# 或失敗後：
af runs diagnose my_new_dag manual__2025-01-14T...
af tasks logs my_new_dag manual__2025-01-14T... failed_task
# 修復問題
af runs trigger-wait my_new_dag  # 重試
```

**情境 2：DAG 無法載入**
```bash
af runs trigger-wait my_dag
# Error: DAG not found

af dags errors  # 查看匯入錯誤
# 修復語法錯誤或缺少的依賴

af runs trigger-wait my_dag  # 重試
```

**情境 3：在 Astro 上進行環境推進測試**
```bash
# 開發環境：快速迭代
astro deploy --dags  # 部署到 dev
af runs trigger-wait my_dag

# 暫存環境：整合測試
astro workspace switch <STAGING_WORKSPACE>
astro deploy <STAGING_ID>

# 生產環境：確認後部署
astro workspace switch <PROD_WORKSPACE>
astro deploy <PROD_ID>
```

## 相關技術

- `af` CLI（`uvx --from astro-airflow-mcp af`）
- `af runs trigger-wait`（核心測試命令）
- `astro dev parse`（無需執行環境的快速驗證）
- `astro dev pytest`（DAG 單元測試）
- Airflow REST API v2
- `jq`（JSON 輸出過濾）
- 相關技能：`authoring-dags`（撰寫 DAG）、`debugging-dags`（深度診斷）、`deploying-airflow`（測試後部署）
