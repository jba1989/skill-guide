# Zeabur 服務清單

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-service-list`

## 描述功能

列出指定 Zeabur 專案中的所有服務，取得服務 ID 以供後續操作使用。服務 ID 是執行查看日誌、重啟服務、管理環境變數、刪除服務等操作的必要識別碼。

## 設計理念

Zeabur CLI 大多數操作都需要服務 ID（`--id`）而非服務名稱（`--name`），因為名稱查找不穩定。取得服務列表是幾乎所有服務管理操作的第一步。需要設定或更新環境變數時，應先載入 `zeabur-variables` 技能，不可猜測 CLI 語法（如 `set` 等不存在的子指令）。

## 使用情境

- 需要取得服務 ID 以執行其他指令
- 確認專案中有哪些服務正在運行
- 用戶說「列出服務」、「目前在跑什麼」或「顯示我的服務」

## 使用範例

**列出所有服務**

```bash
npx zeabur@latest service list --project-id <project-id> -i=false
```

輸出範例：

```
     ID              NAME        TYPE          CREATEDAT
-----------------+-------------+-------------+------------------
 696faeb192eadb...  postgresql   PREBUILT_V2   18 minute(s) ago
 696faeb192eadb...  api          PREBUILT_V2   18 minute(s) ago
 696faeb192eadb...  web          PREBUILT_V2   18 minute(s) ago
```

**取得服務 ID 後的常用操作**

| 需求 | 指令 |
|------|------|
| 查看環境變數 | `npx zeabur@latest variable list --id <service-id> -i=false` |
| 設定環境變數 | `npx zeabur@latest variable create --id <service-id> --key "KEY=value" -y -i=false` |
| 查看日誌 | `npx zeabur@latest deployment log --service-id <id> -t runtime` |
| 重啟服務 | `npx zeabur@latest service restart --id <id> -y` |

> 重要：務必使用 `--id`（服務 ID），而非 `--name`（服務名稱），後者查找不穩定。

> 設定或更新環境變數前，請先載入 `zeabur-variables` 技能，以了解完整語法、已知問題及 Shell 跳脫規則。
