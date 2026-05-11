# /skill-health 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/skill-health`

## 描述功能

顯示 skill 組合的健康度儀表板，包含成功率折線圖（sparkline）、失敗模式分群、待審核的修改提案（pending amendments），以及版本歷史時間軸。

## 設計理念

Skills 不是靜態的，它們的品質會隨時間變化。某些 skill 可能在特定情境下反覆失敗，或者有改進提案等待審核。`/skill-health` 提供一個一站式的健康度視圖，讓維護者快速識別需要關注的 skill，及時進行優化或版本更新。

**儀表板面板：**
- **成功率（30天）**：每個 skill 的每日成功率折線圖
- **失敗模式**：群集化的失敗原因，含水平長條圖
- **待審核修改**：尚未審查的修改提案清單
- **版本歷史**：每個 skill 的版本快照時間軸

## 使用情境

- 定期查看 skill 組合的整體健康狀況
- 識別成功率下降的問題 skill
- 審查待處理的 skill 修改提案
- 決定哪些 skill 需要執行 `/evolve` 進行優化

## 使用範例

```bash
# 完整儀表板視圖
/skill-health

# 只顯示失敗模式面板
/skill-health --panel failures

# 機器可讀的 JSON 輸出（供自動化腳本使用）
/skill-health --json
```

**相關指令：**
- `/skill-create` — 從 git 歷史生成新的 skill
- `/evolve` — 優化健康度下降的 skill
- `instinct-status` — 查看 instinct 學習狀態
