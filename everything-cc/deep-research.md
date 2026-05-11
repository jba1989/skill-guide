# Deep Research

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:deep-research`

## 描述功能

使用 firecrawl 和 exa MCP 工具進行多來源深度網路研究，搜尋網頁、綜合研究結果，並產出附有來源引用的報告。適用於需要從多個來源蒐集證據並綜合成結論的任何研究任務。

## 設計理念

系統性的多步驟研究流程：將主題分解為子問題 → 多來源搜尋 → 深度閱讀關鍵來源 → 綜合並撰寫有引用的報告。每個聲明都需要來源支撐，交叉驗證確保可靠性，清楚區分事實與推論。

## 使用情境

- 使用者想深度研究任何主題
- 競爭分析、技術評估或市場規模估算
- 對公司、投資人或技術進行盡職調查
- 需要從多來源綜合的任何問題
- 使用者說「research」、「deep dive」、「investigate」或「what's the current state of」

## 使用範例

### MCP 需求

至少需要以下其中一個：
- **firecrawl** — `firecrawl_search`、`firecrawl_scrape`、`firecrawl_crawl`
- **exa** — `web_search_exa`、`web_search_advanced_exa`、`crawling_exa`

### 研究工作流程

**步驟 1：了解目標**
詢問 1-2 個快速澄清問題（若使用者說「just research it」則跳過）。

**步驟 2：規劃研究**
將主題分解為 3-5 個子問題。例如：
- 今日 AI 在醫療保健中的主要應用有哪些？
- 已測量哪些臨床結果？
- 有哪些法規挑戰？

**步驟 3：多來源搜尋**
```
firecrawl_search(query: "<子問題關鍵詞>", limit: 8)
web_search_exa(query: "<關鍵詞>", numResults: 8)
web_search_advanced_exa(query: "<關鍵詞>", startPublishedDate: "2025-01-01")
```

**步驟 4：深度閱讀關鍵來源**
對最有價值的 URL 擷取完整內容：
```
firecrawl_scrape(url: "<url>")
crawling_exa(url: "<url>", tokensNum: 5000)
```

**步驟 5：撰寫報告**

```markdown
# [主題]：研究報告
*生成日期：[日期] | 來源數：[N] | 可信度：[高/中/低]*

## 執行摘要
[3-5 句重要發現概述]

## 1. [第一個主要主題]
[附有引用的發現]

## 關鍵要點
- [可行動洞察 1]

## 來源
1. [標題](url) — [一行摘要]
```

### 平行研究（使用子 Agent）

```
同時啟動 3 個研究 Agent：
1. Agent 1：研究子問題 1-2
2. Agent 2：研究子問題 3-4
3. Agent 3：研究子問題 5 + 跨領域主題
```

### 品質規則

1. 每個聲明都需要來源
2. 交叉驗證：只有一個來源說的要標記為未驗證
3. 優先使用過去 12 個月的來源
4. 坦承資訊缺口：找不到好資訊要說明
5. 不編造：不知道就說「找不到足夠資料」
6. 區分事實與推論：清楚標記估算、預測和意見
