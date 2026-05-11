# stripe-best-practices（Stripe 整合最佳實踐）

> **Plugin：** Stripe
> **呼叫方式：** `/stripe:stripe-best-practices` 或 `/stripe-best-practices`

## 描述功能

提供 Stripe 整合決策的完整指引，協助開發者選擇正確的 API（Checkout Sessions vs PaymentIntents）、設定 Connect 平台、實作訂閱計費、整合 Treasury 金融帳戶，以及確保安全的金鑰管理。無論是建立付款流程、市集平台、訂閱服務或安全的 Webhook 處理，都能從本 skill 取得對應的最佳實踐與參考文件。

最新 Stripe API 版本：**2026-04-22.dahlia**

## 設計理念

以「整合路由表」為核心，根據使用者建構的功能類型，指向對應的參考文件（payments、connect、billing、treasury、security），避免開發者在龐大的 Stripe 文件中迷失方向。先閱讀對應的參考文件，再實作或回答整合問題。

## 使用情境

- 建立新的 Stripe 付款整合，需要選擇正確的 API 路線
- 設計市集或平台架構，需要使用 Connect 功能
- 實作訂閱制或循環計費
- 設定 Webhook 接收與處理
- 審查現有 Stripe 整合的安全性（API 金鑰管理、限制金鑰、OAuth）
- 從已棄用的 Stripe API 遷移到新版
- 準備上線前的最終檢查

## 使用範例

### 整合路由決策表

| 建構目標 | 建議 API | 參考文件 |
|----------|----------|----------|
| 一次性付款 | Checkout Sessions | references/payments.md |
| 自訂付款表單（內嵌 UI） | Checkout Sessions + Payment Element | references/payments.md |
| 儲存付款方式以供後續使用 | Setup Intents | references/payments.md |
| Connect 平台或市集 | Accounts v2（`/v2/core/accounts`） | references/connect.md |
| 訂閱或循環計費 | Billing APIs + Checkout Sessions | references/billing.md |
| 內嵌金融帳戶 / 銀行功能 | v2 Financial Accounts | references/treasury.md |
| 安全性（金鑰管理、Webhook、OAuth） | 安全性參考 | references/security.md |

### 一次性付款（Checkout Sessions）

```javascript
// 建立 Checkout Session
const session = await stripe.checkout.sessions.create({
  payment_method_types: ['card'],
  line_items: [{
    price_data: {
      currency: 'twd',
      product_data: { name: '商品名稱' },
      unit_amount: 1000, // 金額以最小貨幣單位表示（此為 10 TWD）
    },
    quantity: 1,
  }],
  mode: 'payment',
  success_url: 'https://example.com/success',
  cancel_url: 'https://example.com/cancel',
}, {
  apiVersion: '2026-04-22.dahlia',  // 明確指定 API 版本
});
```

### 訂閱計費

```javascript
// 建立訂閱（透過 Checkout Session）
const session = await stripe.checkout.sessions.create({
  payment_method_types: ['card'],
  mode: 'subscription',
  line_items: [{
    price: 'price_xxx', // 在 Dashboard 建立的 Price ID
    quantity: 1,
  }],
  success_url: 'https://example.com/success?session_id={CHECKOUT_SESSION_ID}',
  cancel_url: 'https://example.com/cancel',
});
```

### Webhook 安全處理

```javascript
const express = require('express');
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY, {
  apiVersion: '2026-04-22.dahlia',
});

app.post('/webhook', express.raw({type: 'application/json'}), (req, res) => {
  const sig = req.headers['stripe-signature'];

  let event;
  try {
    // 驗證 Webhook 簽名（防止偽造請求）
    event = stripe.webhooks.constructEvent(
      req.body,
      sig,
      process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    return res.status(400).send(`Webhook Error: ${err.message}`);
  }

  // 對未知事件類型要能安全處理（未來新增的事件類型）
  switch (event.type) {
    case 'payment_intent.succeeded':
      // 處理成功付款
      break;
    default:
      // 安全忽略未知事件
      console.log(`未處理的事件類型：${event.type}`);
  }

  res.json({received: true});
});
```

### API 金鑰安全管理

```javascript
// 正確：使用限制金鑰（Restricted API Key）
// 在 Stripe Dashboard 建立只有必要權限的限制金鑰

// 正確：明確指定 API 版本（不依賴帳號預設值）
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY, {
  apiVersion: '2026-04-22.dahlia',
});

// 錯誤：依賴帳號預設 API 版本
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

// 絕對不要：在前端代碼或版本控制中放置密鑰
const stripe = require('stripe')('sk_live_xxxxxx'); // 錯誤！
```

### 上線前檢查清單

```
參考 Go Live Checklist：
https://docs.stripe.com/get-started/checklist/go-live.md

重點確認項目：
- [ ] 使用限制 API 金鑰，而非完整權限金鑰
- [ ] Webhook 端點已驗證簽名
- [ ] 所有 API 呼叫都明確指定 apiVersion
- [ ] Webhook 處理器能安全忽略未知事件類型
- [ ] 資料庫儲存的 Stripe 物件 ID 欄位支援 255 字元（區分大小寫）
- [ ] 從測試模式切換到正式模式前，更換對應的 API 金鑰
```

### 重要文件連結

- 整合選項概覽：https://docs.stripe.com/payments/payment-methods/integration-options.md
- API 導覽：https://docs.stripe.com/payments-api/tour.md
- 上線前檢查清單：https://docs.stripe.com/get-started/checklist/go-live.md
