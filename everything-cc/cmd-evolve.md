# /evolve 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/evolve [--generate]`

## 描述功能

分析已學習的 instincts（直覺規則），將相關的 instincts 歸群並推薦演化成更高層次的結構——可能是 Command（使用者觸發的指令）、Skill（自動觸發的技能）或 Agent（複雜多步驟流程）。加上 `--generate` 旗標時，直接產生對應的檔案。

## 設計理念

隨著 Claude Code 在專案中累積越來越多的 instincts，這些零散的規則可能包含重複的模式。`/evolve` 透過聚類分析，將相關的 instincts 自動整合成更結構化、更易維護的 commands、skills 或 agents，讓學習成果更有組織、更容易複用。

**演化規則：**
- instincts 描述「使用者會明確要求的動作」→ 演化為 **Command**
- instincts 描述「應該自動發生的行為」→ 演化為 **Skill**
- instincts 描述「複雜的多步驟流程」→ 演化為 **Agent**

## 使用情境

- instincts 累積到一定數量，想整理成更結構化的工具
- 發現多個 instincts 都在描述同一類任務的不同步驟
- 想將反覆出現的工作流程固化成可重用的 skill 或 command
- 定期維護和優化 Claude Code 的知識庫

## 使用範例

**分析 instincts 並提出演化建議：**
```
/evolve
```

**分析並自動產生演化後的檔案：**
```
/evolve --generate
```

**輸出格式範例：**
```
EVOLVE ANALYSIS - 12 instincts
Project: my-app

## SKILL CANDIDATES
1. Cluster: "adding tests"
   Instincts: 3, Avg confidence: 82%
   Domains: testing

## COMMAND CANDIDATES
  /adding-tests
    From: test-first-workflow
    Confidence: 84%

## AGENT CANDIDATES
  adding-tests-agent
    Covers 3 instincts, Avg confidence: 82%
```

**產生檔案的位置：**
- 專案範圍：`~/.claude/homunculus/projects/<project-id>/evolved/`
- 全域備援：`~/.claude/homunculus/evolved/`

**相關指令：** `/instinct-status`、`/instinct-export`、`/learn`
