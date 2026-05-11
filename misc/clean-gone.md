# 清理已刪除的遠端分支

> **Plugin：** commit-commands
> **類型：** Command
> **呼叫方式：** `/commit-commands:clean_gone`

## 描述功能

自動清理本地端所有狀態為 `[gone]` 的 Git 分支——即已在遠端被刪除但本地仍殘留的分支。此指令不僅會刪除這些分支，還會一併移除對應的 Git worktree（如果存在的話），徹底清理本地倉庫的狀態。

## 設計理念

長期開發專案中，PR 合併後遠端分支通常會被刪除，但本地的追蹤分支卻容易殘留造成混亂。此指令採用自動化方式，先安全地列出所有 `[gone]` 分支，再依序處理 worktree 移除與分支刪除，確保清理過程有條有理且不誤刪有效分支。

## 使用情境

- 定期維護本地倉庫，移除已合併並關閉的 PR 所留下的分支
- 專案協作中，遠端分支頻繁建立與刪除，需要批次整理本地環境
- 使用 Git worktree 功能後，想一次性清理不再需要的 worktree 與對應分支
- 發現 `git branch -v` 顯示大量 `[gone]` 項目時

## 使用範例

```
/commit-commands:clean_gone
```

執行後，Claude 會依序：
1. 執行 `git branch -v` 列出所有本地分支狀態
2. 執行 `git worktree list` 確認是否有關聯的 worktree
3. 對每個 `[gone]` 分支：
   - 若有關聯的 worktree，先強制移除 worktree
   - 再刪除本地分支（使用 `git branch -D`）
4. 回報清理結果（哪些 worktree 和分支被移除）

若沒有任何 `[gone]` 分支，會回報不需要清理。
