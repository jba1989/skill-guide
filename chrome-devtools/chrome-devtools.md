# chrome-devtools（Chrome 開發者工具）

> **Plugin：** Chrome DevTools MCP
> **呼叫方式：** `/chrome-devtools-mcp:chrome-devtools` 或 `/chrome-devtools`

## 描述功能

透過 MCP（Model Context Protocol）使用 Chrome DevTools，進行網頁除錯、瀏覽器自動化操作、效能分析及網路請求檢查。適用於需要以程式化方式與瀏覽器互動的各種情境，是所有 Chrome DevTools MCP 操作的基礎 skill。

注意：此 skill 不適用於 `--slim` 模式（MCP 設定）。

## 設計理念

**瀏覽器生命週期**：瀏覽器在第一次工具呼叫時使用持久性 Chrome 設定檔自動啟動，無需手動管理。可透過 MCP 伺服器設定中的 CLI 參數進行調整（執行 `npx chrome-devtools-mcp@latest --help` 查看選項），若需要啟用擴充套件，使用 `--categoryExtensions` 參數。

**頁面選擇**：所有工具操作對象為目前選中的頁面。使用 `list_pages` 查看可用分頁，再用 `select_page` 切換操作目標。

**元素互動**：使用 `take_snapshot` 取得頁面結構與元素的唯一識別碼（`uid`）。每個元素有其獨特的 `uid` 供後續互動使用。若找不到元素，重新取一次快照——元素可能已被移除或頁面已更新。

工具選擇原則：
- 自動化與互動 → `take_snapshot`（文字型、速度快、適合自動化）
- 視覺檢查 → `take_screenshot`（需要確認視覺狀態時）
- 補充資訊 → `evaluate_script`（取得無障礙樹以外的資料）

## 使用情境

- 需要自動化操作網頁，進行功能測試或 E2E 測試
- 要除錯網頁的 JavaScript 錯誤或 Console 訊息
- 需要分析頁面效能，找出載入瓶頸
- 要攔截、分析網路請求與回應
- 需要在不同裝置或網路條件下模擬測試
- 要測試 Chrome 擴充套件的行為與副作用

## 使用範例

### 基本互動工作流程

```
與頁面互動的標準流程：

1. navigate_page → 導覽到目標 URL
2. wait_for → 等待特定內容載入（若知道等待目標）
3. take_snapshot → 了解頁面結構，取得元素 uid
4. click / fill / press_key → 使用 uid 執行操作
```

### 效率資料擷取

```
處理大型輸出的建議做法：
- 截圖、快照、追蹤檔等大型輸出 → 使用 filePath 參數儲存到磁碟
- 分頁資料 → 使用 pageIdx / pageSize 分批取得
- 篩選資料 → 使用 types 過濾特定類型
- 互動後不需立即確認狀態 → 設定 includeSnapshot: false 加速操作
```

### 平行工具呼叫

可同時發出多個工具呼叫以提升效率，但必須維持正確順序：

```
正確順序（依序）：
navigate → wait → snapshot → interact

可平行執行的操作：
- 同時在多個分頁取得截圖
- 同時呼叫不相依的 evaluate_script
```

### 測試 Chrome 擴充套件

```
測試擴充套件的完整流程：

1. install_extension → 提供未封裝擴充套件的路徑
2. list_extensions → 取得擴充套件 ID 確認安裝成功
3. trigger_extension_action → 開啟 popup 或側邊面板（若有）
4. evaluate_script（帶 serviceWorkerId）→ 確認 Service Worker 狀態
5. navigate_page → 前往擴充套件運作的目標頁面
6. take_snapshot → 確認 content script 是否正確注入或修改頁面
```

### 平行多分頁分析

```
同時分析多個頁面的範例：

1. new_page "https://site-a.com" → 開啟第一個頁面
2. new_page "https://site-b.com" → 開啟第二個頁面
3. 同時平行執行：
   - select_page 1 → take_snapshot → 分析 Site A
   - select_page 2 → take_snapshot → 分析 Site B
```

### 問題排解

若 `chrome-devtools-mcp` 不足以解決問題：
- Chrome DevTools UI 文件：https://developer.chrome.com/docs/devtools
- Chrome DevTools AI 輔助功能：https://developer.chrome.com/docs/devtools/ai-assistance
- 啟動錯誤排解：https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md
