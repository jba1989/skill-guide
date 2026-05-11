# 管理 Astro 生產部署

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:managing-astro-deployments`

## 描述功能

使用 Astro CLI 管理 Astronomer 平台上的生產部署（Deployments），涵蓋認證、工作區（Workspace）切換、建立/更新/刪除部署、部署程式碼到生產，以及管理部署 API Token。

## 設計理念

- **工作區隔離**：部署按工作區組織，開發、暫存、生產各自獨立
- **快速部署優先**：啟用 DAG-only Deploy 後，只有 DAG 檔案變更時跳過 Docker 映像建置，大幅縮短部署時間（秒級 vs 分鐘級）
- **安全管理**：API Token 只在建立時顯示一次，需立即儲存；部署刪除操作不可逆
- **漸進部署**：建議先部署到暫存環境驗證，再推送到生產環境

## 使用情境

- 設定新的生產 Airflow 部署環境
- 將程式碼從暫存環境推送到生產環境
- 為 CI/CD 管道建立和管理 API Token
- 在不同工作區之間切換（開發/暫存/生產）
- 調整部署的執行器類型或資源設定

## 使用範例

### 認證

```bash
# 登入 Astronomer（開啟瀏覽器進行 OAuth）
astro login

# 確認已登入
astro version
```

### 工作區管理

```bash
# 列出所有可存取的工作區（當前工作區有星號 *）
astro workspace list

# 切換工作區
astro workspace switch <WORKSPACE_ID>
```

### 查看和檢查部署

```bash
# 列出目前工作區的部署
astro deployment list

# 列出所有工作區的部署
astro deployment list --all

# 查看部署詳細資訊（狀態、版本、執行器、資源等）
astro deployment inspect <DEPLOYMENT_ID>

# 用名稱查詢
astro deployment inspect --deployment-name data-service-stg
```

`inspect` 顯示的資訊包括：
- 部署狀態（HEALTHY / UNHEALTHY）
- Airflow 版本和 Runtime 版本
- 執行器類型（CELERY / KUBERNETES / LOCAL）
- Scheduler、Worker Queue 資源設定
- 環境變數列表
- 最後部署時間和版本 Tag

### 建立部署

```bash
# 建立預設設定的部署
astro deployment create

# 指定標籤和執行器
astro deployment create --label production --executor celery
astro deployment create --label staging --executor kubernetes
```

### 更新部署設定

```bash
# 啟用 DAG-only Deploy（快速部署模式）
astro deployment update <DEPLOYMENT_ID> --dag-deploy-enabled

# 查看所有可更新的選項
astro deployment update <DEPLOYMENT_ID> --help
```

### 部署程式碼

```bash
# 完整部署（建置 Docker 映像 + 部署 DAG）
# 在修改 requirements.txt、Dockerfile、packages.txt 後使用
astro deploy <DEPLOYMENT_ID>

# DAG-only Deploy（跳過映像建置，速度快）
# 在只修改 DAG Python 檔案後使用
astro deploy <DEPLOYMENT_ID> --dags

# Image-only Deploy（只更新映像，不更新 DAG）
astro deploy <DEPLOYMENT_ID> --image-only

# 強制部署（跳過安全驗證，謹慎使用）
astro deploy <DEPLOYMENT_ID> --force
```

### 刪除部署

```bash
# 刪除部署（需確認，操作不可逆）
astro deployment delete <DEPLOYMENT_ID>
```

**警告：** 刪除後所有 DAG、執行記錄和元資料都會永久消失。

### 管理 API Token

```bash
# 列出部署的 API Token
astro deployment token list --deployment-id <DEPLOYMENT_ID>

# 建立新 Token（用於 CI/CD）
astro deployment token create \
  --deployment-id <DEPLOYMENT_ID> \
  --name "GitHub Actions CI/CD" \
  --role DEPLOYMENT_ADMIN

# 建立有效期限的 Token（30 天後到期）
astro deployment token create \
  --deployment-id <DEPLOYMENT_ID> \
  --name "Temporary Access" \
  --role DEPLOYMENT_ADMIN \
  --expiry 30
```

**重要：** Token 值只在建立時顯示一次，請立即儲存到安全的地方。

### 常用工作流程

**首次生產部署：**
```bash
astro login
astro workspace list
astro workspace switch <PROD_WORKSPACE_ID>
astro deployment create --label production --executor celery
# 記下 DEPLOYMENT_ID
astro deploy <DEPLOYMENT_ID>
```

**迭代 DAG 開發：**
```bash
# 一次性設定（啟用快速部署）
astro deployment update <DEPLOYMENT_ID> --dag-deploy-enabled

# 每次只有 DAG 變更時
astro deploy <DEPLOYMENT_ID> --dags
```

**從暫存推送到生產：**
```bash
# 先部署到暫存
astro workspace switch <STAGING_WORKSPACE_ID>
astro deploy <STAGING_DEPLOYMENT_ID>

# 在暫存環境測試後，部署到生產
astro workspace switch <PROD_WORKSPACE_ID>
astro deploy <PROD_DEPLOYMENT_ID>
```

## 相關技術

- Astronomer Astro CLI（`astro deployment`、`astro workspace`、`astro deploy`）
- Airflow 執行器（CeleryExecutor、KubernetesExecutor、LocalExecutor）
- Docker（映像建置和部署）
- DAG-only Deploy（快速 DAG 更新機制）
- Astronomer API Token（程式化存取認證）
- 相關技能：`troubleshooting-astro-deployments`（排查部署問題）、`managing-astro-local-env`（本地開發環境）、`setting-up-astro-project`（初始化專案）、`deploying-airflow`（完整部署策略）
