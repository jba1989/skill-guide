# /projects 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/projects`

## 描述功能

列出 `continuous-learning-v2` 系統中已知的所有專案，並顯示每個專案的 instinct（學習直覺）統計資料，包括個人 instinct 數量、繼承的 instinct 數量、觀察事件數與最後活躍時間。

## 設計理念

`continuous-learning-v2` 是 ECC 的持續學習系統，會從每個專案中學習程式設計模式並存儲為 instinct。`/projects` 提供一個儀表板視圖，讓開發者了解系統已從哪些專案累積了多少知識，以及各專案的學習狀況。

## 使用情境

- 查看 continuous-learning-v2 系統中所記錄的所有專案
- 了解每個專案已累積的 instinct 數量
- 診斷某專案是否缺乏足夠的學習資料
- 決定哪些專案的 instinct 值得 promote 至全域範圍

## 使用範例

```bash
# 列出所有專案及其統計資料
/projects
```

**輸出格式範例：**
```
專案登錄列表：

my-app
  ID: abc123
  路徑: /Users/user/projects/my-app
  Remote: github.com/user/my-app
  個人 instincts: 12
  繼承 instincts: 5
  觀察事件: 47
  最後活躍: 2026-05-10

another-project
  ID: def456
  ...

全域 instincts 總計: 23
```

**相關指令：**
- `/promote` — 將專案 instinct 晉升為全域範圍
- `/prune` — 清理過期的 pending instincts
- `/instinct-status` — 查看特定 instinct 的詳細狀態
