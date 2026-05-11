# fewer-permission-prompts

> **類型：** 內建 Skill / 指令
> **呼叫方式：** `/fewer-permission-prompts`

## 描述功能

分析目前對話記錄中頻繁出現的唯讀（read-only）Bash 指令與 MCP 工具呼叫，然後自動將這些工具加入專案的 `.claude/settings.json` allowlist，減少未來執行相同操作時的權限確認提示。

運作流程：
1. 掃描對話記錄，識別重複出現的工具呼叫模式
2. 篩選出低風險的唯讀操作（如 `ls`、`cat`、`git status` 等）
3. 依優先順序排列建議加入的工具
4. 將 allowlist 寫入 `.claude/settings.json`

## 設計理念

Claude Code 預設對每個工具呼叫要求確認，確保用戶知道 AI 正在執行什麼操作。然而，對於像 `ls`、`git log`、`cat` 這類純粹查看資訊的指令，頻繁的確認提示會打斷工作流程而不帶來安全效益。此 skill 採取「讓資料說話」的方式，根據實際使用模式（而非預設猜測）來客製化 allowlist，在安全性與流暢性之間取得平衡。

## 使用情境

以下情境應使用此 skill：

- **新專案初始設定**：在一個新專案工作一段時間後，發現常常需要確認相同的指令
- **提升工作效率**：工作流程中有固定的查詢操作被反覆打斷
- **團隊專案設定**：為專案建立統一的 allowlist 設定，讓所有成員減少相同的干擾
- **結束探索階段**：從探索性工作轉入執行階段，已確認哪些操作是安全的

## 使用範例

**範例 1：新專案工作後優化**
```
情境：在新 Laravel 專案工作了一個小時，不斷確認 ls、git status、cat .env.example 等操作
用戶：「幫我減少這些重複的確認提示」
→ /fewer-permission-prompts 掃描對話，將唯讀操作加入 .claude/settings.json allowlist
```

**範例 2：MCP 工具優化**
```
情境：使用某個 MCP 工具的查詢功能（如資料庫 SELECT）時重複被詢問
→ /fewer-permission-prompts 識別該 MCP 工具的唯讀呼叫，加入允許清單
```

**範例 3：建立專案基礎設定**
```
情境：為新專案建立標準設定，希望常用的 git 查詢和檔案讀取都不需要確認
→ /fewer-permission-prompts 根據對話模式生成 .claude/settings.json 的 allowedTools 設定
```

## 注意事項

- 此 skill 只處理**唯讀操作**，不會將可修改系統狀態的指令加入 allowlist
- 生成的 allowlist 存放在**專案層級**的 `.claude/settings.json`，只影響當前專案
- 若要修改全局權限設定，請使用 `/update-config`
- 建議在探索性工作（容易產生多樣工具呼叫）結束後執行，才能獲得最具代表性的分析結果
- 對於寫入、刪除、修改等操作，應保留確認提示以維護安全性
