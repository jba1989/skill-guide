# 部署 Airflow

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:deploying-airflow`

## 描述功能

涵蓋將 Airflow DAG 和專案部署到生產環境的各種方式，包括 Astronomer Astro（托管平台）、Docker Compose（本地/小型部署），以及 Kubernetes Helm Chart（生產級開源部署）。提供 CI/CD 設定指引和各種部署策略。

## 設計理念

- **平台選擇指引**：Astro 適合托管運維和快速 CI/CD；Docker Compose 適合開發和探索；Kubernetes Helm Chart 適合開源生產部署
- **DAG 只部署優先**：當只有 DAG 檔案變更時，使用 `--dags` 旗標跳過 Docker 映像建置，大幅加快部署速度
- **逐步推進**：從開發環境驗證，再推送到暫存，最後才部署到生產

## 使用情境

- 將本地開發的 DAG 推送到 Astronomer Astro 生產環境
- 設定 GitHub Actions CI/CD，讓程式碼合併到 main 時自動部署
- 在 Docker Compose 上架設開源 Airflow 環境
- 在 Kubernetes 上以 Helm Chart 部署企業級 Airflow

## 使用範例

### Astronomer Astro 部署

```bash
# 完整部署（建置 Docker 映像 + 部署 DAG）
# 在修改 requirements.txt、Dockerfile、packages.txt 或外掛後使用
astro deploy

# 僅部署 DAG（跳過映像建置，速度快得多）
# 在只修改 DAG Python 檔案後使用
astro deploy --dags

# 僅部署映像（多 Repo CI/CD 設定時使用）
astro deploy --image

# 部署 dbt 專案（與 Cosmos 搭配使用）
astro deploy --dbt
```

### Astro CI/CD 策略

| 情境 | 使用指令 | 建議 |
|------|---------|------|
| 功能開發迭代 | `astro deploy --dags` | 快速驗證 DAG 變更 |
| 合併到 main 後 | `astro deploy` | 完整建置，確保依賴正確 |
| 多 Repo 分離管理 | `--image` + `--dags` | 各自獨立 CI 管道 |

### Docker Compose 極簡設定（Airflow 3）

```yaml
x-airflow-common: &airflow-common
  image: apache/airflow:3
  environment: &airflow-common-env
    AIRFLOW__CORE__EXECUTOR: LocalExecutor
    AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    AIRFLOW__CORE__LOAD_EXAMPLES: 'false'
  volumes:
    - ./dags:/opt/airflow/dags
    - ./logs:/opt/airflow/logs
  depends_on:
    postgres:
      condition: service_healthy

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: airflow
      POSTGRES_PASSWORD: airflow
      POSTGRES_DB: airflow
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "airflow"]

  airflow-init:
    <<: *airflow-common
    entrypoint: /bin/bash
    command:
      - -c
      - airflow db migrate && airflow users create --username admin --password admin --role Admin --email admin@example.com --firstname Admin --lastname User

  airflow-apiserver:
    <<: *airflow-common
    command: airflow api-server
    ports:
      - "8080:8080"

  airflow-scheduler:
    <<: *airflow-common
    command: airflow scheduler

  airflow-dag-processor:
    <<: *airflow-common
    command: airflow dag-processor

  airflow-triggerer:
    <<: *airflow-common
    command: airflow triggerer
```

```bash
# 啟動所有服務
docker compose up -d

# 新增套件後重建
docker compose down && docker compose up -d --build
```

### Kubernetes Helm Chart 安裝

```bash
# 新增 Helm Repo
helm repo add apache-airflow https://airflow.apache.org
helm repo update

# 安裝（使用自訂設定）
helm install airflow apache-airflow/airflow \
  --namespace airflow \
  --create-namespace \
  -f values.yaml
```

關鍵 `values.yaml` 設定：

```yaml
executor: KubernetesExecutor  # 或 CeleryExecutor

# Git-sync DAG（生產環境推薦）
dags:
  gitSync:
    enabled: true
    repo: https://github.com/your-org/your-dags.git
    branch: main
    subPath: dags
    wait: 60  # 每 60 秒同步一次

# Airflow 3 新架構：DAG 處理器
dagProcessor:
  enabled: true
```

### 常用 Kubernetes 操作

```bash
# 確認 Pod 狀態
kubectl get pods -n airflow

# 查看 Scheduler 日誌
kubectl logs -f deployment/airflow-scheduler -n airflow

# Port-forward 到本地存取 UI
kubectl port-forward svc/airflow-apiserver 8080:8080 -n airflow
```

## 相關技術

- Astronomer Astro CLI（`astro deploy`、`astro deploy --dags`）
- Docker / Docker Compose（容器化部署）
- Kubernetes / Helm（`apache-airflow/airflow` Helm Chart）
- Git-sync（Kubernetes 上的 DAG 同步機制）
- GitHub Actions / CI/CD（自動化部署管道）
- Airflow 3 架構（API Server、DAG Processor、Triggerer 各自獨立）
- 相關技能：`setting-up-astro-project`（初始化專案）、`managing-astro-local-env`（本地開發）、`managing-astro-deployments`（管理 Astro 部署）
