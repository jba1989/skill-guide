# /go-build 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/go-build`

## 描述功能

呼叫 `go-build-resolver` agent，以最小化、外科手術式的方式逐一修復 Go 建置錯誤（包含 `go vet` 警告、`staticcheck` 問題等），每次修復後重新執行建置確認，最終輸出修復摘要。

## 設計理念

Go 的建置工具鏈提供了豐富的靜態分析（`go vet`、`staticcheck`、`golangci-lint`），能在建置時捕捉許多潛在問題。`/go-build` 按照優先順序處理這些問題：先修建置錯誤，再修 vet 警告，最後處理 lint 問題，且每次只改最小範圍的程式碼。

## 使用情境

- `go build ./...` 執行失敗
- `go vet ./...` 回報問題
- `golangci-lint run` 顯示警告
- 模組依賴關係損壞
- 拉取他人程式碼後建置中斷

## 使用範例

```
/go-build
```

**執行的診斷指令：**
```bash
go build ./...
go vet ./...
staticcheck ./...
golangci-lint run
go mod verify
go mod tidy -v
```

**常見錯誤與修復方式：**

| 錯誤 | 典型修復方式 |
|------|-------------|
| `undefined: X` | 新增 import 或修正拼字 |
| `cannot use X as Y` | 型別轉換或修正賦值 |
| `missing return` | 新增 return 陳述式 |
| `X does not implement Y` | 新增缺少的方法 |
| `import cycle` | 重新整理套件結構 |
| `declared but not used` | 移除或使用該變數 |
| `cannot find package` | `go get` 或 `go mod tidy` |

**修復策略優先順序：**
1. 建置錯誤優先（程式碼必須能編譯）
2. Vet 警告其次
3. Lint 警告最後
4. 一次修一個，驗證後再繼續
5. 最小化修改，不做重構

**相關指令：** `/go-test`、`/go-review`
