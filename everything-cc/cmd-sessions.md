# /sessions 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/sessions`

## 描述功能

管理 Claude Code 的 session 歷史記錄，支援列表顯示、載入、建立別名、查看詳細資訊等操作。Session 檔案儲存於 `~/.claude/sessions/`，別名儲存於 `~/.claude/session-aliases.json`。

## 設計理念

隨著 session 數量增加，找到特定的舊 session 變得困難。`/sessions` 提供完整的 session 管理介面，讓開發者可以：
- 瀏覽所有 session 的概況（日期、分支、worktree）
- 以有意義的別名快速存取常用 session
- 查看 session 的詳細統計（行數、完成/進行中的項目）

特別適合多 worktree 或 tmux 環境，`/sessions info` 可提供包含分支名稱和 worktree 路徑的控制面板視圖。

## 使用情境

- 查看所有歷史 session 的清單
- 為重要的 session 設定易記的別名
- 在多 worktree 環境中快速找到對應的 session
- 查看特定 session 的統計資料

## 使用範例

```bash
# 列出所有 session（預設）
/sessions
/sessions list

# 篩選與分頁
/sessions list --limit 10
/sessions list --date 2026-02-01

# 為 session 建立別名
/sessions alias 2026-02-01 today-work

# 透過別名載入 session
/sessions load today-work
/sessions load a1b2c3d4          # 透過 short ID

# 查看 session 詳細資訊
/sessions info today-work

# 刪除別名
/sessions alias --remove today-work
/sessions unalias today-work

# 列出所有別名
/sessions aliases
```

**列表輸出格式：**
```
Sessions (showing 20 of 47):

ID        Date        Time     Branch       Worktree           Alias
────────────────────────────────────────────────────────────────────
abc123de  2026-05-10  14:23   main         my-project         -
def456gh  2026-05-09  09:15   feature/auth auth-worktree      auth-work
```

**相關指令：**
- `/save-session` — 儲存目前 session
- `/resume-session` — 載入並恢復 session 工作狀態
