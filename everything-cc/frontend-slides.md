# Frontend Slides（網頁簡報製作）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:frontend-slides`

## 描述功能

從零開始或轉換 PowerPoint 檔案，產生零依賴、動畫豐富的 HTML 簡報，完全在瀏覽器中運行。幫助不熟悉設計的使用者透過視覺探索找到合適的風格，而非抽象地回答「你喜歡什麼顏色」。

## 設計理念

- **零依賴原則**：預設輸出單一自包含的 HTML 檔案，內嵌 CSS 與 JavaScript。
- **視窗適配強制規定**：每張投影片必須完整顯示在一個視窗內，不允許內部捲軸。
- **展示而非詢問**：透過視覺預覽讓使用者選擇風格，而不是問抽象問題（「你喜歡什麼風格？」）。
- **有識別度的設計**：避免千篇一律的紫色漸層、系統字體、模板感設計。
- **生產品質**：程式碼有註解、具備無障礙設計、響應式且效能良好。

## 使用情境

- 製作演講稿、提案簡報、工作坊教材或內部報告
- 將 `.ppt` 或 `.pptx` 轉換為 HTML 簡報
- 改善現有 HTML 簡報的版面、動畫或字體排版
- 想探索簡報風格但尚不知道自己偏好的使用者

## 使用範例

### 標準製作流程

1. **偵測模式**：判斷是全新簡報、PPT 轉換，還是現有 HTML 的優化。

2. **探索內容**：詢問目的（提案/教學/演講）、長度（5-10 頁/10-20 頁/20+頁）及內容狀態。

3. **探索風格**：生成 3 個單頁預覽，讓使用者選擇喜歡的視覺方向。

4. **建立簡報**，必須包含：
   - 語義化 HTML 結構（`<section>` 作為投影片）
   - CSS 自訂屬性管理主題色彩
   - 鍵盤、滾輪、觸控導航
   - Intersection Observer 觸發進場動畫
   - 支援 `prefers-reduced-motion`

5. **視窗適配規範**（硬性規定）：
   ```css
   .slide {
     height: 100vh;
     height: 100dvh;
     overflow: hidden;
   }
   ```
   所有文字和間距使用 `clamp()` 縮放；內容放不下時拆成多頁。

6. **驗證尺寸**：1920×1080、1280×720、768×1024、375×667、667×375

### 內容密度限制

| 投影片類型 | 上限 |
|-----------|------|
| 標題頁 | 1 標題 + 1 副標 + 可選標語 |
| 內容頁 | 1 標題 + 4-6 條重點或 2 短段落 |
| 功能格狀 | 最多 6 個卡片 |
| 程式碼 | 最多 8-10 行 |
| 引言 | 1 引言 + 出處 |

### PPT/PPTX 轉換

```bash
# 使用 python-pptx 提取內容
pip install python-pptx
python3 -c "
from pptx import Presentation
prs = Presentation('slides.pptx')
for slide in prs.slides:
    for shape in slide.shapes:
        if shape.has_text_frame:
            print(shape.text_frame.text)
"
```

### 常見反模式（避免）

- 通用的漸層背景，毫無品牌識別
- 大量文字條列，沒有視覺層次
- 需要捲動的程式碼區塊
- 在小螢幕上破版的固定高度容器
- 無效的 CSS 函式如 `-clamp(...)`
