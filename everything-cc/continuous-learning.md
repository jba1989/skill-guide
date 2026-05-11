# Continuous Learning

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:continuous-learning`

## 描述功能

在 Claude Code 每次 Session 結束時，自動評估對話內容並萃取可重複使用的模式，儲存為學習技能供未來使用。透過 Stop hook 機制在 Session 結尾執行，不影響工作流程效能。

## 設計理念

Session 結束後才統一評估（輕量、非阻塞），讓 Claude 能從實際工作中學習，自動累積專案特有的慣例與問題解法。相較於每條訊息都觸發評估，Stop hook 方式效率更高且擁有完整的 Session 上下文。

## 使用情境

- 設定自動從 Claude Code Session 萃取模式
- 配置 Stop hook 進行 Session 評估
- 查閱或整理 `~/.claude/skills/learned/` 中的學習技能
- 調整萃取門檻或模式類別
- 比較 v1（此版）與 v2（instinct-based）的差異

## 使用範例

### Hook 設定

在 `~/.claude/settings.json` 中加入：

```json
{
  "hooks": {
    "Stop": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning/evaluate-session.sh"
      }]
    }]
  }
}
```

### 設定檔 `config.json`

```json
{
  "min_session_length": 10,
  "extraction_threshold": "medium",
  "auto_approve": false,
  "learned_skills_path": "~/.claude/skills/learned/",
  "patterns_to_detect": [
    "error_resolution",
    "user_corrections",
    "workarounds",
    "debugging_techniques",
    "project_specific"
  ],
  "ignore_patterns": [
    "simple_typos",
    "one_time_fixes",
    "external_api_issues"
  ]
}
```

### 可偵測的模式類型

| 模式 | 說明 |
|------|------|
| `error_resolution` | 特定錯誤的解決方式 |
| `user_corrections` | 使用者修正後的模式 |
| `workarounds` | 框架或函式庫的變通解法 |
| `debugging_techniques` | 有效的除錯方法 |
| `project_specific` | 專案特有的慣例 |
