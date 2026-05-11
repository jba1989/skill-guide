# Subagent-Driven Development

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:subagent-driven-development` 或在執行實作計畫時自動觸發（建議優先方式）

## 描述功能

透過為每個任務派發一個全新的 subagent 來執行實作計畫，並在每個任務後進行兩階段審查（先確認規格符合度，再審查程式碼品質）。這是執行實作計畫的**建議方式**，品質高於在同一 session 中執行。

核心原則：**每個任務一個新鮮的 subagent + 兩階段審查（規格確認 → 程式碼品質）= 高品質、快速迭代。**

## 設計理念

每個 subagent 都有全新的、隔離的上下文——由協調者精心構建所需的資訊，而非繼承整個 session 歷史。這確保了：
1. subagent 保持聚焦，不受無關脈絡干擾
2. 協調者保留自己的 context 空間進行整體協調
3. 問題在擴大前被及早發現（每個任務都有兩道品質關卡）

**連續執行原則**：不要在任務間詢問使用者是否繼續，直接執行所有任務。只有在真正被阻礙、存在模糊性妨礙執行、或全部任務完成時才停下來。

## 使用情境

- 有實作計畫，且任務大多彼此獨立
- 需要在目前 session 中執行（不想切換到新 session）
- 希望有兩道品質審查關卡（規格 + 程式碼品質）
- 計畫任務多，需要高效率執行

**相對於 executing-plans 的選擇：**
- 同一 session（無需切換）
- 每個任務有新鮮 subagent（無上下文汙染）
- 自動的兩階段審查
- 無需人工介入的持續執行

## 使用範例

**範例 1：完整執行流程**
```
「我正在使用 Subagent-Driven Development 執行這份計畫。」

[讀取計畫：docs/superpowers/plans/feature-plan.md]
[提取所有 5 個任務的完整內容]
[建立 TodoWrite 追蹤所有任務]

Task 1：Hook 安裝腳本

[派發 Implementer subagent，提供完整任務文字與上下文]

Implementer 問：「Hook 應安裝在 user 層還是 system 層？」
→ 回答：「User 層（~/.config/superpowers/hooks/）」

Implementer 完成並回報：
- 實作了 install-hook 指令
- 5/5 測試通過
- 自我審查：發現遺漏了 --force 旗標，已補充

[派發 Spec reviewer subagent]
Spec reviewer：✅ 符合規格，所有需求已滿足

[取得 git SHA，派發 Code quality reviewer]
Code reviewer：✅ 通過，架構清晰，測試完善

[標記 Task 1 完成，繼續 Task 2...]
```

**範例 2：規格審查發現問題**
```
Task 2 Spec reviewer：❌ 問題：
  - 缺少：進度回報（規格說「每 100 項回報一次」）
  - 多餘：加入了 --json 旗標（未在規格中要求）

[Implementer 修正問題]
Implementer：已移除 --json 旗標，加入進度回報

[Spec reviewer 再次審查]
Spec reviewer：✅ 現在符合規格
```

**範例 3：模型選擇策略**
```
Task 3（修改 1-2 個檔案，規格明確）→ 使用便宜快速的模型
Task 4（多檔案整合，需要判斷）→ 使用標準模型
Final review（整體架構審查）→ 使用最強模型
```

## 注意事項

- **絕不在 main/master 分支開始實作**，除非使用者明確同意
- **不要跳過任何審查**（規格確認和程式碼品質兩者都必要）
- **規格審查必須在程式碼品質審查之前**，順序不可顛倒
- 若 subagent 回報 BLOCKED，不可強制相同模型重試，需評估並改變策略
- 若 subagent 有問題，在繼續前完整回答，不可催促
- subagent 不應讀取計畫檔案，協調者應提供完整任務文字
- 所有任務完成後，派發最終整體審查，再銜接 `finishing-a-development-branch`
