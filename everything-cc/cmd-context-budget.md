# /context-budget 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/context-budget [--verbose]`

## 描述功能

分析 Claude Code 設定中各個元件（agents、skills、MCP servers、rules 等）的上下文視窗（context window）使用量，找出消耗過多 token 的瓶頸，並提供可行的優化建議，協助降低 token 負擔並避免效能警告。

預設輸出摘要與優先建議；加上 `--verbose` 旗標則顯示每個元件的詳細分析。

## 設計理念

Claude Code 的上下文視窗是有限的（預設 200K tokens），而 agents、skills、MCP servers、rules 等元件都會佔用這個空間。隨著設定越來越複雜，token 消耗可能悄悄超出預期，導致效能下降或工作流程受限。`/context-budget` 讓使用者對自己的設定有清楚的掌握，並採取針對性的優化行動。

分析流程分四個階段：Inventory（盤點）→ Classify（分類）→ Detect Issues（偵測問題）→ Report（報告）。

## 使用情境

- Claude Code 運作越來越慢，懷疑是上下文過載
- 設定了大量 skills 或 agents，想了解實際的 token 消耗
- 看到上下文視窗使用量的警告訊息
- 想優化 Claude Code 設定，降低成本或提升回應速度
- 定期健康檢查 Claude Code 的設定效率

## 使用範例

**標準模式（顯示摘要與建議）：**
```
/context-budget
```

**詳細模式（顯示每個元件的 token 分析）：**
```
/context-budget --verbose
```

**報告內容包含：**
- 各元件的 token 估算值
- 上下文視窗使用佔比
- 高消耗元件的詳細分析
- 優化建議（例如：精簡 rules 內容、限制自動載入的 skills 數量）
- 問題元件的確切檔案路徑
