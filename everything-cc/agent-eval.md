# Agent Eval

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:agent-eval`

## 描述功能

一個輕量級的 CLI 工具，用於對多個程式碼代理（Claude Code、Aider、Codex 等）進行可重現的頭對頭比較測試。透過 YAML 任務定義、Git Worktree 隔離與多種裁判機制，系統化地收集通過率、費用、執行時間與一致性等指標，讓「哪個代理最好」的問題不再只憑感覺決定。

## 設計理念

傳統上比較代理好壞往往依賴主觀感受，缺乏可重現性。此 skill 的設計原則：
- **可重現性**：每次執行都在獨立的 Git Worktree 中進行，鎖定至指定 commit，確保結果可比較
- **系統化量化**：同時追蹤通過率、費用、時間、一致性四個維度，而非單一指標
- **彈性裁判**：支援程式碼測試（pytest）、模式比對（grep）、LLM 評分三種裁判類型
- **真實情境優先**：建議使用真實工作負載設計任務，而非玩具範例

## 使用情境

- 在自己的程式碼庫上比較不同的程式碼代理
- 代理更新模型或工具後進行回歸測試
- 採用新工具或模型前，提供資料支持的決策依據
- 為團隊提供有數據佐證的代理選擇報告

## 使用範例

**1. 定義任務（YAML）**

```yaml
name: add-retry-logic
description: 為 HTTP client 加入指數退避重試邏輯
repo: ./my-project
files:
  - src/http_client.py
prompt: |
  為所有 HTTP 請求加入指數退避重試邏輯。
  最多 3 次重試，初始延遲 1 秒，最大延遲 30 秒。
judge:
  - type: pytest
    command: pytest tests/test_http_client.py -v
  - type: grep
    pattern: "exponential_backoff|retry"
    files: src/http_client.py
commit: "abc1234"
```

**2. 執行多個代理並比較**

```bash
agent-eval run --task tasks/add-retry-logic.yaml --agent claude-code --agent aider --runs 3
agent-eval report --format table
```

**3. 比較報告輸出**

```
Task: add-retry-logic (3 runs each)
┌──────────────┬───────────┬────────┬────────┬─────────────┐
│ Agent        │ Pass Rate │ Cost   │ Time   │ Consistency │
├──────────────┼───────────┼────────┼────────┼─────────────┤
│ claude-code  │ 3/3       │ $0.12  │ 45s    │ 100%        │
│ aider        │ 2/3       │ $0.08  │ 38s    │  67%        │
└──────────────┴───────────┴────────┴────────┴─────────────┘
```

**最佳實踐：**
- 從 3-5 個代表真實工作負載的任務開始
- 每個代理至少執行 3 次，因為代理具有不確定性
- 在 YAML 中鎖定 commit 以確保結果可重現
- 同時追蹤費用與通過率，高通過率但高費用不一定是最佳選擇
