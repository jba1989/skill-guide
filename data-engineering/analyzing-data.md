# 資料分析查詢

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:analyzing-data`

## 描述功能

透過查詢資料倉儲回答業務問題。使用內建的 Jupyter Kernel 執行 Python/SQL，支援 Polars 和 Pandas DataFrame，並配備智慧快取機制（概念快取、查詢模式快取、資料表結構快取）以加速重複查詢。

## 設計理念

- **智慧快取優先**：先查詢概念快取和查詢模式，避免重複探索資料倉儲
- **持續學習**：每次成功查詢後，將概念對應（concept → table）和查詢策略存入快取，讓下次查詢更快
- **Kernel 常駐**：Jupyter Kernel 在第一次 `exec` 呼叫時自動啟動，後續呼叫直接使用
- **雙框架支援**：預先匯入 Polars（`pl`）和 Pandas（`pd`），可依需求切換

## 使用情境

- 回答業務問題（如「有多少使用者？」、「上個月的訂單數量？」）
- 進行 SQL 資料探索和趨勢分析
- 查找特定客戶或記錄
- 計算 KPI 指標
- 分析資料分布和比較

## 使用範例

### 標準查詢流程

```bash
# 1. 先查詢快取中是否有對應的查詢策略
uv run scripts/cli.py pattern lookup "過去30天的活躍使用者"

# 2. 查詢概念對應（例如「使用者」對應哪張資料表）
uv run scripts/cli.py concept lookup users

# 3. 若快取未命中，查詢 INFORMATION_SCHEMA 探索資料表
uv run scripts/cli.py exec "df = run_sql('SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES')"

# 4. 執行實際查詢
uv run scripts/cli.py exec "df = run_sql('SELECT COUNT(*) FROM users WHERE created_at >= DATEADD(day, -30, CURRENT_DATE())')"
uv run scripts/cli.py exec "print(df)"

# 5. 學習並快取這次的發現
uv run scripts/cli.py concept learn users ANALYTICS.PUBLIC.USERS -k user_id
uv run scripts/cli.py pattern learn active_users_30d -q "過去30天活躍使用者" -s "過濾 created_at 欄位" -t "ANALYTICS.PUBLIC.USERS"
```

### Kernel 管理

```bash
# 列出可用的資料倉儲
uv run scripts/cli.py warehouse list

# 啟動 Kernel（選擇性指定倉儲）
uv run scripts/cli.py start -w my_warehouse

# 查看 Kernel 狀態
uv run scripts/cli.py status

# 重啟 Kernel（當狀態異常時）
uv run scripts/cli.py restart
```

### 快取管理

```bash
# 查看快取統計
uv run scripts/cli.py cache status

# 清除過期快取
uv run scripts/cli.py cache clear --stale-only

# 列出所有已學習的概念
uv run scripts/cli.py concept list

# 批次匯入概念（從 warehouse.md）
uv run scripts/cli.py concept import -p .astro/warehouse.md
```

### 查詢函式使用

```python
# 在 exec 中使用（回傳 Polars DataFrame）
uv run scripts/cli.py exec "df = run_sql('SELECT * FROM orders LIMIT 100')"
uv run scripts/cli.py exec "print(df.head())"

# Pandas 版本
uv run scripts/cli.py exec "df = run_sql_pandas('SELECT * FROM orders LIMIT 100')"
```

## 相關技術

- Polars（高效能 DataFrame 操作）
- Pandas（資料分析框架）
- Jupyter Kernel（程式碼執行環境）
- SQL / INFORMATION_SCHEMA（資料倉儲查詢）
- Snowflake / BigQuery / Redshift（常見資料倉儲）
- `uv`（Python 套件管理與執行工具）
- 相關技能：`profiling-tables`（深度資料剖析）、`checking-freshness`（資料新鮮度檢查）、`warehouse-init`（初始化倉儲結構探索）
