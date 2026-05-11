# Golang Patterns（Go 語言開發模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:golang-patterns`

## 描述功能

提供慣用的 Go 語言設計模式與最佳實踐，協助開發者撰寫穩健、高效且易於維護的 Go 應用程式。涵蓋錯誤處理、並行模式、介面設計、套件組織、記憶體效能及工具整合。

## 設計理念

- **簡單明瞭優先（Simplicity and Clarity）**：Go 代碼應該「boring in the best way」——可預測、一致且易於理解。
- **零值可用（Make the Zero Value Useful）**：型別的零值應該可以直接使用，無需額外初始化。
- **接受介面，回傳結構體**：函式接受介面參數，回傳具體型別，降低耦合。
- **錯誤是值（Errors Are Values）**：以第一等公民方式處理錯誤，永遠不要忽略錯誤。

## 使用情境

- 撰寫新的 Go 程式碼
- 審查既有 Go 程式碼
- 重構 Go 應用程式
- 設計 Go 套件與模組架構

## 使用範例

### 錯誤處理：包裝錯誤上下文

```go
func LoadConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("load config %s: %w", path, err)
    }

    var cfg Config
    if err := json.Unmarshal(data, &cfg); err != nil {
        return nil, fmt.Errorf("parse config %s: %w", path, err)
    }
    return &cfg, nil
}
```

### 並行模式：Worker Pool

```go
func WorkerPool(jobs <-chan Job, results chan<- Result, numWorkers int) {
    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for job := range jobs {
                results <- process(job)
            }
        }()
    }
    wg.Wait()
    close(results)
}
```

### 優雅關機（Graceful Shutdown）

```go
func GracefulShutdown(server *http.Server) {
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    if err := server.Shutdown(ctx); err != nil {
        log.Fatalf("Server forced to shutdown: %v", err)
    }
}
```

### Functional Options 模式

```go
type Option func(*Server)

func WithTimeout(d time.Duration) Option {
    return func(s *Server) { s.timeout = d }
}

func NewServer(addr string, opts ...Option) *Server {
    s := &Server{addr: addr, timeout: 30 * time.Second}
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// 使用
server := NewServer(":8080",
    WithTimeout(60*time.Second),
)
```

### 效能：預先分配切片

```go
// 不良：多次擴充切片
var results []Result
for _, item := range items {
    results = append(results, process(item))
}

// 良好：單次分配
results := make([]Result, 0, len(items))
for _, item := range items {
    results = append(results, process(item))
}
```

### 推薦工具指令

```bash
go test -race ./...        # 競態條件偵測
go test -cover ./...       # 覆蓋率報告
staticcheck ./...          # 靜態分析
golangci-lint run          # 多合一 linter
gofmt -w .                 # 格式化
```
