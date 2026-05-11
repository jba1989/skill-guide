# Zeabur 資料庫 Migration 問題

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-migration`

## 描述功能

解決服務因等待資料庫 migration 而永久卡住的問題。當應用程式預期有獨立的 migrator 服務執行 migration，但該服務不存在時，主服務會陷入無限等待迴圈。提供兩種解決方案：將 migration 整合到 API 啟動流程，或新增獨立的 migrator 服務。

## 設計理念

`Waiting for database migrations to complete...` 反覆出現代表應用程式在等待一個從未完成的事件。最簡單的修復方式是在 API 服務啟動時直接執行 migration（Option A），因為 migration 操作通常是冪等的（重複執行安全）。若應用程式架構需要獨立的 migrator 服務，則採用 Option B。

## 使用情境

- 日誌中反覆出現 `Waiting for database migrations to complete...`
- 服務部署後一直無法啟動，卡在等待狀態
- 應用程式預期有獨立的 migrator 服務但尚未建立

## 使用範例

**方案 A：將 Migration 整合到 API 啟動命令（推薦）**

`command` 必須放在 `source` 內：

```yaml
spec:
  source:
    image: myapp:latest
    command:
      - /bin/sh
      - -c
      - "python manage.py wait_for_db && python manage.py migrate && exec ./entrypoint.sh"
```

此方案較簡單，migration 在 API 啟動時執行，且操作通常是冪等的（重複執行安全）。

**方案 B：新增獨立的 Migrator 服務**

```yaml
- name: migrator
  spec:
    source:
      image: same-backend-image
      command:
        - ./bin/docker-entrypoint-migrator.sh
    env:
      DATABASE_URL: ...
```

**診斷步驟**

```bash
# 查看服務日誌確認問題
npx zeabur@latest deployment log --service-id <service-id> -t runtime -i=false

# 確認日誌中出現的錯誤訊息
```

**相關技能**

- 若 migration 失敗是因為資料庫尚未啟動，請參考 `zeabur-startup-order`
- 查看 migration 日誌時，使用 `zeabur-deployment-logs`
- 修復後需要重啟服務時，使用 `zeabur-restart`
