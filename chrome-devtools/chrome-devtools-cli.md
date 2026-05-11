# chrome-devtools-cli（命令列操作 Chrome DevTools）

> **Plugin：** Chrome DevTools MCP
> **呼叫方式：** `/chrome-devtools-mcp:chrome-devtools-cli` 或 `/chrome-devtools-cli`

## 描述功能

提供在終端機（Shell）環境中使用 `chrome-devtools-mcp` CLI 工具的完整參考。讓開發者能夠撰寫 Shell 腳本或直接執行指令，自動化瀏覽器操作、擷取畫面、分析效能、監測網路請求等任務，無需開啟圖形介面。

## 設計理念

CLI 設計為「隱式啟動」——背景服務在第一次呼叫工具時自動啟動，不需要在每次使用前手動執行 `start`/`status`/`stop`。指令採統一格式 `chrome-devtools <tool> [arguments] [flags]`，輸出預設為 Markdown 格式，可加上 `--output-format=json` 取得 JSON 結構。

工作流程固定遵循三步驟：
1. **Execute**（執行工具）
2. **Inspect**（用 `take_snapshot` 取得元素 UID）
3. **Act**（用 UID 執行 `click`、`fill` 等操作）

## 使用情境

- 需要在 CI/CD pipeline 或自動化腳本中操控瀏覽器
- 要對多個頁面批次執行截圖或稽核
- 需要透過 Shell 腳本自動填寫表單、執行操作流程
- 要在不開啟 MCP 工具的情況下，從終端機快速查詢瀏覽器狀態
- 需要錄製效能追蹤（trace）並儲存到檔案

## 使用範例

### 基本頁面操作

```bash
# 查看目前開啟的分頁
chrome-devtools list_pages

# 導覽到指定 URL
chrome-devtools navigate_page --url "https://example.com"

# 擷取頁面快照（取得元素 UID）
chrome-devtools take_snapshot

# 點擊元素（uid 從快照取得）
chrome-devtools click "1_4"

# 雙擊並同時返回最新快照
chrome-devtools click "1_4" --dblClick true --includeSnapshot true

# 填寫輸入欄位
chrome-devtools fill "1_6" "user@example.com"

# 按下按鍵
chrome-devtools press_key "Enter"
```

### 表單自動化

```bash
# 完整登入流程範例
chrome-devtools navigate_page --url "https://app.example.com/login"
chrome-devtools take_snapshot  # 找到輸入欄位的 UID
chrome-devtools fill "1_5" "myusername"
chrome-devtools fill "1_7" "mypassword"
chrome-devtools press_key "Enter"
chrome-devtools take_snapshot  # 確認登入後狀態
```

### 截圖與視覺記錄

```bash
# 擷取視窗截圖
chrome-devtools take_screenshot

# 擷取完整頁面（JPEG 格式，品質 80）
chrome-devtools take_screenshot --fullPage true --format "jpeg" --quality 80

# 擷取特定元素截圖並儲存
chrome-devtools take_screenshot --uid "1_3" --filePath "element.png"
```

### 效能分析

```bash
# 開始效能錄製（含頁面重載）
chrome-devtools performance_start_trace true false

# 停止錄製並儲存結果
chrome-devtools performance_stop_trace --filePath "trace.json"

# 分析特定效能洞察（如 LCP 分解）
chrome-devtools performance_analyze_insight "1" "LCPBreakdown"

# 擷取記憶體快照
chrome-devtools take_memory_snapshot "./heap.heapsnapshot"
```

### 網路監測

```bash
# 列出所有網路請求
chrome-devtools list_network_requests

# 篩選 Fetch 請求，每頁 50 筆
chrome-devtools list_network_requests --resourceTypes Fetch --pageSize 50 --pageIdx 0

# 取得特定請求的詳細資訊並儲存
chrome-devtools get_network_request --reqid 1 --responseFilePath res.md
```

### 裝置與環境模擬

```bash
# 模擬離線網路環境
chrome-devtools emulate --networkConditions "Offline"

# 模擬 CPU 降速與 GPS 位置
chrome-devtools emulate --cpuThrottlingRate 4 --geolocation "0x0"

# 模擬深色模式與 1920x1080 視窗
chrome-devtools emulate --colorScheme "dark" --viewport "1920x1080"

# 調整視窗大小
chrome-devtools resize_page 1920 1080
```

### Lighthouse 稽核

```bash
# 執行導覽模式稽核
chrome-devtools lighthouse_audit --mode "navigation"

# 行動裝置模式稽核並儲存報告
chrome-devtools lighthouse_audit --mode "snapshot" --device "mobile" --outputDirPath ./out
```
