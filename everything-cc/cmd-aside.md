# /aside 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/aside <問題>`

## 描述功能

在進行主要任務的過程中，插入一個快速的側邊問答，不中斷也不影響當前任務的進度。回答完畢後，Claude 會自動從原本暫停的地方繼續執行任務。

整個側邊問答期間，Claude 只會「讀取」檔案，絕對不會修改任何檔案，保護任務狀態的完整性。

## 設計理念

開發者在工作時常常會有靈光一閃的疑問，卻不想打斷整個工作流程或開啟新的對話。`/aside` 的設計理念是讓使用者能在不失去上下文脈絡的情況下，快速獲得答案，類似口頭說「等一下，我想問一件事」後再繼續原本的工作。

回應格式固定為：
```
ASIDE: [重述問題]

[你的回答]

— Back to task: [當前任務的一行描述]
```

## 使用情境

- 對 Claude 正在編輯的程式碼感到好奇，想快速了解某個函數或邏輯
- 想確認某個設計決策是否正確，但不想中斷實作流程
- 需要理解一個錯誤、概念或模式，再讓 Claude 繼續執行
- 有與當前任務不相關的小問題，但不想開新的對話
- 想詢問執行緒安全性、效能影響或最佳實踐

## 使用範例

```
/aside what does this function actually return?
```

```
/aside is this pattern thread-safe?
```

```
/aside why are we using X instead of Y here?
```

```
/aside what's the difference between foo() and bar()?
```

```
/aside should we be worried about the N+1 query we just added?
```

**注意事項：**

- 如果問題發現了當前任務的潛在問題，Claude 會先標示警告，等待使用者決定再繼續
- 如果問題其實是要求改變方向（而非側邊提問），Claude 會詢問確認
- 如果沒有附上問題直接輸入 `/aside`，Claude 會提示你輸入問題
