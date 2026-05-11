# MCP Server Patterns（MCP 伺服器設計模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:mcp-server-patterns`

## 描述功能

協助使用 Node/TypeScript SDK 建立 MCP（Model Context Protocol）伺服器，涵蓋工具（Tools）、資源（Resources）、提示（Prompts）、Zod 驗證，以及 stdio 與 Streamable HTTP 傳輸的選擇。SDK API 持續演進，建議搭配 Context7 或官方 MCP 文件取得最新 API 簽名。

## 設計理念

- **Schema 優先**：為每個工具定義輸入 Schema，並文件化參數和回傳格式。
- **結構化錯誤**：回傳模型可理解的結構化錯誤訊息，避免原始 Stack Trace。
- **冪等性優先**：工具盡量設計為冪等（Idempotent），使重試安全。
- **工具與傳輸分離**：工具和資源的邏輯獨立於傳輸層，可以輕鬆切換 stdio 或 HTTP。

## 使用情境

- 實作新的 MCP 伺服器
- 新增工具（Tools）或資源（Resources）
- 選擇 stdio 與 HTTP 傳輸方式
- 升級 SDK 版本
- 除錯 MCP 註冊和傳輸問題

## 使用範例

### 核心概念

| 概念 | 說明 | 適用場景 |
|------|------|---------|
| **Tools** | 模型可以呼叫的操作（如搜尋、執行指令） | 需要執行動作的功能 |
| **Resources** | 模型可讀取的唯讀資料（如檔案內容、API 回應） | 提供上下文資訊 |
| **Prompts** | 可參數化的提示模板（在 Claude Desktop 中可直接使用） | 重複使用的互動模式 |
| **Transport** | stdio（本地端）或 Streamable HTTP（遠端） | 依部署環境選擇 |

### 安裝與基本設定

```bash
npm install @modelcontextprotocol/sdk zod
```

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({ name: "my-server", version: "1.0.0" });
```

### 工具註冊（以 Zod 驗證）

```typescript
// 注意：不同 SDK 版本的 API 簽名可能不同
// 某些版本使用位置參數：server.tool(name, description, schema, handler)
// 某些版本使用物件參數：server.tool({ name, description, inputSchema }, handler)
// 請查閱 Context7（搜尋 "MCP"）或官方文件確認當前版本的簽名

// 概念性範例（使用 Zod 進行輸入驗證）
const SearchSchema = z.object({
    query: z.string().describe("搜尋關鍵字"),
    limit: z.number().min(1).max(100).default(10).describe("回傳結果數量"),
});

// 工具處理器
async function searchHandler(args: z.infer<typeof SearchSchema>) {
    const results = await performSearch(args.query, args.limit);
    return { content: [{ type: "text", text: JSON.stringify(results) }] };
}
```

### 傳輸選擇

**stdio（本地端，如 Claude Desktop）：**
- 建立 stdio 傳輸並連接到伺服器
- 確切的 API 因 SDK 版本而異（建構子 vs 工廠函式）
- 查閱官方文件或 Context7 搜尋「MCP stdio server」取得當前模式

**Streamable HTTP（遠端，如 Cursor、雲端）：**
- 使用 Streamable HTTP 作為單一 MCP HTTP 端點（當前規範）
- 僅在需要向後相容時才支援舊版 HTTP/SSE

### 最佳實踐

1. **Schema 優先**：為每個工具和資源定義 Zod Schema
2. **版本固定**：在 `package.json` 中固定 SDK 版本，升級時查閱 Release Notes
3. **速率和成本文件**：工具如果呼叫外部 API，在描述中說明速率限制和費用
4. **結構化錯誤回應**：
   ```typescript
   // 好的：回傳模型可理解的結構化錯誤
   return {
     content: [{ type: "text", text: "搜尋失敗：API 速率限制超出" }],
     isError: true
   };

   // 不良：拋出原始錯誤
   throw new Error(rawStackTrace);
   ```

### 官方 SDK 和資源

- **JavaScript/TypeScript**：`@modelcontextprotocol/sdk`（npm）
- **Context7 查詢**：使用 `query-docs` 搜尋 "MCP" 取得當前 API
- **Go SDK**：官方 Go SDK 在 GitHub（`modelcontextprotocol/go-sdk`）
- **C# SDK**：官方 .NET SDK

> 注意：MCP SDK API 持續演進，本文件的程式碼範例為概念性說明。建議在實作前查閱 Context7 或官方文件確認當前版本的確切 API 簽名。
