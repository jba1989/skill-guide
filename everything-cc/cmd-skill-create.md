# /skill-create 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/skill-create`

## 描述功能

分析本地 git 歷史記錄，從中提取程式碼模式並生成 SKILL.md 檔案，讓 Claude 學習你的團隊慣例。這是 Skill Creator GitHub App 的本地版本。

## 設計理念

每個團隊都有自己的程式碼慣例、工作流程和架構模式，這些知識往往只存在於開發者的腦中或散落在 git 歷史中。`/skill-create` 透過分析 git commit 歷史，自動識別這些模式並生成結構化的 SKILL.md 文件，讓 Claude 能在後續工作中套用這些團隊特有的最佳實踐。

**分析的模式類型：**
- Commit 訊息慣例（conventional commits 等）
- 檔案共同修改模式（一起變動的檔案）
- 工作流程序列（重複出現的檔案修改順序）
- 架構（目錄結構和命名慣例）
- 測試模式（測試檔案位置、命名、覆蓋率）

## 使用情境

- 加入新專案，想讓 Claude 了解該專案的慣例
- 將隱性的團隊知識顯性化為文件
- 為 `continuous-learning-v2` 系統建立初始 instinct
- 在新進成員 onboarding 過程中記錄程式碼慣例

## 使用範例

```bash
# 分析當前 repo（預設分析最近 200 個 commit）
/skill-create

# 分析最近 100 個 commit
/skill-create --commits 100

# 指定輸出目錄
/skill-create --output ./skills

# 同時生成 instinct（供 continuous-learning-v2 使用）
/skill-create --instincts
```

**生成的 SKILL.md 格式：**
```markdown
---
name: my-app-patterns
description: Coding patterns from my-app repository
version: 1.0.0
source: local-git-analysis
analyzed_commits: 150
---

# My App Patterns

## Commit Conventions
## Code Architecture
## Workflows
## Testing Patterns
```

**進階功能：**
對於超過 10,000 個 commit、多人協作分享、自動 PR 等需求，可使用 [Skill Creator GitHub App](https://github.com/apps/skill-creator)。

**相關指令：**
- `/instinct-import` — 匯入生成的 instinct
- `/instinct-status` — 查看已學習的 instinct
- `/evolve` — 將 instinct 群集化為 skill/agent
