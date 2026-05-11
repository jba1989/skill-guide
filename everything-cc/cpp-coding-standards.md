# C++ Coding Standards

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:cpp-coding-standards`

## 描述功能

基於 [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) 的現代 C++ 編碼標準（C++17/20/23），涵蓋型別安全、資源安全、不可變性、RAII、函式設計、類別設計、並發程式設計及樣板程式設計等各方面。

## 設計理念

六大核心原則：
1. **RAII everywhere** — 資源生命週期與物件生命週期綁定
2. **預設不可變** — 從 `const`/`constexpr` 開始，可變才是例外
3. **型別安全** — 利用型別系統在編譯期防止錯誤
4. **表達意圖** — 名稱、型別與概念應傳達目的
5. **最小化複雜度** — 簡單的程式碼才是正確的程式碼
6. **值語意優於指標語意** — 偏好回傳值與範疇物件

## 使用情境

- 撰寫新的 C++ 程式碼（類別、函式、樣板）
- 審查或重構現有 C++ 程式碼
- 在 C++ 專案中進行架構決策
- 在 C++ 程式碼庫中強制執行一致的風格
- 選擇語言功能（例如 `enum` vs `enum class`、原始指標 vs 智慧指標）

## 使用範例

### RAII 資源管理

```cpp
// 使用智慧指標，不使用裸 new/delete
auto widget = std::make_unique<Widget>("config");   // unique 所有權
auto cache  = std::make_shared<Cache>(1024);         // 共享所有權

// 原始指標 = 非擁有觀察者
void render(const Widget* w) {  // 不擁有 w
    if (w) w->draw();
}
```

### 不可變性預設

```cpp
// Con.1-5: 預設不可變
class Sensor {
public:
    explicit Sensor(std::string id) : id_(std::move(id)) {}
    const std::string& id() const { return id_; }  // Con.2: 預設 const 成員函式
    double last_reading() const { return reading_; }
    void record(double value) { reading_ = value; }  // 只有需要修改時才非 const

private:
    const std::string id_;   // Con.4: 建構後不再改變
    double reading_{0.0};
};
```

### Rule of Zero / Rule of Five

```cpp
// C.20: 讓編譯器生成特殊成員（Zero Rule）
struct Employee {
    std::string name;
    std::string department;
    int id;
    // 不需要解構子、拷貝/移動建構子或指派運算子
};
```

### enum class 取代 plain enum

```cpp
// Enum.3: 使用範圍列舉
enum class Color { red, green, blue };
enum class LogLevel { debug, info, warning, error };

// BAD: 名稱洩漏，可能與巨集衝突
enum { RED, GREEN, BLUE };  // 違反 Enum.3 + Enum.5 + Enum.6
```

### 完成 C++ 工作前的檢查清單

- [ ] 沒有裸 `new`/`delete`，使用智慧指標或 RAII（R.11）
- [ ] 物件在宣告時初始化（ES.20）
- [ ] 變數預設為 `const`/`constexpr`（Con.1, ES.25）
- [ ] 使用 `enum class` 而非 plain `enum`（Enum.3）
- [ ] 使用 `nullptr` 而非 `0`/`NULL`（ES.47）
- [ ] 沒有窄化轉換（ES.46）
- [ ] 沒有 C 風格轉型（ES.48）
- [ ] 單一參數建構子標記為 `explicit`（C.46）
- [ ] 應用 Rule of Zero 或 Rule of Five（C.20, C.21）
- [ ] 鎖使用 RAII（`scoped_lock`/`lock_guard`）（CP.20）
