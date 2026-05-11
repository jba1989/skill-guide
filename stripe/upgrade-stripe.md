# upgrade-stripe（Stripe API 版本升級指南）

> **Plugin：** Stripe
> **呼叫方式：** `/stripe:upgrade-stripe` 或 `/upgrade-stripe`

## 描述功能

提供升級 Stripe API 版本、伺服器端 SDK、Stripe.js 前端函式庫，以及 iOS/Android/React Native 行動端 SDK 的完整指南。涵蓋版本類型說明、升級步驟、測試方法，以及各語言的具體程式碼範例。

最新 Stripe API 版本：**2026-04-22.dahlia**

## 設計理念

Stripe 採用「日期命名 + 代號」的 API 版本管理方式（如 `2026-04-22.dahlia`），讓開發者能夠以自己的節奏逐步採用新版本，而不必一次性切換。核心原則是**在程式碼中明確指定 API 版本**，而非依賴帳號的預設版本，確保行為可預測且可重現。

Stripe.js 採用「長青（Evergreen）」模型，每半年發布一個主要版本（Acacia、Basil、Clover、Dahlia），每個版本自動對應特定 API 版本，無法手動覆蓋。

## 使用情境

- 需要將現有專案升級到最新的 Stripe API 版本
- 更新伺服器端 SDK 套件版本（stripe-node、stripe-python、stripe-ruby 等）
- 從 Stripe.js v3 遷移到新的版本命名系統（Acacia/Basil/Clover/Dahlia）
- 升級 iOS 或 Android Stripe SDK
- 在不影響生產環境的情況下，測試新 API 版本的相容性

## 使用範例

### 伺服器端 SDK 升級

**動態型別語言（Node.js / Python / Ruby / PHP）**

```javascript
// Node.js：全域設定版本
const stripe = require('stripe')('sk_test_xxx', {
  apiVersion: '2026-04-22.dahlia',
});

// 或單一請求覆蓋版本
const customer = await stripe.customers.create(
  { email: 'customer@example.com' },
  { apiVersion: '2026-04-22.dahlia' }
);
```

```python
# Python：全域設定
import stripe
stripe.api_version = '2026-04-22.dahlia'

# 單一請求覆蓋
stripe.Customer.create(
  email="customer@example.com",
  stripe_version='2026-04-22.dahlia'
)
```

```ruby
# Ruby：全域設定
Stripe.api_version = '2026-04-22.dahlia'
```

**靜態型別語言（Java / Go / .NET）**

```
注意：靜態型別語言的 SDK 版本與 API 版本緊密綁定。
不要手動設定不同的 API 版本——可能導致回應物件與 SDK 型別不匹配。
正確做法：升級 SDK 套件版本來獲得新 API 版本。
```

### Stripe.js 升級

**各版本對應關係**

| Stripe.js 版本 | API 版本 |
|----------------|----------|
| Dahlia | 2026-04-22.dahlia |
| Clover | 2025-xx-xx.clover |
| Basil | 2025-08-27.basil |
| Acacia | 2024-12-18.acacia |

**透過 Script Tag 載入**

```html
<!-- 使用 Dahlia 版本 -->
<script src="https://js.stripe.com/dahlia/stripe.js"></script>

<!-- 舊版 v3（Stripe 繼續支援，無需立即升級）-->
<script src="https://js.stripe.com/v3/"></script>
```

**透過 npm 安裝**

```bash
# 安裝最新版本
npm install @stripe/stripe-js

# 主要版本對應特定 Stripe.js 版本
# 查閱 npm 頁面確認版本對應關係
```

**從 v3 遷移步驟**

```
1. 確認目前程式碼使用的 API 版本
2. 查閱 Changelog 確認 v3 到目標版本間的所有重大變更
3. 考慮先逐步更新 API 版本，再切換 Stripe.js 版本
4. 注意：Stripe 繼續長期支援 v3，不必急著遷移
```

### 行動端 SDK 升級

**iOS / Android SDK（語意化版本）**

```
版本號格式：MAJOR.MINOR.PATCH
- MAJOR：有重大 API 變更
- MINOR：新功能（向後相容）
- PATCH：錯誤修復（向後相容）

新功能和修復只在最新的 MAJOR 版本上發布。
建議定期升級以獲得改善。
```

**React Native SDK（0.x.y 格式）**

```
注意：React Native SDK 使用不同的版本規則：
- 次要版本（x）：包含重大變更 AND 新功能
- 修補版本（y）：只包含關鍵錯誤修復

升級次要版本前，務必詳閱 Changelog。
```

### 測試新 API 版本（不影響生產環境）

```bash
# 使用 Stripe-Version 標頭測試新版本
curl https://api.stripe.com/v1/customers \
  -u sk_test_xxx: \
  -H "Stripe-Version: 2026-04-22.dahlia"
```

```javascript
// 在程式碼中測試新版本
const stripe = require('stripe')('sk_test_xxx', {
  apiVersion: '2026-04-22.dahlia'  // 測試新版本
});
```

### 升級完整檢查清單

```
1. 查閱 API Changelog：
   https://docs.stripe.com/changelog.md
   → 確認目前版本到目標版本之間的所有重大變更

2. 查閱升級指南：
   https://docs.stripe.com/upgrades.md

3. 更新 SDK 套件版本：
   npm update stripe
   pip install --upgrade stripe
   bundle update stripe

4. 更新 Stripe 客戶端初始化中的 apiVersion 參數

5. 使用 Stripe-Version 標頭測試整合相容性

6. 更新 Webhook 處理器以處理新的事件結構
   → Webhook 應能安全處理未知事件類型（留空或 log）

7. 更新 Stripe.js（若有需要）

8. 更新行動端 SDK（若有需要）

9. 確認資料庫中儲存 Stripe 物件 ID 的欄位：
   → 支援最多 255 字元
   → 使用區分大小寫的排序規則（case-sensitive collation）
```
