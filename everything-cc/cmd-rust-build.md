# /rust-build 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/rust-build`

## 描述功能

呼叫 **rust-build-resolver** agent，以最小化、漸進式的方式修復 Rust 建置錯誤。每次只修一個錯誤，修完立即重新執行 `cargo check` 驗證，直到所有錯誤解決。

## 設計理念

Rust 的借用檢查器和型別系統錯誤對初學者來說難以理解，且一次嘗試修復多個錯誤往往引入新問題。本指令採用「一次一修」的漸進式策略：診斷 → 分類錯誤 → 最小化修復 → 驗證 → 繼續下一個，確保每一步都可追溯、可還原。

**停止條件：**
- 同一個錯誤修了 3 次仍未解決
- 修復後引入了更多錯誤
- 需要架構層級的修改
- 借用檢查器錯誤需要重新設計資料所有權

**常見錯誤修復策略：**
| 錯誤 | 典型修法 |
|------|---------|
| cannot borrow as mutable | 重新排列，先結束不可變借用再進行可變存取 |
| does not live long enough | 使用擁有型別或新增生命週期標注 |
| cannot move out of | 重新設計以取得所有權；clone 是最後手段 |
| mismatched types | 新增 `.into()`、`as` 或明確轉換 |
| trait X not implemented | 新增 `#[derive(Trait)]` 或手動實作 |

## 使用情境

- `cargo build` 或 `cargo check` 失敗
- `cargo clippy` 回報警告
- 借用檢查器或生命週期錯誤阻礙編譯
- Cargo 依賴解析失敗
- pull 了他人的變更後建置失敗

## 使用範例

```bash
# 修復建置錯誤
/rust-build
```

**執行的診斷指令：**
```bash
cargo check 2>&1                           # 主要建置檢查
cargo clippy -- -D warnings 2>&1          # Lint 建議
cargo fmt --check 2>&1                    # 格式化檢查
cargo tree --duplicates                   # 依賴問題
cargo audit                               # 安全審計（若已安裝）
```

**相關指令：**
- `/rust-test` — 建置成功後執行測試
- `/rust-review` — 審查程式碼品質
- `/verify` — 完整驗證循環
