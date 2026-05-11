# Continuous Learning v2

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:continuous-learning-v2`

## 描述功能

基於 Instinct（本能）的進階學習系統（v2.1），透過 hooks 觀察 Session 行為，建立帶有信心分數的原子化 instinct，並將其演化為 skills、commands 或 agents。v2.1 新增專案範圍隔離，防止跨專案污染。

## 設計理念

v1 版本依賴 skills 觀察（只有 50–80% 可靠），v2 改用 hooks 觀察（100% 可靠）。將學到的行為拆分為最小原子單位「instinct」，每個 instinct 都有信心分數、領域標籤與支撐證據。v2.1 進一步依專案隔離 instincts，React 模式留在 React 專案，Python 慣例留在 Python 專案。

## 使用情境

- 設定從 Claude Code Session 自動學習
- 透過 hooks 配置 instinct 萃取
- 調整學習行為的信心門檻
- 查閱、匯出或匯入 instinct 庫
- 將 instincts 演化為完整的 skills、commands 或 agents
- 管理專案範圍與全域 instincts
- 將 instincts 從專案範圍升格為全域

## 使用範例

### 啟用觀察 Hooks

在 `~/.claude/settings.json` 中加入（Plugin 安裝方式）：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }]
  }
}
```

### 使用指令

```bash
/instinct-status     # 查看 instincts（專案 + 全域）
/evolve              # 將相關 instincts 聚合成 skills/commands
/instinct-export     # 匯出 instincts
/instinct-import     # 從其他來源匯入 instincts
/promote             # 將專案 instinct 升格為全域
/projects            # 列出所有已知專案及其 instinct 數量
```

### 信心分數說明

| 分數 | 意義 | 行為 |
|------|------|------|
| 0.3 | 暫定 | 建議但不強制執行 |
| 0.5 | 中等 | 在相關情境中套用 |
| 0.7 | 強烈 | 自動核准套用 |
| 0.9 | 近乎確定 | 核心行為 |

### 範圍決策指引

| 模式類型 | 範圍 | 範例 |
|---------|------|------|
| 語言/框架慣例 | **project** | 使用 React hooks |
| 檔案結構偏好 | **project** | 測試放在 `__tests__/` |
| 安全慣例 | **global** | 驗證使用者輸入 |
| 一般最佳實踐 | **global** | 先寫測試 |
| 工具工作流偏好 | **global** | 編輯前先搜尋 |
