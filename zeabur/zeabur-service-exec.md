# Zeabur 服務容器執行指令

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-service-exec`

## 描述功能

在運行中的 Zeabur 服務容器內執行指令，類似 `docker exec`。適用於容器層級的除錯（查看環境變數、檔案、行程、網路連線），以及執行一次性資料庫操作（查詢、資料清理、執行 migration）。

## 設計理念

`service exec` 是 Zeabur 最強大的除錯工具，讓開發者直接進入容器環境檢視實際狀態，無需重新部署。所有指令和參數必須放在 `--` 分隔符號之後。複合指令需用 `sh -c "..."` 包裹。容器不一定有完整 shell，建議使用 `sh` 而非 `bash` 提高相容性。

## 使用情境

- 用戶說「進入容器」、「在服務裡執行指令」、「容器層級除錯」
- 直接查詢資料庫（MongoDB、PostgreSQL、MySQL、Redis）
- 檢查容器內的環境變數、檔案路徑、行程狀態
- 測試服務間的網路連線
- 執行一次性資料庫操作或清理任務

## 使用範例

**基本語法**

```bash
npx zeabur@latest service exec --id <service-id> -- <command> [args...]
```

**資料庫操作**

```bash
# MongoDB - 查詢資料
npx zeabur@latest service exec --id <mongodb-service-id> -- \
  mongosh --eval 'db.users.find({})'

# MongoDB - 刪除資料
npx zeabur@latest service exec --id <mongodb-service-id> -- \
  mongosh --eval 'db.sessions.deleteMany({title: /test/i})'

# PostgreSQL - 執行 SQL 查詢
npx zeabur@latest service exec --id <pg-service-id> -- \
  psql -U postgres -c 'SELECT * FROM users LIMIT 10;'

# MySQL - 執行 SQL 查詢
npx zeabur@latest service exec --id <mysql-service-id> -- \
  sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD" -e "SHOW DATABASES;"'

# Redis - 執行指令
npx zeabur@latest service exec --id <redis-service-id> -- redis-cli KEYS '*'
```

**除錯常用指令**

```bash
# 列出目錄
npx zeabur@latest service exec --id <service-id> -- ls -la

# 查看所有環境變數
npx zeabur@latest service exec --id <service-id> -- env

# 查看特定環境變數
npx zeabur@latest service exec --id <service-id> -- sh -c "echo \$DATABASE_URL"

# 測試資料庫連線
npx zeabur@latest service exec --id <service-id> -- sh -c "nc -zv postgres 5432"

# 查看執行中的行程
npx zeabur@latest service exec --id <service-id> -- ps aux

# 讀取設定檔
npx zeabur@latest service exec --id <service-id> -- cat /app/config.json

# 查看磁碟用量
npx zeabur@latest service exec --id <service-id> -- df -h
```

**旗標說明**

| 旗標 | 說明 |
|------|------|
| `--id` | 服務 ID（優先使用） |
| `-n, --name` | 服務名稱（不建議，prefer `--id`） |
| `--env-id` | 環境 ID（有多個環境時使用） |
