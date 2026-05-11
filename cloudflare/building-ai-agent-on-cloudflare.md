# Building AI Agent on Cloudflare

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:building-ai-agent-on-cloudflare`

## 描述功能

此 skill 協助你在 Cloudflare 上使用 Agents SDK 建構 AI agent。涵蓋範圍包含：

- **狀態管理**：透過 SQLite 持久化 agent 狀態，並自動同步至所有連線的用戶端
- **即時 WebSocket 通訊**：處理 WebSocket 連線、訊息收發與斷線重連
- **排程任務**：支援延遲執行、指定時間、或 cron 表達式形式的排程
- **工具呼叫（Tool Calling）**：整合外部 API 與 Workers AI 模型
- **聊天 Agent**：透過 `AIChatAgent` 建構具備對話歷史管理與串流回應的聊天機器人
- **生產部署**：產生可部署至 Cloudflare Workers 的完整 agent 程式碼

## 設計理念

- **優先從文件檢索**：Agents SDK 持續更新，優先向 Cloudflare 官方文件查詢最新 API，而非依賴預訓練知識
- **每個 agent 擁有獨立實例**：每位使用者或 session 擁有獨立的 Durable Object 實例，實現水平擴展
- **狀態即真相（State as Source of Truth）**：`setState()` 同時完成持久化與即時同步，確保所有用戶端狀態一致
- **邊緣執行**：Agent 運行在 Cloudflare 全球邊緣節點，降低延遲

## 使用情境

- 需要建構 AI 聊天機器人或對話 agent
- 需要具備狀態保持的即時 AI 互動（跨請求、跨重連）
- 使用 Cloudflare Agents SDK 開發
- 需要排程定時任務或背景 AI 工作
- 需要基於 WebSocket 的 AI 通訊
- 建構多用戶共用同一 agent 實例的協作功能

## 使用範例

### 快速建立 Agent 專案

```bash
npm create cloudflare@latest -- my-agent --template=cloudflare/agents-starter
cd my-agent
npm start
```

### 基本 Agent 結構

```typescript
import { Agent, Connection } from "agents";

interface State {
  messages: Array<{ role: string; content: string }>;
}

export class MyAgent extends Agent<Env, State> {
  initialState: State = { messages: [] };

  async onConnect(connection: Connection) {
    // 用戶端連線時，發送歷史對話
    connection.send(JSON.stringify({ type: "welcome", history: this.state.messages }));
  }

  async onMessage(connection: Connection, message: string) {
    const data = JSON.parse(message);
    if (data.type === "chat") {
      // 呼叫 Workers AI
      const response = await this.env.AI.run("@cf/meta/llama-3-8b-instruct", {
        messages: [...this.state.messages, { role: "user", content: data.content }],
      });
      // 更新狀態（自動持久化並同步至所有用戶端）
      this.setState({
        messages: [
          ...this.state.messages,
          { role: "user", content: data.content },
          { role: "assistant", content: response.response },
        ],
      });
    }
  }
}
```

### 排程任務

```typescript
// 延遲 1 小時後執行
await this.schedule(3600, "sendReminder", { message: "記得回覆！" });

// 每天早上 9 點執行
await this.schedule("0 9 * * *", "dailyReport", {});
```

### React Hook 整合

```tsx
import { useAgent } from "agents/react";

function Chat() {
  const { state, send, connected } = useAgent({ agent: "my-agent", name: userId });
  return (
    <div>
      {state.messages.map((msg, i) => <div key={i}>{msg.role}: {msg.content}</div>)}
    </div>
  );
}
```

### Wrangler 設定

```jsonc
{
  "name": "my-agent",
  "main": "src/index.ts",
  "compatibility_date": "2024-12-01",
  "ai": { "binding": "AI" },
  "durable_objects": {
    "bindings": [{ "name": "MyAgent", "class_name": "MyAgent" }]
  },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["MyAgent"] }]
}
```

## 相關技術

- **Cloudflare Workers**：Agent 的執行環境
- **Durable Objects**：提供 Agent 的狀態持久化與單一執行緒保證
- **Workers AI**：邊緣 AI 推論，支援 Llama、Mistral 等模型
- **Agents SDK**（`agents` npm 套件）：核心框架，提供 `Agent`、`AIChatAgent`、`routeAgentRequest` 等 API
- **WebSocket**：即時雙向通訊協定
- **SQLite**（內嵌於 Durable Objects）：Agent 狀態儲存
- **React hooks**（`agents/react`）：前端整合
