# /claw 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/claw`（或 `node scripts/claw.js` / `npm run claw`）

## 描述功能

啟動 NanoClaw v2——ECC 的持久化、零依賴 REPL（互動式環境），具備模型路由、技能熱載入、對話分支、上下文壓縮、匯出功能與效能指標追蹤。

對話記錄以 Markdown 格式持久儲存於 `~/.claude/claw/<session-name>.md`，跨會話保存完整歷史。

## 設計理念

NanoClaw 的核心設計原則是「零依賴、持久化」。它不依賴任何外部套件，提供一個輕量且自給自足的互動環境。透過 session 分支與壓縮功能，使用者可以管理長對話的上下文，避免 token 超限的問題。

## 使用情境

- 需要一個持久化的 AI 互動工作環境，跨越多個 Claude Code 會話
- 想在同一個 session 中切換不同模型（Haiku / Sonnet / Opus）
- 需要動態載入特定的 ECC 技能（skill）而不重啟
- 管理多個平行的對話分支（例如探索不同的解決方案）
- 對話過長時進行壓縮，保留最近的上下文
- 將對話記錄匯出為 Markdown、JSON 或純文字格式

## 使用範例

**啟動 Claw：**
```bash
node scripts/claw.js
# 或
npm run claw
```

**使用環境變數設定：**
```bash
CLAW_SESSION=my-project CLAW_MODEL=sonnet npm run claw
```

**REPL 內部指令：**

| 指令 | 說明 |
|------|------|
| `/help` | 顯示說明 |
| `/clear` | 清除當前 session 記錄 |
| `/history` | 列印完整對話歷史 |
| `/sessions` | 列出所有已儲存的 session |
| `/model [name]` | 查看或切換模型 |
| `/load <skill-name>` | 熱載入一個技能到上下文 |
| `/branch <session-name>` | 將當前 session 分支出新的 session |
| `/search <query>` | 搜尋所有 session 的內容 |
| `/compact` | 壓縮舊的對話輪次，保留最近上下文 |
| `/export <md\|json\|txt> [path]` | 匯出 session |
| `/metrics` | 顯示 session 指標（用量、輪次等） |
| `exit` | 離開 |

**環境變數：**

| 變數 | 預設值 | 說明 |
|------|--------|------|
| `CLAW_SESSION` | `default` | Session 名稱 |
| `CLAW_SKILLS` | （空） | 啟動時載入的技能（逗號分隔） |
| `CLAW_MODEL` | `sonnet` | 預設模型 |
