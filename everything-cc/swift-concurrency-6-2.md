# Swift 6.2 平易近人的並發

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:swift-concurrency-6-2`

## 描述功能

提供 Swift 6.2 並發模型的採用模式，其中程式碼預設在單執行緒運行，透過 `@concurrent` 明確進行背景任務卸載，並提供孤立一致性（Isolated Conformances）讓 MainActor 型別可安全地符合協定。

## 設計理念

- **預設單執行緒** — 最自然的程式碼是無資料競爭的；並發是選用的
- **async 留在呼叫 Actor 上** — 消除隱式卸載到背景執行緒導致的資料競爭
- **孤立一致性** — MainActor 型別可安全地符合非孤立協定
- **`@concurrent` 明確選用** — 背景執行是刻意的效能選擇
- **MainActor 預設推斷** — 減少 App 目標中的 `@MainActor` 樣板

## 使用情境

- 將 Swift 5.x 或 6.0/6.1 專案遷移至 Swift 6.2
- 解決資料競爭安全的編譯器錯誤
- 設計以 MainActor 為中心的應用程式架構
- 將 CPU 密集工作卸載到背景執行緒
- 在 MainActor 孤立型別上實作協定一致性

## 使用範例

### Swift 6.1 的問題（隱式卸載）

```swift
// Swift 6.1：錯誤
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }
        // 錯誤：發送 'self.photoProcessor' 有資料競爭風險
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

### Swift 6.2 的解決方案（預設留在 MainActor）

```swift
// Swift 6.2：OK — async 留在 MainActor，無資料競爭
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

### 孤立一致性

```swift
protocol Exportable {
    func export()
}

// Swift 6.2：使用孤立一致性
extension StickerModel: @MainActor Exportable {
    func export() {
        photoProcessor.exportAsPNG()
    }
}
```

### `@concurrent` 進行背景工作

```swift
nonisolated final class PhotoProcessor {
    private var cachedStickers: [String: Sticker] = [:]

    func extractSticker(data: Data, with id: String) async -> Sticker {
        if let sticker = cachedStickers[id] {
            return sticker
        }
        // 將昂貴工作卸載到並發執行緒池
        let sticker = await Self.extractSubject(from: data)
        cachedStickers[id] = sticker
        return sticker
    }

    @concurrent  // 明確選用背景執行
    static func extractSubject(from data: Data) async -> Sticker { /* ... */ }
}
```

### 遷移步驟

1. **在 Xcode 中啟用**：Swift 編譯器 > 建置設定中的並發區段
2. **從 MainActor 預設開始**：為 App 目標啟用推斷模式
3. **在需要時新增 `@concurrent`**：優先使用 Instruments 分析，再卸載熱路徑
4. **徹底測試**：資料競爭問題變成編譯時錯誤

### 要避免的反模式

- 對每個 async 函式套用 `@concurrent`（大多數不需要背景執行）
- 使用 `nonisolated` 抑制編譯器錯誤而不理解隔離
- 假設所有 async 程式碼都在背景執行（Swift 6.2 預設：留在呼叫 Actor 上）
- 與編譯器對抗 — 如果報告資料競爭，程式碼確實有並發問題
