# 初始化 Astro 專案

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:setting-up-astro-project`

## 描述功能

協助初始化和設定 Airflow/Astro 專案，包含建立標準專案結構、新增 Python 和系統套件依賴、設定連線（Connections）和變數（Variables）、以及使用自訂 Dockerfile 進行進階設定。

適用於使用 Astronomer Astro CLI 建立新的 Airflow 專案。若使用開源版本，也提供 Docker Compose 快速入門和 Kubernetes Helm Chart 部署的引導。

## 設計理念

- **Astro CLI 標準化**：使用 `astro dev init` 建立符合 Astronomer 最佳實踐的專案結構
- **設定即程式碼**：連線、變數、資源池透過 `airflow_settings.yaml` 版本控制
- **驗證前置**：使用 `astro dev parse` 在啟動完整環境前快速排查 DAG 錯誤

## 使用情境

- 建立全新的 Airflow/Astro 專案
- 加入現有專案，需要了解如何設定本地開發環境
- 為專案新增新的連線或變數設定
- 設定需要私有 PyPI 或自訂腳本的複雜 Dockerfile

## 使用範例

### 初始化新專案

```bash
# 在目標目錄中初始化
mkdir my-airflow-project && cd my-airflow-project
astro dev init
```

生成的專案結構：
```
my-airflow-project/
├── dags/                  # DAG Python 檔案
├── include/               # SQL、設定檔、輔助檔案
├── plugins/               # 自訂 Airflow 外掛
├── tests/                 # 單元測試
├── Dockerfile             # Docker 映像自訂
├── packages.txt           # OS 系統套件
├── requirements.txt       # Python 套件
└── airflow_settings.yaml  # 連線、變數、資源池設定
```

### 新增 Python 套件依賴

```
# requirements.txt
apache-airflow-providers-snowflake==5.3.0
pandas==2.1.0
requests>=2.28.0
astronomer-cosmos>=1.11.0
```

修改後重啟環境：
```bash
astro dev restart
```

### 新增系統套件

```
# packages.txt
gcc
libpq-dev
libssl-dev
```

### 自訂 Dockerfile（進階）

```dockerfile
# Dockerfile
FROM quay.io/astronomer/astro-runtime:13.0.0

# 安裝來自私有 PyPI 的套件
RUN pip install --extra-index-url https://pypi.example.com/simple my-private-package

# 安裝自訂工具
RUN curl -fsSL https://example.com/install.sh | sh
```

### 設定連線和變數（airflow_settings.yaml）

```yaml
airflow:
  connections:
    - conn_id: snowflake_default
      conn_type: snowflake
      host: my-account.snowflakecomputing.com
      port: 443
      login: my_user
      password: my_password
      schema: my_database

    - conn_id: aws_default
      conn_type: aws
      extra: '{"region_name": "us-east-1"}'

  variables:
    - variable_name: environment
      variable_value: dev

    - variable_name: s3_bucket
      variable_value: my-data-bucket

  pools:
    - pool_name: snowflake_pool
      pool_slot: 5
      pool_description: "限制 Snowflake 並發查詢"
```

此設定在 `astro dev start` 時自動載入。

### 匯出和匯入設定

```bash
# 從執行中的環境匯出連線
astro dev object export --connections --file connections.yaml

# 匯入連線到環境
astro dev object import --connections --file connections.yaml
```

### 快速驗證 DAG（不需啟動完整環境）

```bash
astro dev parse
```

### 開源替代方案

若非使用 Astronomer Astro，提供以下替代方案：

**本地開發（Docker Compose）：**
```bash
curl -LfO 'https://airflow.apache.org/docs/apache-airflow/stable/docker-compose.yaml'
docker compose up -d
```

**生產部署（Kubernetes Helm）：**
```bash
helm repo add apache-airflow https://airflow.apache.org
helm install airflow apache-airflow/airflow --namespace airflow --create-namespace
```

## 相關技術

- Astronomer Astro CLI（`astro dev init`）
- Docker / Dockerfile（映像自訂）
- `airflow_settings.yaml`（設定即程式碼）
- Airflow Connections、Variables、Pools
- `requirements.txt`（Python 依賴）
- `packages.txt`（系統套件）
- Quay.io Astro Runtime 映像（`quay.io/astronomer/astro-runtime`）
- 相關技能：`managing-astro-local-env`（啟動和管理本地環境）、`authoring-dags`（撰寫 DAG）、`deploying-airflow`（部署到生產）
