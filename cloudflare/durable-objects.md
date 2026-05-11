# Durable Objects

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:durable-objects`

## 描述功能

此 skill 協助你建立與審查 Cloudflare Durable Objects（DO）程式碼。Durable Objects 是 Cloudflare 提供的有狀態邊緣計算服務，每個 DO 實例擁有：

- **單一執行緒保證**：同一時間只有一個請求在執行，不需要額外的鎖定機制
- **SQLite 儲存**：內嵌 SQLite 資料庫，支援完整 SQL 查詢
- **RPC 方法**：透過直接方法呼叫進行 Worker 到 DO 的通訊
- **Alarms（定時器）**：每個 DO 實例可設定一個定時器，用於排程工作
- **WebSocket 支援**：處理長連線的即時通訊
- **Vitest 測試**：使用 `@cloudflare/vitest-pool-workers` 進行單元與整合測試

## 設計理念

- **以協調原子為建模單位**：每個聊天室、遊戲、用戶對應一個 DO，不是用一個全域 DO 處理所有請求
- **SQLite 優先**：使用 `new_sqlite_classes` 設定，獲得完整 SQL 能力
- **持久化優先於快取**：先寫入儲存，再更新記憶體狀態，確保崩潰後資料完整
- **RPC 優於 fetch()**：`compatibility_date >= 2024-04-03` 後，使用 RPC 方法而非 HTTP handler
- **建構子初始化**：只在建構子中使用 `blockConcurrencyWhile()` 進行 Schema 初始化

## 使用情境

- 建構聊天室、多人遊戲、協作文件等需要協調的應用
- 實作強一致性需求，如庫存管理、訂位系統、回合制遊戲
- 每個實體需要獨立儲存的多租戶 SaaS
- 需要持久連線的 WebSocket 即時通知系統
- 每個實體需要獨立排程工作（如訂閱續費、遊戲逾時）
- 審查現有 DO 程式碼的最佳實踐

## 使用範例

### Wrangler 設定

```jsonc
{
  "durable_objects": {
    "bindings": [{ "name": "MY_DO", "class_name": "MyDurableObject" }]
  },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["MyDurableObject"] }]
}
```

### 基本 Durable Object

```typescript
import { DurableObject } from "cloudflare:workers";

export class MyDurableObject extends DurableObject<Env> {
  constructor(ctx: DurableObjectState, env: Env) {
    super(ctx, env);
    // 建構子中初始化 Schema（只在此處使用 blockConcurrencyWhile）
    ctx.blockConcurrencyWhile(async () => {
      this.ctx.storage.sql.exec(`
        CREATE TABLE IF NOT EXISTS items (
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          data TEXT NOT NULL
        )
      `);
    });
  }

  async addItem(data: string): Promise<number> {
    const result = this.ctx.storage.sql.exec<{ id: number }>(
      "INSERT INTO items (data) VALUES (?) RETURNING id",
      data
    );
    return result.one().id;
  }

  async getItems(): Promise<Array<{ id: number; data: string }>> {
    return this.ctx.storage.sql.exec<{ id: number; data: string }>(
      "SELECT * FROM items"
    ).toArray();
  }
}
```

### 從 Worker 呼叫 DO

```typescript
export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    // 使用 getByName 確保相同輸入路由到相同實例
    const stub = env.MY_DO.getByName("my-instance");
    const id = await stub.addItem("hello");
    return Response.json({ id });
  },
};
```

### Stub 建立方式

```typescript
// 確定性路由（推薦）
const stub = env.MY_DO.getByName("room-123");

// 從已儲存的 ID 字串還原
const id = env.MY_DO.idFromString(storedIdString);
const stub = env.MY_DO.get(id);

// 建立全新唯一 ID（需外部儲存對應關係）
const id = env.MY_DO.newUniqueId();
const stub = env.MY_DO.get(id);
```

### Alarm（定時器）

```typescript
// 設定 60 秒後觸發（會覆蓋現有定時器）
await this.ctx.storage.setAlarm(Date.now() + 60_000);

// 定時器處理函式
async alarm(): Promise<void> {
  // 執行排程工作
  // 可選擇重新設定下一次定時
  await this.ctx.storage.setAlarm(Date.now() + 60_000);
}

// 取消定時器
await this.ctx.storage.deleteAlarm();
```

### KV 儲存操作

```typescript
// 寫入（非同步）
await this.ctx.storage.put("key", value);

// 讀取（非同步）
const val = await this.ctx.storage.get<MyType>("key");

// SQL（同步）
this.ctx.storage.sql.exec("INSERT INTO t (c) VALUES (?)", value);
const rows = this.ctx.storage.sql.exec<Row>("SELECT * FROM t").toArray();
```

### 測試

```typescript
import { env } from "cloudflare:test";
import { describe, it, expect } from "vitest";

describe("MyDO", () => {
  it("should add items", async () => {
    const stub = env.MY_DO.getByName("test");
    const result = await stub.addItem("test");
    expect(result).toBe(1);
  });
});
```

### 反模式（絕對避免）

- 用單一全域 DO 處理所有請求（瓶頸）
- 在每個請求中使用 `blockConcurrencyWhile()`（降低吞吐量）
- 只將重要狀態存在記憶體（DO 被驅逐或崩潰後遺失）
- 在相關儲存寫入之間使用 `await`（破壞原子性）
- 在 `blockConcurrencyWhile()` 中跨越 `fetch()` 或外部 I/O

## 相關技術

- **Cloudflare Workers**：DO 的呼叫者環境
- **SQLite**（內嵌）：DO 的主要儲存方式（`ctx.storage.sql`）
- **KV 儲存**（`ctx.storage`）：DO 的鍵值儲存替代方案
- **WebSocket**：DO 支援持久 WebSocket 連線
- **Vitest**（`@cloudflare/vitest-pool-workers`）：DO 測試框架
- **Wrangler**：設定 DO bindings 與 migrations
- **Agents SDK**：建構在 Durable Objects 之上的高階 AI Agent 框架
