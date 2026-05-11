# Zeabur 服務啟動順序

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-startup-order`

## 描述功能

處理服務因啟動順序問題而無法連接資料庫或 Redis 的錯誤。當應用程式在資料庫或快取服務尚未就緒前就嘗試連線，會出現 `Connection refused` 等連線錯誤。本技能提供兩種解決方案：為依賴服務加入 `healthCheck`，或在應用程式啟動命令中加入等待邏輯。

## 設計理念

Zeabur 的 `dependencies` 設定僅保證容器的啟動順序，並不保證服務已準備好接受連線。正確做法是透過 `healthCheck` 讓 Zeabur 等待依賴服務的 port 真正可用後，再啟動相依的應用服務，無需修改應用程式本身的程式碼。

## 使用情境

- 服務啟動時出現 `Connection refused :5432` 或 `connection to server failed` 錯誤
- API 服務因資料庫尚未就緒而崩潰
- Redis 連線在服務啟動初期失敗
- 應用程式需要等待外部依賴準備完成才能正常運作

## 使用範例

**方案一：為資料庫服務加入 healthCheck（推薦）**

在 template YAML 中，為 PostgreSQL 或 Redis 服務加入 `healthCheck`，讓 Zeabur 自動等待 port 可用：

```yaml
- name: postgresql
  spec:
    ports:
      - id: database
        port: 5432
        type: TCP
    healthCheck:
      type: TCP
      port: database    # 對應上方定義的 port ID

- name: redis
  spec:
    ports:
      - id: database
        port: 6379
        type: TCP
    healthCheck:
      type: TCP
      port: database
```

**方案二：在啟動命令中加入等待邏輯**

若無法修改 template，可在應用程式的 `command` 中加入等待迴圈（`command` 必須放在 `source` 內）：

```yaml
spec:
  source:
    image: myapp:latest
    command:
      - /bin/sh
      - -c
      - "until nc -z postgres 5432; do sleep 1; done && node server.js"
```

**快速修復：重啟失敗的服務**

若資料庫已就緒，直接重啟失敗的服務即可：

```bash
npx zeabur@latest service restart --id <service-id> -y -i=false
```
