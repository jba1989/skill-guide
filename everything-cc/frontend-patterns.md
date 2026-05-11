# Frontend Patterns（前端開發模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:frontend-patterns`

## 描述功能

提供現代前端開發的設計模式，涵蓋 React 元件設計、狀態管理、資料抓取、效能優化、表單處理、無障礙設計及動畫效果，適用於 React 與 Next.js 專案。

## 設計理念

- **組合優於繼承（Composition Over Inheritance）**：透過 Compound Components 與 Render Props 建立靈活可重用的元件。
- **效能意識**：使用 `useMemo`、`useCallback`、`React.memo`、虛擬化清單（Virtualization）及懶載入（Lazy Loading）減少不必要的重新渲染。
- **型別安全**：所有介面與 Props 皆使用 TypeScript 定義，避免執行期錯誤。
- **無障礙設計**：鍵盤導航、焦點管理、ARIA 屬性一應俱全。

## 使用情境

- 建立 React 元件（組合模式、Props 設計、渲染策略）
- 管理狀態（`useState`、`useReducer`、Zustand、Context）
- 實作資料抓取（SWR、React Query、Server Components）
- 優化效能（memoization、虛擬化、程式碼分割）
- 處理表單（驗證、受控輸入、Zod schema）
- 建立可存取的互動式 UI

## 使用範例

### 複合元件模式（Compound Components）

```typescript
const TabsContext = createContext<TabsContextValue | undefined>(undefined)

export function Tabs({ children, defaultTab }: { children: React.ReactNode, defaultTab: string }) {
  const [activeTab, setActiveTab] = useState(defaultTab)
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      {children}
    </TabsContext.Provider>
  )
}

// 使用
<Tabs defaultTab="overview">
  <TabList>
    <Tab id="overview">概覽</Tab>
    <Tab id="details">詳細</Tab>
  </TabList>
</Tabs>
```

### 自訂 Hook 進行資料抓取

```typescript
export function useQuery<T>(key: string, fetcher: () => Promise<T>) {
  const [data, setData] = useState<T | null>(null)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<Error | null>(null)

  const refetch = useCallback(async () => {
    setLoading(true)
    try {
      const result = await fetcher()
      setData(result)
    } catch (err) {
      setError(err as Error)
    } finally {
      setLoading(false)
    }
  }, [fetcher])

  useEffect(() => { refetch() }, [key])
  return { data, error, loading, refetch }
}
```

### 效能優化：清單虛擬化

```typescript
import { useVirtualizer } from '@tanstack/react-virtual'

export function VirtualMarketList({ markets }: { markets: Market[] }) {
  const parentRef = useRef<HTMLDivElement>(null)
  const virtualizer = useVirtualizer({
    count: markets.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 100,
    overscan: 5
  })

  return (
    <div ref={parentRef} style={{ height: '600px', overflow: 'auto' }}>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: 'relative' }}>
        {virtualizer.getVirtualItems().map(virtualRow => (
          <div key={virtualRow.index} style={{
            position: 'absolute', top: 0, left: 0, width: '100%',
            height: `${virtualRow.size}px`,
            transform: `translateY(${virtualRow.start}px)`
          }}>
            <MarketCard market={markets[virtualRow.index]} />
          </div>
        ))}
      </div>
    </div>
  )
}
```

### 錯誤邊界（Error Boundary）

```typescript
export class ErrorBoundary extends React.Component<
  { children: React.ReactNode },
  { hasError: boolean; error: Error | null }
> {
  state = { hasError: false, error: null }

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error }
  }

  render() {
    if (this.state.hasError) {
      return (
        <div>
          <h2>發生錯誤</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>重試</button>
        </div>
      )
    }
    return this.props.children
  }
}
```
