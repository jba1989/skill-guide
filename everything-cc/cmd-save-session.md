# /save-session 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/save-session`

## 描述功能

將目前 session 的完整工作狀態儲存為帶日期的 `.tmp` 檔案至 `~/.claude/sessions/`，讓未來的 session 能透過 `/resume-session` 完整繼承工作脈絡。

## 設計理念

Claude 的記憶不跨 session 持久化，每次開啟新 session 都要重新建立上下文。`/save-session` 將一次 session 中所有關鍵資訊結構化地記錄下來，特別強調「什麼方法失敗了及原因」這個最容易被遺忘但最重要的資訊，避免未來 session 重蹈覆轍。

**必填的七個區段（誠實填寫，空白就寫 N/A）：**
1. 我們在建置什麼（含充分背景）
2. 確認有效的事項（需有具體佐證）
3. 無效的方法（最重要的區段，含確切原因）
4. 尚未嘗試的方法
5. 檔案目前狀態（逐一列出）
6. 已做出的決策
7. 封鎖項目與未解問題 + 下一步

## 使用情境

- session 結束前儲存工作狀態
- 上下文視窗接近限制時，先儲存再開新 session
- 解決了複雜問題，想留下記錄
- 需要將工作狀態交接給未來的 session

## 使用範例

```bash
# 儲存目前 session
/save-session
```

**Session 檔案命名規則：**
```
~/.claude/sessions/YYYY-MM-DD-<short-id>-session.tmp
```
- short-id 規則：只允許小寫 a-z、數字 0-9、連字符 `-`
- 最少 8 個字元
- 範例：`2024-01-15-abc123de-session.tmp`

**儲存後 Claude 會顯示完整內容並詢問：**
```
Session saved to /Users/you/.claude/sessions/2024-01-15-abc123de-session.tmp

Does this look accurate? Anything to correct or add before we close?
```

**相關指令：**
- `/resume-session` — 在新 session 中載入已儲存的 session
- `/sessions` — 管理所有 session 歷史（列表、別名、搜尋）
