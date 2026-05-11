# /tdd 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/tdd`

## 描述功能

呼叫 **tdd-guide** agent，強制執行測試驅動開發（TDD）工作流程。先定義介面骨架，再撰寫失敗測試（RED），接著實作最小程式碼使測試通過（GREEN），最後重構並確保 80% 以上測試覆蓋率。

## 設計理念

TDD 的核心是「先測試，後實作」，確保每一行程式碼都有其存在的測試依據。本指令強制遵守這個順序，不允許跳過 RED 階段：

**TDD 循環：**
```
RED → GREEN → REFACTOR → REPEAT

RED:      撰寫失敗的測試
GREEN:    實作最小程式碼使測試通過
REFACTOR: 改善程式碼，保持測試綠燈
REPEAT:   下一個功能/情境
```

**覆蓋率要求：**
- 所有程式碼：最低 80%
- 財務計算、認證邏輯、安全關鍵程式碼：100%

## 使用情境

- 實作新功能
- 新增函式或元件
- 修復 Bug（先寫能重現 Bug 的失敗測試）
- 重構現有程式碼
- 建置關鍵業務邏輯

## 使用範例

```bash
# 開始 TDD 開發工作
/tdd I need a function to calculate market liquidity score

# 修復 Bug（先寫測試重現問題）
/tdd Fix the off-by-one error in pagination calculation

# 新功能開發
/tdd Add input validation for the user registration form
```

**TDD 執行流程（以 TypeScript 為例）：**

1. 定義介面（SCAFFOLD）：`function calculateScore(data: MarketData): number { throw new Error('Not implemented') }`
2. 撰寫失敗測試（RED）：包含 happy path、邊界條件、錯誤情境
3. 執行測試驗證失敗：確認測試確實在實作前失敗
4. 實作最小程式碼（GREEN）：剛好夠讓測試通過的程式碼
5. 執行測試驗證通過
6. 重構（REFACTOR）：提取常數、改善可讀性
7. 驗證覆蓋率（80%+）

**應做：**
- 先寫測試，再寫任何實作
- 每次變更後立即執行測試
- 用 `assert_eq!`（Rust）或 `expect(x).toBe(y)` 取代 `assert(x)` 獲得更好的錯誤訊息

**不應做：**
- 實作前不寫測試
- 跳過 RED 階段
- 一次寫太多程式碼
- 測試實作細節（應測試行為）

**相關指令：**
- `/plan` — 先規劃再以 TDD 實作
- `/verify` — 完整驗證循環
- `/test-coverage` — 分析並補充測試覆蓋率
