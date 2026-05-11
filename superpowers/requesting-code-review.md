# Requesting Code Review

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:requesting-code-review` 或在完成功能實作後自動觸發

## 描述功能

派發一個程式碼審查員 subagent，在問題擴大之前及早發現錯誤。審查員獲得精心構建的上下文（而非你的整個 session 歷史），確保他們專注於工作成果，同時也為你保留上下文空間繼續其他工作。

審查的輸入是兩個 git SHA（基準與當前），以及對實作工作的簡要描述。

## 設計理念

核心原則是「早審查，常審查」。透過 subagent 進行審查而非在同一 session 中自我審查，有兩個重要優點：

1. **全新視角**：subagent 沒有你的思維包袱，更容易發現假設錯誤
2. **保留上下文**：審查在獨立 subagent 中進行，不消耗你的 context window

審查結果分三個優先級：Critical（立即修復）、Important（繼續前先修復）、Minor（記錄供日後處理）。

## 使用情境

**強制情境：**
- 在 subagent 驅動開發中，每完成一個任務後
- 完成重要功能後
- 合併到主分支前

**建議情境：**
- 卡住時（需要新鮮視角）
- 重構前（建立基準）
- 修復複雜 bug 後

## 使用範例

**範例 1：完成 Task 2 後的程式碼審查**
```bash
# 取得 git SHA
BASE_SHA=$(git rev-parse HEAD~1)
HEAD_SHA=$(git rev-parse HEAD)

# 派發審查員 subagent（使用 code-reviewer.md 模板）
派發內容：
  DESCRIPTION: 新增了 verifyIndex() 和 repairIndex() 函式，支援 4 種問題類型
  PLAN_OR_REQUIREMENTS: Task 2 來自 docs/superpowers/plans/deployment-plan.md
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661
```

**範例 2：審查結果的處理**
```
審查員回報：
  優點：架構清晰，測試為真實行為而非 mock
  重要問題：缺少進度指示器
  次要問題：magic number (100) 應提取為常數

處理方式：
  → 立即修復「缺少進度指示器」（Important）
  → 提取常數（Minor，可在此任務中順手處理）
  → 繼續 Task 3
```

**範例 3：與工作流程的整合**
```
subagent-driven-development 中的每個任務：
1. Implementer subagent 完成實作
2. Spec reviewer 確認符合規格
3. [呼叫 requesting-code-review] → Code quality reviewer
4. 修復問題 → 標記任務完成 → 進入下一任務
```

## 注意事項

- 永遠不可跳過審查，即使「這很簡單」
- Critical 問題必須立即修復，不可跳過
- Important 問題必須在繼續前修復
- 若審查員判斷有誤，提出技術論據進行反駁（不是情緒性爭論）
- 審查員提出的建議若違反 YAGNI（未使用的功能），可以拒絕並說明原因
- 詳細模板參考：`requesting-code-review/code-reviewer.md`
