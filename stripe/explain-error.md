# explain-error（Stripe 錯誤代碼解說）

> **Plugin：** Stripe
> **呼叫方式：** `/stripe:explain-error` 或 `/explain-error`
> **類型：** Command（命令）
> **參數提示：** `[error_code 或 error_message]`

## 描述功能

接收 Stripe 錯誤代碼或完整錯誤訊息，提供詳盡的中文解說、常見原因分析、具體解決方案，以及對應語言的錯誤處理程式碼範例。讓開發者快速理解錯誤含義並採取正確行動，而非在文件中翻找。

## 設計理念

針對 Stripe 錯誤處理的「全面性解說」設計：不只告訴你錯誤是什麼，還要告訴你為什麼會發生、怎麼修、該如何向使用者呈現友好的錯誤訊息，以及是否適合重試。同時提醒相關聯的錯誤代碼，幫助開發者建立更完善的錯誤處理機制。

## 使用情境

- 整合 Stripe 時遇到不熟悉的錯誤代碼（如 `card_declined`、`insufficient_funds`）
- 需要了解特定錯誤的常見原因與解決方案
- 要在生產環境中建立完善的錯誤處理邏輯
- 需要確認某個錯誤是否適合自動重試
- 想了解與當前錯誤相關聯的其他錯誤代碼

## 使用範例

### 基本用法

```
/stripe:explain-error card_declined
/stripe:explain-error insufficient_funds
/stripe:explain-error Your card was declined
/stripe:explain-error authentication_required
```

### 解說內容結構

呼叫此命令後，會得到以下完整資訊：

1. **錯誤含義**：用白話文解釋這個錯誤代表什麼
2. **常見原因**：列出導致此錯誤的常見情境
3. **解決方案**：具體的修復建議與處理建議
4. **錯誤處理程式碼**：以專案使用的語言示範：
   - 如何捕捉這個特定錯誤
   - 向使用者顯示友好的錯誤訊息
   - 是否適合自動重試
5. **相關錯誤代碼**：應一併處理的相關錯誤
6. **文件連結**：指向 Stripe 官方文件的對應頁面

### 常見錯誤代碼速查

| 錯誤代碼 | 中文說明 | 是否可重試 |
|----------|----------|-----------|
| `card_declined` | 卡片被拒絕（一般性） | 否，需使用者確認 |
| `insufficient_funds` | 餘額不足 | 否，需使用者處理 |
| `incorrect_cvc` | CVC 安全碼錯誤 | 否，需使用者更正 |
| `expired_card` | 卡片已過期 | 否，需使用者更換卡片 |
| `authentication_required` | 需要 3D Secure 驗證 | 是，觸發驗證流程 |
| `rate_limit` | API 請求頻率超限 | 是，退後重試 |
| `idempotency_error` | 冪等鍵衝突 | 否，檢查請求邏輯 |

### 生產環境錯誤處理模板（Node.js）

```javascript
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

async function createPayment(paymentMethodId, amount) {
  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount,
      currency: 'twd',
      payment_method: paymentMethodId,
      confirm: true,
    });
    return { success: true, paymentIntent };
  } catch (err) {
    // 使用 /stripe:explain-error 了解各錯誤代碼的處理方式
    if (err.type === 'StripeCardError') {
      // 卡片錯誤：向使用者顯示友好訊息
      return {
        success: false,
        userMessage: getCardErrorMessage(err.code),
        shouldRetry: false,
      };
    } else if (err.type === 'StripeRateLimitError') {
      // 頻率限制：可以重試
      return { success: false, shouldRetry: true };
    } else if (err.type === 'StripeInvalidRequestError') {
      // 程式碼錯誤：記錄詳細日誌
      console.error('Stripe invalid request:', err.message);
      return { success: false, shouldRetry: false };
    } else {
      // 其他 Stripe 或網路錯誤
      console.error('Stripe error:', err);
      return { success: false, shouldRetry: true };
    }
  }
}

function getCardErrorMessage(code) {
  const messages = {
    'card_declined': '您的卡片被拒絕，請聯繫您的銀行或使用其他卡片',
    'insufficient_funds': '卡片餘額不足，請使用其他卡片',
    'expired_card': '卡片已過期，請使用有效的卡片',
    'incorrect_cvc': 'CVC 安全碼不正確，請重新確認',
    'authentication_required': '需要進行身份驗證，請依照銀行指示完成驗證',
  };
  return messages[code] || '付款處理失敗，請稍後再試或使用其他付款方式';
}
```
