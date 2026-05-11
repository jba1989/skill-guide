# Database Migrations

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:database-migrations`

## 描述功能

資料庫結構變更的安全遷移最佳實踐，涵蓋結構變更、資料遷移、回滾策略及零停機部署。支援 PostgreSQL、MySQL 及常見 ORM（Prisma、Drizzle、Kysely、Django、golang-migrate）。

## 設計理念

五大核心原則：
1. **每次變更都是遷移** — 永遠不要手動修改生產資料庫
2. **生產環境只前進** — 回滾使用新的前進遷移而非反向執行
3. **結構遷移與資料遷移分開** — 同一個遷移中不要混用 DDL 和 DML
4. **測試要使用生產規模的資料** — 100 筆記錄沒問題的遷移在 1000 萬筆時可能鎖表
5. **遷移一旦部署就不可變** — 永遠不要編輯已在生產環境執行過的遷移

## 使用情境

- 建立或修改資料庫資料表
- 新增/移除欄位或索引
- 執行資料遷移（回填、轉換）
- 規劃零停機結構變更
- 為新專案設定遷移工具

## 使用範例

### PostgreSQL 安全新增欄位

```sql
-- 好：可為 null 欄位，不鎖表
ALTER TABLE users ADD COLUMN avatar_url TEXT;

-- 好：有預設值的欄位（Postgres 11+ 是即時的，不需重寫）
ALTER TABLE users ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;

-- 不好：現有資料表上 NOT NULL 沒有預設值（需要完整重寫）
ALTER TABLE users ADD COLUMN role TEXT NOT NULL;
```

### 不停機新增索引

```sql
-- 不好：大資料表上阻塞寫入
CREATE INDEX idx_users_email ON users (email);

-- 好：非阻塞，允許並發寫入
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);
```

### 零停機欄位重新命名（展開-收縮模式）

```sql
-- 第 1 步：新增新欄位（遷移 001）
ALTER TABLE users ADD COLUMN display_name TEXT;

-- 第 2 步：回填資料（遷移 002，資料遷移）
UPDATE users SET display_name = username WHERE display_name IS NULL;

-- 第 3 步：更新應用程式同時讀寫兩個欄位
-- 部署應用程式變更

-- 第 4 步：停止寫入舊欄位，刪除它（遷移 003）
ALTER TABLE users DROP COLUMN username;
```

### 大資料遷移（批次處理）

```sql
-- 不好：單一事務更新所有列（鎖表）
UPDATE users SET normalized_email = LOWER(email);

-- 好：批次更新
DO $$
DECLARE
  batch_size INT := 10000;
  rows_updated INT;
BEGIN
  LOOP
    UPDATE users SET normalized_email = LOWER(email)
    WHERE id IN (SELECT id FROM users WHERE normalized_email IS NULL LIMIT batch_size FOR UPDATE SKIP LOCKED);
    GET DIAGNOSTICS rows_updated = ROW_COUNT;
    EXIT WHEN rows_updated = 0;
    COMMIT;
  END LOOP;
END $$;
```

### 各框架工作流程

| 框架 | 生成遷移 | 套用遷移 |
|------|---------|---------|
| Prisma | `npx prisma migrate dev --name <name>` | `npx prisma migrate deploy` |
| Drizzle | `npx drizzle-kit generate` | `npx drizzle-kit migrate` |
| Kysely | `kysely migrate make <name>` | `kysely migrate latest` |
| Django | `python manage.py makemigrations` | `python manage.py migrate` |
| golang-migrate | `migrate create -ext sql -dir migrations -seq <name>` | `migrate -path migrations -database "$DATABASE_URL" up` |

### 應避免的反模式

| 反模式 | 失敗原因 | 較好做法 |
|-------|---------|---------|
| 在生產環境手動執行 SQL | 無稽查軌跡，不可重現 | 永遠使用遷移檔案 |
| 編輯已部署的遷移 | 造成環境間漂移 | 改建新遷移 |
| NOT NULL 沒有預設值 | 鎖表，重寫所有列 | 先加可為 null，回填後再加約束 |
| 先刪除欄位再移除程式碼 | 應用程式找不到欄位而出錯 | 先移除程式碼，下次部署再刪欄位 |
