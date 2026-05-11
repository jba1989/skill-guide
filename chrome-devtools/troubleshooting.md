# troubleshooting（Chrome DevTools MCP 問題排解）

> **Plugin：** Chrome DevTools MCP
> **呼叫方式：** `/chrome-devtools-mcp:troubleshooting` 或 `/troubleshooting`

## 描述功能

作為 Chrome DevTools MCP 伺服器設定與連線問題的排解精靈（Troubleshooting Wizard）。當 `list_pages`、`new_page`、`navigate_page` 等工具呼叫失敗，或 MCP 伺服器無法啟動時，透過系統化的診斷步驟幫助使用者找出並修復問題。

## 設計理念

採取「先診斷，後處方」的方式，依照固定的步驟順序：先讀取設定檔、比對已知錯誤模式、查閱官方文件，最後才執行診斷指令或搜尋 GitHub Issues。避免在未充分了解錯誤原因前，就貿然建議更換連線方式。

特別注意：`--autoConnect` 相關錯誤有特定的處理流程，不應直接跳到「改用 `--browserUrl`」的建議。

## 使用情境

- `list_pages`、`new_page` 或 `navigate_page` 呼叫失敗並出現錯誤
- MCP 伺服器初始化失敗，工具無法使用
- 伺服器啟動成功但建立了空的新設定檔，而非連接到現有的 Chrome
- 工具列表不完整（例如只有 9 個工具，缺少 `click`、`navigate_page` 等）
- 擴充套件相關工具（`install_extension`）不可用或擴充套件載入失敗

## 使用範例

### 完整診斷流程

**步驟 1：找到並讀取設定檔**

```
搜尋以下設定檔（依序）：
- .mcp.json（專案根目錄）
- .claude/settings.json
- gemini-extension.json
- .vscode/launch.json
- .gemini/settings.json

常見設定問題：
- arguments 中有錯誤的旗標或拼字錯誤（如 --autoBronnect）
- 缺少必要的環境變數
- 在不相容環境中使用了 --autoConnect
```

**步驟 2：比對已知錯誤模式**

**錯誤：`Could not find DevToolsActivePort`**

```
這是 --autoConnect 特有的錯誤，代表 MCP 伺服器找不到正在執行的可除錯 Chrome 實例。
診斷流程（依序）：

1. 確認正確版本的 Chrome（如 Chrome Canary）正在執行
2. 在 Chrome 開啟新分頁，前往 chrome://inspect/#remote-debugging
   確認「Enable remote debugging」核取方塊已勾選
3. 確認以上步驟後，僅執行 list_pages 驗證連線
4. 若 list_pages 成功 → 問題已解決
5. 若仍失敗 → 才考慮進階方案（如 --browserUrl 或沙盒問題）
```

**症狀：伺服器啟動後建立空白新設定檔**

```
可能原因：旗標拼字錯誤
例如：--autoBronnect 而非 --autoConnect
解決方法：仔細核對設定檔中的旗標名稱
```

**症狀：工具不完整（只有 9 個工具）**

```
原因：MCP 客戶端正在強制執行唯讀模式（Read-only mode）

chrome-devtools-mcp 的工具分類：
- readOnlyHint: true  → 安全的非修改工具（list_pages、take_screenshot 等）
- readOnlyHint: false → 修改瀏覽器狀態的工具（click、navigate_page、emulate 等）

解決方法：
- Gemini CLI：退出「Plan Mode」
- 其他客戶端：關閉工具安全模式設定
```

**症狀：擴充套件工具缺失或無法載入**

```
檢查項目：
1. 確認 MCP 伺服器設定中有 --categoryExtensions 旗標
2. 確認 MCP 伺服器設定為「啟動 Chrome」而非「連接到現有實例」
   （Chrome 149 以前版本，使用 --auto-connect 或 --browserUrl 連接時無法載入擴充套件）
```

**步驟 3：查閱已知問題文件**

```
讀取官方問題排解文件：
https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/troubleshooting.md

特別注意：
- macOS Seatbelt 沙盒限制
- Linux 容器環境問題
- WSL 特殊需求
- --autoConnect 的握手流程與逾時（需要 Chrome 144+ 版本）
```

**步驟 4：調整設定組合**

```
根據錯誤與環境（作業系統、MCP 客戶端）調整設定：

沙盒環境（如 Claude Desktop）：
→ 改用 --browser-url=http://127.0.0.1:9222

使用 --autoConnect 仍無法連接：
→ 確認 Chrome 已開啟遠端除錯：chrome://inspect/#remote-debugging

需要除錯日誌：
→ 加入 --logFile <絕對路徑> 旗標

Windows 上的 Codex 逾時問題：
→ 增加 startup_timeout_ms（如設定為 20000）
```

**步驟 5：執行診斷指令**

```bash
# 驗證安裝與 Node.js 環境
npx chrome-devtools-mcp@latest --help

# 擷取詳細日誌分析
DEBUG=* npx chrome-devtools-mcp@latest --logFile=/tmp/cdm-test.log
```

**步驟 6：搜尋 GitHub Issues**

```bash
# 使用 gh CLI 搜尋類似問題
gh issue list \
  --repo ChromeDevTools/chrome-devtools-mcp \
  --search "<錯誤關鍵字>" \
  --state all
```

或手動查閱：
- Issues：https://github.com/ChromeDevTools/chrome-devtools-mcp/issues
- 討論區：https://github.com/ChromeDevTools/chrome-devtools-mcp/discussions
