# Compose Multiplatform Patterns

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:compose-multiplatform-patterns`

## 描述功能

提供使用 Compose Multiplatform 和 Jetpack Compose 在 Android、iOS、Desktop 和 Web 上構建共享 UI 的模式。涵蓋 ViewModel + StateFlow 狀態管理、型別安全導航（Navigation 2.8+）、可組合函式（composable）設計（插槽 API）、KMP 平台特定 UI（expect/actual）、效能最佳化（@Immutable、derivedStateOf、key()），以及 Material 3 動態主題。

## 設計理念

Compose UI 架構的核心原則：
- **單一狀態物件**：每個畫面使用一個 `data class` 作為完整 UI 狀態，透過 `StateFlow` 暴露
- **無狀態可組合函式**：畫面層（Screen）連接 ViewModel，內容層（Content）是純粹無狀態的，方便 Preview 和測試
- **Event Sink 模式**：複雜畫面用 sealed interface 取代多個 callback lambda
- **效能意識**：標記穩定型別（`@Immutable`）以啟用 skippable recomposition，避免在 recomposition 中建立新物件

## 使用情境

- 建立 Compose UI（Jetpack Compose 或 Compose Multiplatform）
- 使用 ViewModel 和 Compose state 管理 UI 狀態
- 在 KMP 或 Android 專案中實作導航
- 設計可重用的 composable 和設計系統
- 最佳化 recomposition 和渲染效能

## 使用範例

**ViewModel + 單一狀態物件：**

```kotlin
data class ItemListState(
    val items: List<Item> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null,
    val searchQuery: String = ""
)

class ItemListViewModel(private val getItems: GetItemsUseCase) : ViewModel() {
    private val _state = MutableStateFlow(ItemListState())
    val state: StateFlow<ItemListState> = _state.asStateFlow()

    fun onSearch(query: String) {
        _state.update { it.copy(searchQuery = query) }
        loadItems(query)
    }
}
```

**無狀態 Composable（易於 Preview 和測試）：**

```kotlin
@Composable
fun ItemListScreen(viewModel: ItemListViewModel = koinViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    ItemListContent(state = state, onSearch = viewModel::onSearch)  // 無狀態
}
```

**Event Sink 模式（複雜畫面）：**

```kotlin
sealed interface ItemListEvent {
    data class Search(val query: String) : ItemListEvent
    data class Delete(val itemId: String) : ItemListEvent
    data object Refresh : ItemListEvent
}
// 單一 lambda 取代多個 callback
ItemListContent(state = state, onEvent = viewModel::onEvent)
```

**型別安全導航（Navigation 2.8+）：**

```kotlin
@Serializable data object HomeRoute
@Serializable data class DetailRoute(val id: String)

NavHost(navController, startDestination = HomeRoute) {
    composable<HomeRoute> {
        HomeScreen(onNavigateToDetail = { id -> navController.navigate(DetailRoute(id)) })
    }
    composable<DetailRoute> { backStackEntry ->
        val route = backStackEntry.toRoute<DetailRoute>()
        DetailScreen(id = route.id)
    }
}
```

**效能最佳化：**

```kotlin
// 標記穩定型別啟用 skippable recomposition
@Immutable
data class ItemUiModel(val id: String, val title: String)

// 使用 key() 和 derivedStateOf 減少不必要的重組
val showScrollToTop by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 5 }
}
```

**反面模式（應避免）：**
- ViewModel 中用 `mutableStateOf` 代替 `MutableStateFlow`
- 將 `NavController` 傳入深層 composable（改用 lambda callback）
- Composable 函式內做大量計算（移到 ViewModel 或 `remember {}`）
- 在 composable 參數中建立新物件實例（導致不必要的重組）
