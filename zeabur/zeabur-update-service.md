# Zeabur 更新服務設定

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-update-service`

## 描述功能

在不重新部署整個 Template 的情況下，修改服務的環境變數設定並重啟服務使其生效。適用於修正環境變數錯誤、新增缺少的設定、更換 Port 或 URL 等情境，快速且精準。

## 設計理念

重新部署整個 Template 成本高且耗時，若只需調整環境變數，直接更新變數並重啟服務即可。此工作流程結合了 `variable create`（新增）或 `variable update`（修改現有）加上 `service restart`，在最短時間內完成設定更新。注意：包含 `${VAR}` 引用的值需在 Dashboard 設定，CLI 會因 Shell 展開而設置為空值。

## 使用情境

- 用戶說「修改環境變數」、「更新設定」、「不重新部署修改變數」
- 修正環境變數中的拼字錯誤
- 新增部署時遺漏的設定
- 更換資料庫連線字串、API Key 或 URL

## 使用範例

**完整更新流程**

```bash
# 步驟 1：取得服務 ID
npx zeabur@latest service list --project-id <project-id> -i=false

# 步驟 2：查看現有變數
npx zeabur@latest variable list --id <service-id> -i=false

# 步驟 3：新增或更新變數
# 新增新的變數（key 不存在時）：
npx zeabur@latest variable create --id <service-id> \
  --key "KEY1=value1" \
  --key "KEY2=value2" \
  -i=false -y

# 更新現有變數（key 已存在時）：
npx zeabur@latest variable update --id <service-id> \
  -k "KEY1=new_value" \
  -y -i=false

# 步驟 4：重啟服務套用新設定
npx zeabur@latest service restart --id <service-id> -y -i=false
```

**注意事項**

| 問題 | 解決方式 |
|------|----------|
| 需要引用 `${VAR}` 的值 | 在 Zeabur Dashboard 設定（CLI 的 Shell 會將其展開為空值） |
| key 已存在但用了 `create` | 會報錯，改用 `variable update` |
| key 不存在但用了 `update` | 不會建立新 key，改用 `variable create` |

**適合使用此技能的情境**

- 修正環境變數拼字錯誤
- 新增遺漏的設定值
- 更換 Port、URL、資料庫連線字串、憑證
- **不需要重新部署整個 Template**
