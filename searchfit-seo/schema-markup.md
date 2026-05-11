# 結構化資料標記（Schema Markup）

> **Plugin：** SearchFit SEO
> **呼叫方式：** `/searchfit-seo:schema-markup`

## 描述功能

根據頁面內容自動識別適合的 Schema.org 類型，並生成符合規範的 JSON-LD 結構化資料程式碼，協助頁面在 Google 搜尋結果中獲得豐富摘要（Rich Results），如星級評分、常見問題展開、操作步驟、麵包屑導覽等增強顯示效果。

## 設計理念

結構化資料是搜尋引擎與頁面內容溝通的「共同語言」。正確實作 Schema 不僅能讓搜尋引擎更準確理解頁面內容，更能讓頁面在搜尋結果中以視覺豐富的格式呈現，直接提升點擊率（CTR）。本技能嚴格遵守 Google 的 Schema 驗證規則，確保生成的程式碼能通過 Google 的 Rich Results Test，且所有數據均來自頁面實際內容，不會捏造資料。

## 使用情境

- 部落格文章需要加入 Article Schema 以符合 Google News 索引要求
- 電商產品頁面需要 Product + Review Schema 以顯示星級評分
- FAQ 頁面需要 FAQPage Schema 以在搜尋結果中直接展開問答
- 教學文章需要 HowTo Schema 以呈現步驟式的豐富摘要
- 首頁或關於頁面需要 Organization Schema 建立品牌知識圖譜
- 需要加入 BreadcrumbList Schema 改善網站在搜尋結果中的路徑顯示
- 有實體門市的企業需要 LocalBusiness Schema

## 使用範例

**情境一：自動識別並生成 Schema**
```
請讀取這個頁面的內容，判斷適合哪種 Schema 類型，
並生成對應的 JSON-LD 程式碼。
[貼上頁面 HTML 或內容]
```

**情境二：指定 Schema 類型**
```
請為這篇「如何設定 Google Analytics 4」的教學文章
生成 HowTo Schema，包含所有步驟。
```

**情境三：Next.js 整合**
```
請生成這個產品頁面的 Product Schema，
並告訴我如何在 Next.js 的 generateMetadata 函數中整合。
```

## 輸出結果

產出可直接使用的 Schema 程式碼，包含：

- **完整 JSON-LD 程式碼**：包裹在正確的 `<script type="application/ld+json">` 標籤中
- **支援的 Schema 類型**：
  - Organization（品牌/組織）
  - Article / BlogPosting（文章/部落格）
  - Product（產品，含價格與評分）
  - FAQPage（常見問題）
  - HowTo（操作教學）
  - BreadcrumbList（麵包屑導覽）
  - LocalBusiness（在地商家）
  - SoftwareApplication（軟體/SaaS）
  - VideoObject（影片）
- **框架整合說明**：針對 Next.js、純 HTML 或 React 的整合方式
- **驗證提醒**：提示使用 Google Rich Results Test 測試連結進行驗證
- **驗證規則說明**：說明哪些欄位為必填、URL 格式要求及日期格式規範
