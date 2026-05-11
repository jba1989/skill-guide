# /prompt-optimize 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/prompt-optimize`

## 描述功能

分析並優化提示詞，以最大化 ECC 工具的使用效益。輸出優化後的提示詞版本（完整版與精簡版），包含診斷分析、推薦的 ECC 元件，以及可直接複製貼上執行的優化提示詞。

**重要**：此指令**只產生建議和優化後的提示詞**，不執行用戶的任務本身。

## 設計理念

不是每個請求都需要同樣的工具組合，錯誤的提示詞可能導致：
- 使用了過重的模型（浪費成本）
- 跳過了應該使用的 skill/agent
- 缺少必要的上下文導致重工

`/prompt-optimize` 透過六個階段分析提示詞，補充缺失資訊，並推薦最佳的 ECC 元件組合，讓下一次執行更精準高效。

**六階段分析管線：**
1. 偵測專案類型（讀取 CLAUDE.md、package.json 等）
2. 分類任務意圖（新功能/Bug 修復/重構/研究/測試等）
3. 評估範圍複雜度（TRIVIAL / LOW / MEDIUM / HIGH / EPIC）
4. 比對 ECC 元件（skill、command、agent、model tier）
5. 識別缺失上下文（若缺少 3 個以上關鍵資訊，先詢問用戶）
6. 決定工作流程與模型，HIGH/EPIC 任務拆分為多個提示詞

## 使用情境

- 任務描述不夠清晰，需要整理思路
- 想知道應該用哪些 ECC 工具處理這個任務
- 複雜任務需要拆分為多個子任務
- 想要優化提示詞讓 Claude 更精準理解需求

## 使用範例

```bash
# 分析並優化提示詞
/prompt-optimize add user authentication to my app

# 複雜任務優化
/prompt-optimize I want to redesign the entire database schema

# 含背景資訊
/prompt-optimize fix the login bug that users reported yesterday
```

**輸出包含：**
- 診斷：任務類型、複雜度評估、識別到的缺口
- 推薦的 ECC 元件：適用的 skill、command、agent
- **完整版優化提示詞**：詳細描述，適合複雜任務
- **精簡版優化提示詞**：緊湊版本，快速執行
- 下一步建議

**注意：** `blueprint` 是一個 skill，而非 slash command，正確用法是「使用 blueprint skill」而不是 `/blueprint`。
