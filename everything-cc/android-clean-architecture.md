# Android Clean Architecture

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:android-clean-architecture`

## 描述功能

提供 Android 和 Kotlin Multiplatform（KMP）專案的 Clean Architecture 模式。涵蓋模組結構、依賴規則、UseCase/Repository 模式、資料層設計（Room、SQLDelight、Ktor），以及 Koin/Hilt 的依賴注入設定。

## 設計理念

Clean Architecture 的核心原則是**依賴方向只能從外層指向內層**：

```
app → presentation, domain, data, core
presentation → domain, design-system, core
data → domain, core
domain → core（或無依賴）
core → （無依賴）
```

**關鍵約束**：`domain` 模組絕不能依賴 `data`、`presentation` 或任何框架，只包含純 Kotlin 程式碼。

每個 UseCase 代表一個業務操作，使用 `operator fun invoke` 讓呼叫端可以直接像函式一樣使用。Mapper 函式以擴充函式（extension functions）的形式放在資料模型旁，負責各層之間的物件轉換。

## 使用情境

- 規劃 Android 或 KMP 專案的模組結構
- 實作 UseCase、Repository 或 DataSource
- 設計跨層（domain、data、presentation）的資料流
- 使用 Koin 或 Hilt 設定依賴注入
- 在分層架構中整合 Room、SQLDelight 或 Ktor

## 使用範例

**推薦模組結構：**

```
project/
├── app/              # Android 進入點、DI 配線
├── core/             # 共用工具、基底類別
├── domain/           # UseCase、領域模型、Repository 介面（純 Kotlin）
├── data/             # Repository 實作、DataSource、DB、網路
├── presentation/     # 畫面、ViewModel、UI 模型、導航
├── design-system/    # 可重用 Compose 元件、主題
└── feature/          # 功能模組（大型專案）
```

**UseCase 模式：**

```kotlin
class GetItemsByCategoryUseCase(
    private val repository: ItemRepository
) {
    suspend operator fun invoke(category: String): Result<List<Item>> {
        return repository.getItemsByCategory(category)
    }
}
```

**Repository 介面（定義在 domain 層）：**

```kotlin
interface ItemRepository {
    suspend fun getItemsByCategory(category: String): Result<List<Item>>
    suspend fun saveItem(item: Item): Result<Unit>
    fun observeItems(): Flow<List<Item>>
}
```

**Mapper 擴充函式：**

```kotlin
fun ItemEntity.toDomain() = Item(
    id = id,
    title = title,
    tags = tags.split("|"),
    status = Status.valueOf(status),
    category = category
)
```

**反面模式（應避免）：**
- 在 `domain` 模組中匯入 Android 框架類別
- 將資料庫實體或 DTO 暴露給 UI 層（應先轉換為領域模型）
- 在 ViewModel 中放業務邏輯（應提取到 UseCase）
- 使用 `GlobalScope` 或非結構化協程（應使用 `viewModelScope`）
- 肥大的 Repository 實作（應拆分為聚焦的 DataSource）
- 循環模組依賴
