# /prune 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/prune`

## 描述功能

清除 `continuous-learning-v2` 系統中超過 30 天仍未被審查或晉升的 pending instinct。這些 instinct 是由系統自動生成但從未被人工確認的暫存學習記錄。

## 設計理念

`continuous-learning-v2` 會持續自動生成 pending instinct，但若長期不整理，會累積大量過期或無效的暫存記錄，降低系統品質。`/prune` 提供自動化的清理機制，移除已過期（超過閾值天數）且從未被晉升的 pending instinct，維持 instinct 系統的整潔。

`--dry-run` 模式讓用戶可以先預覽會被刪除的項目再決定是否執行，避免意外刪除。

## 使用情境

- 定期維護 instinct 系統，清理過期記錄
- 系統累積了大量長期未審查的 pending instinct
- 想預覽哪些 instinct 符合清除條件（不實際刪除）

## 使用範例

```bash
# 刪除超過 30 天的 pending instinct（預設）
/prune

# 自訂清除閾值（60 天）
/prune --max-age 60

# 預覽將被刪除的項目（不實際執行）
/prune --dry-run
```

**相關指令：**
- `/projects` — 查看各專案的 instinct 統計
- `/promote` — 將有價值的 instinct 晉升為全域範圍，避免被 prune
- `/instinct-status` — 查看 instinct 詳細狀態
