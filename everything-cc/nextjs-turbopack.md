# Next.js 與 Turbopack

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:nextjs-turbopack`

## 描述功能

提供 Next.js 16+ 與 Turbopack 的使用指南，包含增量打包（Incremental Bundling）、檔案系統快取（FS Caching）、開發效能優化，以及 Turbopack 與 webpack 的選用時機。Turbopack 是以 Rust 編寫的增量打包工具，大幅提升開發伺服器啟動速度與熱更新（HMR）效率。

## 設計理念

- Next.js 16+ 預設在本機開發使用 Turbopack
- 透過檔案系統快取讓重啟速度大幅提升（大型專案可達 5-14 倍）
- 生產環境打包行為依版本而異，應以官方文件為準
- 僅在遇到 Turbopack bug 或需要 webpack 專屬外掛時才切換回 webpack

## 使用情境

- 開發或除錯 Next.js 16+ 應用程式
- 診斷開發伺服器啟動過慢或 HMR 效能問題
- 優化生產環境的打包大小
- 評估是否使用 Bundle Analyzer 找出體積過大的相依套件

## 使用範例

### 基本指令

```bash
# 啟動開發伺服器（預設使用 Turbopack）
next dev

# 建置生產版本
next build

# 啟動生產伺服器
next start

# 停用 Turbopack，改用 webpack（僅在需要時使用）
next dev --webpack
```

### 最佳實踐

- 保持在 Next.js 16.x 最新穩定版本，以確保 Turbopack 和快取行為的穩定性
- 若開發速度緩慢，確認使用的是預設的 Turbopack，並檢查快取是否被不必要地清除
- 遇到生產打包大小問題時，使用官方 Bundle Analyzer 工具進行分析
- 優先使用 App Router 和 Server Components

### 判斷 Turbopack vs webpack 時機

| 情況 | 建議 |
|------|------|
| 日常開發 | Turbopack（預設） |
| 遇到 Turbopack bug | 切換至 webpack |
| 依賴 webpack 專屬外掛 | 切換至 webpack |
| 大型專案追求快速開發 | Turbopack |
