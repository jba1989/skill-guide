# supabase（Supabase 整合指南）

> **Plugin：** Supabase
> **呼叫方式：** `/supabase:supabase` 或 `/supabase`

## 描述功能

提供所有 Supabase 相關任務的完整操作指引，涵蓋資料庫、Auth 認證、Edge Functions、Realtime 即時更新、Storage 儲存、Vectors 向量搜尋、Cron 排程、Queues 訊息佇列等全系列 Supabase 產品。同時涵蓋 supabase-js、@supabase/ssr 客戶端函式庫，以及 Next.js、React、SvelteKit、Astro、Remix 等框架的整合，以及 Supabase CLI 與 MCP 伺服器的操作方式。

## 設計理念

基於四個核心原則設計：

1. **Supabase 頻繁更新——務必查閱最新文件**：不依賴訓練資料的 Supabase 知識，函式簽名、config.toml 設定和 API 慣例在不同版本間都可能改變。
2. **驗證你的實作**：任何修改後都要執行測試查詢確認結果，未經驗證的修復等於未完成。
3. **遇到錯誤要換方法，不要重複嘗試**：同一方法失敗 2-3 次後停下來，查閱文件或換不同途徑解決。
4. **安全性優先**：對外公開的資料表必須啟用 RLS，且永遠不在前端暴露 `service_role` 金鑰。

## 使用情境

- 使用任何 Supabase 產品（資料庫、Auth、Storage、Edge Functions 等）
- 整合 supabase-js 或 @supabase/ssr 客戶端函式庫
- 處理登入/登出、Session 管理、JWT、Cookie 相關問題
- 使用 Supabase CLI 進行本機開發或資料庫遷移
- 撰寫或審查 RLS（Row-Level Security）政策
- 使用 pg_graphql、pg_cron、pg_vector 等 Postgres 擴充套件
- 排查 Supabase MCP 伺服器連線問題

## 使用範例

### RLS 與資料 API 設定

```sql
-- 1. 建立資料表
CREATE TABLE products (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  name text NOT NULL,
  price decimal(10, 2) NOT NULL,
  owner_id uuid REFERENCES auth.users(id)
);

-- 2. 啟用 RLS（必須）
ALTER TABLE products ENABLE ROW LEVEL SECURITY;

-- 3. 授予角色存取權（視 Data API 設定）
GRANT SELECT ON products TO anon, authenticated;
GRANT INSERT, UPDATE, DELETE ON products TO authenticated;

-- 4. 建立適合實際需求的 RLS 政策
-- 所有人可以看產品
CREATE POLICY "products_public_read" ON products
  FOR SELECT USING (true);

-- 只有擁有者可以修改自己的產品
CREATE POLICY "products_owner_write" ON products
  FOR ALL USING (owner_id = auth.uid());
```

**注意**：新建立的資料表可能不會自動透過 Data API 公開。若 `anon`/`authenticated` 角色需要存取，必須明確執行 GRANT。這與 RLS 是獨立的機制——RLS 控制「哪些列可見」，GRANT 控制「資料表是否可存取」。

### 安全性注意事項

**認證與 Session 安全**

```javascript
// 永遠不要在 RLS 政策中使用 user_metadata 做授權判斷
// user_metadata 是使用者可編輯的，不安全

// 錯誤：使用 user_metadata
auth.jwt() -> 'user_metadata' ->> 'role'

// 正確：使用 app_metadata（只有服務端可修改）
auth.jwt() -> 'app_metadata' ->> 'role'
```

**API 金鑰管理**

```javascript
// 錯誤：在前端使用 service_role 金鑰
const supabase = createClient(url, process.env.SERVICE_ROLE_KEY);

// 正確：前端只使用 anon 金鑰
const supabase = createClient(url, process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY);

// 注意：在 Next.js 中，NEXT_PUBLIC_ 前綴的環境變數會被發送到瀏覽器
```

**View 的 RLS 旁路問題**

```sql
-- 問題：Postgres 15 以前，View 預設繞過 RLS
-- 錯誤：直接建立 View（繞過 RLS）
CREATE VIEW public.user_orders AS SELECT * FROM orders;

-- 正確（Postgres 15+）：使用 security_invoker
CREATE VIEW public.user_orders
WITH (security_invoker = true)
AS SELECT * FROM orders;

-- 舊版 Postgres：撤銷 View 的存取權或放到非公開 schema
REVOKE SELECT ON public.user_orders FROM anon, authenticated;
```

### Schema 變更工作流程

```bash
# 1. 開發階段：使用 execute_sql（MCP）或 supabase db query 直接修改
#    不要在開發中使用 apply_migration（每次呼叫都寫入遷移歷史）

# 2. 確認完成後，執行 advisors 檢查
supabase db advisors  # 需要 CLI v2.81.3+
# 或使用 MCP：get_advisors

# 3. 生成遷移檔案
supabase db pull <descriptive-name> --local --yes

# 4. 確認遷移清單
supabase migration list --local
```

### Supabase CLI 常用指令

```bash
# 查閱所有指令（版本不同指令可能有差異）
supabase --help
supabase db --help
supabase migration --help

# 建立新遷移檔案（永遠用這個指令，不要手動建立）
supabase migration new <migration-name>

# 版本確認
supabase --version  # 確認 CLI 版本

# 注意：
# supabase db query → 需要 CLI v2.79.0+
# supabase db advisors → 需要 CLI v2.81.3+
# 若版本不符，改用 MCP 的 execute_sql / get_advisors
```

### Supabase MCP 伺服器排解

```bash
# 1. 確認伺服器是否可連線（401 代表正常，表示伺服器在線）
curl -so /dev/null -w "%{http_code}" https://mcp.supabase.com/mcp

# 2. 確認專案根目錄有 .mcp.json 且指向正確伺服器 URL

# 3. 若工具不可見，需要重新認證（OAuth 2.1 流程）
#    在 agent 中觸發認證流程，在瀏覽器完成後重新載入 session
```

### 查閱 Supabase 文件（三種方式）

```
優先順序：

1. MCP search_docs 工具（最佳—直接回傳相關片段）

2. 直接抓取 Markdown 版文件：
   在任何 docs 頁面 URL 後加上 .md
   例如：https://supabase.com/docs/guides/auth/row-level-security.md

3. 網路搜尋（當不知道哪個頁面時）
```
