# Agentic Engineering

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:agentic-engineering`

## 描述功能

此 skill 適用於 AI 代理負責大部分實作工作、人類負責品質和風險管控的工程工作流程。提供評估優先（eval-first）執行循環、任務分解、成本感知模型路由（cost-aware model routing）等核心操作原則，幫助工程師在 AI 輔助開發環境中建立系統化的工作方式。

## 設計理念

四個核心操作原則：
1. **執行前定義完成標準**（define completion criteria before execution）
2. **將工作分解為代理可執行的單元**（decompose work into agent-sized units）
3. **依任務複雜度路由模型等級**（route model tiers by task complexity）
4. **用評估與回歸測試來量化成效**（measure with evals and regression checks）

模型路由策略：
- **Haiku**：分類、樣板轉換、範圍小的編輯
- **Sonnet**：實作與重構
- **Opus**：架構設計、根因分析、跨多檔案的不變量維護

## 使用情境

- AI 代理負責執行大部分實作工作的工程工作流
- 需要在 eval 驅動的框架下進行開發
- 管理多個代理 session 的生命週期（何時繼續、何時啟動新 session）
- 對 AI 生成的程式碼進行有重點的人工審查（聚焦在不變量、邊界條件、安全假設）

## 使用範例

**Eval-First 執行循環：**

1. 定義能力評估（capability eval）和回歸評估（regression eval）
2. 執行基準測試並記錄失敗特徵
3. 執行實作
4. 重新執行評估並比較差異

**15 分鐘單元規則（任務分解）：**

每個工作單元應具備：
- 可獨立驗證
- 只有一個主要風險
- 有明確的完成條件

**Session 策略：**
- 緊密關聯的單元：在同一 session 中繼續
- 主要階段轉換後：啟動新 session
- 里程碑完成後進行壓縮（compact），不要在主動除錯時壓縮

**AI 生成程式碼審查重點：**
- 不變量與邊界條件
- 錯誤邊界（error boundaries）
- 安全性與授權假設
- 隱藏的耦合與部署風險

不要浪費審查時間在樣式分歧上（已有自動化 lint/格式工具處理）。

**成本追蹤（每個任務記錄）：**

| 項目 | 說明 |
|------|------|
| model | 使用的模型 |
| token 估計 | 預估的 token 用量 |
| 重試次數 | retries |
| 牆鐘時間 | wall-clock time |
| 成功/失敗 | success/failure |

只有在低階模型出現明顯推理缺口時才升級模型等級。
