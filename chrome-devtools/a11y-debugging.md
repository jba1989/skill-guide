# a11y-debugging（無障礙除錯）

> **Plugin：** Chrome DevTools MCP
> **呼叫方式：** `/chrome-devtools-mcp:a11y-debugging` 或 `/a11y-debugging`

## 描述功能

使用 Chrome DevTools MCP 工具進行網頁無障礙（Accessibility / a11y）的除錯與稽核，依循 web.dev 指南標準。涵蓋語意化 HTML、ARIA 標籤、焦點狀態、鍵盤導覽、點擊目標尺寸、色彩對比等面向的全面檢查。

## 設計理念

本 skill 的核心在於「無障礙樹（Accessibility Tree）」而非 DOM。視覺上隱藏元素（如 CSS `opacity: 0`）與輔助技術「看到」的樣子截然不同，`take_snapshot` 回傳的無障礙樹才是輔助技術的真實視角，是語意結構驗證最可靠的依據。

此外，透過在 web.dev 文件 URL 末尾加上 `.md.txt`（如 `https://web.dev/articles/accessible-tap-targets.md.txt`），可取得乾淨的 Markdown 原始內容，大幅提升文件閱讀效率。

## 使用情境

- 需要對整個頁面進行無障礙稽核，取得基準分數與問題清單
- 要確認標題層級（h1、h2、h3…）是否符合邏輯順序且未跳層
- 需要檢查按鈕、輸入欄位、圖片是否都有正確的無障礙名稱（accessible name）
- 要測試鍵盤 Tab 順序與焦點管理（特別是 Modal 焦點陷阱）
- 需要驗證點擊目標尺寸是否符合 web.dev 建議的 48×48 像素最低標準
- 要確認元素色彩對比是否達到 WCAG 合規門檻
- 要查看 Chrome 原生偵測到的無障礙問題（缺少標籤、ARIA 屬性錯誤等）

## 使用範例

### 1. 執行 Lighthouse 自動稽核

```
1. 執行 Lighthouse 稽核：
   - mode: "navigation"（重新載入頁面以捕捉載入時問題）
   - outputDirPath: "/tmp/lh-report"（儲存完整 JSON 報告）

2. 解析失敗項目（避免逐行讀取大型報告）：
node -e "const r=require('./report.json'); Object.values(r.audits).filter(a=>a.score!==null && a.score<1).forEach(a=>console.log(JSON.stringify({id:a.id, title:a.title, items:a.details?.items})))"
```

### 2. 確認語意結構與標題層級

```
1. navigate_page 到目標頁面
2. take_snapshot → 取得無障礙樹
3. 在快照中確認：
   - 標題角色（heading）及層級（level）不跳號
   - 語意地標（main、nav、header 等）位置正確
4. take_screenshot 對照視覺排版，確認 DOM 順序與顯示順序一致
```

### 3. 檢查鍵盤導覽與焦點

```
1. press_key "Tab" 移動焦點
2. take_snapshot 確認焦點在預期的互動元素上
3. 若 Modal 開啟，確認焦點進入 Modal 並被「陷阱」限制在內部
4. press_key "Shift+Tab" 測試反向導覽
```

### 4. 驗證點擊目標尺寸

在無障礙樹無法顯示元素尺寸的情況下，使用 `evaluate_script` 搭配 `references/a11y-snippets.md` 中的「Measure Tap Target Size」片段，傳入快照中元素的 `uid` 進行量測。

### 5. 色彩對比驗證

```
1. list_console_messages（types: ["issue"]）→ 查看 Chrome 原生的低對比警告
2. 若原生稽核未涵蓋，使用 evaluate_script 搭配「Check Color Contrast」片段手動驗證
3. 若為漸層背景等複雜情況，使用 take_screenshot 目視判斷可讀性
```
