# Blueprint

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:blueprint`

## 描述功能

將一行目標轉化為多 session、多代理工程專案的逐步建構計畫。每個步驟都包含自足的上下文摘要，讓全新的代理可以冷啟動執行。內建對抗性審查閘門（adversarial review gate）、依賴圖（dependency graph）、平行步驟偵測，以及計畫變更協議（plan mutation protocol）。

## 設計理念

Blueprint 運行五階段管道（pipeline）：

1. **Research**（研究）：預飛檢查（git、gh auth、遠端、預設分支），讀取專案結構、現有計畫與記憶檔案
2. **Design**（設計）：將目標分解為一個 PR 大小的步驟（通常 3-12 個），分配依賴邊、平行/串行順序、模型等級與每步驟的回滾策略
3. **Draft**（起草）：將自足的 Markdown 計畫文件寫入 `plans/`，每個步驟包含上下文摘要、任務清單、驗證命令與退出標準
4. **Review**（審查）：委派對抗性審查給最強模型的子代理（如 Opus），針對完整性、依賴正確性和反面模式清單審查
5. **Register**（登記）：儲存計畫，更新記憶索引，向使用者呈現步驟數和平行性摘要

核心設計：純 Markdown 技能，零執行期風險——整個 repository 只包含 `.md` 檔案，不含 hooks、shell 腳本、可執行程式碼或 `package.json`。

## 使用情境

- 將大型功能拆解為多個 PR，有清晰的依賴順序
- 規劃跨多個 session 的重構或遷移
- 協調跨子代理的平行工作流
- 任何 session 之間的上下文遺失會導致返工的任務

**不適用於**：可在單一 PR 完成的任務、少於 3 個工具呼叫的工作，或使用者說「直接做就好」的情況。

## 使用範例

**基本用法：**

```
/blueprint myapp "migrate database to PostgreSQL"
```

產生 `plans/myapp-migrate-database-to-postgresql.md`，包含步驟如：
- Step 1: 加入 PostgreSQL 驅動程式和連線設定
- Step 2: 為每個資料表建立遷移腳本
- Step 3: 更新 repository 層使用新驅動程式
- Step 4: 加入針對 PostgreSQL 的整合測試
- Step 5: 移除舊資料庫程式碼和設定

**多代理專案：**

```
/blueprint chatbot "extract LLM providers into a plugin system"
```

產生含有平行步驟的計畫（例如「實作 Anthropic plugin」和「實作 OpenAI plugin」在 plugin 介面步驟完成後平行執行），並分配模型等級（介面設計步驟使用最強模型，實作使用預設模型）。

**主要特色：**
- **冷啟動執行**：每個步驟包含自足的上下文摘要，不需要讀前面的步驟
- **對抗性審查閘門**：每個計畫都由最強模型子代理審查
- **Branch/PR/CI 工作流**：內建於每個步驟；無 git/gh 時自動降級為直接模式
- **平行步驟偵測**：依賴圖識別無共享檔案的步驟可平行執行
- **計畫變更協議**：步驟可拆分、插入、跳過、重新排序或放棄，留有審計軌跡
