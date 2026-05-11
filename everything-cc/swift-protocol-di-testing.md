# Swift 協定依賴注入測試

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:swift-protocol-di-testing`

## 描述功能

透過在小而專注的協定後面抽象化外部依賴（檔案系統、網路、iCloud）來使 Swift 程式碼可測試的模式。無需 I/O 即可進行確定性測試，並使用 Swift Testing 框架。

## 設計理念

- 每個協定只處理一個外部關注點（單一職責）
- 預設參數讓生產程式碼使用真實實作，測試才需要指定 Mock
- 設計 Mock 時包含可設定的錯誤屬性，用於測試失敗路徑
- 只 Mock 邊界（檔案系統、網路、API），不 Mock 內部型別

## 使用情境

- 撰寫存取檔案系統、網路或外部 API 的 Swift 程式碼
- 需要在不觸發真實失敗的情況下測試錯誤處理路徑
- 建構跨環境運作的模組（App、測試、SwiftUI 預覽）
- 使用 Swift 並發（Actor、Sendable）設計可測試架構

## 使用範例

### 1. 定義小而專注的協定

```swift
public protocol FileSystemProviding: Sendable {
    func containerURL(for purpose: Purpose) -> URL?
}

public protocol FileAccessorProviding: Sendable {
    func read(from url: URL) throws -> Data
    func write(_ data: Data, to url: URL) throws
    func fileExists(at url: URL) -> Bool
}
```

### 2. 生產實作

```swift
public struct DefaultFileAccessor: FileAccessorProviding {
    public init() {}

    public func read(from url: URL) throws -> Data {
        try Data(contentsOf: url)
    }

    public func write(_ data: Data, to url: URL) throws {
        try data.write(to: url, options: .atomic)
    }

    public func fileExists(at url: URL) -> Bool {
        FileManager.default.fileExists(atPath: url.path)
    }
}
```

### 3. 測試用 Mock 實作

```swift
public final class MockFileAccessor: FileAccessorProviding, @unchecked Sendable {
    public var files: [URL: Data] = [:]
    public var readError: Error?     // 可設定的錯誤屬性
    public var writeError: Error?

    public func read(from url: URL) throws -> Data {
        if let error = readError { throw error }
        guard let data = files[url] else {
            throw CocoaError(.fileReadNoSuchFile)
        }
        return data
    }

    public func write(_ data: Data, to url: URL) throws {
        if let error = writeError { throw error }
        files[url] = data
    }

    public func fileExists(at url: URL) -> Bool {
        files[url] != nil
    }
}
```

### 4. 透過預設參數注入依賴

```swift
public actor SyncManager {
    private let fileSystem: FileSystemProviding
    private let fileAccessor: FileAccessorProviding

    // 生產程式碼使用預設值；測試注入 Mock
    public init(
        fileSystem: FileSystemProviding = DefaultFileSystemProvider(),
        fileAccessor: FileAccessorProviding = DefaultFileAccessor()
    ) {
        self.fileSystem = fileSystem
        self.fileAccessor = fileAccessor
    }
}
```

### 5. 使用 Swift Testing 撰寫測試

```swift
import Testing

@Test("Sync manager handles missing container")
func testMissingContainer() async {
    let mockFileSystem = MockFileSystemProvider(containerURL: nil)
    let manager = SyncManager(fileSystem: mockFileSystem)

    await #expect(throws: SyncError.containerNotAvailable) {
        try await manager.sync()
    }
}

@Test("Sync manager handles read errors gracefully")
func testReadError() async {
    let mockFileAccessor = MockFileAccessor()
    mockFileAccessor.readError = CocoaError(.fileReadCorruptFile)

    let manager = SyncManager(fileAccessor: mockFileAccessor)

    await #expect(throws: SyncError.self) {
        try await manager.sync()
    }
}
```

### 要避免的反模式

- 建立一個涵蓋所有外部存取的大型「神協定」
- Mock 沒有外部依賴的內部型別
- 在 Actor 邊界使用時忘記 `Sendable` 一致性
- 過度設計：如果型別沒有外部依賴，就不需要協定
