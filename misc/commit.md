# 建立 Git Commit

> **Plugin：** commit-commands
> **類型：** Command
> **呼叫方式：** `/commit-commands:commit`

## 描述功能

根據目前工作目錄的變更，自動產生並執行一個適當的 Git commit。指令會讀取 git 狀態、差異內容與近期 commit 歷史，然後在單一操作中完成暫存（stage）與提交（commit），無需手動輸入 commit 訊息。

## 設計理念

讓 Claude 依據實際程式碼變更的語義，自動撰寫符合慣例的 commit 訊息，避免開發者在撰寫 commit 訊息上耗費時間或寫出語意不清的訊息。透過讀取近期 commit 歷史，指令能夠學習並遵循該專案既有的 commit 風格。

## 使用情境

- 完成一個功能或修復後，想要快速建立一個語意清晰的 commit
- 不確定如何為目前的變更撰寫合適的 commit 訊息
- 希望 commit 訊息風格與專案歷史保持一致
- 快速迭代開發中，不想中斷思考流程去手動撰寫 commit

## 使用範例

```
/commit-commands:commit
```

執行後，Claude 會：
1. 讀取 `git status`（了解目前工作區狀態）
2. 讀取 `git diff HEAD`（了解所有已暫存和未暫存的變更）
3. 讀取目前分支名稱
4. 讀取最近 10 筆 commit（參考訊息風格）
5. 一次性執行暫存與 commit，並附上適當的訊息

> 注意：此指令僅執行 commit，不會 push 到遠端。如需同時 push 並建立 PR，請使用 `/commit-commands:commit-push-pr`。
