# /go-review 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/go-review`

## 描述功能

呼叫 `go-reviewer` agent，對 Go 程式碼進行全面審查，涵蓋慣用模式（idiomatic Go）、並發安全性、錯誤處理方式與安全性漏洞。同時執行 `go vet`、`staticcheck`、`golangci-lint` 靜態分析與競態條件偵測。

## 設計理念

Go 有其特定的慣用語法與最佳實踐（如錯誤包裝、context 傳遞、結構化並發）。`/go-review` 不只檢查程式碼是否能運作，更關注程式碼是否符合 Go 生態系的習慣，降低未來維護的難度。

## 使用情境

- 撰寫或修改 Go 程式碼後
- 提交 Go 變更之前
- 審查含有 Go 程式碼的 Pull Request
- 熟悉新的 Go 程式碼庫
- 學習 Go 的慣用模式

## 使用範例

```
/go-review
```

**審查分類：**

**CRITICAL（必須修復）：**
- SQL/指令注入漏洞
- 無同步化的競態條件（race conditions）
- Goroutine 洩漏
- Hardcoded 憑證
- 不安全的指標操作
- 關鍵路徑上忽略的錯誤

**HIGH（應該修復）：**
- 錯誤未附帶上下文資訊（應使用 `fmt.Errorf("... %w", err)`）
- 使用 panic 而非回傳 error
- Context 未向下傳遞
- 無緩衝 channel 造成 deadlock
- 缺少 mutex 保護

**MEDIUM（建議改善）：**
- 非慣用的 Go 寫法（Java 風格的程式碼）
- 匯出函數/類型缺少 godoc 註解
- 字串串接效率低落
- Slice 未預先分配容量
- 未使用表格驅動測試

**自動執行的靜態分析：**
```bash
go vet ./...
staticcheck ./...
golangci-lint run
go build -race ./...   # 競態條件偵測
govulncheck ./...      # 安全漏洞掃描
```

**核准標準：**

| 狀態 | 條件 |
|------|------|
| 核准 | 無 CRITICAL 或 HIGH 問題 |
| 警告 | 僅有 MEDIUM 問題（謹慎合併） |
| 封鎖 | 發現 CRITICAL 或 HIGH 問題 |

**相關指令：** `/go-build`、`/go-test`
