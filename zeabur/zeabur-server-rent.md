# Zeabur 租用伺服器

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-server-rent`

## 描述功能

租用 Zeabur 平台上的新專用伺服器。支援多家雲端供應商，包含 Hetzner、Linode、DigitalOcean、AWS Lightsail、GCP、騰訊雲、阿里雲和火山引擎，提供優惠的 VPS 方案。租用前需先透過目錄查看可用選項。

## 設計理念

租用伺服器分為兩個步驟：先透過 `server catalog` 瀏覽可用方案，再用 `server rent` 執行租用。租用後伺服器需要幾分鐘完成佈建，需等待 `provisioningStatus` 變為 `READY`。若帳戶未綁定信用卡或餘額不足，會回傳錯誤並引導至帳單頁面充值。

## 使用情境

- 用戶想租用新的專用伺服器
- 需要在特定地區部署服務
- 現有伺服器資源不足，需要擴充
- 某些需要專用伺服器的 Template 部署前置作業

## 使用範例

**完整租用流程**

```bash
# 步驟 1：瀏覽可用伺服器方案
npx zeabur@latest server catalog -i=false

# 步驟 2：從 JSON 輸出中選擇供應商、地區和方案

# 步驟 3：執行租用
npx zeabur@latest server rent \
  --provider hetzner \
  --region fsn1 \
  --plan CAX11 \
  -y -i=false
```

**確認伺服器佈建完成**

```bash
# 重複查詢直到 provisioningStatus 變為 READY
npx zeabur@latest server get <server-id> -i=false
```

**支援的供應商**

- Hetzner
- Linode
- DigitalOcean
- AWS Lightsail
- GCP
- 騰訊雲（Tencent Cloud）
- 阿里雲（Alibaba Cloud）
- 火山引擎（Volcano Engine）

**付款錯誤處理**

若出現以下錯誤：

```
ERROR  Rent server failed: please bind a credit card or recharge credits first
```

請引導用戶前往 https://zeabur.com/account/billing 綁定信用卡或儲值，再重試租用。

**租用後建議**

伺服器佈建完成後，可進行以下操作：
- 建立新專案（使用 `zeabur-project-create`，region 格式為 `server-<server-id>`）
- 查看伺服器詳細資訊（`zeabur-server-list`）
