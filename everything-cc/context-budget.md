# Context Budget

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:context-budget`

## 描述功能

審查 Claude Code session 中所有已載入元件（agents、skills、MCP servers、rules）的上下文窗口（context window）消耗，識別膨脹、冗餘元件，並產生優先排序的節省 token 建議。幫助使用者了解實際的上下文空間剩餘量，並在加入更多元件前評估空間是否足夠。

## 設計理念

Context Window 管理四個階段：

1. **清查（Inventory）**：掃描所有元件目錄，估算每個元件的 token 消耗
   - Agents（`agents/*.md`）：> 200 行標記為「重型」
   - Skills（`skills/*/SKILL.md`）：> 400 行標記
   - Rules（`rules/**/*.md`）：> 100 行標記
   - MCP Servers：每個工具 schema 約 500 tokens，> 20 個工具標記為警告
   - CLAUDE.md：超過 300 行總計標記

2. **分類（Classify）**：將每個元件分為「始終需要」、「有時需要」、「很少需要」

3. **偵測問題（Detect Issues）**：膨脹的 agent 描述、冗餘元件、MCP 過度訂閱

4. **報告（Report）**：量化的上下文預算報告，附優先排序的最佳化建議

核心洞察：**MCP 工具 schema 是最大的 token 消耗杠杆**——每個工具 ~500 tokens，一個 30 工具的 server 消耗超過所有 skills 的總和。

## 使用情境

- Session 效能感覺遲緩或輸出品質下降
- 最近新增了許多 skills、agents 或 MCP servers
- 想了解實際可用的上下文空間剩餘量
- 規劃新增更多元件前，需要評估是否有空間
- 執行 `/context-budget` 指令（此 skill 提供支援）

## 使用範例

**基本審查：**

```
使用者: /context-budget
結果: 掃描設置 → 16 agents（12,400 tokens）、28 skills（6,200）、87 MCP 工具（43,500）、2 個 CLAUDE.md（1,200）
      標記：3 個重型 agents、14 個 MCP servers（3 個可用 CLI 替換）
      最大節省：移除 3 個 MCP servers → -27,500 tokens（47% 開銷減少）
```

**詳細模式（--verbose）：**

輸出每個檔案的 token 計數、最重檔案的逐行分解、重疊元件間的冗餘行，以及 MCP 工具清單（含每個工具的 schema 大小估算）。

**擴展前的空間檢查：**

```
使用者: 我想新增 5 個 MCP servers，有空間嗎？
結果: 目前開銷 33% → 新增 5 個 servers（約 50 個工具）會增加約 25,000 tokens → 推至 45% 開銷
      建議：先移除 2 個可用 CLI 替換的 servers，維持在 40% 以下
```

**上下文預算報告格式：**

```
Context Budget Report
═══════════════════════════════════════
Total estimated overhead: ~XX,XXX tokens
Context model: Claude Sonnet (200K window)
Effective available context: ~XXX,XXX tokens (XX%)

Component Breakdown:
┌─────────────────┬────────┬───────────┐
│ Component       │ Count  │ Tokens    │
├─────────────────┼────────┼───────────┤
│ Agents          │ N      │ ~X,XXX    │
│ Skills          │ N      │ ~X,XXX    │
│ Rules           │ N      │ ~X,XXX    │
│ MCP tools       │ N      │ ~XX,XXX   │
│ CLAUDE.md       │ N      │ ~X,XXX    │
└─────────────────┴────────┴───────────┘

⚠ Issues Found (N):
Top 3 Optimizations:
1. [動作] → 節省約 X,XXX tokens
2. [動作] → 節省約 X,XXX tokens
```

**最佳實踐：**
- Token 估算：散文用 `字數 × 1.3`，程式碼多的檔案用 `字元數 / 4`
- Agent 描述始終被載入（即使 agent 從未被呼叫，其 description 欄位也存在於每個 Task 工具上下文中）
- 變更後執行審查（每次新增 agent、skill 或 MCP server 後）
- 詳細模式用於除錯，不用於常規審查
