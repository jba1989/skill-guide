# /kotlin-test 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/kotlin-test [描述]`

## 描述功能

強制執行 Kotlin 的測試驅動開發（TDD）工作流程，使用 Kotest 測試框架、MockK 模擬函式庫，並以 Kover 驗證覆蓋率達到 80% 以上。先定義介面、撰寫測試（RED），確認測試失敗後再實作程式碼（GREEN），最後重構。

## 設計理念

Kotest 提供了豐富的 DSL（StringSpec、BehaviorSpec、FunSpec 等），讓測試程式碼更具可讀性。MockK 是專為 Kotlin 設計的模擬框架，支援 Coroutine 的 `coEvery`/`coVerify`。Kover 提供精確的 Kotlin 覆蓋率追蹤。這個組合是 Kotlin 生態系中最具慣用性的 TDD 工具鏈。

## 使用情境

- 實作新的 Kotlin 函數或類別
- 為既有 Kotlin 程式碼補充測試
- 修復 bug（先撰寫能重現 bug 的測試）
- 建構關鍵業務邏輯
- 學習 Kotlin TDD 工作流程

## 使用範例

```
/kotlin-test I need a function to validate user registration requests
```

**TDD 循環：**
```
RED     → 撰寫失敗的 Kotest 測試
GREEN   → 撰寫最小程式碼讓測試通過
REFACTOR → 改善程式碼，測試維持綠色
REPEAT  → 進行下一個測試案例
```

**Kotest 測試樣式：**

```kotlin
// 最簡單的 StringSpec
class CalculatorTest : StringSpec({
    "add two positive numbers" {
        Calculator.add(2, 3) shouldBe 5
    }
})

// BDD 風格的 BehaviorSpec
class OrderServiceTest : BehaviorSpec({
    Given("a valid order") {
        When("placed") {
            Then("should be confirmed") { /* ... */ }
        }
    }
})

// Coroutine 測試
class AsyncServiceTest : FunSpec({
    test("concurrent fetch completes") {
        runTest {
            val result = service.fetchAll()
            result.shouldNotBeEmpty()
        }
    }
})
```

**覆蓋率指令：**
```bash
./gradlew koverHtmlReport   # 產生 HTML 報告
./gradlew koverVerify        # 驗證覆蓋率門檻
./gradlew koverXmlReport     # XML 格式（供 CI 使用）
open build/reports/kover/html/index.html
```

**覆蓋率目標：**

| 程式碼類型 | 目標 |
|----------|------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 自動產生的程式碼 | 排除 |

**相關指令：** `/kotlin-build`、`/kotlin-review`
