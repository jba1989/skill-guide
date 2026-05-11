# /go-test 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/go-test [描述]`

## 描述功能

強制執行 Go 的測試驅動開發（TDD）工作流程，採用 Go 慣用的表格驅動測試（table-driven tests）模式。先定義介面、撰寫測試（RED），確認測試失敗後再實作程式碼（GREEN），最後重構並以 `go test -cover` 驗證覆蓋率達到 80% 以上。

## 設計理念

Go 的測試生態系強調表格驅動測試，這是語言社群認可的最佳實踐。一個測試函數涵蓋多個測試案例，比起分開撰寫多個函數更易讀、更易維護。`/go-test` 強制執行這個模式，並確保覆蓋率目標。

## 使用情境

- 實作新的 Go 函數
- 為既有程式碼補充測試
- 修復 bug（先撰寫能重現 bug 的測試）
- 建構關鍵業務邏輯
- 學習 Go 的 TDD 工作流程

## 使用範例

```
/go-test I need a function to validate email addresses
```

**TDD 循環：**
```
RED     → 撰寫失敗的表格驅動測試
GREEN   → 撰寫最小程式碼讓測試通過
REFACTOR → 改善程式碼，測試維持綠色
REPEAT  → 進行下一個測試案例
```

**標準表格驅動測試模式：**
```go
func TestValidateEmail(t *testing.T) {
    tests := []struct {
        name    string
        email   string
        wantErr bool
    }{
        {"valid email", "user@example.com", false},
        {"empty string", "", true},
        {"no at sign", "userexample.com", true},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            err := ValidateEmail(tt.email)
            if tt.wantErr && err == nil {
                t.Errorf("expected error, got nil")
            }
        })
    }
}
```

**覆蓋率指令：**
```bash
go test -cover ./...                        # 基本覆蓋率
go test -coverprofile=coverage.out ./...    # 產生覆蓋率報告
go tool cover -html=coverage.out            # 在瀏覽器查看
go test -race -cover ./...                  # 含競態條件偵測
```

**覆蓋率目標：**

| 程式碼類型 | 目標 |
|----------|------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 自動產生的程式碼 | 排除 |

**相關指令：** `/go-build`、`/go-review`
