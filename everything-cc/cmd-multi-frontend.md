# /multi-frontend 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/multi-frontend`

## 描述功能

以 Gemini 為主導的前端開發工作流程，透過多模型協作完成 UI/UX 任務。流程包含六個階段：Research → Ideation → Plan → Execute → Optimize → Review。

Gemini 為前端 UI/UX 設計的權威模型，Codex 提供後端視角作為輔助參考，Claude 擔任協調者與程式碼實作者。

## 設計理念

前端開發需要高度的視覺設計感知與使用者體驗思維。本指令的設計分工：
- **Gemini** 負責 UI/UX 分析、元件設計、視覺方案（信任度高）
- **Codex** 提供後端視角作為參考（前端意見僅供參考）
- **Claude** 統籌協調並執行所有程式碼修改

外部模型完全沒有檔案系統寫入權限，確保 Claude 維持程式碼品質控制。

## 使用情境

- 設計與實作 React/Vue 元件
- 響應式版型設計
- UI 動畫與互動效果
- 設計系統整合與樣式優化
- 可及性（Accessibility）改善
- 複雜 UI 流程設計

## 使用範例

```bash
# 元件設計
/multi-frontend create a responsive data table with sorting and filtering

# 動畫效果
/multi-frontend add smooth page transition animations

# 設計系統整合
/multi-frontend refactor all buttons to use the new design system tokens

# 響應式設計
/multi-frontend make the dashboard layout mobile-friendly
```

**執行流程：**
1. `[Mode: Research]` — 收集現有元件、樣式、設計系統上下文
2. `[Mode: Ideation]` — Gemini 分析 UI 可行性，提出至少 2 個視覺方案
3. `[Mode: Plan]` — Gemini 規劃元件結構與 UI 流程，Claude 整合後請用戶確認
4. `[Mode: Execute]` — Claude 依計畫實作，確保響應式與可及性
5. `[Mode: Optimize]` — Gemini 審查可及性、響應式、效能與設計一致性
6. `[Mode: Review]` — 最終驗證響應式與可及性合規
