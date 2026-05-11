# Backend Patterns

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:backend-patterns`

## 描述功能

後端架構模式與最佳實踐，適用於可擴展的伺服器端應用程式。涵蓋 RESTful API 結構、Repository 模式、Service 層模式、中介軟體（Middleware）、資料庫查詢最佳化（N+1 問題、索引、連線池）、快取策略（Redis、HTTP 快取）、錯誤處理、認證授權、速率限制，以及後台工作佇列，以 Node.js、Express、Next.js API routes 為主要範例。

## 設計理念

後端架構的核心是關注點分離（Separation of Concerns）：
- **Repository 層**：封裝資料存取邏輯，讓業務邏輯不依賴具體儲存機制
- **Service 層**：放置業務邏輯，不直接依賴資料存取細節
- **Middleware**：處理橫切關注點（cross-cutting concerns），如認證、日誌、速率限制

快取設計使用 Cache-Aside 模式：先查快取，未命中再查資料庫，查到後寫入快取。Redis key 使用有意義的前綴（如 `market:{id}`），並設定適當的 TTL。

## 使用情境

- 設計 REST 或 GraphQL API 端點
- 實作 Repository、Service 或 Controller 層
- 最佳化資料庫查詢（N+1、索引、連線池）
- 加入快取（Redis、記憶體快取、HTTP cache headers）
- 設定後台工作或非同步處理
- 為 API 建構錯誤處理和輸入驗證
- 建立中介軟體（認證、日誌、速率限制）

## 使用範例

**Repository 模式：**

```typescript
interface MarketRepository {
  findAll(filters?: MarketFilters): Promise<Market[]>
  findById(id: string): Promise<Market | null>
  create(data: CreateMarketDto): Promise<Market>
  update(id: string, data: UpdateMarketDto): Promise<Market>
  delete(id: string): Promise<void>
}
```

**N+1 問題解決（批次查詢）：**

```typescript
// ❌ 錯誤：N+1 查詢
for (const market of markets) {
  market.creator = await getUser(market.creator_id)  // N 次查詢
}

// ✅ 正確：批次查詢
const creatorIds = markets.map(m => m.creator_id)
const creators = await getUsers(creatorIds)  // 1 次查詢
```

**Redis Cache-Aside 快取：**

```typescript
async function getMarketWithCache(id: string): Promise<Market> {
  const cached = await redis.get(`market:${id}`)
  if (cached) return JSON.parse(cached)

  const market = await db.markets.findUnique({ where: { id } })
  if (!market) throw new Error('Market not found')
  await redis.setex(`market:${id}`, 300, JSON.stringify(market))
  return market
}
```

**指數退避重試：**

```typescript
async function fetchWithRetry<T>(fn: () => Promise<T>, maxRetries = 3): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try { return await fn() }
    catch (error) {
      if (i < maxRetries - 1) {
        await new Promise(resolve => setTimeout(resolve, Math.pow(2, i) * 1000))
      }
    }
  }
  throw lastError!
}
```

**集中式錯誤處理：**

```typescript
class ApiError extends Error {
  constructor(public statusCode: number, message: string) {
    super(message)
  }
}

export function errorHandler(error: unknown): Response {
  if (error instanceof ApiError) {
    return NextResponse.json({ success: false, error: error.message }, { status: error.statusCode })
  }
  if (error instanceof z.ZodError) {
    return NextResponse.json({ success: false, error: 'Validation failed', details: error.errors }, { status: 400 })
  }
  return NextResponse.json({ success: false, error: 'Internal server error' }, { status: 500 })
}
```

**Role-Based Access Control（RBAC）：**

```typescript
const rolePermissions: Record<User['role'], Permission[]> = {
  admin: ['read', 'write', 'delete', 'admin'],
  moderator: ['read', 'write', 'delete'],
  user: ['read', 'write']
}
```
