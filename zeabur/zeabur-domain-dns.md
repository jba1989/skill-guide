# Zeabur 網域 DNS 管理

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-domain-dns`

## 描述功能

管理在 Zeabur 平台註冊的網域之 DNS 記錄，支援新增、更新、刪除各類型 DNS 記錄（A、AAAA、CNAME、MX、TXT、SRV、CAA、NS）。此技能專門用於管理 DNS 記錄，而非將網域綁定到服務（請使用 `zeabur-domain-url`）。

## 設計理念

此技能只適用於在 Zeabur 平台直接購買的網域。透過其他服務商（如 Cloudflare、Namecheap）購買的網域，需在各自平台管理 DNS。更新 DNS 記錄後需等待傳播，可使用 `dig` 指令驗證是否生效。

## 使用情境

- 用戶說「新增 DNS 記錄」、「設定 A 記錄」、「新增 CNAME」、「管理 DNS」
- 為 Zeabur 購買的網域設定郵件 MX 記錄
- 設定 SPF、DKIM 等 TXT 記錄
- 更新或刪除現有 DNS 記錄

## 使用範例

**列出所有 DNS 記錄**

```bash
npx zeabur@latest domain dns list --domain example.com -i=false
```

**新增各類型 DNS 記錄**

```bash
# A 記錄（指向 IP）
npx zeabur@latest domain dns create \
  --domain example.com --type A --name @ --content 93.184.216.34 -i=false

# CNAME 記錄
npx zeabur@latest domain dns create \
  --domain example.com --type CNAME --name www --content example.com -i=false

# MX 記錄（含優先順序）
npx zeabur@latest domain dns create \
  --domain example.com --type MX --name @ \
  --content mail.example.com --priority 10 -i=false

# TXT 記錄（SPF）
npx zeabur@latest domain dns create \
  --domain example.com --type TXT --name @ \
  --content "v=spf1 include:_spf.google.com ~all" -i=false
```

**更新 DNS 記錄**

使用 `--type` 和 `--name` 識別記錄，無需查詢 ID：

```bash
npx zeabur@latest domain dns update \
  --domain example.com --type A --name @ --content 5.6.7.8 -i=false
```

若同一 type+name 有多筆記錄，使用 `--record-id` 指定。

**刪除 DNS 記錄**

```bash
npx zeabur@latest domain dns delete \
  --domain example.com --type A --name test -y -i=false
```

**驗證 DNS 傳播**

```bash
dig @<nameserver> <name>.<domain> <type> +short
```

**可選旗標**

| 旗標 | 說明 |
|------|------|
| `--ttl` | TTL 秒數（預設 1 = 自動） |
| `--priority` | MX/SRV 記錄的優先順序 |
| `--proxied` | 透過 Cloudflare Proxy |
