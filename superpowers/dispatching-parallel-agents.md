# Dispatching Parallel Agents

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:dispatching-parallel-agents` 或面對 2 個以上獨立任務時自動觸發

## 描述功能

將多個彼此獨立的任務同時委派給多個專門的 subagent 並行處理。每個 agent 獲得精心設計的上下文，聚焦於單一問題域，避免繼承主 session 的歷史脈絡（這樣既保持 agent 專注，也為協調者保留 context 空間）。

核心原則：**每個獨立問題域派發一個 agent，讓它們同步執行。**

## 設計理念

當多個問題彼此獨立時，循序調查是浪費時間的。每個調查都是獨立的，可以同步進行。

判斷是否可以並行的關鍵：
- **是否獨立**：修復一個不影響另一個
- **是否有共享狀態**：agent 不會互相干擾（不修改同一份檔案）
- **是否需要相互理解**：理解一個不需要了解另一個

Agent prompt 的品質決定成效：scope 必須聚焦、包含所有必要上下文、明確指定預期輸出格式、設定不可越界的約束。

## 使用情境

- 同一測試套件中有 3+ 個測試檔案因不同原因失敗
- 多個獨立子系統同時出現問題
- 需要對不同模組進行平行的安全審查、效能審查
- 實作計畫中有多個獨立的任務可以同時進行

**不適用情境：**
- 問題彼此關聯（修復一個可能修復另一個）
- 需要理解整體系統狀態
- agent 會修改到同一份檔案

## 使用範例

**範例 1：多個測試檔案失敗**
```
6 個測試失敗，分佈在 3 個檔案：
- agent-tool-abort.test.ts：3 個失敗（時序問題）
- batch-completion-behavior.test.ts：2 個失敗（事件結構問題）
- tool-approval-race-conditions.test.ts：1 個失敗（非同步問題）

→ 判斷：三個域彼此獨立
→ 同時派發：

Agent 1 任務：
「修復 src/agents/agent-tool-abort.test.ts 中的 3 個失敗測試：
1. 'should abort tool with partial output capture' - 預期訊息含 'interrupted at'
2. 'should handle mixed completed and aborted tools' - 快速工具被中斷而非完成
3. 'should properly track pendingToolCount' - 預期 3 個結果但得到 0

這些是時序/競態問題。不要只增加 timeout，找出真正原因。
回報：你發現了什麼以及修改了什麼。」

（Agent 2 和 3 類似，各自聚焦於自己的測試檔案）
```

**範例 2：整合後的驗證**
```
三個 agent 回報完成後：
1. 閱讀每個 agent 的摘要
2. 確認修改沒有衝突（沒有編輯同一份檔案）
3. 執行完整測試套件
4. 確認所有修復共同生效
```

## 注意事項

- Agent prompt 不可「太廣」（如「修復所有測試」）也不可「無上下文」（如「修復競態條件」）
- 必須明確告知 agent 的約束（如「不要修改生產程式碼」）
- 必須指定預期輸出格式（如「回報根本原因和修改摘要」）
- agent 回報後，必須獨立驗證（不只信任 agent 的「成功」回報）
- 若 agent 間可能修改相同檔案，改用循序處理而非並行
