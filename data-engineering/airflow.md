# Airflow 操作總覽

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:airflow`

## 描述功能

使用 `af`（`uvx --from astro-airflow-mcp af`）命令列工具查詢、管理和排查 Apache Airflow 工作流程。涵蓋 DAG 列表、觸發執行、讀取任務日誌、診斷失敗、排查 DAG 匯入錯誤，以及檢查連線（Connections）、變數（Variables）、資源池（Pools）和系統健康狀態。

同時作為路由中心，根據使用者意圖導引至適合的子技能（authoring-dags、debugging-dags、deploying-airflow 等）。

## 設計理念

- **`af` CLI 優先**：所有操作透過 `uvx --from astro-airflow-mcp af` 執行，無需額外安裝
- **JSON 輸出**：所有命令輸出 JSON，方便搭配 `jq` 過濾
- **多實例管理**：支援透過 `~/.af/config.yaml` 設定多個 Airflow 實例
- **Astro CLI 整合**：與 Astronomer Astro CLI 協同運作，提供本地開發和生產部署能力

## 使用情境

- 列出所有 DAG 或查詢特定 DAG 的詳細資訊
- 觸發 DAG 執行並等待完成
- 查看任務日誌，診斷執行失敗原因
- 每日健康檢查（系統狀態、損壞的 DAG、資源池使用率）
- 管理多個 Airflow 實例（本地開發、暫存、生產環境）
- 探索可用的 API 端點

## 使用範例

### 設定實例並切換

```bash
# 新增實例
af instance add prod --url https://airflow.example.com --token "$API_TOKEN"
af instance add staging --url https://staging.example.com --username admin --password admin

# 查看並切換
af instance list
af instance use prod
```

### 常用 DAG 操作

```bash
# 查看所有 DAG
af dags list

# 深入檢查一個 DAG（含原始碼、任務、依賴關係）
af dags explore my_dag

# 查看匯入錯誤
af dags errors

# 暫停 / 恢復
af dags pause my_dag
af dags unpause my_dag
```

### 執行管理

```bash
# 觸發並等待完成
af runs trigger-wait my_dag --timeout 1800

# 診斷失敗的執行
af runs diagnose my_dag manual__2024-01-15T10:00:00+00:00

# 查看失敗任務的日誌
af tasks logs my_dag manual__2024-01-15T10:00:00+00:00 extract_data

# 清除執行以重試
af runs clear my_dag manual__2024-01-15T10:00:00+00:00
```

### 每日健康檢查流程

```bash
# 整體系統健康
af health

# 確認是否有損壞的 DAG
af dags errors

# 確認資源池使用狀況
af config pools
```

### 搭配 jq 過濾輸出

```bash
# 找出失敗的執行
af runs list | jq '.dag_runs[] | select(.state == "failed")'

# 只列出 DAG ID
af dags list | jq '.dags[].dag_id'
```

## 相關技術

- Apache Airflow（`af` CLI 工具）
- `uvx`（無需安裝即可執行 Python 工具）
- Astronomer Astro CLI（`astro dev`、`astro deploy`）
- Airflow REST API v2
- `jq`（JSON 命令列過濾工具）
- 相關子技能：`authoring-dags`、`debugging-dags`、`testing-dags`、`deploying-airflow`、`migrating-airflow-2-to-3`
