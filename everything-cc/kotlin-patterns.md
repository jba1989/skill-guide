# Kotlin Patterns（Kotlin 語言設計模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:kotlin-patterns`

## 描述功能

提供慣用的 Kotlin 語言設計模式與最佳實踐，協助開發者建立穩健、高效且易於維護的應用程式。涵蓋 Null Safety、不可變性、Sealed Class、協程（Coroutines）、擴充函式（Extension Functions）、DSL Builder，以及 Gradle Kotlin DSL。

## 設計理念

- **善用型別系統**：Kotlin 的 Null Safety 與 Sealed Class 讓不可能的狀態在編譯期就無法表示。
- **預設不可變**：優先使用 `val`，以 `copy()` 進行資料轉換，而非直接修改。
- **簡潔但可讀**：使用 Expression Body、Scope Functions，但避免過度巢狀而損害可讀性。
- **編譯器是你的朋友**：讓 `when` 的窮舉檢查、型別推導協助你發現潛在錯誤。

## 使用情境

- 撰寫新的 Kotlin 程式碼
- 審查既有 Kotlin 程式碼
- 重構現有 Kotlin 應用程式
- 設計 Kotlin 模組或函式庫
- 設定 Gradle Kotlin DSL 建置

## 使用範例

### Null Safety（不使用 `!!`）

```kotlin
// 使用 safe call 和 Elvis 運算子
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}
```

### Sealed Class 表示窮舉狀態

```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
    data object Loading : Result<Nothing>()
}

// 窮舉的 when 表達式，遺漏任何分支會編譯失敗
fun <T> Result<T>.getOrNull(): T? = when (this) {
    is Result.Success -> data
    is Result.Failure -> null
    is Result.Loading -> null
}
```

### Value Class（零開銷包裝型別）

```kotlin
@JvmInline
value class UserId(val value: String) {
    init { require(value.isNotBlank()) { "UserId cannot be blank" } }
}

@JvmInline
value class Email(val value: String) {
    init { require('@' in value) { "Invalid email: $value" } }
}
```

### Scope Functions 選用指南

```kotlin
// let：轉換 nullable 或作用域結果
val length: Int? = name?.let { it.trim().length }

// apply：設定物件（回傳物件本身）
val user = User().apply { name = "Alice"; email = "alice@example.com" }

// also：執行副作用（回傳物件本身）
val user = createUser(request).also { logger.info("Created user: ${it.id}") }
```

### 擴充函式（Extension Functions）

```kotlin
fun String.toSlug(): String =
    lowercase()
        .replace(Regex("[^a-z0-9\\s-]"), "")
        .replace(Regex("\\s+"), "-")
        .trim('-')

// 限制擴充函式在特定範圍內，避免污染全域命名空間
class UserService {
    private fun User.isActive(): Boolean =
        status == Status.ACTIVE
}
```

### 結構化並行

```kotlin
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val user = async { userService.getUser(userId) }
        val posts = async { postService.getUserPosts(userId) }
        UserProfile(user = user.await(), posts = posts.await())
    }
```

### DSL Builder

```kotlin
@DslMarker annotation class ServerDsl

class ServerConfigBuilder {
    var host: String = "0.0.0.0"
    var port: Int = 8080
    fun build(): ServerConfig = ServerConfig(host, port)
}

fun serverConfig(init: ServerConfigBuilder.() -> Unit): ServerConfig =
    ServerConfigBuilder().apply(init).build()

// 使用
val config = serverConfig {
    host = "0.0.0.0"
    port = 443
}
```

### 常見反模式（避免）

```kotlin
// 不要強制解包 nullable
val name = user!!.name  // 不良

// 不要用 GlobalScope
GlobalScope.launch { ... }  // 不良，改用 coroutineScope 或 viewModelScope

// 不要過度巢狀 scope functions
user?.address?.city?.let { process(it) }  // 好的
user?.let { u -> u.address?.let { a -> a.city?.let { process(it) } } }  // 不良
```
