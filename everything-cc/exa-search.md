# Exa Search

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:exa-search`

## 描述功能

透過 Exa MCP 伺服器進行神經網路搜尋，支援網頁內容、程式碼、公司和人員研究。Exa 使用語義搜尋而非關鍵字比對，能更精準地理解搜尋意圖，特別適合技術文件和程式碼範例的搜尋。

## 設計理念

Exa 的神經搜尋引擎理解語義而非單純比對關鍵字，因此對於技術問題、程式碼搜尋和概念性查詢特別有效。搭配 `deep-research` skill 使用可獲得最佳的研究覆蓋率（Exa 做神經搜尋，firecrawl 做全頁面爬取）。

## 使用情境

- 使用者需要當前的網路資訊或新聞
- 搜尋程式碼範例、API 文件或技術參考資料
- 研究公司、競爭對手或市場參與者
- 尋找某領域的專業人士或相關人員
- 為任何開發任務進行背景研究
- 使用者說「search for」、「look up」、「find」或「what's the latest on」

## 使用範例

### MCP 設定

在 `~/.claude.json` 中加入：
```json
"exa-web-search": {
  "command": "npx",
  "args": ["-y", "exa-mcp-server"],
  "env": { "EXA_API_KEY": "YOUR_EXA_API_KEY_HERE" }
}
```

在 [exa.ai](https://exa.ai) 取得 API 金鑰。

### 核心工具

**`web_search_exa`** — 一般網路搜尋
```
web_search_exa(query: "latest AI developments 2026", numResults: 5)
```

| 參數 | 類型 | 預設值 | 說明 |
|------|------|--------|------|
| `query` | string | 必填 | 搜尋查詢 |
| `numResults` | number | 8 | 結果數量 |
| `type` | string | `auto` | 搜尋模式 |
| `livecrawl` | string | `fallback` | 需要時優先即時爬取 |
| `category` | string | 無 | 選填焦點（如 `company`、`research paper`） |

**`get_code_context_exa`** — 程式碼搜尋
```
get_code_context_exa(query: "Python asyncio patterns", tokensNum: 3000)
```

### 使用模式

**快速查詢：**
```
web_search_exa(query: "Node.js 22 new features", numResults: 3)
```

**程式碼研究：**
```
get_code_context_exa(query: "Rust error handling patterns Result type", tokensNum: 3000)
```

**公司或人員研究：**
```
web_search_exa(query: "Vercel funding valuation 2026", numResults: 3, category: "company")
web_search_exa(query: "site:linkedin.com/in AI safety researchers Anthropic", numResults: 5)
```

**技術深度研究：**
```
web_search_exa(query: "WebAssembly component model status and adoption", numResults: 5)
get_code_context_exa(query: "WebAssembly component model examples", tokensNum: 4000)
```

### 使用技巧

- 使用 `web_search_exa` 取得當前資訊、公司查詢和廣泛探索
- 使用 `site:`、引號短語和 `intitle:` 等搜尋運算符縮小結果
- 較低的 `tokensNum`（1000-2000）適合聚焦的程式碼片段，較高（5000+）適合全面的情境
- 需要 API 用法或程式碼範例（而非一般網頁）時使用 `get_code_context_exa`

### 相關技能

- `deep-research` — 使用 firecrawl + exa 的完整研究工作流程
- `market-research` — 商業導向的研究與決策框架
