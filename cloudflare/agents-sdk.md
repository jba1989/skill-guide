# Agents SDK

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:agents-sdk`

## 描述功能

此 skill 協助你使用 Cloudflare Agents SDK 建構 AI Agent。這是比 `building-ai-agent-on-cloudflare` 更聚焦於 SDK 本身 API 細節的技能，涵蓋：

- **持久化狀態**：SQLite 支援的狀態管理，自動同步至所有連線的用戶端
- **Callable RPC**：使用 `@callable()` 裝飾器定義可透過 WebSocket 呼叫的方法
- **排程系統**：單次、重複（`scheduleEvery`）、Cron 表達式排程
- **Workflows 整合**：透過 `AgentWorkflow` 執行持久化多步驟背景處理
- **MCP 整合**：連接 MCP 伺服器（MCP Client）或建構 MCP 伺服器（`McpAgent`）
- **Email 處理**：接收並回覆電子郵件的安全路由
- **串流聊天**：`AIChatAgent` 支援可恢復的串流回應（斷線重連後繼續）
- **React Hooks**：`useAgent`、`useAgentChat` 簡化前端整合

## 設計理念

- **優先從文件檢索**：Agents SDK 持續演進，每次實作前先從 `https://github.com/cloudflare/agents/tree/main/docs` 取得最新文件
- **狀態驗證（validateStateChange）**：同步驗證，拋出例外即拒絕更新，確保狀態合法性
- **狀態通知（onStateUpdate）**：非同步通知，狀態持久化後觸發，用於副作用
- **Callable 方法**：`@callable()` 使方法可被用戶端透過 WebSocket 直接呼叫，取代手寫訊息路由
- **建構在 Durable Objects 之上**：每個 Agent 實例是一個獨立的 Durable Object

## 使用情境

- 建構有狀態 AI Agent 或聊天機器人
- 需要持久化工作流程（多步驟、可恢復）
- 建構即時 WebSocket 應用
- 需要排程任務（定時提醒、週期性輪詢）
- 整合 MCP 伺服器或建構 MCP 服務
- 需要電子郵件路由與處理
- 建構具備 React 前端的 Agent 應用

## 使用範例

### 安裝

```bash
npm ls agents  # 確認已安裝
npm install agents  # 若未安裝
```

### Wrangler 設定

```jsonc
{
  "durable_objects": {
    "bindings": [{ "name": "MyAgent", "class_name": "MyAgent" }]
  },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["MyAgent"] }]
}
```

### 完整 Agent 類別

```typescript
import { Agent, routeAgentRequest, callable } from "agents";

type State = { count: number; history: string[] };

export class Counter extends Agent<Env, State> {
  initialState = { count: 0, history: [] };

  // 同步驗證：拋出例外拒絕更新
  validateStateChange(nextState: State, source: Connection | "server") {
    if (nextState.count < 0) throw new Error("Count cannot be negative");
  }

  // 非同步通知：狀態持久化後觸發
  onStateUpdate(state: State, source: Connection | "server") {
    console.log("State updated:", state);
  }

  // Callable RPC 方法：可被用戶端直接呼叫
  @callable()
  increment() {
    this.setState({ ...this.state, count: this.state.count + 1 });
    return this.state.count;
  }

  // 串流 RPC 方法
  @callable({ streaming: true })
  async streamData(res: StreamResponse) {
    for (let i = 0; i < 10; i++) {
      await res.write(`chunk-${i}`);
    }
  }
}

export default {
  fetch: (req, env) =>
    routeAgentRequest(req, env) ?? new Response("Not found", { status: 404 })
};
```

### 路由規則

| Agent 類別 | 連線 URL |
|-----------|---------|
| `Counter` | `/agents/counter/user-123` |
| `ChatRoom` | `/agents/chat-room/lobby` |

### 核心 API 快速參考

| 任務 | API |
|------|-----|
| 讀取狀態 | `this.state.count` |
| 寫入狀態 | `this.setState({ count: 1 })` |
| SQL 查詢 | `` this.sql`SELECT * FROM users WHERE id = ${id}` `` |
| 延遲排程（60 秒後） | `await this.schedule(60, "task", payload)` |
| Cron 排程（每日 9 點） | `await this.schedule("0 9 * * *", "task", payload)` |
| 重複排程（每 30 秒） | `await this.scheduleEvery(30, "poll")` |
| 啟動 Workflow | `await this.runWorkflow("ProcessingWorkflow", params)` |

### React 用戶端整合

```tsx
import { useAgent } from "agents/react";

function App() {
  const [state, setLocalState] = useState({ count: 0 });

  const agent = useAgent({
    agent: "Counter",
    name: "my-instance",
    onStateUpdate: (newState) => setLocalState(newState),
  });

  return (
    <button onClick={() => agent.setState({ count: state.count + 1 })}>
      Count: {state.count}
    </button>
  );
}
```

### 聊天 Agent（串流 + 可恢復）

```typescript
import { AIChatAgent } from "agents";

export class ChatBot extends AIChatAgent<Env> {
  async onChatMessage(message: string) {
    const response = await this.env.AI.run("@cf/meta/llama-3-8b-instruct", {
      messages: [
        { role: "system", content: "You are a helpful assistant." },
        ...this.messages,  // 自動管理歷史對話
        { role: "user", content: message },
      ],
      stream: true,
    });
    return response;  // 串流自動恢復（斷線重連後繼續）
  }
}
```

## 相關技術

- **Cloudflare Workers**：Agent 的執行環境
- **Durable Objects**：Agent 狀態持久化的底層機制
- **Workers AI**：整合 Llama、Mistral 等邊緣 AI 模型
- **Agents SDK**（`agents` npm 套件）：`Agent`、`AIChatAgent`、`McpAgent`、`callable`
- **`agents/react`**：前端 React Hook（`useAgent`、`useAgentChat`）
- **AgentWorkflow**：持久化多步驟工作流程
- **MCP（Model Context Protocol）**：透過 `McpAgent` 建構 MCP 伺服器
- **WebSocket**：Agent 與用戶端之間的即時通訊協定
- **SQLite**（內嵌）：Agent 狀態的底層儲存引擎
