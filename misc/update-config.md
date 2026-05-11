# update-config

> **類型：** 內建 Skill / 指令
> **呼叫方式：** `/update-config`

## 描述功能

用於設定 Claude Code harness 的 `settings.json`，管理自動化行為、工具權限、環境變數與 hooks。凡是需要修改 `~/.claude/settings.json`、`~/.claude/settings.local.json` 或專案層級 `.claude/settings.json` 的需求，都應透過此 skill 處理。

主要涵蓋的設定類型：
- **Hooks**：設定 PreToolUse / PostToolUse / Stop 事件的自動化行為
- **Permissions**：管理工具的允許清單（allowedTools）
- **環境變數**：設定或修改 env vars
- **除錯**：排查 hook 無法觸發等設定問題

## 設計理念

Claude Code 有兩種「記憶」方式：對話中的記憶（session-scoped）和寫入 `settings.json` 的持久設定。對於「每次 X 都要做 Y」這類自動化需求，必須寫入 `settings.json` 的 hooks 才能持久生效，因為 hooks 是由 harness（執行環境）觸發，而非由 Claude 本身記住。此 skill 解決的核心問題是：讓用戶能正確區分「需要寫入設定」和「對話中即可完成」的需求，並協助完成設定修改。

## 使用情境

以下情境應使用此 skill：

- **自動化行為**：「每次 Claude 停止時顯示摘要」、「每次儲存檔案後自動執行 lint」、「在任何 git commit 前執行測試」
- **工具權限**：「允許執行 npm 指令」、「加入 bq 工具到全局權限」、「將某個權限移至使用者設定」
- **環境變數**：「設定 DEBUG=true」、「加入 API_KEY 到環境設定」
- **Hook 除錯**：「我的 PostToolUse hook 沒有觸發」、「為什麼自動格式化不生效」

以下情境**不需要**此 skill，建議使用 `/config` 指令：
- 修改主題（theme）
- 切換模型（model）
- 其他簡單的介面設定

## 使用範例

**範例 1：允許 npm 工具自動執行**
```
用戶：「允許 npm 指令不需要每次都詢問」
→ 觸發 update-config，將 npm 相關指令加入 allowedTools
```

**範例 2：設定 Stop hook 顯示摘要**
```
用戶：「每次 Claude 停止時，自動顯示本次修改的檔案清單」
→ 觸發 update-config，在 settings.json 的 Stop hooks 中加入對應指令
```

**範例 3：設定環境變數**
```
用戶：「設定 DEBUG=true 到 Claude Code 環境」
→ 觸發 update-config，在 settings.json 的 env 欄位加入 DEBUG=true
```

## 注意事項

- 自動化行為（週期性、條件性觸發）**必須**透過 hooks 設定，無法僅靠對話記憶持久生效
- 全局設定（`~/.claude/settings.json`）影響所有專案；專案設定（`.claude/settings.json`）僅影響當前專案
- 修改 `settings.json` 後，部分設定需要重新啟動 Claude Code 才會生效
- 簡單的外觀或模型設定建議使用 `/config` 指令，更直觀快速
