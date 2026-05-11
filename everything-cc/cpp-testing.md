# C++ Testing

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:cpp-testing`

## 描述功能

以 Agent 為中心的現代 C++（C++17/20）測試工作流程，使用 GoogleTest/GoogleMock 搭配 CMake/CTest。涵蓋 TDD 循環、Fixture、Mock、覆蓋率設定、Sanitizers 及不穩定測試處理策略。

## 設計理念

- **TDD 循環**：紅（失敗）→ 綠（通過）→ 重構
- **隔離性**：偏好依賴注入與 fake，避免全域狀態
- **測試佈局**：`tests/unit`、`tests/integration`、`tests/testdata`
- **Mock vs Fake**：Mock 用於互動驗證，fake 用於有狀態行為
- **CTest 自動發現**：使用 `gtest_discover_tests()` 穩定發現測試
- **CI 優先**：先執行子集，再用 `--output-on-failure` 執行全套測試

## 使用情境

- 撰寫新的 C++ 測試或修復現有測試
- 設計 C++ 元件的單元/整合測試覆蓋
- 新增測試覆蓋率、CI 閘道或回歸保護
- 配置 CMake/CTest 工作流程以確保一致執行
- 調查測試失敗或不穩定行為
- 啟用 Sanitizers 進行記憶體/競態診斷

## 使用範例

### 基本單元測試

```cpp
// tests/calculator_test.cpp
#include <gtest/gtest.h>

int Add(int a, int b);

TEST(CalculatorTest, AddsTwoNumbers) {
    EXPECT_EQ(Add(2, 3), 5);
}
```

### Fixture 測試

```cpp
class UserStoreTest : public ::testing::Test {
protected:
    void SetUp() override {
        store = std::make_unique<UserStore>(":memory:");
        store->Seed({{"alice"}, {"bob"}});
    }
    std::unique_ptr<UserStore> store;
};

TEST_F(UserStoreTest, FindsExistingUser) {
    auto user = store->Find("alice");
    ASSERT_TRUE(user.has_value());
    EXPECT_EQ(user->name, "alice");
}
```

### Mock 測試（GMock）

```cpp
class MockNotifier : public Notifier {
public:
    MOCK_METHOD(void, Send, (const std::string &message), (override));
};

TEST(ServiceTest, SendsNotifications) {
    MockNotifier notifier;
    Service service(notifier);
    EXPECT_CALL(notifier, Send("hello")).Times(1);
    service.Publish("hello");
}
```

### CMake 設定

```cmake
cmake_minimum_required(VERSION 3.20)
project(example LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)

include(FetchContent)
FetchContent_Declare(googletest
  URL https://github.com/google/googletest/archive/refs/tags/v1.17.0.zip)
FetchContent_MakeAvailable(googletest)

add_executable(example_tests tests/calculator_test.cpp src/calculator.cpp)
target_link_libraries(example_tests GTest::gtest GTest::gmock GTest::gtest_main)
enable_testing()
include(GoogleTest)
gtest_discover_tests(example_tests)
```

### 執行測試

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build -j
ctest --test-dir build --output-on-failure
```

### 不穩定測試防護原則

- 絕不使用 `sleep` 進行同步；改用 condition variable 或 latch
- 每個測試使用唯一的臨時目錄並清理
- 單元測試中避免真實時間、網路或檔案系統依賴
- 隨機化輸入使用確定性種子
