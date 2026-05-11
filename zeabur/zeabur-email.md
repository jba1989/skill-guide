# Zeabur 電子郵件服務（ZSend）

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-email`

## 描述功能

管理 Zeabur 電子郵件服務（ZSend），包含電子郵件發送域名設定、API 金鑰管理及 Webhook 事件通知設定。ZSend 提供可靠的交易型電子郵件發送基礎設施，適合應用程式整合電子郵件功能。

## 設計理念

ZSend 採用三層架構：域名（驗證發信來源）、API 金鑰（授權發送存取）、Webhook（追蹤郵件事件）。API 金鑰和 Webhook 密鑰只在建立時顯示一次，必須立即妥善保存。域名設定完成後需驗證 DNS 記錄，確認設定生效後才能正常發信。

## 使用情境

- 用戶提到「電子郵件」、「發送郵件」、「Email API」、「ZSend」相關需求
- 需要設定應用程式的電子郵件發送功能
- 管理 Email 發送域名（新增、驗證、刪除）
- 建立或輪替 API 金鑰
- 設定 Webhook 追蹤郵件投遞狀態

## 使用範例

**查看 Email 服務狀態**

```bash
npx zeabur@latest email status -i=false
```

**域名設定流程**

```bash
# 步驟 1：新增域名
npx zeabur@latest email domains add \
  --domain example.com \
  --region us-east-1 \
  -i=false --json

# 步驟 2：查看 DNS 記錄設定說明
npx zeabur@latest email domains get --id <domain-id> -i=false

# 步驟 3：完成 DNS 設定後驗證
npx zeabur@latest email domains verify --id <domain-id> -i=false
```

支援地區：`us-east-1`、`us-west-1`、`eu-central-1`、`ap-northeast-1`、`ap-northeast-3`、`ap-southeast-1`

**管理 API 金鑰**

```bash
# 列出所有金鑰
npx zeabur@latest email keys list -i=false

# 建立新金鑰（權限：all / send_only / read_only）
npx zeabur@latest email keys create --name "production" --permission send_only -i=false

# 刪除金鑰
npx zeabur@latest email keys delete --id <key-id> -i=false
```

> 警告：API 金鑰只在建立時顯示一次，請立即保存。

**Webhook 管理**

```bash
# 建立 Webhook
npx zeabur@latest email webhooks create \
  --name "delivery-tracker" \
  --endpoint "https://example.com/webhook" \
  --events "delivery,bounce" \
  -i=false
```

支援事件：`send`、`delivery`、`bounce`、`complaint`、`reject`、`open`、`click`
