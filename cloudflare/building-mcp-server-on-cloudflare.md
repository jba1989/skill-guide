# Building MCP Server on Cloudflare

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:building-mcp-server-on-cloudflare`

## 描述功能

此 skill 協助你在 Cloudflare Workers 上建構遠端 MCP（Model Context Protocol）伺服器。主要功能包含：

- **工具定義（Tools）**：使用 `server.tool()` 定義 MCP 客戶端可呼叫的函式，支援 Zod 參數驗證
- **OAuth 驗證**：整合 GitHub、Google、Auth0、Stytch、WorkOS 等 OAuth 2.0 提供者，保護 MCP 端點
- **生產部署**：將 MCP 伺服器部署至 Cloudflare Workers，透過全球邊緣節點提供服務
- **Cloudflare 資源存取**：在 MCP 工具中存取 D1、KV、R2 等 Cloudflare bindings
- **無驗證公開伺服器**：快速建立不需驗證的公開 MCP 伺服器

## 設計理念

- **優先從文件檢索**：MCP SDK 與 Cloudflare 整合持續演進，優先查詢官方最新文件
- **協議標準化**：遵循 Model Context Protocol 規範，確保與所有 MCP 客戶端相容
- **Zod 驗證**：所有工具參數必須使用 Zod schema 驗證，保證型別安全
- **無狀態工具**：每個工具呼叫應保持冪等性，避免副作用
- **彈性認證**：支援公開與 OAuth 保護兩種部署模式

## 使用情境

- 想要建立可被 Claude Desktop 或其他 MCP 客戶端呼叫的遠端工具伺服器
- 需要將現有 API 或 Cloudflare 資源（D1 資料庫、KV 儲存）暴露為 MCP 工具
- 需要為 MCP 端點加入 OAuth 驗證保護
- 在 Cloudflare Workers 上部署 MCP 基礎設施
- 開發需要呼叫外部 API 的 AI 工具整合

## 使用範例

### 快速建立（無驗證）

```bash
npm create cloudflare@latest -- my-mcp-server \
  --template=cloudflare/ai/demos/remote-mcp-authless
cd my-mcp-server
npm start
# 伺服器運行於 http://localhost:8788/mcp
```

### 定義 MCP 工具

```typescript
import { McpAgent } from "agents/mcp";
import { z } from "zod";

export class MyMCP extends McpAgent {
  server = new Server({ name: "my-mcp", version: "1.0.0" });

  async init() {
    // 基本計算工具
    this.server.tool(
      "add",
      { a: z.number(), b: z.number() },
      async ({ a, b }) => ({
        content: [{ type: "text", text: String(a + b) }],
      })
    );

    // 呼叫外部 API 的工具
    this.server.tool(
      "get_weather",
      { city: z.string() },
      async ({ city }) => {
        const response = await fetch(`https://api.weather.com/${city}`);
        const data = await response.json();
        return { content: [{ type: "text", text: JSON.stringify(data) }] };
      }
    );
  }
}
```

### 存取 Cloudflare Bindings

```typescript
export class MyMCP extends McpAgent<Env> {
  async init() {
    this.server.tool("query_db", { sql: z.string() }, async ({ sql }) => {
      const result = await this.env.DB.prepare(sql).all();
      return { content: [{ type: "text", text: JSON.stringify(result) }] };
    });
  }
}
```

### 部署與連接

```bash
npx wrangler deploy
```

在 Claude Desktop 設定檔中加入：

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["mcp-remote", "https://my-mcp.workers.dev/mcp"]
    }
  }
}
```

### Wrangler 設定

```toml
name = "my-mcp-server"
main = "src/index.ts"
compatibility_date = "2024-12-01"

[durable_objects]
bindings = [{ name = "MCP", class_name = "MyMCP" }]

[[migrations]]
tag = "v1"
new_classes = ["MyMCP"]
```

## 相關技術

- **Model Context Protocol（MCP）**：AI 工具整合的標準協定
- **Cloudflare Workers**：MCP 伺服器的執行環境
- **Durable Objects**：提供 McpAgent 的狀態持久化
- **Agents SDK**（`agents/mcp`）：`McpAgent` 基礎類別
- **Zod**：工具參數的型別驗證
- **OAuth 2.0**：支援 GitHub、Google、Auth0 等驗證提供者
- **D1、KV、R2**：可在 MCP 工具中存取的 Cloudflare 儲存服務
- **MCP Inspector**：本地測試工具（`npx @modelcontextprotocol/inspector`）
