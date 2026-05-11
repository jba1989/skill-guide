# API Design

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:api-design`

## 描述功能

提供設計一致且對開發者友善的 REST API 的慣例與最佳實踐。涵蓋資源命名、HTTP 方法語意、狀態碼使用、分頁（offset-based 與 cursor-based）、過濾排序、認證授權、速率限制（rate limiting）與 API 版本策略。並提供 TypeScript（Next.js）、Python（Django REST Framework）、Go（net/http）的實作範例。

## 設計理念

好的 API 設計讓消費端不需要猜測，關鍵原則：
- **資源是名詞，複數小寫 kebab-case**，URL 中不放動詞
- **正確使用 HTTP 狀態碼**，不用 200 回應所有事
- **一致的錯誤格式**，包含機器可讀的 code 與人類可讀的 message
- **分頁使用 cursor-based**（大型資料集）或 offset-based（小型資料集）
- **版本策略以 URL 路徑版本為主**（如 `/api/v1/`），清晰且易於快取

## 使用情境

- 設計新的 API 端點
- 審查現有的 API 合約
- 新增分頁、過濾或排序功能
- 為 API 實作錯誤處理
- 規劃 API 版本控制策略
- 建立對外公開或合作夥伴用的 API

## 使用範例

**URL 結構：**

```
GET    /api/v1/users
GET    /api/v1/users/:id
POST   /api/v1/users
PUT    /api/v1/users/:id
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id
GET    /api/v1/users/:id/orders    # 子資源關聯
POST   /api/v1/orders/:id/cancel   # 動作（謹慎使用動詞）
```

**統一的回應格式：**

```json
// 成功回應（單一資源）
{ "data": { "id": "abc-123", "email": "alice@example.com" } }

// 集合回應（含分頁）
{
  "data": [...],
  "meta": { "total": 142, "page": 1, "per_page": 20, "total_pages": 8 },
  "links": { "self": "...", "next": "...", "last": "..." }
}

// 錯誤回應
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [{ "field": "email", "message": "Must be a valid email", "code": "invalid_format" }]
  }
}
```

**Cursor-based 分頁（大型資料集推薦）：**

```
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20
```

**版本控制策略：**

1. 從 `/api/v1/` 開始，需要時才新增版本
2. 最多維護 2 個活躍版本（當前版 + 前一版）
3. 廢棄公告提前 6 個月（公開 API）
4. 加入 `Sunset` header 明示廢棄日期
5. 非破壞性變更（新增欄位、新增端點）不需要新版本

**速率限制 Headers：**

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000

# 超出限制時
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

**發布端點前的檢查清單：**
- URL 遵循命名慣例（複數、kebab-case、無動詞）
- 使用正確的 HTTP 方法
- 回傳適當的狀態碼
- 輸入使用 schema 驗證（Zod、Pydantic）
- 錯誤格式一致
- 列表端點實作分頁
- 認證與授權已設定
- 速率限制已配置
- 回應未洩露內部細節（堆疊追蹤、SQL 錯誤）
