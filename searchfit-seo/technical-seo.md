# 技術性 SEO 稽核（Technical SEO）

> **Plugin：** SearchFit SEO
> **呼叫方式：** `/searchfit-seo:technical-seo`

## 描述功能

深入診斷影響搜尋引擎爬取、索引及排名的技術性問題，涵蓋爬取性（Crawlability）、索引設定、Core Web Vitals 效能指標、行動裝置相容性、HTTPS 安全性、URL 結構以及國際化 SEO 設定，並針對 Next.js / React 等現代前端框架提供框架特定的優化建議。

## 設計理念

技術性 SEO 是所有 SEO 工作的地基。即使內容品質再好、外部連結再多，如果搜尋引擎無法正常爬取和索引頁面，一切都是徒勞。本技能聚焦於找出那些「看不見卻影響重大」的技術問題，並提供明確的修復優先順序，從最嚴重的問題開始解決，確保技術基礎穩固。

## 使用情境

- 網站上線前的技術 SEO 預審，確保搜尋引擎能正確索引
- Core Web Vitals 分數不理想，需要找出效能瓶頸
- 懷疑 robots.txt 設定錯誤，導致重要頁面被封鎖爬取
- 網站遷移（更換網域、改用 HTTPS）後的技術確認
- 發現有頁面無法被 Google 索引，需要排查原因
- Next.js 或 React 專案上線前，審查 Server Component 使用是否正確影響 SEO
- 多語言網站的 hreflang 設定驗證

## 使用範例

**情境一：程式碼庫技術稽核**
```
請審查這個 Next.js 專案的技術 SEO 設定，
重點檢查 robots.txt、sitemap 生成、圖片最佳化和 Server Component 使用。
```

**情境二：效能優化**
```
我的網站 LCP 分數超過 4 秒，Core Web Vitals 不及格，
請幫我找出最主要的效能問題並提供修復建議。
```

**情境三：爬取問題排查**
```
Google Search Console 顯示有幾百個頁面「已探索但未索引」，
請幫我檢查可能的技術原因。
```

## 輸出結果

產出一份分項評分的技術 SEO 稽核報告，各面向均有獨立分數（0-100）：

- **爬取性**：robots.txt 設定、sitemap 完整性、爬取指令衝突問題
- **索引設定**：狀態碼、重複內容、canonical 標籤、重定向設定
- **效能**：Core Web Vitals（LCP < 2.5s、INP < 200ms、CLS < 0.1）、圖片優化、資源壓縮
- **行動裝置**：RWD 設定、觸控目標大小、文字可讀性
- **安全性**：HTTPS 設定、混合內容問題、HSTS 標頭
- **優先修復清單**：按嚴重程度（Critical / High / Medium）排列，每項附帶具體修復方法
