# NanoClaw REPL

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:nanoclaw-repl`

## 描述功能

NanoClaw v2 是 ECC 內建的零依賴、具有 Session 感知能力的 REPL（互動式命令環境），基於 `claude -p` 建構。支援持久化 Markdown 格式的 Session、模型切換、動態技能載入、Session 分支、跨 Session 搜尋、歷史壓縮，以及多格式匯出。

## 設計理念

- 零外部執行期依賴（Zero external runtime dependencies）
- 以 Markdown 作為資料庫，確保可攜性與可讀性
- 所有指令處理器保持確定性（Deterministic）且僅在本機執行
- 透過 `scripts/claw.js` 運行與擴充

## 使用情境

- 需要持久化且可追蹤的 AI 對話 Session
- 在同一 Session 中切換不同 AI 模型
- 動態載入特定 ECC 技能以擴充功能
- 在高風險操作前分支 Session，以便回溯
- 在重大里程碑後壓縮對話歷史
- 匯出 Session 以分享或存檔

## 使用範例

```bash
# 切換模型
/model claude-opus-4-5

# 動態載入技能
/load python-patterns

# 分支 Session（在執行高風險操作前）
/branch feature-experiment

# 壓縮對話歷史（在主要里程碑後）
/compact

# 匯出 Session
/export markdown

# 查看 Session 指標
/metrics

# 跨 Session 搜尋
/search "API key handling"
```

**操作建議：**
1. 保持每個 Session 專注於特定任務
2. 在高風險變更前先分支
3. 在重大里程碑後壓縮
4. 分享或存檔前先匯出
