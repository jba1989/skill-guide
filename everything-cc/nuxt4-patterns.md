# Nuxt 4 模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:nuxt4-patterns`

## 描述功能

提供 Nuxt 4 應用程式的開發模式與最佳實踐，涵蓋 SSR 水合安全（Hydration Safety）、效能優化、路由規則（Route Rules）、延遲載入（Lazy Loading），以及使用 `useFetch`、`useAsyncData` 進行 SSR 安全的資料取得。

## 設計理念

- 確保伺服器端渲染（SSR）與客戶端水合（Hydration）產生一致的 DOM
- 資料取得應透過 Nuxt 的組合式函數，避免重複請求
- 依路由特性選擇最適合的渲染策略（prerender、SWR、ISR、CSR）
- 延遲載入非關鍵元件以提升首次載入效能

## 使用情境

- SSR 水合不一致（伺服器 HTML 與客戶端狀態不符）
- 需要針對不同路由設定渲染策略（prerender、SWR、ISR、CSR）
- 效能優化工作（延遲載入、延遲水合、Payload 大小）
- 使用 `useFetch`、`useAsyncData` 或 `$fetch` 進行頁面或元件資料取得
- 與路由參數、中間件或 SSR/客戶端差異相關的路由問題

## 使用範例

### 資料取得

```typescript
const route = useRoute()

// SSR 安全的資料取得（推薦）
const { data: article, status, error, refresh } = await useAsyncData(
  () => `article:${route.params.slug}`,
  () => $fetch(`/api/articles/${route.params.slug}`),
)

// 非關鍵資料使用延遲載入
const { data: comments } = await useFetch(`/api/articles/${route.params.slug}/comments`, {
  lazy: true,
  server: false,
})
```

### 路由規則設定

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  routeRules: {
    '/': { prerender: true },          // 靜態預渲染
    '/products/**': { swr: 3600 },     // 背景重新驗證快取
    '/blog/**': { isr: true },         // 增量靜態再生
    '/admin/**': { ssr: false },        // 客戶端渲染
    '/api/**': { cache: { maxAge: 60 * 60 } },
  },
})
```

### 延遲載入元件

```vue
<template>
  <!-- 條件式延遲載入 -->
  <LazyRecommendations v-if="showRecommendations" />
  <!-- 可見時才水合 -->
  <LazyProductGallery hydrate-on-visible />
</template>
```

### 水合安全注意事項

```typescript
// 錯誤：在 SSR 渲染中使用瀏覽器 API
const id = Math.random() // 不一致！

// 正確：移至 onMounted 或使用 ClientOnly
onMounted(() => {
  const id = Math.random() // 僅在客戶端執行
})
```

### 審查清單

- 第一次 SSR 渲染與客戶端水合後的 Markup 相同
- 頁面資料使用 `useFetch` 或 `useAsyncData`，而非頂層 `$fetch`
- 非關鍵資料採延遲載入並有明確的載入狀態 UI
- 路由規則符合頁面的 SEO 和即時性需求
- 重型互動元件採延遲載入或延遲水合
