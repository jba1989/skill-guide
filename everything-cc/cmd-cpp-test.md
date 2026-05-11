# /cpp-test 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/cpp-test [描述]`

## 描述功能

強制執行 C++ 的測試驅動開發（TDD）工作流程，使用 GoogleTest/GoogleMock 搭配 CMake/CTest。先定義介面、撰寫測試（RED），確認測試失敗後再實作程式碼（GREEN），最後重構並以 gcov/lcov 驗證覆蓋率達到 80% 以上。

## 設計理念

TDD 的核心是「先寫測試，再寫程式碼」。透過強制執行 RED → GREEN → REFACTOR 的循環，確保每行程式碼都有對應的測試覆蓋，並且測試是在確認「失敗」的狀態下撰寫的，避免測試本身的錯誤被忽略。

## 使用情境

- 實作新的 C++ 函數或類別
- 為既有程式碼補充測試
- 修復 bug（先撰寫能重現 bug 的測試）
- 建構關鍵業務邏輯
- 學習 C++ 的 TDD 工作流程

## 使用範例

```
/cpp-test I need a function to validate email addresses
```

**TDD 循環：**
```
RED     → 撰寫失敗的 GoogleTest 測試
GREEN   → 撰寫最小程式碼讓測試通過
REFACTOR → 改善程式碼，測試維持綠色
REPEAT  → 進行下一個測試案例
```

**覆蓋率指令：**
```bash
# 啟用覆蓋率建置
cmake -DCMAKE_CXX_FLAGS="--coverage" -B build

# 執行測試
ctest --test-dir build

# 產生覆蓋率報告
lcov --capture --directory build --output-file coverage.info
genhtml coverage.info --output-directory coverage_html
```

**覆蓋率目標：**

| 程式碼類型 | 目標 |
|----------|------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 自動產生的程式碼 | 排除 |

**測試樣式：**
- 基本測試：`TEST(SuiteName, TestName)`
- Fixture 測試：繼承 `::testing::Test`
- 參數化測試：`TEST_P` + `INSTANTIATE_TEST_SUITE_P`

**相關指令：** `/cpp-build`、`/cpp-review`
