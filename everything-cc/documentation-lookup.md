# Documentation Lookup

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:documentation-lookup`

## 描述功能

當使用者詢問函式庫、框架或 API 相關問題時，透過 Context7 MCP（`resolve-library-id` 和 `query-docs` 工具）擷取最新文件，而非依賴訓練資料。確保提供的程式碼範例和 API 資訊反映當前版本。

## 設計理念

訓練資料有截止日期，函式庫和 API 則持續更新。Context7 MCP 提供即時文件存取，確保回答基於當前的 API 行為而非可能已過期的訓練資料。即使對知名框架也使用此方式，因為近期的重大變更可能尚未反映在訓練資料中。

## 使用情境

- 使用者詢問設定或設定問題（例如「如何設定 Next.js middleware？」）
- 請求依賴函式庫的程式碼（「寫一個 Prisma 查詢...」）
- 需要 API 或參考資訊（「Supabase auth 方法有哪些？」）
- 提及特定框架或函式庫（React、Vue、Svelte、Express、Tailwind、Prisma、Supabase 等）

## 使用範例

### 工作流程

**步驟 1：解析函式庫 ID**
呼叫 `resolve-library-id`，傳入：
- `libraryName`：從使用者問題取得的函式庫名稱（例如 `Next.js`、`Prisma`）
- `query`：使用者的完整問題（提升相關性排名）

**步驟 2：選擇最佳匹配**
從解析結果中選擇：
- 名稱最接近使用者所詢問的
- 評分最高（100 為最高）
- 來源聲譽較高（High 或 Medium）
- 若使用者指定版本，優先選擇版本特定的 ID

**步驟 3：擷取文件**
呼叫 `query-docs`，傳入：
- `libraryId`：步驟 2 選取的 Context7 函式庫 ID
- `query`：使用者的具體問題（越具體越好）

限制：每個問題最多呼叫 3 次（`query-docs` 或 `resolve-library-id`）。

**步驟 4：使用文件回答**
- 用擷取到的當前資訊回答使用者問題
- 包含文件中的相關程式碼範例
- 在版本重要時引用函式庫或版本

### 範例：Next.js Middleware

```
1. 呼叫 resolve-library-id：libraryName: "Next.js"，query: "如何設定 Next.js middleware？"
2. 選擇最佳匹配（例如 /vercel/next.js）
3. 呼叫 query-docs：libraryId: "/vercel/next.js"，query: "如何設定 Next.js middleware？"
4. 使用回傳的片段和文字回答，包含相關的 middleware.ts 範例
```

### 範例：Prisma 查詢

```
1. 呼叫 resolve-library-id：libraryName: "Prisma"，query: "如何查詢關聯？"
2. 選擇官方 Prisma 函式庫 ID（例如 /prisma/prisma）
3. 呼叫 query-docs，查詢 include 或 select 模式
4. 回傳帶有程式碼片段的 Prisma Client 模式
```

### 最佳實踐

- **具體查詢**：盡可能使用使用者的完整問題作為查詢以獲得更好的相關性
- **版本意識**：使用者提及版本時，若有可用則選擇版本特定的函式庫 ID
- **官方來源優先**：多個匹配時，優先選擇官方或主要套件
- **不傳送敏感資料**：在傳送給 Context7 前，從查詢中移除 API 金鑰、密碼、token 等機密資訊
