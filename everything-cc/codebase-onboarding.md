# Codebase Onboarding

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:codebase-onboarding`

## 描述功能

系統化分析陌生的程式碼庫，產生結構化的入職指南（包含架構地圖、關鍵進入點、慣例說明），以及一個起始的 CLAUDE.md 檔案。設計給初次接觸新專案的開發者，或第一次在現有 repo 中設定 Claude Code 的使用者。

## 設計理念

入職分析透過四個階段進行：

1. **偵察（Reconnaissance）**：平行執行多個檢查（套件清單偵測、框架指紋、進入點識別、目錄結構快照、設定與工具偵測、測試結構偵測），不讀取每個檔案，使用 Glob 和 Grep 效率收集信號
2. **架構映射（Architecture Mapping）**：識別技術堆疊、架構模式（單體/單一倉庫/微服務）、關鍵目錄用途、資料流（從請求到回應的追蹤）
3. **慣例偵測（Convention Detection）**：命名慣例（檔案、元件、測試）、程式碼模式（錯誤處理、依賴注入）、Git 慣例
4. **產生入職文件**：入職指南（印在對話中）+ CLAUDE.md（寫入專案根目錄）

原則：**驗證而非猜測**；若 config 與程式碼不一致，相信程式碼；若無法確定，說「無法偵測」而非猜測。

## 使用情境

- 第一次用 Claude Code 開啟專案
- 加入新團隊或新 repository
- 使用者說「幫我了解這個程式碼庫」
- 使用者要求產生 CLAUDE.md
- 使用者說「入職我」或「帶我了解這個 repo」

## 使用範例

**入職指南輸出格式：**

```markdown
# Onboarding Guide: [Project Name]

## Overview
[2-3 句話說明這個專案做什麼、服務對象是誰]

## Tech Stack
| Layer | Technology | Version |
|-------|-----------|---------|
| Language | TypeScript | 5.x |
| Framework | Next.js | 14.x |

## Key Entry Points
- **API routes**: `src/app/api/`
- **UI pages**: `src/app/(dashboard)/`
- **Database**: `prisma/schema.prisma`

## Request Lifecycle
[追蹤一個 API 請求從進入到回應的流程]

## Common Tasks
- **Run dev server**: `npm run dev`
- **Run tests**: `npm test`
```

**情境一：首次開啟新 repo**
說「幫我入職」→ 執行完整四階段 → 產生入職指南（印在對話中）+ 寫入 `CLAUDE.md`

**情境二：產生 CLAUDE.md**
說「為這個專案產生 CLAUDE.md」→ 執行階段 1-3 → 只產生 CLAUDE.md

**情境三：強化現有 CLAUDE.md**
說「用最新慣例更新 CLAUDE.md」→ 先讀現有 CLAUDE.md → 合併新發現 → 清楚標記哪些是新增

**入職指南品質標準：**
- 2 分鐘內可讀完（精簡）
- 不列出所有依賴（只列影響撰寫程式碼的依賴）
- 不解釋顯而易見的目錄名稱（`src/` 不需要解釋）
- 不抄 README（入職指南加入 README 缺少的結構洞察）
- CLAUDE.md 不超過 100 行
