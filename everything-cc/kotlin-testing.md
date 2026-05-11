# Kotlin Testing（Kotlin 測試模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:kotlin-testing`

## 描述功能

提供使用 Kotest 和 MockK 的完整 Kotlin 測試模式，包含多種 Spec 風格、協程測試、屬性導向測試（Property-Based Testing）、Kover 覆蓋率管理，以及 Ktor `testApplication` 整合測試，遵循 TDD 方法論。

## 設計理念

- **TDD 優先**：先寫失敗測試（RED），再寫最少實作（GREEN），最後重構（REFACTOR）。
- **Kotest 統一測試框架**：在整個專案中一致使用 Kotest 的 Spec 風格，不混用多種框架。
- **MockK 的 `coEvery`/`coVerify`**：測試 `suspend` 函式時必須使用協程感知的 Mock。
- **`runTest` 測試協程**：使用 `kotlinx-coroutines-test` 中的 `runTest` 而非真實延遲。

## 使用情境

- 為新功能或錯誤修復撰寫 Kotlin 測試
- 使用屬性導向測試驗證純函式
- 測試協程和 Flow
- 設定 Kover 程式碼覆蓋率報告
- 使用 `testApplication` 撰寫 Ktor 整合測試

## 使用範例

### TDD 循環（Kotlin 版）

```
RED   → 撰寫失敗測試
GREEN → 最少程式碼使測試通過
REFACTOR → 重構，保持測試綠燈
```

### Kotest Spec 風格選擇

```kotlin
// StringSpec：最簡單，適合單元測試
class CalculatorTest : StringSpec({
    "add two positive numbers" {
        Calculator.add(2, 3) shouldBe 5
    }
})

// FunSpec：類似 JUnit，適合服務層測試
class UserServiceTest : FunSpec({
    test("getUser returns user when found") {
        coEvery { repository.findById("1") } returns User(id = "1", name = "Alice")
        service.getUser("1").name shouldBe "Alice"
    }
})

// BehaviorSpec：BDD 風格，適合業務流程測試
class OrderServiceTest : BehaviorSpec({
    Given("a valid order request") {
        When("the order is placed") {
            Then("it should return a confirmed order") { ... }
        }
    }
})
```

### MockK 使用

```kotlin
val repository = mockk<UserRepository>()
val logger = mockk<Logger>(relaxed = true) // relaxed = 回傳預設值

beforeTest { clearMocks(repository, logger) }

// 同步 Mock
every { repository.findById("1") } returns testUser

// 協程 Mock（suspend 函式必用）
coEvery { repository.findById("1") } returns testUser
coVerify { repository.findById("1") }

// 參數捕獲
val slot = slot<User>()
coEvery { repository.save(capture(slot)) } returns Unit
service.createUser(request)
slot.captured.name shouldBe "Alice"
```

### 協程測試

```kotlin
@Test
fun `parallel load completes correctly`() = runTest {
    val viewModel = DashboardViewModel(FakeItemRepo(), FakeStatsRepo())
    viewModel.load()
    advanceUntilIdle()

    val state = viewModel.state.value
    assertNotNull(state.items)
}
```

### 屬性導向測試（Property-Based Testing）

```kotlin
class PropertyTest : FunSpec({
    test("string reverse is involutory") {
        forAll<String> { s ->
            s.reversed().reversed() == s
        }
    }

    test("list sort is idempotent") {
        forAll(Arb.list(Arb.int())) { list ->
            list.sorted() == list.sorted().sorted()
        }
    }
})
```

### Kover 覆蓋率設定

```kotlin
// build.gradle.kts
kover {
    reports {
        verify {
            rule {
                minBound(80) // 低於 80% 建置失敗
            }
        }
    }
}
```

```bash
./gradlew koverHtmlReport    # 產生 HTML 報告
./gradlew koverVerify        # 驗證覆蓋率門檻
```

### 覆蓋率目標

| 程式碼類型 | 目標 |
|---------|------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 生成/設定程式碼 | 排除 |
