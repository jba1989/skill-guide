# 取消 Ralph Loop

> **Plugin：** ralph-loop
> **類型：** Command
> **呼叫方式：** `/ralph-loop:cancel-ralph`

## 描述功能

取消當前正在執行中的 Ralph Loop，透過刪除 `.claude/ralph-loop.local.md` 狀態檔案來停止迭代循環。執行後會回報取消時的迭代次數，讓使用者了解循環執行了多久。若目前沒有活躍的 Ralph Loop，會回報相應訊息。

## 設計理念

Ralph Loop 透過 Stop hook 攔截 Claude 的退出動作來實現循環，因此需要一個明確的機制來中斷這個循環。此指令透過移除狀態檔案，讓 Stop hook 在下次檢查時不再觸發迭代，優雅地終止循環而不需要強制中斷程序。

## 使用情境

- Ralph Loop 已達成目標但尚未自動停止（未設定完成承諾或最大迭代次數）
- 發現任務需求有變更，需要中斷並重新規劃
- Ralph Loop 似乎卡住了或走偏了方向，需要手動介入
- 想在達到 `--max-iterations` 限制前提前停止

## 使用範例

```
/ralph-loop:cancel-ralph
```

**執行流程：**
1. 檢查 `.claude/ralph-loop.local.md` 是否存在
2. 若**不存在**：回報「找不到活躍的 Ralph Loop」
3. 若**存在**：
   - 讀取狀態檔中的 `iteration:` 欄位
   - 刪除狀態檔案
   - 回報：「已取消 Ralph Loop（停止於第 N 次迭代）」

## 注意事項

- 此指令不會影響 Ralph Loop 對程式碼所做的任何修改
- 取消後，所有已修改的檔案仍會保留在工作目錄中
- 若需要恢復 Ralph Loop，可再次執行 `/ralph-loop:ralph-loop` 並傳入相同的提示詞
