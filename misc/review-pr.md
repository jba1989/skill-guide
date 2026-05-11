# 全面 PR 審查

> **Plugin：** pr-review-toolkit
> **類型：** Command
> **呼叫方式：** `/pr-review-toolkit:review-pr [review-aspects]`

## 描述功能

使用多個專門的 AI Agent 對 Pull Request 進行全面性審查，每個 Agent 負責不同的程式碼品質面向。指令會分析 git 差異，根據變更的性質選擇適用的 Agent，並彙整所有發現，提供一份包含關鍵問題、重要建議與正向觀察的完整報告。

## 設計理念

單一的程式碼審查往往無法兼顧所有面向。此指令將審查工作拆分給多個專才 Agent，每個 Agent 在其專業領域進行深度分析，最後由主流程彙整結果，確保審查的廣度與深度兼具。支援循序與平行兩種執行模式，彈性適應不同需求。

## 使用情境

- 建立 PR 之前，想確保程式碼品質符合標準
- 完成功能開發後，進行最終的程式碼健檢
- 收到 PR 回饋後修正，想驗證問題是否已解決
- 想針對特定面向（例如只檢查錯誤處理或測試覆蓋率）進行快速審查

## 使用範例

**完整審查（預設）：**
```
/pr-review-toolkit:review-pr
```

**指定特定審查面向：**
```
/pr-review-toolkit:review-pr tests errors
# 只審查測試覆蓋率和錯誤處理

/pr-review-toolkit:review-pr comments
# 只審查程式碼註解

/pr-review-toolkit:review-pr simplify
# 只進行程式碼簡化建議
```

**平行執行所有審查：**
```
/pr-review-toolkit:review-pr all parallel
```

## 可用審查面向

| 面向 | Agent | 說明 |
|------|-------|------|
| `code` | code-reviewer | 一般程式碼品質與專案規範 |
| `tests` | pr-test-analyzer | 測試覆蓋率與完整性 |
| `comments` | comment-analyzer | 程式碼註解正確性 |
| `errors` | silent-failure-hunter | 靜默錯誤與錯誤處理 |
| `types` | type-design-analyzer | 型別設計與不變量 |
| `simplify` | code-simplifier | 程式碼簡化與可讀性 |

## 輸出格式

審查完成後，報告分為以下區段：
- **關鍵問題**（合併前必須修正）
- **重要問題**（應該修正）
- **建議**（可以考慮改進）
- **優點**（做得好的地方）
- **建議行動計畫**（優先處理順序）
