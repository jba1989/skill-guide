# Commit、Push 並建立 PR

> **Plugin：** commit-commands
> **類型：** Command
> **呼叫方式：** `/commit-commands:commit-push-pr`

## 描述功能

一鍵完成 Git 工作流程的三個核心步驟：建立 commit、推送分支到遠端，以及透過 GitHub CLI 建立 Pull Request。此指令會自動讀取目前的 git 狀態與差異，並在單一訊息中完成所有操作，不需要任何額外的人工介入。

## 設計理念

將常見的 git 發布流程壓縮成一個單一指令，減少開發者在重複性操作上花費的時間。指令強制在單一回應中完成所有步驟，確保操作的原子性與一致性。若目前位於 `main` 分支，會自動先建立新分支再進行後續操作，保護主分支的安全。

## 使用情境

- 功能開發完成，想要快速建立 PR 請求 code review
- 修復 bug 後需要迅速發布到遠端並建立合併請求
- 想要在不離開 Claude Code 介面的情況下完成完整的 git 發布流程
- 進行小型修改（文件更新、設定調整）需要快速推送時

## 使用範例

```
/commit-commands:commit-push-pr
```

執行後，Claude 會：
1. 讀取目前的 `git status` 與 `git diff HEAD`
2. 確認目前所在分支（若在 `main`，自動建立新分支）
3. 建立一個帶有適當訊息的 commit
4. 將分支推送到 `origin`
5. 使用 `gh pr create` 建立 Pull Request
