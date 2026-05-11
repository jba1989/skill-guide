# SwiftUI 模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:swiftui-patterns`

## 描述功能

提供在 Apple 平台建構宣告式、高效能使用者介面的現代 SwiftUI 模式。涵蓋 Observation 框架、View 組合、型別安全導覽、效能優化和現代 iOS/macOS UI 最佳實踐。

## 設計理念

- 使用 `@Observable`（而非 `ObservableObject`）— 追蹤屬性層級變更，只重新渲染讀取變更屬性的 View
- 選擇最簡單符合需求的狀態包裝器
- 將 View 拆分成小而專注的結構，限制無效化範圍
- 使用 `NavigationStack` 進行型別安全的程式化路由

## 使用情境

- 建構 SwiftUI View 和管理狀態（`@State`、`@Observable`、`@Binding`）
- 設計使用 `NavigationStack` 的導覽流程
- 構建 ViewModel 和資料流
- 優化列表和複雜佈局的渲染效能
- 在 SwiftUI 中使用環境值和依賴注入

## 使用範例

### 狀態包裝器選擇指南

| 包裝器 | 使用時機 |
|-------|---------|
| `@State` | View 本地值型別（切換、表單欄位）|
| `@Binding` | 對父 `@State` 的雙向引用 |
| `@Observable` class + `@State` | 擁有的 Model，包含多個屬性 |
| `@Bindable` | 對 `@Observable` 屬性的雙向綁定 |
| `@Environment` | 透過 `.environment()` 注入的共享依賴 |

### @Observable ViewModel

```swift
@Observable
final class ItemListViewModel {
    private(set) var items: [Item] = []
    private(set) var isLoading = false
    var searchText = ""

    func load() async {
        isLoading = true
        defer { isLoading = false }
        items = (try? await repository.fetchAll()) ?? []
    }
}

struct ItemListView: View {
    @State private var viewModel: ItemListViewModel

    var body: some View {
        List(viewModel.items) { item in
            ItemRow(item: item)
        }
        .searchable(text: $viewModel.searchText)
        .overlay { if viewModel.isLoading { ProgressView() } }
        .task { await viewModel.load() }
    }
}
```

### 型別安全的導覽

```swift
@Observable
final class Router {
    var path = NavigationPath()

    func navigate(to destination: Destination) {
        path.append(destination)
    }
}

enum Destination: Hashable {
    case detail(Item.ID)
    case settings
    case profile(User.ID)
}

struct RootView: View {
    @State private var router = Router()

    var body: some View {
        NavigationStack(path: $router.path) {
            HomeView()
                .navigationDestination(for: Destination.self) { dest in
                    switch dest {
                    case .detail(let id): ItemDetailView(itemID: id)
                    case .settings: SettingsView()
                    case .profile(let id): ProfileView(userID: id)
                    }
                }
        }
        .environment(router)
    }
}
```

### 效能優化

```swift
// 大型集合使用延遲容器
ScrollView {
    LazyVStack(spacing: 8) {
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
}

// 使用 .task {} 進行非同步工作（View 消失時自動取消）
.task { await viewModel.load() }
```

### 要避免的反模式

- 在新程式碼中使用 `ObservableObject` / `@Published` / `@StateObject` / `@EnvironmentObject` — 遷移至 `@Observable`
- 在 `body` 或 `init` 中直接進行 async 工作 — 使用 `.task {}`
- 使用 `AnyView` 型別擦除 — 偏好 `@ViewBuilder` 或 `Group`
