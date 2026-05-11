# Eval Harness

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:eval-harness`

## 描述功能

Claude Code Session 的正式評估框架，實作評估驅動開發（EDD）原則。將評估視為「AI 開發的單元測試」，在實作前定義預期行為，持續執行評估追蹤回歸，並使用 pass@k 指標量測 Agent 可靠性。

## 設計理念

評估驅動開發（EDD）哲學：先定義成功標準再開始實作，讓評估引導而非驗證開發過程。結合程式碼評分者（確定性）、模型評分者（開放式輸出）和人工評分者（高風險決策），根據任務重要性選擇適當的評分方式。

## 使用情境

- 為 AI 輔助工作流程設定評估驅動開發（EDD）
- 為 Claude Code 任務完成定義通過/失敗標準
- 用 pass@k 指標量測 Agent 可靠性
- 為提示或 Agent 變更建立回歸測試套件
- 跨模型版本進行 Agent 效能基準測試

## 使用範例

### 評估類型

**能力評估（Capability Evals）**
```markdown
[CAPABILITY EVAL: feature-name]
任務：Claude 應完成的事項描述
成功標準：
  - [ ] 標準 1
  - [ ] 標準 2
預期輸出：預期結果描述
```

**回歸評估（Regression Evals）**
```markdown
[REGRESSION EVAL: feature-name]
基線：SHA 或檢查點名稱
測試：
  - existing-test-1: PASS/FAIL
  - existing-test-2: PASS/FAIL
結果：X/Y 通過（之前 Y/Y）
```

### 評分者類型

**1. 程式碼評分者（確定性）**
```bash
grep -q "export function handleAuth" src/auth.ts && echo "PASS" || echo "FAIL"
npm test -- --testPathPattern="auth" && echo "PASS" || echo "FAIL"
```

**2. 模型評分者（開放式）**
```markdown
[MODEL GRADER PROMPT]
評估以下程式碼變更：
1. 是否解決了所述問題？
2. 結構是否良好？
3. 是否處理了邊緣案例？
分數：1-5（1=差，5=優秀）
```

**3. 人工評分者**
```markdown
[HUMAN REVIEW REQUIRED]
變更：變更描述
原因：需要人工審查的理由
風險等級：LOW/MEDIUM/HIGH
```

### pass@k 指標

| 指標 | 意義 | 建議門檻 |
|------|------|---------|
| `pass@1` | 第一次嘗試成功率 | 直接可靠性 |
| `pass@3` | 3 次嘗試內至少一次成功 | ≥ 90%（能力評估） |
| `pass^3` | 3 次連續嘗試全部成功 | 100%（關鍵路徑回歸） |

### EDD 工作流程

```
步驟 1：定義（編碼前）→ 建立 .claude/evals/<feature>.md
步驟 2：實作 → 撰寫程式碼通過定義的評估
步驟 3：評估 → 執行所有評估，記錄 PASS/FAIL
步驟 4：報告 → 產生完整評估報告
```

### 評估報告格式

```markdown
EVAL REPORT: feature-xyz
========================

能力評估：
  create-user:     PASS (pass@1)
  validate-email:  PASS (pass@2)
  hash-password:   PASS (pass@1)
  整體：3/3 通過

回歸評估：
  login-flow:      PASS
  session-mgmt:    PASS
  logout-flow:     PASS
  整體：3/3 通過

指標：
  pass@1: 67% (2/3)
  pass@3: 100% (3/3)

狀態：READY FOR REVIEW
```

### 評估反模式

- 對已知評估範例過度優化提示
- 只量測快樂路徑輸出
- 在追求通過率的同時忽略成本和延遲飄移
- 在發布閘道中允許不穩定的評分者
