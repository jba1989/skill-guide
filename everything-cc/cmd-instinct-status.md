# /instinct-status 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/instinct-status`

## 描述功能

顯示當前專案以及全域範圍的所有已學習 instincts（直覺規則），按領域分組展示，並附上信心度視覺化（進度條）和觀察次數統計。專案範圍的 instincts 在 ID 衝突時優先於全域 instincts。

## 設計理念

`/instinct-status` 是 Claude Code 持續學習系統的「儀表板」，讓使用者隨時掌握目前累積了哪些自動行為規則、各規則的可信度，以及它們的適用範圍。信心度視覺化（進度條）讓使用者能快速識別哪些規則已經足夠穩固。

## 使用情境

- 了解 Claude Code 目前「記住」了哪些行為規則
- 確認特定領域（如 testing、security）的 instincts 是否已建立
- 在使用 `/evolve` 前先查看可演化的 instincts 數量
- 匯入 instincts 後確認結果
- 定期審視累積的知識，移除過時的規則

## 使用範例

```
/instinct-status
```

**輸出格式範例：**
```
============================================================
  INSTINCT STATUS - 12 total
============================================================

  Project: my-app (a1b2c3d4e5f6)
  Project instincts: 8
  Global instincts:  4

## PROJECT-SCOPED (my-app)
  ### WORKFLOW (3)
    ███████░░░  70%  grep-before-edit [project]
              trigger: when modifying code

    ████████░░  80%  test-first-workflow [project]
              trigger: when implementing new features

  ### TESTING (2)
    █████████░  85%  validate-assertions [project]
              trigger: when writing tests

## GLOBAL (apply to all projects)
  ### SECURITY (2)
    █████████░  85%  validate-user-input [global]
              trigger: when handling user input

    ████████░░  80%  no-hardcoded-secrets [global]
              trigger: when adding configuration
```

**讀取 instincts 的路徑：**
- 專案 instincts：`~/.claude/homunculus/projects/<project-id>/instincts/`
- 全域 instincts：`~/.claude/homunculus/instincts/`

**相關指令：** `/instinct-export`、`/instinct-import`、`/evolve`、`/learn`
