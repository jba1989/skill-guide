# Executing Plans

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:executing-plans` 或由 writing-plans skill 銜接（使用者選擇內嵌執行時）

## 描述功能

載入已存在的實作計畫，批次執行所有任務，並在關鍵節點提供檢查點供確認。這是在「單一 session 內執行計畫」的方式，適用於不支援 subagent 的環境，或使用者希望在同一個對話中監控整個執行過程的情境。

執行流程：載入計畫 → 批判性審查 → 逐步執行任務 → 完成後銜接 `finishing-a-development-branch`。

## 設計理念

這個 skill 強調「忠實執行」——嚴格按照計畫的每個步驟行動，不跳過驗證步驟，不猜測不明確的指令。遇到阻礙時立即停下來詢問，而非自行推斷繼續前進。

與 `subagent-driven-development` 的差異：
- `executing-plans`：在同一 session 執行，適合無 subagent 支援的環境
- `subagent-driven-development`：每個任務派發獨立的 subagent，品質更高，建議優先使用

## 使用情境

- 使用者選擇「內嵌執行」而非 subagent 驅動執行時
- 在不支援 subagent 工具的平台上執行計畫時
- 計畫任務彼此緊密耦合，需要在同一脈絡下執行時

## 使用範例

**範例 1：執行開始**
```
「我正在使用 executing-plans skill 來實作這份計畫。」

1. 讀取計畫檔案：docs/superpowers/plans/2025-01-15-notifications.md
2. 審查計畫，確認理解所有步驟
3. 建立 TodoWrite 追蹤所有任務
4. 依序執行每個任務的每個步驟
```

**範例 2：遇到阻礙時**
```
執行 Task 2 時發現缺少 Redis 連線設定：

「遇到阻礙：計畫第 2 步需要 Redis 連線字串，
但環境變數 REDIS_URL 未設定，也無法在程式碼庫中找到預設值。

應如何處理？
A) 使用本地開發預設值 redis://localhost:6379
B) 跳過此任務，先完成其他不依賴 Redis 的任務
C) 停止並等待提供設定」
```

**範例 3：全部完成後**
```
所有任務執行完畢。

「我正在使用 finishing-a-development-branch skill 完成這份工作。」
→ 驗證測試通過 → 呈現合併/PR/保留選項
```

## 注意事項

- 如果平台支援 subagent，優先使用 `subagent-driven-development`，品質更高
- 絕對不在 main/master 分支上開始實作，除非使用者明確同意
- 遇到阻礙時**停止並詢問**，不可猜測繼續
- 每個步驟的驗證不可跳過
- 整合的必要技能：`using-git-worktrees`（建立隔離工作區）、`writing-plans`（建立計畫）、`finishing-a-development-branch`（完成開發）
