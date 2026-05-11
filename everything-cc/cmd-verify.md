# /verify 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/verify`

## 描述功能

對目前程式碼庫狀態執行全面驗證，依序執行：建置檢查 → 型別檢查 → Lint 檢查 → 測試套件 → console.log 審計 → Git 狀態，最終產出簡潔的驗證報告，並給出是否可提交 PR 的明確建議。

## 設計理念

在提交程式碼或開 PR 前，需要確認程式碼品質符合基準。`/verify` 提供一個標準化的完整驗證清單，確保：
- 建置不能在錯誤狀態下繼續（建置失敗立即停止）
- 所有品質指標都有數據化的結果
- 最終給出明確的 YES/NO 建議，而非模糊的「看起來還好」

## 使用情境

- 完成功能開發，準備提交 PR 前
- 解決 Bug 後確認修復不引入新問題
- 定期檢查程式碼庫整體健康狀態
- CI 流程的本地預檢

## 使用範例

```bash
# 完整驗證（預設）
/verify

# 快速驗證（只有建置 + 型別）
/verify quick

# 提交前驗證
/verify pre-commit

# 開 PR 前完整驗證（含安全掃描）
/verify pre-pr
```

**驗證順序（嚴格依序，建置失敗立即停止）：**
1. 建置檢查：執行專案的 build 指令
2. 型別檢查：TypeScript 或對應語言的型別檢查
3. Lint 檢查：回報警告和錯誤
4. 測試套件：回報通過/失敗數量及覆蓋率
5. console.log 審計：搜尋原始碼中的 console.log
6. Git 狀態：顯示未提交的變更

**輸出報告格式：**
```
VERIFICATION: [PASS/FAIL]

Build:    [OK/FAIL]
Types:    [OK/X errors]
Lint:     [OK/X issues]
Tests:    [X/Y passed, Z% coverage]
Secrets:  [OK/X found]
Logs:     [OK/X console.logs]

Ready for PR: [YES/NO]
```

**相關指令：**
- `/tdd` — 以 TDD 方式確保測試先行
- `/quality-gate` — 手動觸發品質管線
- `/rust-review`、`/python-review` — 語言特定的深度審查
