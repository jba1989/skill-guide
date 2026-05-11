# /multi-execute 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/multi-execute`

## 描述功能

多模型協作執行指令。從計畫檔案中獲取原型 → Claude 重構並實作 → 多模型審計交付。

這是 `/multi-plan` 的執行配對指令：`/multi-plan` 負責生成計畫，用戶確認後由 `/multi-execute` 讀取計畫並執行實作。

## 設計理念

執行階段遵循「髒原型重構」原則：Codex 和 Gemini 提供的 Unified Diff 被視為「髒原型」，Claude 必須將其重構為生產級程式碼。核心原則包括：

- **程式碼主權**：所有檔案修改由 Claude 執行，外部模型無寫入權限
- **髒原型重構**：外部模型輸出視為草稿，必須重構至生產品質
- **信任規則**：後端邏輯跟隨 Codex，前端設計跟隨 Gemini
- **最小變更**：只修改必要程式碼，避免副作用
- **強制審計**：修改後必須進行多模型 Code Review

任務類型自動路由：
- 前端/UI → Gemini
- 後端/邏輯 → Codex
- 全端 → Codex 與 Gemini 並行

## 使用情境

- 在 `/multi-plan` 生成並確認計畫後執行實作
- 執行已有 SESSION_ID 的計畫檔案
- 需要多模型品質審計的功能實作

## 使用範例

```bash
# 執行計畫檔案（最常用）
/multi-execute .claude/plan/user-auth.md

# 直接描述任務（需先確認）
/multi-execute implement user authentication based on previous plan
```

**執行流程：**
1. `[Mode: Prepare]` — 讀取計畫，識別任務類型（前端/後端/全端）
2. `[Mode: Retrieval]` — 快速擷取相關程式碼上下文
3. `[Mode: Prototype]` — 呼叫 Codex/Gemini 取得實作原型（Unified Diff）
4. `[Mode: Implement]` — Claude 重構原型，執行實際程式碼修改
5. `[Mode: Audit]` — 並行呼叫 Codex + Gemini 進行 Code Review，整合回饋修正
