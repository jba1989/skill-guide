# Zeabur 部署日誌

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-deployment-logs`

## 描述功能

查看 Zeabur 服務的執行時期日誌（runtime）和建置日誌（build），協助診斷部署失敗原因、追蹤運行狀態及即時監控服務輸出。

## 設計理念

日誌是 Zeabur 服務除錯的主要工具。指令為 `deployment log`（單數，非 `logs`）。日誌輸出可能較大量，建議搭配 `tail` 只看最近幾行，或搭配 `grep` 過濾關鍵字。查看日誌前需先取得服務 ID。

## 使用情境

- 用戶說「看日誌」、「為什麼部署失敗」、「查看建置輸出」、「除錯執行時期錯誤」
- 部署後確認服務是否正常啟動
- Template 迭代開發中查看失敗原因
- 即時監控服務運行狀態

## 使用範例

**標準工作流程**

```bash
# 步驟 1：取得服務 ID
npx zeabur@latest service list --project-id <project-id> -i=false

# 步驟 2：查看執行時期日誌（只看最後 50 行）
npx zeabur@latest deployment log --service-id <service-id> -t runtime -i=false 2>&1 | tail -50
```

**各類型日誌指令**

```bash
# 執行時期日誌
npx zeabur@latest deployment log --service-id <id> -t runtime -i=false

# 建置日誌
npx zeabur@latest deployment log --service-id <id> -t build -i=false

# 即時日誌（Live tail）
npx zeabur@latest deployment log --service-id <id> -w -i=false
```

**篩選關鍵日誌**

```bash
# 只看錯誤、啟動成功或就緒相關的日誌
npx zeabur@latest deployment log --service-id <id> -t runtime -i=false 2>&1 \
  | grep -i "error\|started\|ready"
```

**使用技巧**

| 技巧 | 說明 |
|------|------|
| 使用 `tail -50` | 日誌可能很長，用 tail 只看最近的輸出 |
| 使用 `grep` 過濾 | 快速定位錯誤或關鍵訊息 |
| 注意為單數 | `deployment log`，不是 `deployment logs` |
| 確認啟動成功 | 找 `SERVER STARTED`、`Ready`、`listening` 等關鍵字 |
