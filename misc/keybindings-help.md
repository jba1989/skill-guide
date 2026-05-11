# keybindings-help

> **類型：** 內建 Skill / 指令
> **呼叫方式：** `/keybindings-help`

## 描述功能

協助用戶自訂 Claude Code 的鍵盤快捷鍵。透過修改 `~/.claude/keybindings.json`，可以重新綁定按鍵、建立和弦快捷鍵（chord shortcuts），或調整提交鍵等核心操作的觸發方式。

支援的操作包括：
- 重新綁定現有快捷鍵到不同按鍵組合
- 新增自訂快捷鍵
- 設定和弦快捷鍵（先後按兩個組合鍵觸發）
- 修改提交（submit）鍵的行為

## 設計理念

不同用戶有不同的鍵盤習慣與工作流程偏好。Claude Code 提供可自訂的快捷鍵系統，讓用戶能將慣用的按鍵映射延伸到 AI 對話場景。此 skill 封裝了 `keybindings.json` 的格式知識，讓用戶不需要查閱文件就能快速完成自訂。

## 使用情境

以下情境應使用此 skill：

- **重新綁定按鍵**：「把送出訊息的快捷鍵從 Enter 改成 Ctrl+Enter」
- **新增快捷鍵**：「加入一個快捷鍵來清除對話」
- **和弦快捷鍵**：「設定 Ctrl+K, Ctrl+C 來觸發某個動作」
- **修改提交鍵**：「讓 Enter 只換行，Ctrl+Enter 才送出」
- **查詢現有設定**：「目前有哪些快捷鍵」

## 使用範例

**範例 1：修改提交鍵**
```
用戶：「我希望按 Enter 換行，Ctrl+Enter 才送出訊息」
→ 觸發 keybindings-help，修改 ~/.claude/keybindings.json 中的 submit 綁定
```

**範例 2：新增和弦快捷鍵**
```
用戶：「加入一個和弦快捷鍵 Ctrl+K, Ctrl+N 來開新對話」
→ 觸發 keybindings-help，在 keybindings.json 中加入 chord 設定
```

**範例 3：重新綁定現有功能**
```
用戶：「把 Ctrl+S 綁定到儲存目前對話」
→ 觸發 keybindings-help，新增或修改對應的按鍵綁定
```

## 注意事項

- 快捷鍵設定存放於 `~/.claude/keybindings.json`，為全局設定，影響所有專案
- 和弦快捷鍵需要注意與作業系統或終端機的按鍵衝突
- 修改後可能需要重新啟動 Claude Code 才能生效
- 如果只是查詢或修改主題、模型等一般設定，建議使用 `/config` 指令
