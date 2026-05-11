# /rules-distill 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/rules-distill`

## 描述功能

掃描已安裝的 skills，從中提取跨領域的共通原則，並將這些原則精煉（distill）成 rules 檔案。相當於從大量的「如何做」（skills）中歸納出「應該做什麼」（rules）。

## 設計理念

ECC 區分兩種知識層次：
- **Skills**：具體、可操作的深度參考資料（「如何做」）
- **Rules**：跨領域的通用標準與原則（「應該做什麼」）

當 skills 累積到一定數量，其中隱藏的共通最佳實踐模式往往需要手動整理才能提升為明確的 rules。`/rules-distill` 自動化了這個知識蒸餾過程，掃描所有已安裝的 skills，識別反覆出現的原則，生成對應的 rules 文件。

具體執行流程由 `rules-distill` skill 定義。

## 使用情境

- 安裝了大量新 skills 後，想提煉出通用原則
- 定期維護 rules 體系，確保 rules 反映最新的最佳實踐
- 從特定語言/框架的 skills 中歸納出對應的 rules
- 建立新語言支援時，從現有 skills 快速生成初始 rules

## 使用範例

```bash
# 掃描所有 skills 並蒸餾出 rules
/rules-distill
```

**相關概念：**
- `/skill-create` — 從 git 歷史生成 skill 檔案
- `/skill-health` — 查看 skill 健康度儀表板
- Rules 目錄結構：`~/.claude/rules/common/`（通用）+ `~/.claude/rules/{language}/`（語言特定）
