# Workers Best Practices

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:workers-best-practices`

## 描述功能

此 skill 協助你撰寫和審查符合生產標準的 Cloudflare Workers 程式碼。涵蓋的面向包含：

- **設定最佳實踐**：`compatibility_date`、`nodejs_compat`、型別生成、Secret 管理
- **請求與回應處理**：串流（Streaming）、`waitUntil` 的正確用法
- **架構模式**：使用 Bindings 而非 REST API、服務 Binding、Queues/Workflows 解耦
- **觀測性（Observability）**：結構化 JSON 日誌、`head_sampling_rate` 設定
- **程式碼模式**：禁止全域請求狀態、確保所有 Promise 都被正確處理
- **資安**：使用 Web Crypto、Secret 管理、時間安全比較
- **常見反模式識別**：找出並修正 14 種典型的 Workers 反模式

## 設計理念

- **優先從文件檢索**：Cloudflare Workers API、型別、設定可能有所更新，每次審查前先取得最新資訊
- **確定性優先**：先檢索再標記問題，不確定時先查文件再提出建議
- **以正確性為核心**：一個正確的簡短範例，勝過一個錯誤的完整範例
- **聚焦開發者常複製的程式碼**：Workers 的範例程式碼會被直接貼入生產環境

## 使用情境

- 撰寫新的 Cloudflare Worker
- 審查現有 Worker 程式碼是否符合最佳實踐
- 設定 `wrangler.jsonc` 設定檔
- 檢查常見的 Workers 反模式（串流、浮動 Promise、全域狀態、Secret、Bindings、觀測性）

## 使用範例

### 設定檢查清單

| 規則 | 說明 |
|------|------|
| compatibility_date | 新專案設為今日；現有專案定期更新 |
| nodejs_compat | 啟用此 flag，許多套件需要 Node.js built-ins |
| wrangler types | 執行 `wrangler types` 生成 Env；不要手寫 binding 介面 |
| Secrets | 使用 `wrangler secret put`，絕對不硬編碼 |
| wrangler.jsonc | 使用 JSONC 格式，新功能僅支援 JSON |

### 常見反模式與修正

| 反模式 | 問題 | 修正方式 |
|--------|------|---------|
| `await response.text()` 於無界資料 | 記憶體耗盡（128MB 限制） | 使用串流處理 |
| 原始碼中硬編碼 Secret | 版本控制洩漏憑證 | 使用 `wrangler secret put` |
| `Math.random()` 用於 Token/ID | 可預測，非加密安全 | 使用 `crypto.randomUUID()` |
| 裸 `fetch()` 無 `await` 或 `waitUntil` | 浮動 Promise，結果被丟棄 | 加上 `await` 或 `ctx.waitUntil()` |
| 模組層級可變變數儲存請求狀態 | 跨請求資料洩漏 | 不使用全域狀態 |
| 在 Worker 內部呼叫 Cloudflare REST API | 多餘的網路跳躍與延遲 | 使用 in-process Bindings |
| `ctx.passThroughOnException()` | 隱藏 Bug，無法除錯 | 使用明確的 try/catch |
| 手寫 `Env` 介面 | 與實際 wrangler 設定不符 | 執行 `wrangler types` |
| 直接字串比較 Secret 值 | 時序側通道攻擊 | 使用 `crypto.subtle.timingSafeEqual` |
| 解構 `ctx`（`const { waitUntil } = ctx`） | 失去 `this` binding，執行時報錯 | 使用 `ctx.waitUntil()` |
| `implements` 平台基礎類別（而非 `extends`） | 失去 `this.ctx`、`this.env` | 改用 `extends DurableObject` |

### 正確的 Worker 結構

```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    try {
      // 使用 streaming 處理大型資料
      const body = request.body;  // 不使用 await response.text()

      // 後台工作使用 waitUntil
      ctx.waitUntil(logToAnalytics(request, env));

      return new Response("OK");
    } catch (error) {
      // 明確的錯誤處理
      console.error(JSON.stringify({ error: error.message, url: request.url }));
      return new Response("Internal Error", { status: 500 });
    }
  },
};
```

### 審查流程

1. 取得最新 best practices 文件與 workers-types
2. 閱讀完整檔案（非僅 diff）
3. 檢查型別（binding 存取、handler 簽章、無 `any`）
4. 檢查設定（compatibility_date、nodejs_compat、observability）
5. 檢查模式（串流、浮動 Promise、全域狀態）
6. 檢查資安（Crypto 使用、Secret 處理、時間安全比較）
7. 執行驗證工具（`npx tsc --noEmit`、lint）

## 相關技術

- **Cloudflare Workers**：邊緣執行環境
- **`@cloudflare/workers-types`**：Workers 型別定義
- **Wrangler**：設定生成與 Secret 管理
- **Web Crypto API**：`crypto.randomUUID()`、`crypto.subtle.timingSafeEqual()`
- **KV / D1 / R2 / Queues**：透過 Bindings 存取的 Cloudflare 服務
- **Hyperdrive**：外部 PostgreSQL/MySQL 連線加速器
- **Durable Objects**：有狀態協調（需載入 `durable-objects` skill）
- **Observability**：Workers 結構化日誌與追蹤
