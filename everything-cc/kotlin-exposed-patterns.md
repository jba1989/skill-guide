# Kotlin Exposed Patterns（JetBrains Exposed ORM 設計模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:kotlin-exposed-patterns`

## 描述功能

提供使用 JetBrains Exposed ORM 進行資料庫存取的完整設計模式，包含 DSL 查詢、DAO 模式、交易管理、HikariCP 連線池設定、Flyway 資料庫遷移，以及 Repository Pattern。

## 設計理念

- **兩種查詢風格**：DSL 適合直接的 SQL 式查詢；DAO 適合需要實體生命週期管理的場景。
- **協程安全**：所有資料庫操作使用 `newSuspendedTransaction` 確保協程安全性和原子性。
- **Repository 隔離**：業務邏輯透過介面存取資料層，測試時可以換成 H2 記憶體資料庫。
- **安全搜尋**：LIKE 查詢前必須先轉義使用者輸入，防止 wildcard 注入。

## 使用情境

- 使用 Exposed 設定資料庫存取
- 使用 Exposed DSL 或 DAO 撰寫 SQL 查詢
- 使用 HikariCP 設定連線池
- 使用 Flyway 建立資料庫遷移
- 實作 Repository Pattern
- 處理 JSON 欄位和複雜查詢

## 使用範例

### 資料表定義（DSL 風格）

```kotlin
object UsersTable : UUIDTable("users") {
    val name = varchar("name", 100)
    val email = varchar("email", 255).uniqueIndex()
    val role = enumerationByName<Role>("role", 20)
    val metadata = jsonb<UserMetadata>("metadata", Json.Default).nullable()
    val createdAt = timestampWithTimeZone("created_at")
        .defaultExpression(CurrentTimestampWithTimeZone)
}
```

### 基本 CRUD（DSL）

```kotlin
// 查詢
suspend fun findUserById(id: UUID): UserRow? =
    newSuspendedTransaction {
        UsersTable.selectAll()
            .where { UsersTable.id eq id }
            .map { it.toUser() }
            .singleOrNull()
    }

// 插入
suspend fun insertUser(name: String, email: String, role: Role): UUID =
    newSuspendedTransaction {
        UsersTable.insertAndGetId {
            it[UsersTable.name] = name
            it[UsersTable.email] = email
            it[UsersTable.role] = role
        }.value
    }
```

### HikariCP 連線池設定

```kotlin
val hikariConfig = HikariConfig().apply {
    driverClassName = config.driver
    jdbcUrl = config.url
    username = config.username
    password = config.password
    maximumPoolSize = config.maxPoolSize
    isAutoCommit = false
    transactionIsolation = "TRANSACTION_READ_COMMITTED"
    validate()
}
val database = Database.connect(HikariDataSource(hikariConfig))
```

### Flyway 資料庫遷移

```kotlin
fun runMigrations(config: DatabaseConfig) {
    Flyway.configure()
        .dataSource(config.url, config.username, config.password)
        .locations("classpath:db/migration")
        .baselineOnMigrate(true)
        .load()
        .migrate()
}
```

### Repository Pattern

```kotlin
interface UserRepository {
    suspend fun findById(id: UUID): User?
    suspend fun findByEmail(email: String): User?
    suspend fun findAll(page: Int, limit: Int): Page<User>
    suspend fun create(request: CreateUserRequest): User
    suspend fun update(id: UUID, request: UpdateUserRequest): User?
    suspend fun delete(id: UUID): Boolean
}

class ExposedUserRepository(private val database: Database) : UserRepository {
    override suspend fun findById(id: UUID): User? =
        newSuspendedTransaction(db = database) {
            UsersTable.selectAll()
                .where { UsersTable.id eq id }
                .map { it.toUser() }
                .singleOrNull()
        }
}
```

### 安全 LIKE 搜尋（防止 Wildcard 注入）

```kotlin
private fun escapeLikePattern(input: String): String =
    input.replace("\\", "\\\\")
         .replace("%", "\\%")
         .replace("_", "\\_")

suspend fun searchUsers(query: String): List<UserRow> =
    newSuspendedTransaction {
        val sanitized = escapeLikePattern(query.lowercase())
        UsersTable.selectAll()
            .where {
                (UsersTable.name.lowerCase() like "%${sanitized}%") or
                (UsersTable.email.lowerCase() like "%${sanitized}%")
            }
            .map { it.toUser() }
    }
```

### 測試（H2 記憶體資料庫）

```kotlin
beforeSpec {
    database = Database.connect(
        url = "jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;MODE=PostgreSQL",
        driver = "org.h2.Driver"
    )
    transaction(database) { SchemaUtils.create(UsersTable) }
    repository = ExposedUserRepository(database)
}

beforeTest {
    transaction(database) { UsersTable.deleteAll() }
}
```
