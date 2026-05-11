# Foundation Models On-Device（裝置端語言模型）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:foundation-models-on-device`

## 描述功能

提供整合 Apple FoundationModels 框架的設計模式，讓開發者能在 iOS 26+ 裝置上運行大型語言模型（LLM）。涵蓋文字生成、使用 `@Generable` 的結構化輸出、自訂工具呼叫（Tool Calling），以及快照串流（Snapshot Streaming），全部在裝置上執行，確保隱私與離線支援。

## 設計理念

- **隱私優先**：所有運算在裝置本地執行，資料不離開裝置。
- **結構化輸出**：透過 `@Generable` 巨集（macro）在編譯期保證型別安全，比解析原始字串更可靠。
- **快照串流**：每次串流更新都是完整的部分狀態（partial state），方便 SwiftUI 即時更新 UI。
- **可用性優先**：永遠先檢查 `model.availability`，妥善處理所有不可用情境。

## 使用情境

- 使用 Apple Intelligence 打造 AI 功能的 iOS 26+ App
- 需要文字生成或摘要，但不依賴雲端服務
- 從自然語言輸入中提取結構化資料（如表單填寫、日曆事件解析）
- 需要在離線環境下運作的 AI 輔助功能
- 即時串流顯示生成內容的 UI 場景
- 需要隱私保護的 AI 功能（如日記、健康資訊處理）

## 使用範例

### 基本可用性檢查（必要步驟）

```swift
struct GenerativeView: View {
    private var model = SystemLanguageModel.default

    var body: some View {
        switch model.availability {
        case .available:
            ContentView()
        case .unavailable(.deviceNotEligible):
            Text("此裝置不支援 Apple Intelligence")
        case .unavailable(.appleIntelligenceNotEnabled):
            Text("請在設定中啟用 Apple Intelligence")
        case .unavailable(.modelNotReady):
            Text("模型下載中或尚未就緒")
        case .unavailable(let other):
            Text("模型不可用：\(other)")
        }
    }
}
```

### 結構化輸出（@Generable）

```swift
@Generable(description: "貓咪的基本資訊")
struct CatProfile {
    var name: String

    @Guide(description: "貓咪年齡", .range(0...20))
    var age: Int

    @Guide(description: "一句話描述貓咪個性")
    var profile: String
}

// 使用結構化輸出
let response = try await session.respond(
    to: "生成一隻可愛的救援貓資料",
    generating: CatProfile.self
)
print("名字：\(response.content.name)")
```

### 工具呼叫（Tool Calling）

```swift
struct RecipeSearchTool: Tool {
    let name = "recipe_search"
    let description = "搜尋食譜並回傳結果清單"

    @Generable
    struct Arguments {
        var searchTerm: String
        var numberOfResults: Int
    }

    func call(arguments: Arguments) async throws -> ToolOutput {
        let recipes = await searchRecipes(term: arguments.searchTerm, limit: arguments.numberOfResults)
        return .string(recipes.map { "- \($0.name)：\($0.description)" }.joined(separator: "\n"))
    }
}

let session = LanguageModelSession(tools: [RecipeSearchTool()])
let response = try await session.respond(to: "找幾個義大利麵食譜")
```

### SwiftUI 串流整合

```swift
@State private var partialResult: TripIdeas.PartiallyGenerated?

var body: some View {
    List {
        ForEach(partialResult?.ideas ?? [], id: \.self) { idea in
            Text(idea)
        }
    }
    .task {
        let stream = session.streamResponse(to: prompt, generating: TripIdeas.self)
        for try await partial in stream {
            partialResult = partial
        }
    }
}
```
