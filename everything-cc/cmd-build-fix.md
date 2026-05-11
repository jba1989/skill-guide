# /build-fix 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/build-fix`

## 描述功能

自動偵測專案的建置系統，逐一修復建置錯誤與型別錯誤，每次只修改最小範圍的程式碼，並在每次修復後重新執行建置確認結果。支援多種語言與建置工具。

## 設計理念

建置錯誤的修復應該是「外科手術式」的——每次只處理一個錯誤，確認修好後再繼續下一個，而非一次性大量修改。這樣的方式可以避免引入新的錯誤，也讓每次修改的影響範圍清晰可追蹤。

**支援的建置系統：**

| 指示檔案 | 建置指令 |
|---------|---------|
| `package.json`（含 build 腳本） | `npm run build` 或 `pnpm build` |
| `tsconfig.json`（TypeScript） | `npx tsc --noEmit` |
| `Cargo.toml` | `cargo build` |
| `pom.xml` | `mvn compile` |
| `build.gradle` | `./gradlew compileJava` |
| `go.mod` | `go build ./...` |
| `pyproject.toml` | `python -m compileall` 或 `mypy` |

## 使用情境

- 執行建置指令後出現大量錯誤，不知從何下手
- TypeScript 型別檢查失敗，需要逐一修正
- 拉取他人的程式碼後建置失敗
- 需要安全、可追蹤地修復一系列編譯錯誤
- 修復 Rust、Go、Java、Python 等語言的建置問題

## 使用範例

```
/build-fix
```

**執行流程：**

1. 偵測建置系統並執行建置指令
2. 解析並依檔案分組錯誤（優先修依賴順序）
3. 逐一修復：讀取錯誤上下文 → 診斷根因 → 最小修改 → 重新建置
4. 輸出修復摘要，包含已修復項目與未解決項目

**自動停止條件（需詢問使用者）：**

- 一次修復導致更多錯誤
- 同一個錯誤修了 3 次仍未解決（可能是深層問題）
- 修復需要架構層面的調整
- 錯誤源自缺少依賴套件（需執行 `npm install` 等）
