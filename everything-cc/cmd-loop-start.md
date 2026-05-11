# /loop-start 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/loop-start [pattern] [--mode safe|fast]`

## 描述功能

啟動一個帶有安全預設值的自主循環（autonomous loop）流程。先確認 repository 狀態、選擇循環模式、啟用必要的 hooks，然後建立循環計畫並輸出到 `.claude/plans/` 目錄，最後顯示啟動與監控循環的指令。

## 設計理念

自主循環是讓 Claude Code 持續執行任務（如連續開 PR、順序實作多個功能）的機制。`/loop-start` 的設計以「安全優先」為原則，預設模式（safe）包含嚴格的品質門檻和檢查點，確保循環過程中不會在錯誤上越走越遠。所有循環都必須有明確的停止條件。

## 使用情境

- 需要自動化、循序執行一系列開發任務
- 實作一個功能清單中的多個獨立功能
- 持續整合流程：實作 → 測試 → PR → 下一個任務
- RFC-DAG 驅動的開發流程
- 監控長時間運行的自動化開發任務

## 使用範例

**啟動循序模式（預設安全模式）：**
```
/loop-start sequential
```

**啟動連續 PR 模式：**
```
/loop-start continuous-pr
```

**啟動 RFC-DAG 模式（快速模式）：**
```
/loop-start rfc-dag --mode fast
```

**無限循環模式：**
```
/loop-start infinite
```

**可用循環模式（pattern）：**

| 模式 | 說明 |
|------|------|
| `sequential` | 循序執行任務清單 |
| `continuous-pr` | 持續建立 Pull Request |
| `rfc-dag` | 依 RFC DAG 結構執行 |
| `infinite` | 無限循環（需明確停止條件） |

**可用執行模式（--mode）：**

| 模式 | 說明 |
|------|------|
| `safe`（預設） | 嚴格品質門檻與檢查點 |
| `fast` | 降低門檻以提升速度 |

**啟動前安全檢查：**
- 確認測試在第一個循環迭代前通過
- 確認 `ECC_HOOK_PROFILE` 未全域停用
- 確認循環有明確的停止條件

**相關指令：** `/loop-status`
