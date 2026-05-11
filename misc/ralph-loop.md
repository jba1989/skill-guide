# 啟動 Ralph Loop

> **Plugin：** ralph-loop
> **類型：** Command
> **呼叫方式：** `/ralph-loop:ralph-loop "提示詞" [--max-iterations N] [--completion-promise TEXT]`

## 描述功能

在當前 session 中啟動 Ralph Loop——一個基於 Ralph Wiggum 技術的迭代式開發循環。執行後，Claude 會持續收到相同的提示詞，每次迭代都能看到前一次的工作成果，不斷改進直到任務完成（透過完成承諾偵測）或達到最大迭代次數為止。

## 設計理念

Ralph Loop 的核心是透過腳本設定 Stop hook，讓 Claude 每次嘗試結束 session 時，系統自動將相同提示詞重新餵入，形成迭代循環。「自我參照」並非 Claude 直接與自己對話，而是 Claude 在每次迭代中看到自己修改過的檔案與 git 歷史，以此作為上下文進行改進。

這個技術被描述為「在不確定的世界中確定性地失敗」——失敗的模式是可預測的，使得透過調整提示詞來系統性改進成為可能。

## 使用情境

- 需要多次嘗試才能收斂的複雜重構任務
- 反覆迭代直到所有測試通過的 TDD 工作流程
- Bug 修復需要多次嘗試才能找到正確解法
- 任何有明確完成標準的迭代型開發任務

## 使用範例

**基本使用：**
```
/ralph-loop:ralph-loop "重構快取層，讓程式碼更清晰易維護" --max-iterations 20
```

**帶完成承諾：**
```
/ralph-loop:ralph-loop "新增測試" --completion-promise "TESTS COMPLETE"
```

**完整範例（Bug 修復）：**
```
/ralph-loop:ralph-loop "修復 auth.ts 中的 token 刷新邏輯。當所有測試通過時輸出 <promise>FIXED</promise>" --completion-promise "FIXED" --max-iterations 10
```

## 指令選項

| 選項 | 說明 |
|------|------|
| `--max-iterations N` | 最大迭代次數，達到後自動停止 |
| `--completion-promise TEXT` | 完成承諾文字，Claude 輸出包含此文字的 `<promise>` 標籤時停止 |

## 完成承諾機制

Claude 必須輸出 `<promise>` 標籤來表示任務完成：
```
<promise>TASK COMPLETE</promise>
```

**重要規則：** 只有在承諾的陳述完全且無庸置疑地為真時，Claude 才能輸出完成承諾。即使感覺卡住或應該退出，也不能輸出虛假的承諾來逃離循環。

## 停止條件

循環在以下情況下停止：
1. Claude 輸出了包含完成承諾文字的 `<promise>` 標籤
2. 達到 `--max-iterations` 設定的最大迭代次數
3. 手動執行 `/ralph-loop:cancel-ralph`

若未設定以上任何條件，循環將無限執行。
