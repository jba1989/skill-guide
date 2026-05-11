# /promote 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/promote`

## 描述功能

將 `continuous-learning-v2` 系統中專案範圍（project scope）的 instinct 晉升為全域範圍（global scope）。晉升後的 instinct 可在所有專案中被 Claude 套用。

## 設計理念

`continuous-learning-v2` 的學習是分層的：首先在特定專案中累積觀察，當某個模式在多個專案中重複出現，就代表這是一個普遍性的良好實踐，值得晉升為全域 instinct。

`/promote` 實作了這個「從局部到全域」的晉升機制：
- **自動偵測候選**：找出出現在至少 2 個專案且信心度達標的 instinct
- **指定晉升**：可直接指定特定 instinct ID 進行晉升
- **試運行模式**：`--dry-run` 預覽晉升候選，不實際執行

晉升的 instinct 會寫入 `~/.claude/homunculus/instincts/personal/` 並標記 `scope: global`。

## 使用情境

- 在多個專案中發現相同的良好模式，希望全域套用
- 定期維護 instinct 系統，將成熟的學習提升為全域原則
- 確認某個特定 instinct 已準備好在所有專案中使用

## 使用範例

```bash
# 自動偵測並晉升候選 instinct
/promote

# 預覽晉升候選（不實際執行）
/promote --dry-run

# 強制晉升所有合格候選（不詢問確認）
/promote --force

# 晉升特定 instinct
/promote grep-before-edit
```

**晉升條件：**
- 出現在至少 2 個不同專案中
- 信心度達到設定閾值
- 未被手動標記為不晉升

**相關指令：**
- `/projects` — 查看各專案的 instinct 統計
- `/prune` — 清理過期的 pending instincts
- `/instinct-status` — 查看 instinct 詳細狀態
