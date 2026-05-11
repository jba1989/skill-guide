# Zeabur 網域 URL 設定

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-domain-url`

## 描述功能

管理 Zeabur 服務的公開網域與 URL 設定，解決重導向錯誤、CORS 問題及 URL 尾部斜線問題。支援建立 Zeabur 管理的子網域（`*.zeabur.app`）或自訂網域，並提供完整的網域新增、刪除、列表管理功能。

## 設計理念

Zeabur 提供兩個系統變數：`ZEABUR_WEB_URL`（含尾部斜線）與 `ZEABUR_WEB_DOMAIN`（純網域名稱）。建議一律使用 `https://${ZEABUR_WEB_DOMAIN}` 組合完整 URL，避免尾部斜線造成路徑拼接問題。跨服務共享 URL 時，使用 `expose: true` 將變數暴露給其他服務引用。

## 使用情境

- 服務需要公開 URL 用於重導向或 CORS 設定
- `WEB_URL` 或類似變數出現尾部斜線問題
- 用戶回報「重導向到錯誤 URL」或「CORS 錯誤」
- 需要新增、設定、綁定或管理 Zeabur 服務的網域

## 使用範例

**跨服務共享公開 URL（避免尾部斜線）**

```yaml
- name: entry-service
  domainKey: PUBLIC_DOMAIN
  spec:
    env:
      APP_URL:
        default: https://${ZEABUR_WEB_DOMAIN}  # 使用 DOMAIN 而非 URL
        expose: true

- name: backend
  spec:
    env:
      WEB_URL:
        default: ${APP_URL}
```

**列出服務的所有網域**

```bash
npx zeabur@latest domain list --id <service-id> -i=false
```

**建立 Zeabur 管理的子網域**

使用 `-g` 旗標時，`--domain` 只需提供前綴（不含 `.zeabur.app`）：

```bash
npx zeabur@latest domain create --id <service-id> -g --domain myapp -y -i=false
# 自動產生：myapp.zeabur.app
```

**建立自訂網域**

不使用 `-g` 時，`--domain` 需提供完整網域名稱：

```bash
npx zeabur@latest domain create --id <service-id> --domain example.com -y -i=false
```

建立自訂網域後，需至 DNS 供應商設定 A 記錄，IP 可從 server list 取得：

```bash
npx zeabur@latest server list -i=false
```

**刪除網域**

```bash
npx zeabur@latest domain delete --id <service-id> --domain <domain> -y -i=false
```
