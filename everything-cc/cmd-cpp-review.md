# /cpp-review 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/cpp-review`

## 描述功能

呼叫 `cpp-reviewer` agent，對 C++ 程式碼進行全面審查，涵蓋記憶體安全性、現代 C++ 慣用語法、並發安全與安全性漏洞，並執行 `clang-tidy` 和 `cppcheck` 靜態分析。

## 設計理念

C++ 的程式碼審查需要特別關注記憶體管理（RAII、智慧指標）、執行緒安全性與型別安全性，這些是 C++ 特有的風險點。透過結合靜態分析工具與 AI 審查，能更全面地捕捉問題。

## 使用情境

- 撰寫或修改 C++ 程式碼後
- 提交 C++ 變更之前
- 審查含有 C++ 程式碼的 Pull Request
- 熟悉新的 C++ 程式碼庫
- 檢查記憶體安全性問題

## 使用範例

```
/cpp-review
```

**審查分類：**

**CRITICAL（必須修復）：**
- 使用原始 `new`/`delete` 而未採用 RAII
- 緩衝區溢位與 use-after-free
- 無同步化的資料競爭
- 透過 `system()` 的指令注入
- 讀取未初始化的變數
- Null pointer 解引用

**HIGH（應該修復）：**
- 違反 Rule of Five
- 缺少 `std::lock_guard` / `std::scoped_lock`
- 分離的執行緒未妥善管理生命週期
- 使用 C-style 轉型而非 `static_cast`/`dynamic_cast`
- 缺少 const 正確性

**MEDIUM（建議改善）：**
- 不必要的複製（應改為 `const&` 傳遞）
- 已知大小的容器缺少 `reserve()`
- 在標頭檔中使用 `using namespace std;`
- 重要回傳值缺少 `[[nodiscard]]`

**核准標準：**

| 狀態 | 條件 |
|------|------|
| 核准 | 無 CRITICAL 或 HIGH 問題 |
| 警告 | 僅有 MEDIUM 問題（謹慎合併） |
| 封鎖 | 發現 CRITICAL 或 HIGH 問題 |

**相關指令：** `/cpp-build`、`/cpp-test`
