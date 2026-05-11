# Kotlin Ktor Patterns（Ktor 伺服器設計模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:kotlin-ktor-patterns`

## 描述功能

提供使用 Kotlin 協程建立穩健、可維護 HTTP 伺服器的完整 Ktor 設計模式，涵蓋路由 DSL、Plugin 設定、JWT 認證、Koin 依賴注入、kotlinx.serialization、WebSocket 及 `testApplication` 整合測試。

## 設計理念

- **路由精簡**：路由處理器保持薄薄一層，業務邏輯推入 Service 層。
- **Plugin 化架構**：認證、序列化、錯誤處理、CORS 各自在獨立的 Plugin 檔案中設定。
- **Koin 依賴注入**：使用 Koin 管理依賴，測試時可以輕鬆替換 Mock 模組。
- **`testApplication` 整合測試**：以實際的 HTTP 請求測試路由，而非 Unit Test 模擬。

## 使用情境

- 建立 Ktor HTTP 伺服器
- 設定 Ktor Plugin（Auth、CORS、ContentNegotiation、StatusPages）
- 使用 Ktor 實作 REST API
- 使用 Koin 設定依賴注入
- 使用 `testApplication` 撰寫 Ktor 整合測試
- 在 Ktor 中使用 WebSocket

## 使用範例

### 應用程式入口

```kotlin
fun main() {
    embeddedServer(Netty, port = 8080, module = Application::module).start(wait = true)
}

fun Application.module() {
    configureSerialization()
    configureAuthentication()
    configureStatusPages()
    configureCORS()
    configureDI()
    configureRouting()
}
```

### 路由 DSL

```kotlin
fun Route.userRoutes() {
    val userService by inject<UserService>()

    route("/users") {
        get { call.respond(userService.getAll()) }

        get("/{id}") {
            val id = call.parameters["id"]
                ?: return@get call.respond(HttpStatusCode.BadRequest, "Missing id")
            val user = userService.getById(id)
                ?: return@get call.respond(HttpStatusCode.NotFound)
            call.respond(user)
        }

        authenticate("jwt") {
            post {
                val request = call.receive<CreateUserRequest>()
                val user = userService.create(request)
                call.respond(HttpStatusCode.Created, user)
            }
        }
    }
}
```

### JWT 認證設定

```kotlin
fun Application.configureAuthentication() {
    install(Authentication) {
        jwt("jwt") {
            realm = jwtRealm
            verifier(JWT.require(Algorithm.HMAC256(jwtSecret))
                .withAudience(jwtAudience).withIssuer(jwtIssuer).build())
            validate { credential ->
                if (credential.payload.audience.contains(jwtAudience))
                    JWTPrincipal(credential.payload)
                else null
            }
            challenge { _, _ ->
                call.respond(HttpStatusCode.Unauthorized,
                    ApiResponse.error<Unit>("Invalid or expired token"))
            }
        }
    }
}
```

### StatusPages 錯誤處理

```kotlin
fun Application.configureStatusPages() {
    install(StatusPages) {
        exception<IllegalArgumentException> { call, cause ->
            call.respond(HttpStatusCode.BadRequest,
                ApiResponse.error<Unit>(cause.message ?: "Bad request"))
        }
        exception<NotFoundException> { call, cause ->
            call.respond(HttpStatusCode.NotFound,
                ApiResponse.error<Unit>(cause.message ?: "Resource not found"))
        }
        exception<Throwable> { call, cause ->
            call.application.log.error("Unhandled exception", cause)
            call.respond(HttpStatusCode.InternalServerError,
                ApiResponse.error<Unit>("Internal server error"))
        }
    }
}
```

### Koin 依賴注入

```kotlin
val appModule = module {
    single<Database> { DatabaseFactory.create(get()) }
    single<UserRepository> { ExposedUserRepository(get()) }
    single { UserService(get()) }
    single { AuthService(get(), get()) }
}

fun Application.configureDI() {
    install(Koin) { modules(appModule) }
}
```

### `testApplication` 整合測試

```kotlin
test("POST /users creates a user") {
    testApplication {
        application {
            install(Koin) { modules(testModule) }
            configureSerialization()
            configureStatusPages()
            configureRouting()
        }

        val client = createClient {
            install(ContentNegotiation) { json() }
        }

        val response = client.post("/users") {
            contentType(ContentType.Application.Json)
            setBody(CreateUserRequest("Alice", "alice@example.com"))
        }

        response.status shouldBe HttpStatusCode.Created
    }
}
```
