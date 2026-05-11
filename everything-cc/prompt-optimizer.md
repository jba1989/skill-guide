# 提示詞優化器

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:prompt-optimizer`

## 描述功能

分析草稿提示詞，識別意圖與不足之處，匹配適合的 ECC 元件（技能/指令/Agent/Hook），並輸出可直接貼上使用的優化後提示詞。**純諮詢角色，不執行實際任務**。

## 設計理念

- 分析提示詞時依序執行六個階段的流程：專案偵測 → 意圖識別 → 範疇評估 → ECC 元件匹配 → 缺失上下文偵測 → 工作流程與模型建議
- 輸出完整版和快速版兩種優化提示詞
- 支援中英文提示詞優化
- 建議適合的模型（Haiku/Sonnet/Opus）依任務複雜度而定

## 使用情境

**啟動條件：**
- 說「optimize this prompt」、「improve my prompt」、「rewrite this prompt」
- 說「help me write a better prompt for...」
- 說「优化prompt」、「改进prompt」、「怎么写prompt」、「帮我优化这个指令」
- 貼上草稿提示詞並請求回饋或強化
- 說「how should I use ECC for...」

**不啟動條件：**
- 使用者要直接執行任務（不要優化，直接做）
- 說「优化代码」、「optimize this code」（這些是重構任務）
- 說「just do it」或「直接做」

## 使用範例

### 觸發範例

```
# 中文觸發
帮我优化这个指令：「幫我寫一個用戶登入頁面」

# 英文觸發
Optimize this prompt for ECC: "Add a REST API endpoint for user profile updates"
```

### 輸出格式

**診斷報告（Section 1）**
- 原始提示詞優點
- 問題表格（問題/影響/建議修正）
- 需澄清事項

**推薦 ECC 元件（Section 2）**

| 類型 | 元件 | 用途 |
|------|------|------|
| 指令 | /plan | 編碼前規劃架構 |
| 技能 | tdd-workflow | TDD 方法論指引 |
| Agent | code-reviewer | 實作後審查 |
| 模型 | Sonnet 4.6 | 此範疇的建議 |

**優化提示詞完整版（Section 3）**— 自包含、可直接貼上
**優化提示詞快速版（Section 4）**— 有 ECC 經驗的使用者版本
**強化理由（Section 5）**— 每項強化的說明

### 任務範疇分類

| 範疇 | 啟發式 | 建議 |
|------|-------|------|
| TRIVIAL | 單一檔案、< 50 行 | 直接執行 |
| LOW | 單一元件或模組 | 單一指令或技能 |
| MEDIUM | 多元件、同領域 | 指令鏈 + /verify |
| HIGH | 跨領域、5+ 檔案 | 先 /plan，再分階段執行 |
| EPIC | 多 Session、多 PR | 使用 blueprint 技能規劃 |
