# Pull Request 程式碼審查

> **Plugin：** code-review
> **類型：** Command
> **呼叫方式：** `/code-review:code-review`

## 描述功能

對指定的 Pull Request 進行全面且多角度的程式碼審查，並直接在 PR 上留下評論。採用多 Agent 平行架構：先用 Haiku Agent 進行前置篩選與資訊收集，再啟動 5 個平行的 Sonnet Agent 從不同角度獨立審查，最後用 Haiku Agent 對每個發現的問題進行信心分數評估，過濾掉誤報後才在 PR 上發表評論。

## 設計理念

傳統的 AI 程式碼審查容易產生大量誤報和瑣碎的建議，讓開發者感到疲乏。此指令採用多層過濾機制：5 個獨立 Agent 各自從不同角度審查，再由信心分數評估（0–100）過濾出真正重要的問題（80 分以上才回報），並排除預先存在的問題、型別錯誤等 CI 已涵蓋的檢查項目，確保每個回報都值得關注。

## 使用情境

- PR 建立或更新後，想要自動化的程式碼品質把關
- 維護大型專案，想確保每個 PR 都符合 CLAUDE.md 規範
- 想在人工 review 前先有一個 AI 初步篩選
- 需要從多個角度（規範合規性、Bug 偵測、歷史脈絡）進行審查

## 使用範例

```
/code-review:code-review
```

或提供 PR 編號：
```
/code-review:code-review 123
```

## 五個平行審查 Agent

| Agent | 審查角度 |
|-------|----------|
| Agent #1 | 確認變更是否符合 CLAUDE.md 規範 |
| Agent #2 | 淺度掃描明顯 Bug（聚焦變更本身，避免誤報） |
| Agent #3 | 讀取 git blame 與歷史，從歷史脈絡發現 Bug |
| Agent #4 | 查看相同檔案的過往 PR 評論，找出可能重複的問題 |
| Agent #5 | 讀取程式碼中的現有注釋，確認變更是否遵循其中的說明 |

## 信心分數系統

| 分數 | 意義 |
|------|------|
| 0 | 完全不確定，確定是誤報 |
| 25 | 可能是誤報，無法驗證為真實問題 |
| 50 | 中等確信，但可能是小問題 |
| 75 | 高度確信，很可能影響實際功能 |
| 100 | 絕對確定，必定會在實際情況中出現 |

**80 分以下的問題直接過濾，不回報。**

## 誤報排除規則

以下情況不視為問題：
- 既有問題（非此次 PR 引入的）
- linter、型別檢查器或編譯器會自動捕捉的問題
- 測試覆蓋率、安全性等通用品質問題（除非 CLAUDE.md 明確要求）
- 可能是刻意的功能變更
- 被 lint-ignore 等明確靜默的 CLAUDE.md 規則

## PR 評論格式

```markdown
### Code review

Found N issues:

1. <問題簡短描述> (CLAUDE.md says "...")
   <連結到對應的 GitHub 檔案行數，需完整 SHA>

🤖 Generated with [Claude Code](https://claude.ai/code)
```

若無問題：
```markdown
### Code review

No issues found. Checked for bugs and CLAUDE.md compliance.
```
