# Ghost CMS 管理工具

> **Plugin 來源：** 自訂技能（本地安裝）
> **呼叫方式：** `/ghost-manager`

## 描述功能

這個 skill 提供透過 `ghost_api.py` 模組對 Ghost CMS 進行完整程式化管理的能力。涵蓋功能包含：列出與搜尋文章（支援 NQL 篩選語法）、建立與更新草稿、發布與排程文章、上傳圖片、設定封面圖（含 Unsplash 整合與授權說明）、管理 Tags、Pages、Members、Newsletters、Tiers，以及加入文章目錄導覽（TOC）功能。支援 Markdown workflow（`ghost_md.py`）與 Lexical JSON 格式操作。

## 設計理念

這個 skill 以 `ghost_api.py` 為核心，封裝了 Ghost Admin API 與 Content API 的 JWT 認證細節，讓使用者只需要透過統一的 Python 介面操作。設計上區分了 Admin API（需認證，用於讀寫草稿、管理資源）與 Content API（公開讀取），並在方法呼叫時自動依路徑前綴（`admin/` 或 `content/`）選擇對應認證方式。更新文章時自動取得 `updated_at`，避免版本衝突錯誤。破壞性操作（刪除、取消發布）強制要求先與使用者確認。

## 使用情境

- 需要列出、搜尋或篩選 Ghost 文章（例如：查看所有草稿、篩選特定 tag 的文章）時
- 需要建立或更新文章草稿時
- 需要發布草稿或為文章設定排程發布時間時
- 需要上傳圖片到 Ghost 或設定文章封面圖時
- 需要搜尋 Unsplash 圖片並套用為封面圖時
- 需要管理 Tags、Pages、Members、Newsletters 時
- 需要為 Ghost 文章加入目錄導覽（TOC）功能時
- 需要設定 Ghost Collection（routes.yaml 路由分組）時

## 使用範例

**範例 1：列出最近 15 篇文章（含草稿）**
```
/ghost-manager 列出最近 15 篇文章，包含草稿
```
skill 執行：
```python
posts = g.get("admin/posts", include="tags,authors", formats="html", limit=15)
```

**範例 2：用 NQL 篩選文章**
```
/ghost-manager 列出 tag 為 laravel 的所有已發布文章
```
skill 執行：
```python
posts = g.get("admin/posts", filter="status:published+tag:laravel", formats="html")
```

**範例 3：更新文章 slug**
```
/ghost-manager 幫我把文章 ID abc123 的 slug 改成 laravel-queue-patterns
```
skill 執行 `update_post`，自動取得 `updated_at` 後寫入。

**範例 4：加入文章目錄導覽**
```
/ghost-manager 幫文章 abc123 加入側邊欄目錄導覽
```
skill 參考 `references/toc.md`，優先透過 Code Injection 方式注入 TOC 功能。

**範例 5：搜尋並設定 Unsplash 封面圖**
```
/ghost-manager 幫文章 abc123 搜尋 "green tea ceremony" 的 Unsplash 圖片並設定封面
```

## 注意事項

- 使用前需確認有 `.env` 檔案，包含 `GHOST_URL`、`GHOST_ADMIN_API_KEY`、`GHOST_CONTENT_API_KEY`
- 所有操作使用 `PYTHONPATH=~/.claude/skills/ghost-manager python3 << 'PY'` 模式執行
- **編輯現有文章內容**優先使用 `ghost_md.py pull/push`（Markdown workflow），不是直接 PUT HTML
- Tags 操作是**完整取代**，PUT 時需帶齊所有要保留的 tag，否則會遺失
- **刪除、取消發布等破壞性操作必須先與使用者確認**
- Admin API 讀取文章時需加 `formats="html"`，否則只回傳 Lexical JSON 格式
- Ghost CMS Collection（routes.yaml）設定無法透過 API 上傳，必須直接寫入容器檔案後重啟服務
- Token 有效期 5 分鐘，長時間批次操作時 `ghost_api.py` 每次請求會自動重新生成，無需手動處理
