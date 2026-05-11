# /docs 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/docs [函式庫名稱] [問題]`

## 描述功能

透過 Context7 MCP 查詢指定函式庫或框架的最新官方文件，回傳精確的摘要答案與相關程式碼範例。由於使用的是即時文件（而非訓練資料），回答能反映最新的 API 變更與版本資訊。

## 設計理念

AI 的訓練資料有截止日期，對於快速迭代的函式庫（如 Next.js、Prisma、Supabase 等）可能已經過時。`/docs` 透過 Context7 的 `resolve-library-id` 和 `query-docs` 工具即時查詢官方文件，確保回答的準確性，特別適合需要確認最新 API 語法或設定方式的情境。

## 使用情境

- 查詢某個函式庫的最新 API 語法或用法
- 確認框架設定選項（例如 Next.js middleware 設定）
- 了解如何從舊版本升級到新版本
- 查看 CLI 工具的指令選項
- 確認雲端服務的 SDK 使用方式

## 使用範例

```
/docs Next.js "How do I configure middleware?"
```

```
/docs Prisma "How to set up relations?"
```

```
/docs Supabase "Auth methods"
```

```
/docs Tailwind "How to add custom colors?"
```

**多字詞引數請使用引號：**
```
/docs "React Query" "How to handle optimistic updates?"
```

**省略引數時，Claude 會提示輸入：**
```
/docs
→ Claude 會詢問：函式庫名稱？問題是什麼？
```

**輸出格式：**
- 簡潔精確的回答（基於最新文件）
- 相關程式碼範例
- 函式庫名稱（必要時附版本資訊）
- 若 Context7 不可用，會告知並從訓練資料回答（標注可能過時）
