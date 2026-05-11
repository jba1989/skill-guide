# /checkpoint 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/checkpoint [create|verify|list] [名稱]`

## 描述功能

在開發工作流程中建立或驗證檢查點（checkpoint）。可以在重要節點存下當前狀態（透過 git stash 或 commit），並在後續比對測試通過率、覆蓋率等指標的變化，確認開發進度。

## 設計理念

軟體開發中常常需要「回頭看」——確認某個重構沒有破壞原有功能，或確認新功能的進度符合預期。Checkpoint 系統提供了一個輕量的快照機制，讓開發者可以在任意時間點留下標記，並在之後精確比對差異。

所有的檢查點記錄存放於 `.claude/checkpoints.log`。

## 使用情境

- 開始實作新功能前，建立「起始點」的快照
- 完成核心邏輯後建立里程碑，方便後續重構時比對
- 重構前後驗證測試通過率沒有下降
- 準備提交 PR 前，確認整體進度與起始點的差異
- 多人協作時標記各自的工作節點

## 使用範例

**建立檢查點：**
```
/checkpoint create feature-start
/checkpoint create core-done
/checkpoint create refactor-done
```

**驗證與比對：**
```
/checkpoint verify core-done
/checkpoint verify feature-start
```

**列出所有檢查點：**
```
/checkpoint list
```

**清理舊檢查點（保留最近 5 個）：**
```
/checkpoint clear
```

**典型工作流程：**
```
開始 → /checkpoint create "feature-start"
實作 → /checkpoint create "core-done"
測試 → /checkpoint verify "core-done"
重構 → /checkpoint create "refactor-done"
PR   → /checkpoint verify "feature-start"
```

**驗證報告格式：**
```
CHECKPOINT COMPARISON: feature-start
============================
Files changed: 5
Tests: +12 passed / -0 failed
Coverage: +8%
Build: PASS
```
