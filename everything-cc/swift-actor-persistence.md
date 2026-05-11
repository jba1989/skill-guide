# Swift Actor 持久化

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:swift-actor-persistence`

## 描述功能

使用 Swift Actor 建構執行緒安全資料持久化層的模式。結合記憶體快取與檔案儲存，利用 Actor 模型在編譯時消除資料競爭，不需要手動同步機制（鎖、DispatchQueue）。

## 設計理念

- Actor 模型保證序列化存取 — 無資料競爭，由編譯器強制執行
- 記憶體快取（In-memory Cache）+ 檔案持久化 — 快速讀取，可靠寫入
- 原子寫入（`.atomic` 選項）防止崩潰時的部分寫入
- 使用泛型（`Codable & Identifiable`）確保可在任何模型型別重用

## 使用情境

- 在 Swift 5.5+ 中建構資料持久化層
- 需要對共享可變狀態進行執行緒安全存取
- 想要消除手動同步（鎖、DispatchQueue）
- 建構具有本機儲存的離線優先應用程式

## 使用範例

### Actor 為基礎的 Repository

```swift
public actor LocalRepository<T: Codable & Identifiable> where T.ID == String {
    private var cache: [String: T] = [:]
    private let fileURL: URL

    public init(directory: URL = .documentsDirectory, filename: String = "data.json") {
        self.fileURL = directory.appendingPathComponent(filename)
        // 初始化時同步載入（Actor 隔離尚未啟用）
        self.cache = Self.loadSynchronously(from: fileURL)
    }

    public func save(_ item: T) throws {
        cache[item.id] = item
        try persistToFile()
    }

    public func delete(_ id: String) throws {
        cache[id] = nil
        try persistToFile()
    }

    public func find(by id: String) -> T? {
        cache[id]
    }

    public func loadAll() -> [T] {
        Array(cache.values)
    }

    private func persistToFile() throws {
        let data = try JSONEncoder().encode(Array(cache.values))
        try data.write(to: fileURL, options: .atomic)  // 原子寫入
    }
}
```

### 使用方式（所有呼叫因 Actor 隔離自動變為 async）

```swift
let repository = LocalRepository<Question>()

// 讀取 — 從記憶體快取的 O(1) 查詢
let question = await repository.find(by: "q-001")
let allQuestions = await repository.loadAll()

// 寫入 — 更新快取並原子持久化到檔案
try await repository.save(newQuestion)
try await repository.delete("q-001")
```

### 與 @Observable ViewModel 結合

```swift
@Observable
final class QuestionListViewModel {
    private(set) var questions: [Question] = []
    private let repository: LocalRepository<Question>

    func load() async {
        questions = await repository.loadAll()
    }

    func add(_ question: Question) async throws {
        try await repository.save(question)
        questions = await repository.loadAll()
    }
}
```

### 設計決策

| 決策 | 理由 |
|------|------|
| Actor（非 class + 鎖）| 編譯器強制執行執行緒安全，無手動同步 |
| 記憶體快取 + 檔案持久化 | 讀取快速，寫入可靠 |
| 初始化時同步載入 | 避免 async 初始化的複雜性 |
| 以 ID 為鍵的字典 | O(1) 識別碼查詢 |
| 泛型 `Codable & Identifiable` | 可在任何模型型別重用 |

### 要避免的反模式

- 在新的 Swift 並發程式碼中使用 `DispatchQueue` 或 `NSLock`
- 將內部快取字典暴露給外部呼叫者
- 忘記所有 Actor 方法呼叫都是 `await` — 呼叫者必須在 async 上下文中
- 使用 `nonisolated` 繞過 Actor 隔離（違背其用途）
