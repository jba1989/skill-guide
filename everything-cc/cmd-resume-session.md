# /resume-session 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/resume-session`

## 描述功能

從 `~/.claude/sessions/` 載入最近的 session 檔案，讓 Claude 充分吸收上次工作的完整上下文後，再繼續進行工作。這是 `/save-session` 的配對指令。

## 設計理念

跨 session 的工作連續性是開發效率的關鍵。當 Claude 的上下文視窗達到限制、或開發者隔天重新開啟工作時，過去的決策脈絡、失敗的嘗試、以及精確的下一步都可能被遺忘。`/resume-session` 確保新 session 能完整繼承上次的工作狀態，避免重蹈覆轍。

載入後的固定簡報格式讓開發者快速確認 Claude 是否正確理解了狀態，特別強調「不應重試的方法」，避免浪費時間在已知無效的方案上。

## 使用情境

- 跨天繼續上次未完成的工作
- 因上下文視窗達到限制而開啟新 session
- 接手他人轉交的 session 檔案
- 任何需要完整了解上次工作狀態再開始的情況

## 使用範例

```bash
# 載入最新的 session 檔案
/resume-session

# 載入特定日期的 session
/resume-session 2024-01-15

# 載入特定 session 檔案
/resume-session ~/.claude/sessions/2024-01-15-abc123de-session.tmp
```

**載入後輸出的固定格式：**
```
SESSION LOADED: /Users/you/.claude/sessions/2024-01-15-abc123de-session.tmp
════════════════════════════════════════════════

PROJECT: 專案名稱 — 工作主題

WHAT WE'RE BUILDING:
[2-3 句摘要]

CURRENT STATE:
✅ Working: N 個已確認完成
🔄 In Progress: [進行中的檔案]
🗒️ Not Started: [規劃但未開始]

WHAT NOT TO RETRY:
❌ [失敗的方法] — [確切原因]

OPEN QUESTIONS / BLOCKERS:
[未解決的問題]

NEXT STEP:
[下一步的精確描述]

════════════════════════════════════════════════
Ready to continue. What would you like to do?
```

載入後 Claude 會等待用戶指示，**不會自動開始工作**。
