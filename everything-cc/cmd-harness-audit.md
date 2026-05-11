# /harness-audit 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/harness-audit [scope] [--format text|json]`

## 描述功能

執行確定性的程式庫 harness 審計，透過固定的評分腳本（`scripts/harness-audit.js`）對 Claude Code 設定的各個面向評分，回傳優先排序的計分卡與改善行動清單。評分結果可重現（同一個 commit 得到相同分數）。

## 設計理念

Harness audit 使用固定的評分腳本而非 AI 的主觀判斷，確保評分的一致性和可重現性。7 個評分類別涵蓋了 Claude Code 設定效率的各個面向，讓使用者能客觀地了解當前設定的品質，並獲得具體的改善方向。

評分腳本版本：`2026-03-16`

## 使用情境

- 定期審計 Claude Code 設定的整體健康狀況
- 找出安全性、效率或覆蓋率方面的弱點
- 了解 hooks、skills、commands、agents 的設定品質
- 獲得具體的優先改善行動清單
- 在 CI/CD 流程中自動化品質檢查（使用 `--format json`）

## 使用範例

**審計整個 repo（預設）：**
```
/harness-audit
```

**只審計特定範圍：**
```
/harness-audit hooks
/harness-audit skills
/harness-audit commands
/harness-audit agents
```

**輸出 JSON 格式（供自動化使用）：**
```
/harness-audit --format json
/harness-audit hooks --format json
```

**評分類別（各 0-10 分，滿分 70）：**

| 類別 | 說明 |
|------|------|
| Tool Coverage | 工具使用覆蓋率 |
| Context Efficiency | 上下文視窗效率 |
| Quality Gates | 品質門檻設定 |
| Memory Persistence | 記憶持久化 |
| Eval Coverage | 評估覆蓋率 |
| Security Guardrails | 安全防護機制 |
| Cost Efficiency | 成本效率 |

**輸出範例：**
```
Harness Audit (repo): 66/70
- Tool Coverage: 10/10
- Context Efficiency: 9/10
- Security Guardrails: 8/10

Top 3 Actions:
1) [Security Guardrails] Add prompt/tool preflight security guards in hooks/hooks.json.
2) [Tool Coverage] Sync commands/harness-audit.md and .opencode/commands/harness-audit.md.
3) [Eval Coverage] Increase automated test coverage across scripts/hooks/lib.
```
