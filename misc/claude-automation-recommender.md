# Claude Automation Recommender

> **Plugin：** claude-code-setup
> **呼叫方式：** `/claude-code-setup:claude-automation-recommender`

## 描述功能

Claude Automation Recommender 分析你的程式碼庫，並針對每種自動化類型推薦最適合的 Claude Code 自動化配置。它涵蓋以下五種擴展選項：

| 類型 | 最適合 |
|------|--------|
| **Hooks** | 工具事件的自動化動作（儲存時自動格式化、lint、封鎖編輯） |
| **Subagents** | 可平行執行的專門審查員/分析師 |
| **Skills** | 打包的專業知識、工作流程和可重複任務 |
| **Plugins** | 多個 skill 的集合包 |
| **MCP Servers** | 外部工具整合（資料庫、API、瀏覽器、文件） |

**注意：** 這個 skill 是唯讀的。它分析程式碼庫並輸出建議，不會自動建立或修改任何檔案。用戶需自行實作這些建議，或另外請 Claude 協助建立。

## 設計理念

### 分析流程

**第一階段：程式碼庫分析**

自動偵測以下關鍵指標：

| 類別 | 偵測對象 | 用於推薦 |
|------|----------|----------|
| 語言/框架 | package.json, pyproject.toml, import 模式 | Hooks, MCP servers |
| 前端技術 | React, Vue, Angular, Next.js | Playwright MCP, 前端 skills |
| 後端技術 | Express, FastAPI, Django | API 文件工具 |
| 資料庫 | Prisma, Supabase, 原始 SQL | 資料庫 MCP servers |
| 外部 API | Stripe, OpenAI, AWS SDK | context7 MCP 文件查詢 |
| 測試框架 | Jest, pytest, Playwright | 測試 hooks, subagents |
| CI/CD | GitHub Actions | GitHub MCP server |

**第二階段：生成建議**

- 每個類別只推薦 1-2 個最有價值的自動化方案
- 不會過度轟炸，只挑選最適合特定程式碼庫的選項
- 如果某類別與專案不相關，直接跳過

**第三階段：輸出建議報告**

格式化的 Markdown 報告，包含：
- 程式碼庫概況（語言、框架、關鍵函式庫）
- 各類別的具體建議及原因
- 安裝/配置指令
- 說明可索取更多特定類別的建議

## 使用情境

- 剛開始使用 Claude Code，想知道如何為當前專案最佳化配置
- 接手新專案，想快速設定好自動化工具
- 想要提升 Claude Code 工作流程效率但不知從何下手
- 想了解有哪些 Claude Code 功能可以應用在自己的技術棧上
- 尋求針對特定框架或工具的自動化建議

## 使用範例

**範例 1：新專案初始化配置**

```
/claude-code-setup:claude-automation-recommender
幫我分析這個 Next.js + Supabase 專案，推薦最適合的 Claude Code 自動化設定
```

**範例 2：詢問特定類別建議**

```
/claude-code-setup:claude-automation-recommender
只看 MCP servers 的建議，我們使用 PostgreSQL 和 GitHub
```

**範例 3：優化現有配置**

```
/claude-code-setup:claude-automation-recommender
我們是一個 Python FastAPI 專案，已有基本設定，
請推薦還可以加什麼自動化提升開發體驗
```

### 常見推薦對應表

**MCP Servers（外部服務整合）**

| 程式碼庫訊號 | 推薦 MCP |
|------------|---------|
| 使用 React/Vue 等熱門框架 | context7（即時文件查詢） |
| 需要 UI 測試 | Playwright（瀏覽器自動化） |
| 使用 Supabase | Supabase MCP（直接資料庫操作） |
| GitHub 儲存庫 | GitHub MCP（Issues, PRs, Actions） |
| AWS 基礎設施 | AWS MCP（雲端資源管理） |

**Hooks（自動化動作）**

| 程式碼庫訊號 | 推薦 Hook |
|------------|---------|
| 配置了 Prettier | PostToolUse：儲存時自動格式化 |
| 配置了 ESLint/Ruff | PostToolUse：儲存時自動 lint |
| TypeScript 專案 | PostToolUse：編輯時型別檢查 |
| 有 .env 檔案 | PreToolUse：封鎖 .env 編輯 |
