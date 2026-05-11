# Coding Standards

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:coding-standards`

## 描述功能

適用於 TypeScript、JavaScript、React 和 Node.js 開發的通用程式設計標準、最佳實踐與模式。涵蓋命名慣例、不可變性模式（immutability）、錯誤處理、非同步最佳實踐、型別安全、React 元件設計、API 設計標準、檔案組織，以及效能最佳化（記憶化、懶加載）。

## 設計理念

四個核心品質原則：
1. **可讀性優先**（Readability First）：程式碼被讀的次數遠多於被寫的次數
2. **KISS**（Keep It Simple, Stupid）：最簡單能運作的方案，避免過度設計
3. **DRY**（Don't Repeat Yourself）：提取共用邏輯，建立可重用元件
4. **YAGNI**（You Aren't Gonna Need It）：不先建立尚未需要的功能

**不可變性是最關鍵的規則**：永遠建立新物件，絕不直接修改現有物件。

## 使用情境

- 開始新專案或模組
- 審查程式碼的品質和可維護性
- 重構現有程式碼以遵循慣例
- 制定命名、格式或結構的一致性規範
- 設定 linting、格式化或型別檢查規則
- 為新貢獻者介紹程式設計慣例

## 使用範例

**命名慣例：**

```typescript
// ✅ 描述性命名
const marketSearchQuery = 'election'
const isUserAuthenticated = true
async function fetchMarketData(marketId: string) { }

// ❌ 不清楚的命名
const q = 'election'
const flag = true
async function market(id: string) { }
```

**不可變性模式（嚴格遵循）：**

```typescript
// ✅ 使用展開運算符
const updatedUser = { ...user, name: 'New Name' }
const updatedArray = [...items, newItem]

// ❌ 絕不直接修改
user.name = 'New Name'  // 錯誤
items.push(newItem)     // 錯誤
```

**async/await 最佳實踐（平行執行）：**

```typescript
// ✅ 可以平行的操作要平行執行
const [users, markets, stats] = await Promise.all([
  fetchUsers(), fetchMarkets(), fetchStats()
])

// ❌ 不必要的串行等待
const users = await fetchUsers()
const markets = await fetchMarkets()  // 其實可以平行
```

**React 元件設計：**

```typescript
// ✅ 有型別的函式元件
interface ButtonProps {
  children: React.ReactNode
  onClick: () => void
  disabled?: boolean
}

export function Button({ children, onClick, disabled = false }: ButtonProps) {
  return <button onClick={onClick} disabled={disabled}>{children}</button>
}

// 使用 functional update 更新狀態（避免 stale closure）
setCount(prev => prev + 1)  // ✅
setCount(count + 1)         // ❌ 在非同步場景可能是過期值
```

**程式碼壞味道偵測：**

| 壞味道 | 問題 | 解決方法 |
|--------|------|---------|
| 長函式（>50 行） | 難以理解和測試 | 拆分成更小的函式 |
| 深層巢狀（>4 層） | 難以閱讀 | 使用早期返回（early return） |
| 魔法數字 | 意圖不明確 | 使用命名常數 |
| 使用 `any` 型別 | 失去型別安全 | 定義明確的介面或型別 |

**測試命名標準（AAA 模式）：**

```typescript
test('當沒有市場符合查詢時回傳空陣列', () => {
  // Arrange - 設定
  const query = 'nonexistent'
  // Act - 執行
  const result = searchMarkets(query)
  // Assert - 驗證
  expect(result).toEqual([])
})
```

**JSDoc 用於公開 API：**

```typescript
/**
 * 使用語義相似度搜尋市場。
 * @param query - 自然語言搜尋查詢
 * @param limit - 最大結果數量（預設 10）
 * @returns 依相似度分數排序的市場陣列
 */
export async function searchMarkets(query: string, limit = 10): Promise<Market[]>
```
