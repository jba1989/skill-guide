# /rust-test 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/rust-test`

## 描述功能

在 Rust 專案中強制執行測試驅動開發（TDD）工作流程。先定義型別/Trait 骨架，接著撰寫失敗測試（RED），再實作最小程式碼使測試通過（GREEN），最後重構並用 `cargo-llvm-cov` 驗證 80% 以上的覆蓋率。

## 設計理念

TDD 的「先測試再實作」原則在 Rust 中特別有價值：Rust 的型別系統讓介面定義成為強制合約，`todo!()` 巨集讓骨架程式碼能編譯但執行時恐慌，使得 RED 階段非常清晰。本指令確保不跳過 RED 階段，強制驗證測試確實在實作前失敗。

**測試框架支援：**
- 標準 `#[test]`：單元測試
- rstest：參數化測試
- proptest：屬性測試（Property-based testing）
- tokio::test：非同步測試

## 使用情境

- 實作新的 Rust 函式、方法或 Trait
- 為現有 Rust 程式碼新增測試覆蓋
- 修復 Bug（先寫能重現 Bug 的測試）
- 建置關鍵業務邏輯
- 學習 Rust 的 TDD 工作流程

## 使用範例

```bash
# 為特定功能進行 TDD 開發
/rust-test I need a function to validate user registration

# 為現有函式補充測試
/rust-test add tests for the payment processor module
```

**TDD 循環：**
```
RED     → 先寫失敗的測試
GREEN   → 實作最小程式碼使測試通過
REFACTOR → 改善程式碼，測試保持綠燈
REPEAT  → 下一個測試案例
```

**覆蓋率指令：**
```bash
cargo llvm-cov                          # 摘要報告
cargo llvm-cov --html                   # HTML 報告
cargo llvm-cov --fail-under-lines 80    # 低於閾值時失敗
```

**覆蓋率目標：**
| 程式碼類型 | 目標 |
|----------|------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 生成碼 / FFI bindings | 排除 |

**相關指令：**
- `/rust-build` — 修復建置錯誤
- `/rust-review` — 實作後審查程式碼品質
- `/verify` — 完整驗證循環
