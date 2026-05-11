# 團隊建構器

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:team-builder`

## 描述功能

互動式的 Agent 選擇器，用於按需組合和派遣平行 Agent 團隊。支援扁平和領域子目錄兩種 Agent 集合佈局，自動探索可用 Agent，讓使用者選擇組合，並平行派遣所有選定 Agent。

## 設計理念

- **動態探索**：永不硬編碼 Agent 清單，新增檔案即自動出現在選單中
- **最多 5 個 Agent**：超過 5 個效益遞減且 Token 使用量過高
- **平行派遣**：所有 Agent 同時執行，而非順序執行
- **整合綜合**：收集所有輸出，呈現統一報告，突顯共識、衝突和後續步驟

## 使用情境

- 有多個 Agent 角色（Markdown 檔案）並想選擇使用哪些
- 希望從不同領域組合臨時團隊（例如：安全 + SEO + 架構）
- 希望在決定前瀏覽有哪些可用 Agent

## 使用範例

### Agent 目錄結構

**子目錄佈局**（領域從資料夾名稱推斷）：
```
agents/
├── engineering/
│   ├── security-engineer.md
│   └── software-architect.md
├── marketing/
│   └── seo-specialist.md
└── sales/
    └── discovery-coach.md
```

### 互動流程

```
使用者：team builder

Claude：
可用 Agent 領域：
1. Engineering（2）— Software Architect, Security Engineer
2. Marketing（1）— SEO Specialist
3. Sales（4）— Discovery Coach, Outbound Strategist, ...

選擇領域或指名特定 Agent（例如："1,3" 或 "security + seo"）：

使用者：security + seo

Claude：
已選擇：Security Engineer + SEO Specialist
他們要處理什麼任務？（描述任務）：

使用者：在上線前審查我的 Next.js 電商網站

[兩個 Agent 平行執行，各自運用其專業]

Claude：
## Security Engineer 發現
- [發現...]

## SEO Specialist 發現
- [發現...]

## 綜合報告
兩位 Agent 一致認為：[...]
張力：安全建議 CSP 阻擋內嵌樣式，SEO 需要內嵌 Schema 標記。
解決方案：[...]
後續步驟：[...]
```

### 輸入彈性

- 數字："1,3" — 選擇 Engineering 和 Sales 的所有 Agent
- 名稱："security + seo" — 模糊匹配發現的 Agent
- "all from engineering" — 選擇 Engineering 領域的所有 Agent

**選超過 5 個時**，列出並要求縮減。

### Agent 探索路徑

1. `./agents/**/*.md` + `./agents/*.md` — 專案本地 Agent
2. `~/.claude/agents/**/*.md` + `~/.claude/agents/*.md` — 全域 Agent

專案本地 Agent 優先於同名的全域 Agent。
