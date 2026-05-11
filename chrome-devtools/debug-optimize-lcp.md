# debug-optimize-lcp（LCP 效能除錯與優化）

> **Plugin：** Chrome DevTools MCP
> **呼叫方式：** `/chrome-devtools-mcp:debug-optimize-lcp` 或 `/debug-optimize-lcp`

## 描述功能

引導開發者使用 Chrome DevTools MCP 工具除錯並優化 LCP（Largest Contentful Paint，最大內容繪製）。LCP 是 Core Web Vitals 的核心指標，衡量頁面主要內容從導覽開始到顯示在視窗內所需的時間，直接影響使用者體驗與搜尋引擎排名。

**LCP 評分標準：**
- 良好：2.5 秒以下
- 需要改善：2.5–4.0 秒
- 差：超過 4.0 秒

## 設計理念

LCP 拆分為四個依序發生、無重疊的子部分：

| 子部分 | 理想佔比 | 測量內容 |
|--------|----------|----------|
| TTFB（首字節時間） | ~40% | 導覽開始 → 收到第一個 HTML 位元組 |
| 資源載入延遲 | <10% | TTFB → 瀏覽器開始載入 LCP 資源 |
| 資源載入時長 | ~40% | 下載 LCP 資源所需時間 |
| 元素渲染延遲 | <10% | LCP 資源下載完成 → LCP 元素渲染 |

核心原則：**延遲子部分（load delay、render delay）應盡可能接近零**。常見陷阱是只優化一個子部分（如壓縮圖片），卻沒意識到真正瓶頸在其他子部分，導致優化效果不彰。

## 使用情境

- 使用者反映頁面載入緩慢，主要圖片或英雄區塊（Hero section）出現太晚
- 需要改善 Core Web Vitals（CWV）分數
- Lighthouse 報告顯示 LCP 評分不佳
- 想了解「最大內容繪製」的瓶頸究竟在哪個階段
- 需要在慢速網路或低效能裝置上測試頁面表現

## 使用範例

### 完整 LCP 除錯流程

**步驟 1：錄製效能追蹤**

```
1. navigate_page → 導覽到目標 URL
2. performance_start_trace（reload: true, autoStop: true）
   → 含頁面重載以捕捉完整載入過程
   → 記錄輸出中的 insight set ID
```

**步驟 2：分析 LCP 洞察**

```
performance_analyze_insight（帶 insight set ID）

重要洞察名稱：
- LCPBreakdown     → 顯示四個子部分的詳細時間
- DocumentLatency  → 伺服器回應時間（影響 TTFB）
- RenderBlocking   → 阻塞渲染的資源
- LCPDiscovery     → LCP 資源是否能被早期發現
```

**步驟 3：識別 LCP 元素**

```
evaluate_script → 使用 references/lcp-snippets.md 中的「Identify LCP Element」片段

輸出包含：
- 元素標籤（tag）
- 資源 URL（url 欄位為空表示是文字型 LCP）
- 原始時間數據
```

**步驟 4：分析網路瀑布**

```
list_network_requests（resourceTypes: ["Image", "Font"]）
→ 找到 LCP 資源請求

get_network_request（帶 LCP 資源的 request ID）
→ 確認：
  - 開始時間：相較第一個資源，起始是否太晚？（→ 資源載入延遲）
  - 持續時間：檔案是否太大或伺服器太慢？（→ 資源載入時長）
```

**步驟 5：常見問題稽核**

```
evaluate_script → 使用「Audit Common Issues」片段檢查：
- 在視窗內的圖片是否使用了 lazy loading
- 是否缺少 fetchpriority="high"
- 是否有阻塞渲染的腳本
```

### 根據瓶頸子部分的優化策略

**消除資源載入延遲（目標 < 10%）**

```html
<!-- 錯誤：透過 JS 或 data-src 載入 LCP 圖片 -->
<img data-src="hero.jpg" class="lazyload">

<!-- 正確：標準 img 標籤，加上 fetchpriority -->
<img src="hero.jpg" fetchpriority="high" alt="Hero Image">

<!-- 或加上 preload link -->
<link rel="preload" fetchpriority="high" as="image" href="hero.jpg">
```

**消除元素渲染延遲（目標 < 10%）**

```
優化方向：
- 內聯關鍵 CSS，延遲載入非關鍵 CSS/JS
- 拆分長任務（Long Task），減少主執行緒阻塞
- 使用 SSR（伺服器端渲染），確保元素存在於初始 HTML 中
```

**縮短資源載入時長（目標 ~40%）**

```
優化方向：
- 改用現代圖片格式（WebP、AVIF）
- 使用 srcset 提供不同尺寸的響應式圖片
- 透過 CDN 提供資源
- 設定 Cache-Control 標頭
- 若 LCP 是文字且等待字型：font-display: swap
```

**降低 TTFB（目標 ~40%）**

```
優化方向：
- 減少重新導向（redirect）次數
- 在 CDN 邊緣快取 HTML
- 確保頁面符合 bfcache（前後快取）條件
```

### 驗證優化效果

```
1. 重新執行追蹤：
   performance_start_trace（reload: true）

2. 再次分析 LCPBreakdown 比較前後差異

3. 模擬真實用戶環境進行驗證：
   emulate（networkConditions: "Fast 3G", cpuThrottlingRate: 4）
   → 實驗室數據與真實世界有差距，慢速設備上的問題特別明顯
```
