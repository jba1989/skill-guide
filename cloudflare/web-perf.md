# Web Performance 效能稽核

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:web-perf`

## 描述功能

此 skill 使用 Chrome DevTools MCP 對網頁進行效能分析與稽核。涵蓋的分析面向包含：

- **Core Web Vitals 量測**：LCP（最大內容繪製）、INP（互動到下一次繪製）、CLS（累計版面位移）
- **輔助指標**：FCP（首次內容繪製）、TBT（總封鎖時間）、Speed Index
- **阻塞渲染資源**：識別延遲首次繪製的 CSS/JS
- **網路相依鏈分析**：找出延遲關鍵資源的請求依賴
- **版面位移偵測**：找出導致 CLS 的元素（無尺寸圖片、注入內容、字型替換）
- **快取問題**：缺少或過弱的快取標頭
- **無障礙快照**：ARIA、對比度、焦點管理等可存取性檢測
- **程式碼分析**：框架偵測、Tree-shaking、未使用的 JS/CSS、Polyfill 最佳化

## 設計理念

- **優先驗證再建議**：確認某項資源真的未使用，再建議移除
- **量化影響**：只關注有具體節省估算的問題，忽略 0ms 影響的項目
- **具體指向**：說「壓縮 hero.png（450KB）為 WebP」，而非「最佳化圖片」
- **依優先順序排列**：LCP 200ms 且 CLS 0 的網站已經很優秀，如實說明
- **使用 Chrome DevTools MCP**：所有分析透過 MCP 工具進行，需要 chrome-devtools MCP 伺服器

## 使用情境

- 稽核網頁 Lighthouse 分數
- 調試頁面載入效能
- 優化 Core Web Vitals 以提升 SEO 排名
- 找出渲染阻塞資源
- 分析網路請求瀑布圖
- 排查版面位移問題
- 進行無障礙功能（A11y）快速檢測

## 使用範例

### 前置確認（MCP 工具是否可用）

在開始前確認 chrome-devtools MCP 已設定：

```json
"chrome-devtools": {
  "type": "local",
  "command": ["npx", "-y", "chrome-devtools-mcp@latest"]
}
```

### 完整稽核流程

```
Phase 1: 效能追蹤
  navigate_page(url: "https://example.com")
  performance_start_trace(autoStop: true, reload: true)

Phase 2: Core Web Vitals 分析
  performance_analyze_insight(insightSetId: "<id>", insightName: "LCPBreakdown")
  performance_analyze_insight(insightSetId: "<id>", insightName: "CLSCulprits")
  performance_analyze_insight(insightSetId: "<id>", insightName: "RenderBlocking")

Phase 3: 網路分析
  list_network_requests(resourceTypes: ["Script", "Stylesheet", "Document", "Font", "Image"])
  get_network_request(reqid: <id>)

Phase 4: 無障礙快照
  take_snapshot(verbose: true)

Phase 5: 程式碼分析（僅限可存取原始碼的網站）
  分析框架設定、Tree-shaking、Polyfill
```

### Core Web Vitals 閾值

| 指標 | 良好 | 需改善 | 差 |
|------|------|--------|----|
| TTFB | < 800ms | < 1.8s | > 1.8s |
| FCP | < 1.8s | < 3s | > 3s |
| LCP | < 2.5s | < 4s | > 4s |
| INP | < 200ms | < 500ms | > 500ms |
| TBT | < 200ms | < 600ms | > 600ms |
| CLS | < 0.1 | < 0.25 | > 0.25 |
| Speed Index | < 3.4s | < 5.8s | > 5.8s |

### 輸出格式

1. **Core Web Vitals 摘要**：指標值與評等表格（良好/需改善/差）
2. **主要問題**：依影響程度排序的問題清單（高/中/低）
3. **具體建議**：包含程式碼片段或設定變更的可行建議
4. **程式碼發現**：框架/打包工具、最佳化機會（無法存取原始碼時略過）

## 相關技術

- **Chrome DevTools MCP**：效能分析的核心工具（`chrome-devtools-mcp`）
- **Lighthouse**：整合於 Chrome DevTools 的效能評分引擎
- **Core Web Vitals**：Google 定義的網頁體驗核心指標
- **Webpack / Vite / Rollup / esbuild**：前端打包工具分析
- **Web Accessibility（WCAG AA）**：無障礙對比度標準（一般文字 4.5:1，大文字 3:1）
- **Cache-Control / ETag**：HTTP 快取機制
- **Cloudflare CDN**：可透過 Workers、Cache API 最佳化資源快取與傳輸
