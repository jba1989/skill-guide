# Kotlin Coroutines & Flows（Kotlin 協程與資料流）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:kotlin-coroutines-flows`

## 描述功能

提供 Android 和 Kotlin Multiplatform（KMP）專案中，結構化並行、Flow 響應式資料流、StateFlow、SharedFlow、錯誤處理及協程測試的完整設計模式。

## 設計理念

- **結構化並行（Structured Concurrency）**：永遠不使用 `GlobalScope`，所有協程都有明確的生命週期範圍（Scope）。
- **不可變狀態更新**：使用 `_state.update { it.copy(...) }` 而非直接修改可變集合。
- **適當選擇 StateFlow vs SharedFlow**：UI 狀態用 `StateFlow`，一次性事件（如導航、Snackbar）用 `SharedFlow`。
- **`WhileSubscribed(5_000)` 模式**：在最後一個訂閱者離開後保持上游活躍 5 秒，安全度過設備旋轉等設定變更。

## 使用情境

- 使用 Kotlin 協程撰寫非同步程式碼
- 使用 Flow、StateFlow 或 SharedFlow 實現響應式資料
- 處理並行操作（平行載入、防抖、重試）
- 測試協程和 Flow
- 管理協程範圍（Scope）和取消（Cancellation）

## 使用範例

### 結構化並行：平行分解

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val items = async { itemRepository.getRecent() }
    val stats = async { statsRepository.getToday() }
    val profile = async { userRepository.getCurrent() }
    Dashboard(
        items = items.await(),
        stats = stats.await(),
        profile = profile.await()
    )
}
```

### StateFlow 管理 UI 狀態

```kotlin
class DashboardViewModel(
    observeProgress: ObserveUserProgressUseCase
) : ViewModel() {
    val progress: StateFlow<UserProgress> = observeProgress()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = UserProgress.EMPTY
        )
}
```

### 搜尋防抖（Debounce）

```kotlin
searchQuery
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query -> repository.search(query) }
    .catch { emit(emptyList()) }
    .collect { results -> _state.update { it.copy(results = results) } }
```

### SharedFlow 處理一次性事件

```kotlin
class ItemListViewModel : ViewModel() {
    private val _effects = MutableSharedFlow<Effect>()
    val effects: SharedFlow<Effect> = _effects.asSharedFlow()

    sealed interface Effect {
        data class ShowSnackbar(val message: String) : Effect
        data class NavigateTo(val route: String) : Effect
    }
}

// 在 Composable 中收集
LaunchedEffect(Unit) {
    viewModel.effects.collect { effect ->
        when (effect) {
            is Effect.ShowSnackbar -> snackbarHostState.showSnackbar(effect.message)
            is Effect.NavigateTo -> navController.navigate(effect.route)
        }
    }
}
```

### 取消時的清理

```kotlin
viewModelScope.launch {
    try {
        _state.update { it.copy(isLoading = true) }
        val data = repository.fetch()
        _state.update { it.copy(data = data) }
    } finally {
        // 取消時也會執行
        _state.update { it.copy(isLoading = false) }
    }
}
```

### 使用 Turbine 測試 StateFlow

```kotlin
@Test
fun `search updates item list`() = runTest {
    val viewModel = ItemListViewModel(GetItemsUseCase(FakeItemRepository()))

    viewModel.state.test {
        assertEquals(ItemListState(), awaitItem()) // 初始狀態

        viewModel.onSearch("query")
        val loading = awaitItem()
        assertTrue(loading.isLoading)

        val loaded = awaitItem()
        assertFalse(loaded.isLoading)
        assertEquals(1, loaded.items.size)
    }
}
```

### 常見反模式（避免）

- 使用 `GlobalScope`：洩漏協程，無結構化取消
- 在 `init {}` 中收集 Flow 而不指定 Scope
- 使用可變集合更新 `MutableStateFlow`
- 捕獲 `CancellationException`，讓它正常傳播
