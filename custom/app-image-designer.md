# App 圖片設計師

> **Plugin 來源：** 自訂技能（本地安裝）
> **呼叫方式：** `/app-image-designer`

## 描述功能

這個 skill 扮演資深 App 設計師角色，透過 **Gemini CLI + Nano Banana API** 為 iOS / Android App 專案生成風格一致的圖片素材。執行流程分為七個步驟：讀取專案的 `design-system.json`（或其他格式的風格設定檔）、確認圖片規格與尺寸、依風格設定撰寫英文提示詞、套用命名規則、規劃輸出路徑、執行 Gemini CLI 指令生成圖片，最後輸出完整的生成計畫清單給使用者。

## 設計理念

這個 skill 的核心設計原則是**風格一致性**：所有圖片生成前必須先讀取設計系統設定，確保同一個 App 的所有素材使用相同的風格關鍵字與品牌色彩，避免各頁面視覺語言不統一。命名規則採用結構化格式（`{頁面}_{用途}_{寬}x{高}.{副檔名}`），讓素材管理更清晰。輸出路徑按功能模組分類（`brand/`、`onboarding/`、`empty-states/` 等），符合大型 App 專案的資源管理慣例。

## 使用情境

- 需要為 App 生成 Banner、Icon、Splash Screen 等 UI 圖片時
- 需要 Onboarding 引導頁插圖、空白頁（Empty State）插圖時
- 需要 Avatar 佔位圖、Card 縮圖、通知 Banner 圖時
- 說「幫我產生 App 圖片」、「用 Nano Banana 生成圖」、「產生插圖」等需求時
- 需要批次生成多張尺寸的素材（例如 @1x/@2x/@3x Retina 圖）時
- App 專案有 design-system 設定檔，想確保新素材符合既有風格時

## 使用範例

**範例 1：生成 Splash Screen**
```
/app-image-designer 幫我生成一張 Splash Screen
```
skill 會先讀取 `design-system.json`，確認風格後生成 1242×2688 尺寸的提示詞並執行：
```bash
gemini -m gemini-3-pro-image-preview \
  -p "minimal flat illustration, brand colors #4A90E2, centered logo mark, ..." \
  --output "assets/images/brand/splash_screen_1242x2688.png"
```

**範例 2：生成 Onboarding 插圖**
```
/app-image-designer 幫我生成 Onboarding 第一頁的插圖，主題是「輕鬆記帳」
```
skill 輸出尺寸 1080×1080 的正方形插圖到 `assets/images/onboarding/`。

**範例 3：批次生成多張素材**
```
/app-image-designer 幫我同時生成首頁 Banner、個人頁頭像佔位圖、空白搜尋結果插圖
```
skill 輸出完整的生成計畫表格與對應 Gemini CLI 指令清單。

**輸出計畫範例：**
```markdown
## App 圖片生成計畫

### 圖片清單
| # | 檔名 | 尺寸 | 路徑 | 模型 |
|---|------|------|------|------|
| 1 | splash_screen_1242x2688.png | 1242×2688 | assets/images/brand/ | Nano Banana Pro |
| 2 | onboarding_step1_1080x1080.png | 1080×1080 | assets/images/onboarding/ | Nano Banana 2 |
```

## 注意事項

- 必須先設定環境變數 `GEMINI_API_KEY` 才能呼叫 Nano Banana API
- 若找不到 `design-system.json`（或其他格式的風格設定檔），skill 會主動詢問 App 風格、主色調、目標受眾
- Nano Banana API 不直接接受 px 尺寸，需轉換為長寬比（`--ar`）；若需精確尺寸可用 ImageMagick 後處理：
  ```bash
  convert input.png -resize 1242x2688^ -gravity center -extent 1242x2688 output.png
  ```
- @2x/@3x Retina 圖建議以最大尺寸（@3x）生成後縮小，避免多次 API 呼叫
- 詳細手機尺寸規範見 `references/mobile-sizes.md`，Gemini CLI 完整用法見 `references/gemini-cli-usage.md`
