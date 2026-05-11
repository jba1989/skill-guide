# playground（互動式 HTML Playground 建構器）

> **Plugin：** Playground
> **呼叫方式：** `/playground:playground` 或 `/playground`

## 描述功能

建立互動式的單一 HTML 檔案工具，讓使用者可以透過視覺化控制項調整參數、即時預覽效果，並將設定轉換為自然語言提示詞（Prompt）複製回 Claude。適用於視覺設計探索、資料查詢建構、概念學習地圖、文件審查、程式碼差異比較等各種互動工具。

## 設計理念

Playground 的核心概念是**「探索 → 視覺 → 提示詞」循環**：使用者調整控制項，即時看到視覺效果，最後複製生成的自然語言提示詞貼回 Claude，讓 Claude 根據使用者的選擇進行實作或修改。

**六大核心設計原則：**
1. **單一 HTML 檔案**：所有 CSS 和 JS 都內嵌，無外部依賴（CDN 失效不會讓工具壞掉）
2. **即時預覽**：每次控制項變更立即更新，無「Apply」按鈕
3. **自然語言提示詞輸出**：不是數值傾倒，而是可直接使用的指令（只提及非預設值）
4. **複製按鈕**：一鍵複製提示詞，顯示「Copied!」短暫確認
5. **合理預設值 + 3-5 個預設組合（Presets）**：初始載入就看起來良好
6. **深色主題**：UI 使用系統字型，程式碼使用等寬字型，最小化視覺干擾

## 使用情境

- 需要視覺化探索設計決策（如元件樣式、排版、間距、色彩）
- 要建立互動式的 SQL 查詢建構器或 API 呼叫設計器
- 想要用視覺化方式學習或探索某個概念的範疇
- 需要對文件進行結構化審查（接受/拒絕/評論工作流程）
- 要進行互動式的程式碼差異比較或 PR 審查
- 需要視覺化展示程式碼庫的架構或元件關係

## 使用範例

### 呼叫方式

```
/playground 幫我建立一個 CSS 按鈕樣式探索器
/playground 建立一個 SQL 查詢建構器
/playground 建立一個概念地圖探索器，主題是機器學習
```

### 五種模板類型

呼叫後，skill 會根據需求選擇最接近的模板：

| 模板 | 適用場景 |
|------|----------|
| `design-playground.md` | 視覺設計決策（元件、排版、間距、色彩、字型） |
| `data-explorer.md` | 資料與查詢建構（SQL、API、Pipeline、Regex） |
| `concept-map.md` | 學習與探索（概念地圖、知識缺口、範疇映射） |
| `document-critique.md` | 文件審查（接受/拒絕/評論工作流程） |
| `diff-review.md` | 程式碼審查（Git diff、提交、PR 逐行評論） |
| `code-map.md` | 程式碼庫架構（元件關係、資料流、層級圖） |

### 技術實作模式

**狀態管理（單一狀態物件）**

```javascript
// 所有可配置值集中在一個 state 物件
const state = {
  borderRadius: 8,
  shadowBlur: 4,
  primaryColor: '#3B82F6',
  // ...其他設定
};

// 統一的更新函式
function updateAll() {
  renderPreview();  // 更新視覺預覽
  updatePrompt();   // 重建提示詞文字
}

// 每個控制項的 onChange 都呼叫 updateAll()
document.getElementById('borderRadius').addEventListener('input', (e) => {
  state.borderRadius = e.target.value;
  updateAll();
});
```

**提示詞輸出（自然語言，非數值傾倒）**

```javascript
const DEFAULTS = { borderRadius: 8, shadowBlur: 0 };

function updatePrompt() {
  const parts = [];

  // 只提及偏離預設值的設定
  if (state.borderRadius !== DEFAULTS.borderRadius) {
    parts.push(`border-radius 為 ${state.borderRadius}px`);
  }

  // 使用定性描述（而非只有數字）
  if (state.shadowBlur > 16) parts.push('明顯的陰影效果');
  else if (state.shadowBlur > 0) parts.push('細微的陰影效果');

  // 生成自然語言指令
  const instruction = parts.length > 0
    ? `請將按鈕更新為使用${parts.join('、')}。`
    : '請使用預設樣式的按鈕。';

  document.getElementById('prompt').textContent = instruction;
}
```

### 常見錯誤與避免方式

| 常見錯誤 | 正確做法 |
|----------|----------|
| 提示詞只是數值列表 | 撰寫為自然語言指令 |
| 一次顯示太多控制項 | 依關聯性分組，進階選項放收合區塊 |
| 預覽不即時更新 | 每次控制項變更都觸發立即重新渲染 |
| 沒有預設值或預設組合 | 提供合理預設值與 3-5 個命名預設組合 |
| 依賴外部 CDN | 所有 CSS/JS 必須內嵌 |
| 提示詞缺乏上下文 | 提示詞必須包含足夠資訊，不看 Playground 也能執行 |

### 完成後的操作

```bash
# Skill 建立 HTML 檔案後，自動在瀏覽器開啟
open <filename>.html
```
