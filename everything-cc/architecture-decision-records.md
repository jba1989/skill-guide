# Architecture Decision Records

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:architecture-decision-records`

## 描述功能

在程式碼工作階段中即時擷取架構決策，產生結構化的 ADR（Architecture Decision Record）文件，讓決策記錄與程式碼並存。避免決策只存在於 Slack 討論串、PR 留言或某人的記憶中，讓未來的開發者能理解程式碼庫形成的原因。

## 設計理念

基於 Michael Nygard 提出的輕量 ADR 格式，特別針對 AI 輔助開發環境調整：
- **記錄「為什麼」比記錄「做了什麼」更重要**
- ADR 應在 2 分鐘內可讀完
- 一個 ADR 只記錄一個明確的架構決策
- 必須包含被拒絕的替代方案——未來的開發者需要知道當時考慮過什麼
- 記錄應誠實反映取捨，每個決策都有代價

ADR 的生命週期：`proposed → accepted → deprecated | superseded by ADR-NNNN`

## 使用情境

- 使用者明確說「記錄這個決策」或「ADR 這件事」
- 在重大替代方案（框架、函式庫、模式、資料庫、API 設計）之間做出選擇
- 使用者說「我們決定要...」或「我們用 X 而不用 Y 的原因是...」
- 使用者問「我們為什麼選擇 X？」（查閱現有 ADR）
- 規劃階段討論架構取捨時

## 使用範例

**ADR 文件格式：**

```markdown
# ADR-0001: 使用 Next.js 作為前端框架

**Date**: 2026-05-11
**Status**: accepted
**Deciders**: 開發團隊

## Context
需要選擇前端框架以支援 SSR 和 SEO 需求，同時整合後端 API 路由。

## Decision
採用 Next.js 作為主要前端框架，搭配 App Router 架構。

## Alternatives Considered

### Alternative 1: Nuxt.js
- **Pros**: Vue 生態系，學習曲線低
- **Cons**: 團隊對 React 更熟悉
- **Why not**: 降低切換成本

### Alternative 2: SvelteKit
- **Pros**: 效能優異
- **Cons**: 生態系較小，招募難度高
- **Why not**: 長期維護成本考量

## Consequences
### Positive
- 豐富的 React 生態系可複用
- Vercel 部署整合佳

### Negative
- 較重的客戶端 bundle
```

**ADR 目錄結構：**

```
docs/adr/
├── README.md              # ADR 索引（自動維護）
├── 0001-use-nextjs.md
├── 0002-postgres-over-mongo.md
└── template.md
```

**應記錄的決策類型：**

| 類別 | 範例 |
|------|------|
| 技術選型 | 框架、語言、資料庫、雲端供應商 |
| 架構模式 | 單體 vs 微服務、事件驅動、CQRS |
| API 設計 | REST vs GraphQL、版本策略、認證機制 |
| 資料模型 | Schema 設計、正規化決策、快取策略 |
| 基礎設施 | 部署模型、CI/CD 管線、監控堆疊 |
| 安全 | 認證策略、加密方式、機密管理 |
| 測試 | 測試框架、覆蓋率目標 |

**不應記錄：**
- 瑣碎決策（變數命名、格式化）
- 文章式長篇解釋（超過 10 行的 Context 代表太長）
- 沒有替代方案的 ADR（「就這樣選的」不是合理理由）
