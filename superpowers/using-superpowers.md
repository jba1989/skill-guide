# Using Superpowers

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:using-superpowers` 或在對話開始時自動觸發

## 描述功能

建立如何找到並使用 superpowers skills 的基礎規則。這是整個 superpowers 框架的入口點 skill，定義了：何時呼叫 skill、呼叫的優先順序、不同平台的使用方式，以及常見的合理化藉口（紅旗）。

核心規則：**在任何回應或行動之前，先呼叫相關 skill。即使只有 1% 的機率某個 skill 可能適用，也必須先呼叫它。**

## 設計理念

Superpowers skills 覆蓋了 Claude 的預設系統提示行為，但使用者指令的優先級永遠高於 skill。

優先級順序：
1. **使用者的明確指令**（CLAUDE.md、GEMINI.md、AGENTS.md、直接請求）— 最高優先級
2. **Superpowers skills** — 覆蓋預設系統行為
3. **預設系統提示** — 最低優先級

Skill 分兩種類型：
- **嚴格型**（TDD、除錯）：精確遵守，不可因「靈活應變」而偏離紀律
- **彈性型**（模式類）：根據情境調整原則的應用方式

## 使用情境

- 對話開始時（建立如何使用 skill 的基礎規則）
- 任何任務開始前，評估是否有適用的 skill
- 即將進入 Plan Mode 之前（確認是否已完成 brainstorming）

**注意：** 此 skill 不適用於被派發為 subagent 執行特定任務的情況。

## 使用範例

**範例 1：對話開始的 skill 搜尋流程**
```
使用者：「幫我加入使用者認證功能」

→ 評估：可能適用 brainstorming（創意工作前必用）
→ 呼叫 brainstorming skill
→ 依 skill 指引進行設計對話
```

**範例 2：多個 skill 可能適用時**
```
使用者：「修復這個 bug」

→ 優先呼叫流程型 skill：systematic-debugging（決定如何接近問題）
→ 後呼叫實作型 skill：test-driven-development（指導修復方式）
→ 完成後呼叫：verification-before-completion（確認修復有效）
```

**範例 3：進入 Plan Mode 前**
```
→ 評估：是否已完成 brainstorming？
→ 若未完成 → 先呼叫 brainstorming skill
→ 完成後 → 繼續進入計畫撰寫
```

**範例 4：不同平台的使用方式**
```
Claude Code：使用 Skill 工具呼叫
Copilot CLI：使用 skill 工具（參考 references/copilot-tools.md）
Gemini CLI：透過 activate_skill 工具（會自動載入工具對應）
```

## 注意事項

- 即使你「記得」這個 skill 的內容，也要重新呼叫它，因為 skill 會更新
- 使用者說「做 X」不代表跳過工作流程——使用者說的是**做什麼**，不是**怎麼做**
- Skill 有清單時，為清單中的每個項目建立 TodoWrite 任務來追蹤進度
- 常見的合理化紅旗（遇到這些想法就停下來檢查）：
  - 「這只是個簡單問題」→ 問題也是任務，檢查 skill
  - 「我需要先了解更多背景」→ Skill 會告訴你如何取得資訊
  - 「我知道這個 skill 的內容了」→ 了解概念 ≠ 使用 skill，呼叫它
  - 「這個 skill 太重了」→ 簡單的事也會變複雜，使用它
