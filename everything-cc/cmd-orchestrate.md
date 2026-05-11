# /orchestrate 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/orchestrate`

## 描述功能

順序式多 Agent 工作流程指令，適用於複雜任務的協調執行。每個 Agent 完成後產出「交接文件」，傳遞給下一個 Agent，最終彙整成完整報告。

支援四種預設工作流類型，也可自訂 Agent 序列。

## 設計理念

複雜任務需要多個專業角色依序協作：規劃者分析需求、TDD 指導者確保測試先行、程式碼審查者把關品質、安全審查者確保安全。

每個 Agent 之間透過「HANDOFF 文件」傳遞上下文，確保資訊不遺失。支援 tmux/worktree 外部並行工作環境，適合需要隔離 git 狀態的長時間任務。

**預設工作流類型：**
- `feature`：`planner → tdd-guide → code-reviewer → security-reviewer`
- `bugfix`：`planner → tdd-guide → code-reviewer`
- `refactor`：`architect → code-reviewer → tdd-guide`
- `security`：`security-reviewer → code-reviewer → architect`

## 使用情境

- 實作需要完整品質保證的新功能
- 修復需要測試驗證的 Bug
- 安全敏感的功能（認證、支付、個人資料）
- 大型重構需要多角度審查
- 跨多個 session 或 worktree 的長時間任務

## 使用範例

```bash
# 功能開發工作流
/orchestrate feature "Add user authentication"

# Bug 修復工作流
/orchestrate bugfix "Fix race condition in order processing"

# 重構工作流
/orchestrate refactor "Redesign caching layer"

# 安全審查工作流
/orchestrate security "Review payment processing module"

# 自訂 Agent 序列
/orchestrate custom "architect,tdd-guide,code-reviewer" "Redesign caching layer"
```

**HANDOFF 文件格式：**
```markdown
## HANDOFF: planner -> tdd-guide

### Context
[上一個 Agent 做了什麼]

### Findings
[關鍵發現或決策]

### Files Modified
[修改的檔案列表]

### Open Questions
[待下一個 Agent 處理的未解事項]

### Recommendations
[建議的下一步]
```

**最終報告輸出：**
包含工作流摘要、各 Agent 輸出、修改的檔案、測試結果、安全狀態，以及最終建議（SHIP / NEEDS WORK / BLOCKED）。
