# Wrangler CLI

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:wrangler`

## 描述功能

此 skill 涵蓋 Cloudflare Workers 官方 CLI 工具 Wrangler 的完整使用指南。支援的資源管理包含：

- **Workers**：部署、開發、回滾、日誌追蹤
- **KV（鍵值儲存）**：Namespace 與鍵值管理
- **R2（物件儲存）**：Bucket 與物件管理
- **D1（SQL 資料庫）**：資料庫建立、SQL 執行、Migration 管理、匯出備份
- **Vectorize（向量資料庫）**：索引建立與向量管理
- **Hyperdrive**：外部資料庫連線加速設定
- **Workers AI**：模型清單查詢
- **Queues**：佇列建立與 Consumer 管理
- **Containers**：容器映像建構、推送、管理
- **Workflows**：工作流程觸發與實例管理
- **Pipelines**：資料管線建立與管理
- **Secrets Store**：集中式 Secret 管理
- **Pages**：前端部署
- **Observability**：即時日誌追蹤

## 設計理念

- **優先從文件檢索**：Wrangler CLI 指令、flags、設定欄位持續更新，執行前先查詢最新文件
- **使用 `wrangler.jsonc`**：優先使用 JSON 設定而非 TOML；新功能僅支援 JSON
- **型別自動生成**：設定變更後執行 `wrangler types`，讓型別與設定同步
- **本地開發預設**：`wrangler dev` 預設使用本地模擬，只在必要時加上 `remote: true`
- **環境分離**：使用 `env.staging`、`env.production` 分離不同環境設定

## 使用情境

- 建立和部署 Cloudflare Workers
- 本地開發與測試
- 管理 KV、R2、D1、Vectorize、Queues 等 Cloudflare 資源
- 設定 Secret 與環境變數
- 版本管理與回滾
- 查看即時日誌
- 執行 D1 Migration

## 使用範例

### 安裝與驗證

```bash
# 確認版本（需 v4.x+）
wrangler --version

# 安裝或更新
npm install -D wrangler@latest

# 登入
wrangler login

# 確認身份
wrangler whoami
```

### 核心指令

| 任務 | 指令 |
|------|------|
| 啟動本地開發伺服器 | `wrangler dev` |
| 部署至 Cloudflare | `wrangler deploy` |
| 乾跑部署（驗證但不部署） | `wrangler deploy --dry-run` |
| 生成 TypeScript 型別 | `wrangler types` |
| 分析 Worker 啟動時間 | `wrangler check startup` |
| 查看即時日誌 | `wrangler tail` |
| 回滾至上一版本 | `wrangler rollback` |

### 基本設定（wrangler.jsonc）

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "my-worker",
  "main": "src/index.ts",
  "compatibility_date": "2026-01-01",
  "compatibility_flags": ["nodejs_compat"],
  "observability": {
    "enabled": true,
    "head_sampling_rate": 1
  }
}
```

### D1 資料庫管理

```bash
# 建立資料庫
wrangler d1 create my-database

# 執行 SQL
wrangler d1 execute my-database --remote --command "SELECT * FROM users"

# 建立 Migration 檔案
wrangler d1 migrations create my-database create_users_table

# 套用 Migration（本地）
wrangler d1 migrations apply my-database --local

# 套用 Migration（遠端）
wrangler d1 migrations apply my-database --remote

# 匯出備份
wrangler d1 export my-database --remote --output backup.sql
```

### Secret 管理

```bash
# 設定 Secret（互動式）
wrangler secret put API_KEY

# 從 stdin 設定
echo "secret-value" | wrangler secret put API_KEY

# 批次設定（從 JSON 檔案）
wrangler secret bulk secrets.json

# 列出 Secret
wrangler secret list
```

### 本地開發技巧

```bash
# 使用指定環境
wrangler dev --env staging

# 測試 Cron 排程
wrangler dev --test-scheduled
# 然後造訪: http://localhost:8787/__scheduled

# 即時日誌過濾
wrangler tail --status error
wrangler tail --search "timeout"
wrangler tail --format json
```

### 最佳實踐

1. 將 `wrangler.jsonc` 納入版本控制（作為 Worker 設定的唯一真相來源）
2. 在 CI 中執行 `wrangler types --check`（確認型別與設定同步）
3. 使用 `.dev.vars` 管理本地 Secret（不要 commit 至版本控制）
4. 使用 `--dry-run` 在重大部署前驗證變更
5. 定期更新 `compatibility_date`（每季度更新一次）

## 相關技術

- **Cloudflare Workers**：Wrangler 的主要管理對象
- **`wrangler.jsonc`**：Worker 設定檔（優於 TOML）
- **`wrangler types`**：從設定生成 TypeScript Env 型別
- **D1**：Cloudflare 的 SQLite 相容 SQL 資料庫
- **KV**：Cloudflare 全球分散式鍵值儲存
- **R2**：S3 相容的物件儲存
- **Vectorize**：Cloudflare 向量資料庫
- **Hyperdrive**：外部 PostgreSQL/MySQL 連線加速
- **Queues**：非同步訊息佇列
- **Workflows**：持久化多步驟工作流程
- **Containers**：Cloudflare 容器執行環境
