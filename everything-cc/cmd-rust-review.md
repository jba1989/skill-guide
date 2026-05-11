# /rust-review 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/rust-review`

## 描述功能

呼叫 **rust-reviewer** agent，對 Rust 程式碼進行全面審查，包含所有權管理、生命週期、錯誤處理、unsafe 使用，以及慣用 Rust 模式。首先執行自動化檢查，通過後才進行深度人工分析。

## 設計理念

Rust 的獨特性質（所有權系統、borrowing、unsafe 程式碼）需要特定的審查重點。本指令的設計原則：
- **建置門控**：`cargo check`、`cargo clippy`、`cargo fmt --check`、`cargo test` 全部通過才進入審查
- **分層嚴重性**：CRITICAL（必修）→ HIGH（應修）→ MEDIUM（考慮）
- **Rust 慣用優先**：例如優先用 `&str` 而非 `String` 參數，優先用 `?` 而非 unwrap

**審查嚴重性等級：**
- **CRITICAL（必修）**：未檢查的 `unwrap()`/`expect()` 在生產路徑、`unsafe` 無 `// SAFETY:` 注解、SQL 注入、命令注入、硬編碼憑證
- **HIGH（應修）**：不必要的 `.clone()`、`String` 參數應用 `&str`、在 async 中阻塞、缺少 `Send`/`Sync` bounds
- **MEDIUM（考慮）**：熱路徑中不必要的分配、缺少 `#[must_use]`、無說明的 clippy 警告壓制

## 使用情境

- 撰寫或修改 Rust 程式碼後
- 提交 Rust 變更前
- 審查包含 Rust 程式碼的 Pull Request
- 學習慣用 Rust 寫法

## 使用範例

```bash
# 審查所有修改的 Rust 檔案
/rust-review
```

**自動執行的指令：**
```bash
cargo check                           # 建置門控
cargo clippy -- -D warnings          # Lint 與建議
cargo fmt --check                    # 格式化
cargo test                           # 測試套件
cargo audit                          # 安全審計（若已安裝）
```

**核准標準：**
| 狀態 | 條件 |
|------|------|
| 核准 | 無 CRITICAL 或 HIGH 問題 |
| 警告 | 只有 MEDIUM 問題（謹慎合併） |
| 封鎖 | 存在 CRITICAL 或 HIGH 問題 |

**相關指令：**
- `/rust-build` — 建置失敗時先修復錯誤
- `/rust-test` — 執行測試確認功能正確
- `/verify` — 完整驗證循環
