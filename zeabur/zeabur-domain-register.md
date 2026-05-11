# Zeabur 網域註冊與管理

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-domain-register`

## 描述功能

直接透過 Zeabur 搜尋、購買、續費及管理網域，無需使用 GoDaddy、Namecheap 等第三方服務。支援 .com、.net、.org、.io、.dev、.app、.co、.me、.xyz 等常見頂級網域，並提供 WHOIS 聯絡資訊管理、ICANN 驗證及自動續費設定。

## 設計理念

Zeabur 整合了 OpenSRS 和 Cloudflare DNS 區域，提供一站式的網域購買與管理體驗。購買網域後必須完成 ICANN 電子郵件驗證，否則 15 天內網域可能遭到暫停。Zeabur 的 Registrant Profile 是儲存 WHOIS 聯絡資訊的設定檔，但更新 Profile 不會自動更新已購買網域的 WHOIS 資料，需另行使用 `update-contact` 指令。

## 使用情境

- 想購買新網域，替代 GoDaddy、Namecheap 等服務
- 搜尋特定網域是否可用及其價格
- 管理已購買的網域（查看、續費、開關自動續費）
- 處理 ICANN 驗證問題（驗證郵件未收到、網域遭暫停）
- 更新 WHOIS 聯絡資訊

## 使用範例

**搜尋網域可用性**

```bash
npx zeabur@latest domain search example.com -i=false
```

**購買網域（分三步驟）**

1. 建立 Registrant Profile（若尚無）：

```bash
npx zeabur@latest domain registrant create \
  --first-name John \
  --last-name Doe \
  --email john@example.com \
  --phone "+1.5551234567" \
  --address1 "123 Main St" \
  --city "San Francisco" \
  --state CA \
  --country US \
  --postal-code 94105 \
  -i=false
```

2. 確認已有 Profile：

```bash
npx zeabur@latest domain registrant list -i=false --json
```

3. 購買網域：

```bash
npx zeabur@latest domain purchase example.com --registrant-id <profile-id> -y -i=false
```

**查看已購買的網域**

```bash
npx zeabur@latest domain list-registered -i=false
```

**設定自動續費**

```bash
# 啟用自動續費
npx zeabur@latest domain auto-renew --id <domain-id> --enable -i=false

# 停用自動續費
npx zeabur@latest domain auto-renew --id <domain-id> --disable -i=false
```

**處理 ICANN 驗證問題**

```bash
# 查看驗證狀態
npx zeabur@latest domain verification status --id <domain-id> -i=false

# 重新發送驗證郵件
npx zeabur@latest domain verification resend --id <domain-id> -i=false

# 更新 WHOIS 聯絡資訊（若 Email 填錯）
npx zeabur@latest domain verification update-contact --id <domain-id> \
  --email correct@example.com \
  -i=false
```

> 注意：更新聯絡 Email 會觸發新一輪 ICANN 驗證流程。
