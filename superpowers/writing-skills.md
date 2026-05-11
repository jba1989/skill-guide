# Writing Skills

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:writing-skills` 或在建立新 skill、編輯現有 skill 時使用

## 描述功能

提供撰寫 skill 文件的完整方法論——這本質上是**將 TDD 應用於流程文件**。你寫測試情境（用 subagent 模擬壓力場景），觀察失敗（基準行為），寫 skill（文件），觀察測試通過（agent 遵守），再重構（堵住漏洞）。

Skill 是可重用技術和模式的參考指南，供未來的 Claude 實例找到並應用有效方法。

## 設計理念

核心鐵律：**沒有失敗的測試，就不能有 skill。**

TDD 與 skill 建立的對應關係：
- 測試案例 = 對 subagent 的壓力情境
- 產品程式碼 = Skill 文件（SKILL.md）
- 測試失敗（RED）= agent 在沒有 skill 時違反規則（基準）
- 測試通過（GREEN）= agent 有了 skill 後遵守規則
- 重構 = 堵住漏洞，同時維持遵守

這個方法確保 skill 確實解決 agent 在壓力下的真實失敗模式，而非只是「看起來正確」的文件。

## 使用情境

- 需要建立新的 skill 時
- 編輯現有 skill 時（也需要測試！）
- 在多個專案中發現重複出現的有效模式時
- 需要讓 agent 在壓力下遵守特定紀律時

**適合建立 skill 的情境：**
- 技術對你來說不是直覺顯而易見的
- 這個模式跨專案廣泛適用
- 其他人會從中受益

**不適合的情境：**
- 一次性解決方案
- 標準實踐（在其他地方已有完善文件）
- 專案特定的慣例（放在 CLAUDE.md）

## 使用範例

**範例 1：完整的 RED-GREEN-REFACTOR 流程**
```
RED：建立壓力情境
→ 給 subagent 時間壓力 + 沉沒成本壓力 + 疲勞壓力
→ 在沒有 skill 的情況下執行
→ 記錄 agent 使用的確切合理化藉口

例：「測試太簡單不值得寫」、「先寫程式碼後補測試也一樣」

GREEN：寫最小 skill
→ 只針對上述具體失敗模式撰寫
→ 用同樣的情境重新測試
→ 確認 agent 現在遵守

REFACTOR：堵住漏洞
→ Agent 找到新的合理化方式？加入明確的反駁
→ 建立合理化藉口表格
→ 建立紅旗清單
→ 重複測試直到堅不可摧
```

**範例 2：SKILL.md 結構**
```yaml
---
name: my-skill-name
description: Use when [具體觸發條件和症狀]
---

# Skill 名稱

## Overview
這是什麼？核心原則 1-2 句話。

## When to Use
[決策流程圖（若非顯而易見）]
使用情境列表
不適用情境

## Core Pattern
前後程式碼對比

## Quick Reference
掃描用的表格或清單

## Common Mistakes
常見錯誤及修正方式
```

**範例 3：描述欄位的正確寫法**
```yaml
# 錯誤：摘要了 skill 的流程（agent 可能直接依描述行事而不讀完整 skill）
description: Use when executing plans - dispatches subagent per task with code review

# 正確：只描述觸發條件
description: Use when executing implementation plans with independent tasks in the current session
```

## 注意事項

- YAML frontmatter 總長度不超過 1024 字元
- `name` 只能使用字母、數字、連字號（不可有括號或特殊符號）
- `description` 必須以「Use when...」開頭，只描述觸發條件，**絕不摘要 skill 的流程**
- 每個 skill 必須在部署前完成完整的 RED-GREEN-REFACTOR 測試，不可批次建立後統一測試
- 為紀律型 skill（如 TDD、驗證）需明確列出所有合理化藉口的反駁
- 加入「紅旗清單」讓 agent 自我檢查是否在合理化
- 參考詳細方法論：`testing-skills-with-subagents.md`、`persuasion-principles.md`
