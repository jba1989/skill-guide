# Golang Testing（Go 語言測試模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:golang-testing`

## 描述功能

提供完整的 Go 語言測試模式，包含表格驅動測試（Table-Driven Tests）、子測試（Subtests）、基準測試（Benchmarks）、模糊測試（Fuzzing）及測試覆蓋率管理，遵循 TDD 方法論與 Go 慣用實踐。

## 設計理念

- **TDD 優先**：RED（寫失敗測試）→ GREEN（最少程式碼通過）→ REFACTOR（優化）循環。
- **表格驅動測試**：Go 的標準測試模式，以最少程式碼達到全面覆蓋。
- **測試即文件**：良好的測試展示程式碼的使用方式，描述性的測試名稱說明使用情境。
- **行為導向**：測試行為，而非實作細節；使用介面進行 Mock，而非直接依賴實作。

## 使用情境

- 為新功能撰寫測試（TDD）
- 為現有程式碼補充測試覆蓋率
- 為效能敏感程式碼建立基準測試
- 為輸入驗證實作模糊測試
- 在 Go 專案中遵循 TDD 工作流程

## 使用範例

### 表格驅動測試（標準模式）

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"正數相加", 2, 3, 5},
        {"負數相加", -1, -2, -3},
        {"零值", 0, 0, 0},
        {"正負混合", -1, 1, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)
            if got != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d", tt.a, tt.b, got, tt.expected)
            }
        })
    }
}
```

### HTTP Handler 測試

```go
func TestHealthHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/health", nil)
    w := httptest.NewRecorder()

    HealthHandler(w, req)

    resp := w.Result()
    defer resp.Body.Close()

    if resp.StatusCode != http.StatusOK {
        t.Errorf("got status %d; want %d", resp.StatusCode, http.StatusOK)
    }
}
```

### 介面 Mock 進行單元測試

```go
type MockUserRepository struct {
    GetUserFunc func(id string) (*User, error)
}

func (m *MockUserRepository) GetUser(id string) (*User, error) {
    return m.GetUserFunc(id)
}

func TestUserService(t *testing.T) {
    mock := &MockUserRepository{
        GetUserFunc: func(id string) (*User, error) {
            if id == "123" {
                return &User{ID: "123", Name: "Alice"}, nil
            }
            return nil, ErrNotFound
        },
    }
    service := NewUserService(mock)
    user, err := service.GetUserProfile("123")
    if err != nil {
        t.Fatalf("unexpected error: %v", err)
    }
    if user.Name != "Alice" {
        t.Errorf("got name %q; want %q", user.Name, "Alice")
    }
}
```

### 基準測試

```go
func BenchmarkProcess(b *testing.B) {
    data := generateTestData(1000)
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        Process(data)
    }
}
// 執行：go test -bench=BenchmarkProcess -benchmem
```

### 模糊測試（Go 1.18+）

```go
func FuzzParseJSON(f *testing.F) {
    f.Add(`{"name": "test"}`)
    f.Add(`[]`)
    f.Fuzz(func(t *testing.T, input string) {
        var result map[string]interface{}
        if err := json.Unmarshal([]byte(input), &result); err != nil {
            return // 無效 JSON 是預期行為
        }
        if _, err := json.Marshal(result); err != nil {
            t.Errorf("Marshal failed after successful Unmarshal: %v", err)
        }
    })
}
// 執行：go test -fuzz=FuzzParseJSON -fuzztime=30s
```

### 常用測試指令

```bash
go test ./...                                    # 執行所有測試
go test -race ./...                              # 競態偵測
go test -coverprofile=coverage.out ./...         # 產生覆蓋率報告
go tool cover -html=coverage.out                 # 在瀏覽器查看覆蓋率
go test -run "TestUser/Create" ./...             # 執行特定子測試
```
