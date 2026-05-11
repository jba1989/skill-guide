# Autonomous Loops

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:autonomous-loops`

## 描述功能

提供自主執行 Claude Code 迴圈的模式、架構與參考實作，從簡單的循序管道（sequential pipelines）到 RFC 驅動的多代理 DAG 系統（Ralphinho）。包含六種漸進式的迴圈模式，並提供選擇適合模式的決策矩陣。

> 注意：此 skill 的規範名稱已更新為 `continuous-agent-loop`，`autonomous-loops` 保留相容性。

## 設計理念

迴圈複雜度應與任務複雜度匹配——從最簡單開始，只在有充分理由時才增加複雜度。核心設計原則：

1. **每個 `claude -p` 呼叫從全新上下文開始**，需用檔案系統橋接迭代間的資訊
2. **不要用負向指令限制代理**（「不要做 X」），改用獨立的清理步驟
3. **所有迴圈都需要退出條件**（最大次數、最大費用、最大時間或完成訊號）
4. **審查者絕不應與作者是同一個代理**（消除作者偏見）

## 使用情境

- 設定無需人工干預的自主開發工作流
- 選擇適合問題的迴圈架構
- 建立 CI/CD 風格的持續開發管道
- 執行需要合併協調的平行代理工作
- 在迴圈迭代間實作上下文持久化
- 在自主工作流中加入品質閘門與清理步驟

## 使用範例

**六種迴圈模式（從簡單到複雜）：**

| 模式 | 複雜度 | 最適用於 |
|------|--------|---------|
| Sequential Pipeline | 低 | 日常開發步驟、腳本化工作流 |
| NanoClaw REPL | 低 | 互動式持久會話 |
| Infinite Agentic Loop | 中 | 平行內容生成、規格驅動工作 |
| Continuous Claude PR Loop | 中 | 多日迭代專案，含 CI 閘門 |
| De-Sloppify Pattern | 附加 | 實作步驟後的品質清理 |
| Ralphinho / RFC-Driven DAG | 高 | 大型功能、多單元平行工作，含合併佇列 |

**Sequential Pipeline 範例：**

```bash
#!/bin/bash
# 實作功能
claude -p "根據 docs/auth-spec.md 實作 OAuth2 登入，先寫測試（TDD）"

# De-sloppify 清理
claude -p "審查上一次 commit 修改的所有檔案，移除不必要的型別測試與過度防禦性檢查"

# 驗證
claude -p "執行完整的建置、lint、型別檢查和測試套件，修復任何失敗"

# Commit
claude -p "為所有暫存變更建立符合 conventional commits 格式的 commit"
```

**De-Sloppify 模式（清理步驟）：**

```bash
# Step 1: 讓代理徹底實作（包括測試）
claude -p "用 TDD 方式實作功能，測試要充分"

# Step 2: 獨立的清理步驟
claude -p "審查所有變更，移除：測試語言/框架行為的測試、型別系統已保障的多餘型別檢查、console.log 陳述、已注解的程式碼"
```

**Ralphinho 模式（RFC 驅動 DAG，最複雜）：**

```
RFC 文件
  ↓ AI 分解為有依賴關係的工作單元（DAG）
  ↓ 依 DAG 層次依序執行（同層可平行）
  ↓ 每個單元：研究 → 規劃 → 實作 → 測試 → 審查（各自獨立上下文）
  ↓ 合併佇列：rebase → 測試 → 合併或驅逐
  ↓ 驅逐的單元攜帶衝突上下文重新執行
```

**反面模式（應避免）：**
- 無限迴圈沒有退出條件
- 迭代間沒有上下文橋接（SHARED_TASK_NOTES.md）
- 重複相同的失敗而不擷取錯誤上下文
- 用負向指令替代獨立清理步驟
- 讓作者和審查者是同一個代理
