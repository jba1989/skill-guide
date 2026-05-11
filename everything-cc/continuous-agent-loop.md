# Continuous Agent Loop

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:continuous-agent-loop`

## 描述功能

持續自主 Agent 迴圈的設計模式集，包含品質關卡、評估機制與錯誤回復控制。這是 ECC v1.8+ 的正式迴圈技能名稱，取代舊版 `autonomous-loops`。

## 設計理念

根據任務類型選擇最適合的迴圈模式，而非一律採用同一種方式。透過品質關卡與評估迴圈確保每次迭代都有可量測的進展，避免無效循環浪費資源。

## 使用情境

- 需要嚴格 CI/PR 控制時 → 使用 `continuous-pr`
- 需要 RFC 分解任務時 → 使用 `rfc-dag`
- 需要探索式平行生成時 → 使用 `infinite`
- 一般預設情境 → 使用 `sequential`

## 使用範例

### 迴圈選擇流程

```text
Start
  |
  +-- 需要嚴格 CI/PR 控制？ → yes → continuous-pr
  |
  +-- 需要 RFC 分解？ → yes → rfc-dag
  |
  +-- 需要探索式平行生成？ → yes → infinite
  |
  +-- 預設 → sequential
```

### 推薦的生產環境組合

1. RFC 分解（`ralphinho-rfc-pipeline`）
2. 品質關卡（`plankton-code-quality` + `/quality-gate`）
3. 評估迴圈（`eval-harness`）
4. Session 持久化（`nanoclaw-repl`）

### 常見失敗模式與處理

| 失敗模式 | 說明 |
|---------|------|
| 迴圈空轉無進展 | 未定義可量測的成功標準 |
| 相同根本原因重複重試 | 需要先修復根本問題 |
| Merge queue 卡住 | 檢查 CI 狀態 |
| 無限升級造成費用暴增 | 設定預算上限 |

### 錯誤回復步驟

1. 凍結迴圈
2. 執行 `/harness-audit`
3. 縮小範圍至失敗的最小單元
4. 以明確的接受標準重新執行
