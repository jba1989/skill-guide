# /multi-workflow 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/multi-workflow`

## 描述功能

多模型協作完整開發工作流程，整合六個階段：Research → Ideation → Plan → Execute → Optimize → Review。具備智慧路由：前端任務導向 Gemini，後端任務導向 Codex。

這是 ECC 多模型系統的「全流程一站式」指令，將 `/multi-plan` 和 `/multi-execute` 的功能整合進單一連貫工作流，並在每個階段後請用戶確認。

## 設計理念

完整的軟體開發需要研究、構思、規劃、執行、優化、審查六個環節缺一不可。本指令採用品質門控（quality gate）設計：每個階段分數低於 7 分或用戶不批准，則強制停止。

多模型分工：
- **ace-tool MCP**（可選）— 程式碼擷取 + 提示詞增強
- **Codex** — 後端邏輯、演算法、除錯（後端權威，信任度高）
- **Gemini** — 前端 UI/UX、視覺設計（前端專家，後端意見僅供參考）
- **Claude** — 統籌協調、規劃、執行、交付

需求完整度評分維度（0-10）：目標清晰度（0-3）、預期結果（0-3）、範圍邊界（0-2）、限制條件（0-2）。

## 使用情境

- 需要完整開發週期的新功能實作
- 全端功能（同時涉及前後端）
- 希望在每個里程碑都有用戶確認點的複雜任務
- 需要多模型協作審查的重要功能

## 使用範例

```bash
# 全端功能
/multi-workflow add user profile page with avatar upload

# 後端任務
/multi-workflow implement rate limiting for API endpoints

# 前端任務
/multi-workflow redesign the dashboard with new chart components
```

**執行流程：**
1. `[Mode: Research]` — 提示詞增強（可選）、程式碼上下文擷取、需求完整度評分
2. `[Mode: Ideation]` — Codex + Gemini 並行分析，輸出至少 2 個方案供用戶選擇
3. `[Mode: Plan]` — 雙模型並行規劃，Claude 整合計畫，儲存至 `.claude/plan/`
4. `[Mode: Execute]` — 依計畫實作，在關鍵里程碑請求回饋
5. `[Mode: Optimize]` — Codex（安全/效能）+ Gemini（可及性/設計）並行審查
6. `[Mode: Review]` — 最終驗證，請求用戶最終確認
