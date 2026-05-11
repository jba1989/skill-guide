# Ghost CMS 文章發布工作流程

> **Plugin 來源：** 自訂技能（本地安裝）
> **呼叫方式：** `/ghost-blog-publisher`

## 描述功能

這個 skill 提供完整的 Ghost CMS 內容發布自動化流程，一次性完成從文章生成到封面圖套用的全套作業。具體步驟為：根據主題生成 SEO 優化的 HTML 文章內容（含 meta_title、meta_description、slug、tags），以草稿形式透過 Ghost Admin API 發布，接著自動搜尋 Unsplash 免費圖片並挑選最合適的封面圖套用，最後回報後台編輯連結。若使用者提供的是網址，會先用 WebFetch 抓取頁面內容再撰文。

## 設計理念

這個 skill 的核心理念是**讓內容創作者不需要手動處理技術細節**。SEO slug 永遠使用英文（即使文章是繁體中文），從主關鍵字推導而非直接音譯標題；封面圖完全自動化，不需使用者介入選圖。Ghost Collection 感知規則確保 Ghost CMS 主題文章自動歸入 `/ghosts/` 路由，避免重複的路徑前綴問題。文章語言跟隨使用者的對話語言，預設繁體中文。

## 使用情境

- 說「幫我寫一篇文章」或「寫一篇關於 X 的文章」時
- 說「發布到 Ghost」或「create a blog post」時
- 提供一個 URL 並希望將其內容整理成文章時
- 需要一篇 SEO 優化的文章並自動配圖時
- 任何涉及 Ghost CMS 內容創作的需求

## 使用範例

**範例 1：依主題寫文章**
```
/ghost-blog-publisher 幫我寫一篇關於 Laravel Queue 設計模式的文章
```
skill 會生成文章、建立草稿、自動套用 Unsplash 封面圖，並回報後台編輯連結。

**範例 2：依 URL 轉寫文章**
```
/ghost-blog-publisher https://laravel.com/docs/queues 幫我把這頁內容整理成一篇文章
```
skill 先 WebFetch 抓取頁面，理解內容後撰寫文章，再發布草稿。

**範例 3：Ghost CMS 主題文章**
```
/ghost-blog-publisher 幫我寫一篇 Ghost CMS 整合 Prism.js 語法高亮的教學
```
skill 自動判斷這是 Ghost CMS 主題，slug 生成為 `prismjs-highlight`，tags 自動加入 `ghosts`。

**範例 4：指定語言**
```
/ghost-blog-publisher Write an article about Taiwan specialty coffee in English
```

## 注意事項

- 文章一律以**草稿（draft）**形式發布，不會直接公開
- SEO Slug 永遠為英文，即使文章是繁體中文
- Slug 命名規則：取 3-4 個核心關鍵字，去除停用詞與冗餘後綴，不超過 50 字元
- Ghost CMS 主題文章需加 tag `ghosts`（非 `ghost`），且 slug 不加 `ghost-` 前綴
- 封面圖只選取 Unsplash **免費圖片**（非 Unsplash Plus），自動附上授權說明
- 此 skill 依賴 `ghost-manager` skill 的 `ghost_api.py` 模組與 `.env` 設定（需要 `GHOST_URL`、`GHOST_ADMIN_API_KEY`）
