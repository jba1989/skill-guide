# 管理 Astro 本地開發環境

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:managing-astro-local-env`

## 描述功能

使用 Astro CLI 管理本地 Airflow 開發環境，支援兩種執行模式：
- **Docker 模式**（預設）：使用容器化環境，與生產環境一致
- **Standalone 模式**：免 Docker，直接在本機虛擬環境（`.venv`）執行，需要 Airflow 3 + `uv`

提供啟動、停止、重啟、查看日誌、執行 CLI 命令、查詢 Airflow API 等完整操作。

## 設計理念

- **模式靈活**：Docker 模式保持與生產環境的一致性；Standalone 模式提供更快的啟動速度和免 Docker 的便利性
- **反向代理支援**：可同時運行多個 Airflow 專案，各自使用不同的 hostname，透過代理分流
- **API 查詢整合**：提供 `astro api airflow` 命令直接查詢本地 Airflow REST API

## 使用情境

- 在本機啟動/停止/重啟 Airflow 進行開發和測試
- 查看不同元件（Scheduler、Webserver）的日誌排查問題
- 透過 Airflow REST API 直接操作 DAG、執行和任務
- 在不佔用 Docker 資源的情況下快速開發（Standalone 模式）
- 同時運行多個 Airflow 專案而不衝突連接埠

## 使用範例

### Docker 模式基本操作

```bash
# 啟動 Airflow（預設：http://localhost:8080，帳密：admin/admin）
astro dev start

# 停止（保留資料）
astro dev stop

# 強制清除（重置所有資料和 Volume）
astro dev kill

# 重啟
astro dev restart

# 重啟特定元件
astro dev restart --scheduler
astro dev restart --webserver

# 查看狀態
astro dev ps
```

### Standalone 模式

```bash
# 設定為預設模式（一次性設定）
astro config set dev.mode standalone

# 或每次指定旗標
astro dev start --standalone
```

Standalone 特性：
- 不需要 Docker
- 使用 `.venv/` 管理 Python 環境
- 不支援 Windows
- 需要 Airflow 3 Runtime 和 `uv`

### 查看日誌

```bash
# 所有日誌
astro dev logs

# 特定元件日誌
astro dev logs --scheduler
astro dev logs --webserver

# 即時追蹤
astro dev logs -f
```

### 執行 Airflow CLI 命令

```bash
# 開啟 Airflow 環境的 Shell
astro dev bash

# 執行 Airflow 命令
astro dev run airflow dags list
astro dev run airflow info
```

### 查詢本地 Airflow REST API

```bash
# 探索可用端點
astro api airflow ls
astro api airflow ls dags
astro api airflow describe get_dag

# 列出所有 DAG
astro api airflow get_dags

# 過濾包含 etl 的 DAG
astro api airflow get_dags -F dag_id_pattern=%etl%

# 觸發執行
astro api airflow trigger_dag_run -p dag_id=my_dag

# 觸發並帶設定
astro api airflow trigger_dag_run -p dag_id=my_dag -F conf[key]=value

# 清除失敗的任務
astro api airflow post_clear_task_instances -p dag_id=my_dag \
  -F dag_run_id=manual__2026-04-07 -F only_failed=true -F dry_run=false

# 用 jq 過濾（取得失敗的任務 ID）
astro api airflow get_task_instances -p dag_id=my_dag -p dag_run_id=~ \
  -q '[.task_instances[] | select(.state=="failed") | .task_id]'
```

### 反向代理管理

```bash
# 查看代理狀態（每個專案的 hostname）
astro dev proxy status

# 停止代理
astro dev proxy stop

# 更改代理埠
astro config set proxy.port 8000
```

### 問題排查

| 問題 | 解決方法 |
|------|---------|
| 連接埠 8080 被佔用 | 停止其他容器或修改 `.astro/config.yaml` |
| 容器無法啟動 | `astro dev kill` 後重新 `astro dev start` |
| DAG 不顯示 | `astro dev parse` 確認是否有匯入錯誤 |
| 磁碟空間不足 | `docker system prune` |
| Standalone 無法啟動 | 確認 `uv` 在 PATH 中且 Runtime 版本為 3.x |
| `.venv` 損壞 | `astro dev kill` 後重新 `astro dev start --standalone` |

## 相關技術

- Astronomer Astro CLI（`astro dev start/stop/restart/kill`）
- Docker / Docker Compose（Docker 模式）
- `uv`（Standalone 模式的 Python 環境管理）
- Airflow REST API v2（透過 `astro api airflow` 存取）
- `jq`（JSON 過濾工具）
- 相關技能：`setting-up-astro-project`（初始化新專案）、`authoring-dags`（撰寫 DAG）、`testing-dags`（測試 DAG）、`deploying-airflow`（部署到生產）
