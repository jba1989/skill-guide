# dmux Workflows

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:dmux-workflows`

## 描述功能

使用 dmux（tmux pane 管理器）協調跨 Claude Code、Codex、OpenCode 等 AI harness 的平行 Agent Session。適合需要分治法平行處理的複雜任務，或需要跨多個 Agent 協調工作的情境。

## 設計理念

只有互相獨立的任務才適合平行化。每個 pane 應操作不同的檔案或關注點，並需要在合併前審查各 pane 的輸出以避免衝突。對於可能碰到相同檔案的任務，使用 git worktrees 進行隔離。

## 使用情境

- 同時運行多個 Agent Session
- 協調 Claude Code、Codex 等不同工具的工作
- 複雜任務受益於分治法平行化
- 使用者說「run in parallel」、「split this work」、「use dmux」或「multi-agent」

## 使用範例

### 快速入門

```bash
# 啟動 dmux
dmux

# 建立 Agent panes（在 dmux 中按 'n'，輸入提示）
# Pane 1: "在 src/auth/ 實作 auth middleware"
# Pane 2: "為 user service 寫測試"
# Pane 3: "更新 API 文件"

# 按 'm' 合併結果
```

### 工作流程模式

**模式 1：研究 + 實作**
```
Pane 1（研究）: "研究 Node.js rate limiting 最佳實踐。
  將結果寫入 /tmp/rate-limit-research.md"
Pane 2（實作）: "實作 Express API 的 rate limiting middleware。
  從基本 token bucket 開始，等研究完成後再細化。"
```

**模式 2：多檔案功能**
```
Pane 1: "建立 billing 功能的資料庫 schema 和遷移"
Pane 2: "在 src/api/billing/ 建立 billing API 端點"
Pane 3: "建立 billing 儀表板 UI 元件"
# 全部合併後，在主 pane 進行整合
```

**模式 3：測試 + 修復迴圈**
```
Pane 1（監看）: "以 watch 模式執行測試套件。測試失敗時摘要失敗內容。"
Pane 2（修復）: "根據 pane 1 的錯誤輸出修復失敗的測試"
```

**模式 4：跨工具**
```
Pane 1（Claude Code）: "審查 auth 模組的安全性"
Pane 2（Codex）: "重構 utility functions 以提升效能"
Pane 3（Claude Code）: "為 checkout 流程撰寫 E2E 測試"
```

**模式 5：程式碼審查管線**
```
Pane 1: "審查 src/api/ 的安全漏洞"
Pane 2: "審查 src/api/ 的效能問題"
Pane 3: "審查 src/api/ 的測試覆蓋率缺口"
# 合併所有審查成單一報告
```

### Git Worktree 整合

```bash
# 為可能衝突的任務建立 worktrees
git worktree add -b feat/auth ../feature-auth HEAD
git worktree add -b feat/billing ../feature-billing HEAD

# 在獨立 worktrees 中執行 agents
# Pane 1: cd ../feature-auth && claude
# Pane 2: cd ../feature-billing && claude

# 完成後合併分支
git merge feat/auth
git merge feat/billing
```

### ECC 協調腳本

```json
{
  "sessionName": "skill-audit",
  "baseRef": "HEAD",
  "launcherCommand": "codex exec --cwd {worktree_path} --task-file {task_file}",
  "workers": [
    { "name": "docs-a", "task": "修復 skills 1-4 並撰寫交接筆記。" },
    { "name": "docs-b", "task": "修復 skills 5-8 並撰寫交接筆記。" }
  ]
}
```

### 最佳實踐

1. **只平行化獨立任務**，不要平行化互相依賴的任務
2. **清楚的邊界**，每個 pane 操作不同的檔案或關注點
3. **策略性合併**，合併前先審查 pane 輸出
4. **資源意識**，每個 pane 消耗 API tokens，總 panes 數維持在 5-6 個以下
