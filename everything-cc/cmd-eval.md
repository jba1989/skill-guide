# /eval 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/eval [define|check|report|list] [功能名稱]`

## 描述功能

管理評估驅動開發（eval-driven development）工作流程。可以為功能定義評估標準（capabilities evals）與回歸測試標準（regression evals），執行評估並記錄結果，最終產生包含通過率與出貨建議的完整報告。

## 設計理念

評估驅動開發的核心概念是：在開發功能前先定義「什麼叫做成功」，然後用可重複執行的評估來驗證功能是否達到標準。這與 TDD 類似，但更聚焦在功能層面的品質，而非程式碼的正確性。評估標準儲存在 `.claude/evals/` 目錄中。

## 使用情境

- 為新功能定義明確的成功標準
- 持續追蹤功能的評估通過率
- 確認重構後沒有破壞既有功能（回歸評估）
- 決定功能是否已準備好出貨
- 列出所有功能的評估狀態總覽

## 使用範例

**定義新功能的評估標準：**
```
/eval define user-search
```

**執行評估並檢查結果：**
```
/eval check user-search
```

**產生完整評估報告：**
```
/eval report user-search
```

**列出所有評估定義：**
```
/eval list
```

**清理舊的評估記錄（保留最近 10 次）：**
```
/eval clean
```

**評估定義範本（`.claude/evals/feature-name.md`）：**
```markdown
## EVAL: feature-name

### Capability Evals
- [ ] 能夠處理空字串輸入
- [ ] 能夠正確搜尋中文字元

### Regression Evals
- [ ] 既有的搜尋功能仍正常運作

### Success Criteria
- pass@3 > 90%（能力評估）
- pass^3 = 100%（回歸評估）
```

**評估報告格式：**
```
EVAL REPORT: user-search
Capability pass@1: 67%
Capability pass@3: 100%
Regression pass^3: 100%
RECOMMENDATION: SHIP / NEEDS WORK / BLOCKED
```
