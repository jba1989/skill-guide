# test-cards（Stripe 測試卡號參考）

> **Plugin：** Stripe
> **呼叫方式：** `/stripe:test-cards` 或 `/test-cards`
> **類型：** Command（命令）
> **參數提示：** `[scenario]`（可選：如 "declined"、"3dsecure"、"fraud"）

## 描述功能

快速查閱 Stripe 測試環境的卡號參考資料。可依情境篩選（如拒絕付款、3D Secure 驗證、詐欺偵測等），或直接列出最常用的測試卡號分類，附帶預期行為說明。若使用者正在撰寫測試程式，還可協助生成使用這些卡號的測試案例。

**重要**：這些卡號只在測試模式（Test mode）下有效，無法用於真實付款。

## 設計理念

開發者在測試 Stripe 整合時，需要快速找到對應情境的測試卡號，而不必每次都去查閱完整文件。本命令將最常用的測試卡號按使用情境分類整理，以視覺符號（✓ 成功、⚠️ 需驗證、✗ 拒絕）快速區別預期行為。

## 使用情境

- 開發付款功能時，需要測試成功付款流程
- 需要測試各種付款失敗情境（餘額不足、卡片過期等）
- 測試 3D Secure 驗證流程
- 模擬詐欺偵測或高風險交易的行為
- 撰寫整合測試，需要對應情境的卡號

## 使用範例

### 基本用法

```
/stripe:test-cards                    # 顯示最常用測試卡號
/stripe:test-cards declined           # 顯示各種拒絕情境的卡號
/stripe:test-cards 3dsecure           # 顯示 3D Secure 驗證相關卡號
/stripe:test-cards fraud              # 顯示詐欺偵測相關卡號
/stripe:test-cards insufficient_funds # 顯示餘額不足相關卡號
```

### 常用測試卡號快速參考

**所有測試卡號通用：**
- 到期日：任何未來日期（如 12/34）
- CVC：任意 3 位數字（Amex 為 4 位）
- 郵遞區號：任意（視設定而定）

#### 成功付款

| 卡號 | 品牌 | 說明 |
|------|------|------|
| `4242 4242 4242 4242` | Visa | ✓ 成功付款（最常用） |
| `4000 0566 5566 5556` | Visa（簽帳卡） | ✓ 成功簽帳卡付款 |
| `5555 5555 5555 4444` | Mastercard | ✓ 成功付款 |
| `3782 822463 10005` | American Express | ✓ 成功付款 |

#### 3D Secure 驗證

| 卡號 | 說明 |
|------|------|
| `4000 0027 6000 3184` | ⚠️ 需要 3D Secure 驗證 |
| `4000 0025 0000 3155` | ⚠️ 需要 3D Secure 驗證（進行額外身份認證） |
| `4000 0000 0000 3220` | ⚠️ 3D Secure 2 必須驗證 |

#### 付款拒絕

| 卡號 | 拒絕原因 |
|------|----------|
| `4000 0000 0000 0002` | ✗ 一般性拒絕（generic_decline） |
| `4000 0000 0000 9995` | ✗ 餘額不足（insufficient_funds） |
| `4000 0000 0000 0069` | ✗ 卡片過期（expired_card） |
| `4000 0000 0000 0127` | ✗ CVC 錯誤（incorrect_cvc） |
| `4000 0000 0000 0119` | ✗ 處理錯誤（processing_error）—— 可重試 |
| `4000 0000 0000 0259` | ✗ 被盜卡片（stolen_card） |
| `4000 0000 0000 0341` | ✗ 加入黑名單（lost_card） |

#### 詐欺偵測

| 卡號 | 說明 |
|------|------|
| `4100 0000 0000 0019` | ✗ 高風險，觸發 Radar 規則封鎖 |
| `4000 0000 0000 4954` | ✗ 觸發詐欺警告（fraudulent） |

### 生成測試程式碼範例

呼叫 `/stripe:test-cards` 後，若使用者正在撰寫測試程式，可以要求生成對應的測試案例：

```javascript
// Jest 測試範例
describe('付款流程', () => {
  test('成功付款', async () => {
    const paymentMethod = await stripe.paymentMethods.create({
      type: 'card',
      card: {
        number: '4242424242424242',  // 成功付款測試卡
        exp_month: 12,
        exp_year: 2034,
        cvc: '123',
      },
    });

    const result = await createPayment(paymentMethod.id, 1000);
    expect(result.success).toBe(true);
  });

  test('餘額不足時拒絕付款', async () => {
    const paymentMethod = await stripe.paymentMethods.create({
      type: 'card',
      card: {
        number: '4000000000009995',  // 餘額不足測試卡
        exp_month: 12,
        exp_year: 2034,
        cvc: '123',
      },
    });

    const result = await createPayment(paymentMethod.id, 1000);
    expect(result.success).toBe(false);
    expect(result.errorCode).toBe('insufficient_funds');
  });
});
```

### 完整測試卡號文件

更多測試卡號與進階情境（特定國家、特定銀行行為等）：
https://docs.stripe.com/testing.md
