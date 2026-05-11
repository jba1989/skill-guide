# Skill Creator

> **Plugin：** skill-creator
> **呼叫方式：** `/skill-creator:skill-creator` 或 `/skill-creator`

## 描述功能

Skill Creator 是一個用於建立新 skill、修改和改進現有 skill，以及評估 skill 效能的元技能（meta-skill）。它提供完整的 skill 開發生命週期管理，包括：

- 從零開始建立新的 skill
- 編輯和優化現有 skill
- 執行評估測試（evals）來驗證 skill 的效果
- 用變異分析進行效能基準測試
- 優化 skill 的 description 欄位以提升觸發準確率

## 設計理念

Skill Creator 採用迭代改進的循環流程：

1. **理解意圖** → 確認 skill 要做什麼
2. **訪談研究** → 深入了解邊緣案例和需求
3. **撰寫草稿** → 建立 SKILL.md 文件
4. **執行測試** → 平行執行有/無 skill 的對比測試
5. **量化評估** → 使用斷言（assertions）衡量輸出品質
6. **人工審查** → 透過瀏覽器查看器讓用戶評閱結果
7. **根據反饋改進** → 修訂 skill 內容
8. **重複迭代** → 直到滿意為止
9. **優化觸發描述** → 讓 skill 在正確時機自動觸發

### Skill 結構說明

```
skill-name/
├── SKILL.md （必要）
│   ├── YAML frontmatter（name, description 必填）
│   └── Markdown 指令內容
└── 捆綁資源（選用）
    ├── scripts/    - 可執行腳本（用於確定性/重複性任務）
    ├── references/ - 按需載入到情境的文件
    └── assets/     - 輸出時使用的檔案（範本、圖示、字體）
```

### 三層載入系統

1. **元資料**（name + description）：永遠在情境中（約 100 字）
2. **SKILL.md 本體**：在 skill 觸發時載入（理想上 500 行以內）
3. **捆綁資源**：按需載入（無限制，腳本可不載入直接執行）

## 使用情境

- 想要將重複的工作流程打包成可重用的 skill
- 有一個工作流程想要分享給團隊使用
- 現有 skill 效果不佳，需要優化改進
- 想要測量不同版本 skill 的效能差異
- 需要優化 skill description 以確保在正確情境下自動觸發
- 剛完成一次複雜任務，想把這個流程制度化

## 使用範例

**範例 1：從零建立新 skill**

```
/skill-creator 我想建立一個 skill，能夠自動幫我的 Python 專案
生成符合公司規範的單元測試
```

**範例 2：改進現有 skill**

```
/skill-creator 我有一個 code-review skill，但它常常漏掉安全性問題，
可以幫我優化嗎？
```

**範例 3：將現有工作流程打包為 skill**

當你剛完成一次複雜工作後：
```
/skill-creator 把我們剛才做的這個資料庫遷移流程做成一個 skill
```

**範例 4：優化 skill 觸發描述**

```
/skill-creator 我的 skill 很少自動觸發，幫我優化一下 description 欄位
```

**範例 5：執行效能對比測試**

```
/skill-creator 我修改了我的 skill，幫我跑評估測試，
看看新版本是否比舊版本更好
```

### Skill 描述欄位寫法重點

好的 description 欄位應該：
- 說明 skill 做什麼以及何時使用
- 稍微「主動積極」——當場景符合時，明確表明應使用此 skill
- 包含具體的觸發情境關鍵詞

範例對比：
- 較弱：「如何建立儀表板」
- 較強：「如何建立儀表板。每當用戶提到儀表板、數據視覺化、內部指標，或想展示任何資料時，都應使用此 skill，即使他們沒有明確要求「儀表板」」
