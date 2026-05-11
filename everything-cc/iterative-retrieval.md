# Iterative Retrieval（迭代式上下文檢索）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:iterative-retrieval`

## 描述功能

解決多代理人工作流程中的「上下文問題」：子代理（Subagent）在開始工作之前，無法預知自己需要哪些程式碼脈絡。透過四個階段的迭代迴圈，逐步精煉上下文檢索，最多進行 3 輪循環。

## 設計理念

- **漸進式精煉（Progressive Refinement）**：從廣到窄，不過度指定初始查詢，讓第一輪揭示程式碼庫的命名慣例。
- **相關性評分**：對每個檔案進行 0-1 的相關性評分，只保留高相關（≥0.7）的結果。
- **明確追蹤缺口**：每輪評估後，明確記錄還缺少哪些上下文，驅動下一輪的精煉。
- **「夠好就停」**：3 個高相關檔案勝過 10 個平庸結果，達到足夠上下文即停止迭代。

## 使用情境

- 啟動子代理時需要程式碼庫上下文，但無法預知具體位置
- 建立多代理工作流程，上下文需要逐步精煉
- 在代理任務中遇到「上下文過大」或「上下文不足」的失敗
- 設計程式碼探索的 RAG 式檢索管線
- 優化代理協調中的 Token 使用

## 使用範例

### 四階段迭代迴圈

```
┌──────────────────────────────────────────┐
│                                          │
│  DISPATCH → EVALUATE → REFINE → LOOP    │
│     ↑__________________________|         │
│                                          │
│     最多 3 輪循環，之後強制繼續           │
└──────────────────────────────────────────┘
```

### 階段一：DISPATCH（廣泛查詢）

```javascript
const initialQuery = {
  patterns: ['src/**/*.ts', 'lib/**/*.ts'],
  keywords: ['authentication', 'user', 'session'],
  excludes: ['*.test.ts', '*.spec.ts']
};
const candidates = await retrieveFiles(initialQuery);
```

### 階段二：EVALUATE（相關性評分）

```javascript
// 評分標準
// 高相關 (0.8-1.0)：直接實作目標功能
// 中等相關 (0.5-0.7)：包含相關模式或型別
// 低相關 (0.2-0.4)：間接相關
// 無關 (0-0.2)：排除

function evaluateRelevance(files, task) {
  return files.map(file => ({
    path: file.path,
    relevance: scoreRelevance(file.content, task),
    missingContext: identifyGaps(file.content, task)
  }));
}
```

### 階段三：REFINE（精煉查詢）

```javascript
function refineQuery(evaluation, previousQuery) {
  return {
    // 加入在高相關檔案中發現的新模式
    patterns: [...previousQuery.patterns, ...extractPatterns(evaluation)],
    // 加入程式碼庫中使用的實際術語
    keywords: [...previousQuery.keywords, ...extractKeywords(evaluation)],
    // 排除確認無關的路徑
    excludes: [...previousQuery.excludes, ...evaluation
      .filter(e => e.relevance < 0.2).map(e => e.path)
    ]
  };
}
```

### 實際範例：修復 Bug

```
任務：「修復 authentication token 過期 bug」

第 1 輪：
  DISPATCH: 搜尋 "token", "auth", "expiry" in src/**
  EVALUATE: auth.ts (0.9), tokens.ts (0.8), user.ts (0.3)
  REFINE: 加入 "refresh", "jwt"；排除 user.ts

第 2 輪：
  DISPATCH: 搜尋精煉後的詞彙
  EVALUATE: session-manager.ts (0.95), jwt-utils.ts (0.85)
  REFINE: 已有足夠上下文（2 個高相關檔案）

結果：auth.ts, tokens.ts, session-manager.ts, jwt-utils.ts
```

### 代理提示語模板

```markdown
在為此任務檢索上下文時：
1. 從廣泛的關鍵字搜尋開始
2. 對每個檔案進行相關性評分（0-1）
3. 識別仍缺失的上下文
4. 精煉搜尋條件並重複（最多 3 輪）
5. 回傳相關性 >= 0.7 的檔案
```

### 最佳實踐

1. **從廣到窄**：不要過度指定初始查詢
2. **學習程式碼庫術語**：第一輪通常揭示命名慣例
3. **追蹤缺口**：明確識別缺失上下文才能驅動精煉
4. **適可而止**：3 個高相關 > 10 個平庸結果
5. **大膽排除**：低相關的檔案不會突然變得相關
