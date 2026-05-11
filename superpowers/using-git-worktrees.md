# Using Git Worktrees

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:using-git-worktrees` 或在開始功能開發前自動觸發

## 描述功能

確保開發工作在隔離的工作區中進行，防止對目前分支造成影響。此 skill 優先使用平台原生的工作樹工具，若無原生工具則回退到手動 git worktree 命令。

完整流程包含：偵測現有隔離狀態 → 建立工作樹（若需要）→ 安裝專案依賴 → 執行基準測試確保環境乾淨。

## 設計理念

核心原則是「偵測現有隔離，優先使用原生工具，必要時才使用 git fallback，永遠不與 harness 對抗」。

設計上避免兩個常見錯誤：
1. 在已隔離的工作區中再次建立工作樹（產生巢狀工作樹）
2. 有原生工具（如 `EnterWorktree`）卻直接使用 git 命令（造成 harness 無法管理的幽靈狀態）

## 使用情境

- 開始新功能開發，需要保護目前的工作分支
- 執行實作計畫（`executing-plans` 或 `subagent-driven-development`）前
- 需要在不影響主分支的情況下進行實驗性開發
- 執行可能破壞現有程式碼的重構工作前

## 使用範例

**範例 1：偵測已在隔離環境中**
```bash
# 執行偵測
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)

# 若 GIT_DIR != GIT_COMMON（且非子模組）
→ 「已在隔離工作區 .worktrees/feature-x，分支 feature/add-notifications，跳過建立步驟。」
```

**範例 2：建立新工作樹**
```bash
# 平台有原生工具時
→ 直接使用 EnterWorktree 工具

# 無原生工具時，手動建立
git check-ignore -q .worktrees  # 確認已加入 .gitignore
git worktree add .worktrees/feature-notifications -b feature/notifications
cd .worktrees/feature-notifications
npm install  # 安裝依賴
npm test     # 確認基準測試通過
```

**範例 3：建立完成後的報告**
```
工作樹已就緒：.worktrees/feature-notifications
測試通過（42 個測試，0 個失敗）
準備實作 notification 功能
```

## 注意事項

- 偵測到子模組時（`git rev-parse --show-superproject-working-tree` 有輸出），視為一般 repo 處理
- 工作樹目錄必須在 `.gitignore` 中，否則先加入並提交再繼續
- 全域路徑（`~/.config/superpowers/worktrees/`）不需要 gitignore 驗證
- 若 `git worktree add` 因沙箱限制失敗，告知使用者並在原地繼續工作
- 基準測試失敗時，**不可自動繼續**，需回報並詢問是否繼續
- 目錄選擇優先序：使用者明確指定 > 現有 `.worktrees/` > 現有 `worktrees/` > 全域路徑 > 預設 `.worktrees/`
