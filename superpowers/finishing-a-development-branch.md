# Finishing a Development Branch

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:finishing-a-development-branch` 或在所有任務完成後由執行 skill 自動銜接

## 描述功能

引導完成開發工作的最後階段：驗證測試 → 偵測環境狀態 → 呈現結構化選項 → 執行選擇 → 清理工作樹。確保在呈現選項之前測試通過，並根據環境狀態（正常 repo 或 worktree）提供正確的選項。

## 設計理念

核心原則：**驗證測試 → 偵測環境 → 呈現選項 → 執行選擇 → 清理。**

設計重點是「正確的清理時機」：
- **選項 1（本地合併）和選項 4（丟棄）**：完成後清理工作樹
- **選項 2（建立 PR）和選項 3（保留）**：不清理工作樹，使用者還需要它

此外，永遠只清理由 superpowers 建立的工作樹（路徑在 `.worktrees/`、`worktrees/` 或 `~/.config/superpowers/worktrees/`），不碰由外部環境建立的工作樹。

## 使用情境

- 所有實作任務完成、測試通過後，準備整合工作
- `executing-plans` 或 `subagent-driven-development` 完成所有任務後
- 需要決定如何整合分支工作時

## 使用範例

**範例 1：正常流程**
```
「我正在使用 finishing-a-development-branch skill 完成這份工作。」

步驟 1：驗證測試
$ npm test → 42 tests passed, 0 failed ✅

步驟 2：偵測環境
→ GIT_DIR != GIT_COMMON（在 worktree 中）
→ 分支名稱：feature/add-notifications
→ 顯示標準 4 個選項

步驟 3：呈現選項
「實作完成。你想怎麼處理？

1. 合併回本地 main 分支
2. 推送並建立 Pull Request
3. 保留分支（我稍後自行處理）
4. 丟棄這份工作

選擇哪個選項？」
```

**範例 2：選擇建立 PR**
```
使用者選擇：2

[推送分支]
git push -u origin feature/add-notifications

[建立 PR]
gh pr create --title "feat: add real-time notifications" --body "..."

→ 工作樹保留（使用者還需要它來處理 PR 回饋）
→ 提供 PR URL
```

**範例 3：選擇本地合併**
```
使用者選擇：1

[切換到 main]
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
git checkout main && git pull
git merge feature/add-notifications

[確認測試在合併結果上通過]
npm test → 42 tests passed ✅

[清理工作樹]
git worktree remove .worktrees/feature-add-notifications
git worktree prune
git branch -d feature/add-notifications
```

**範例 4：Detached HEAD 狀態（外部管理的工作區）**
```
→ 只呈現 3 個選項（無本地合併）：
1. 推送為新分支並建立 Pull Request
2. 保留（我稍後自行處理）
3. 丟棄這份工作
→ 不清理工作樹（由外部環境管理）
```

## 注意事項

- 測試失敗時必須停下，不可繼續呈現選項
- 丟棄選項（選項 4）必須要求使用者輸入 `'discard'` 確認
- 在工作樹中執行 `git worktree remove` 之前，必須先 `cd` 到主 repo 根目錄
- 清理工作樹前先確認合併成功，不可先刪後合
- 先執行 `git worktree remove`，再執行 `git branch -d`（反向會失敗）
- 合併後執行 `git worktree prune` 清理過時的登錄
