# Rust 測試模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:rust-testing`

## 描述功能

提供完整的 Rust 測試模式，包含單元測試、整合測試、非同步測試、屬性基礎測試（Property-Based Testing）、Mocking 和覆蓋率。遵循 TDD 方法論。

## 設計理念

- 先寫測試（TDD：RED → GREEN → REFACTOR）
- 使用 `#[cfg(test)]` 模組進行單元測試
- 測試行為，而非實作細節
- 使用 `?` 讓測試錯誤更清晰
- 目標覆蓋率 80% 以上，關鍵業務邏輯 100%

## 使用情境

- 撰寫新 Rust 函式、方法或 Trait
- 為現有程式碼增加測試覆蓋率
- 為效能關鍵程式碼建立基準測試
- 為輸入驗證實作屬性基礎測試
- 在 Rust 專案中遵循 TDD 工作流程

## 使用範例

### TDD 工作流程

```rust
// RED：先寫失敗測試
pub fn add(a: i32, b: i32) -> i32 { todo!() }

#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn test_add() { assert_eq!(add(2, 3), 5); }
}
// cargo test → 在 'not yet implemented' panic

// GREEN：替換 todo!() 為最小化實作
pub fn add(a: i32, b: i32) -> i32 { a + b }
// cargo test → PASS，然後 REFACTOR
```

### 單元測試

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn creates_user_with_valid_email() {
        let user = User::new("Alice", "alice@example.com").unwrap();
        assert_eq!(user.display_name(), "Alice");
    }

    #[test]
    fn rejects_invalid_email() {
        let result = User::new("Bob", "not-an-email");
        assert!(result.is_err());
        assert!(result.unwrap_err().contains("invalid email"));
    }
}
```

### 非同步測試（Tokio）

```rust
#[tokio::test]
async fn fetches_data_successfully() {
    let client = TestClient::new().await;
    let result = client.get("/data").await;
    assert!(result.is_ok());
}
```

### 參數化測試（rstest）

```rust
use rstest::rstest;

#[rstest]
#[case("hello", 5)]
#[case("", 0)]
#[case("rust", 4)]
fn test_string_length(#[case] input: &str, #[case] expected: usize) {
    assert_eq!(input.len(), expected);
}
```

### 屬性基礎測試（proptest）

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn encode_decode_roundtrip(input in ".*") {
        let encoded = encode(&input);
        let decoded = decode(&encoded).unwrap();
        assert_eq!(input, decoded);
    }
}
```

### Mocking（mockall）

```rust
use mockall::{automock, predicate::eq};

#[automock]
trait UserRepository {
    fn find_by_id(&self, id: u64) -> Option<User>;
}

#[test]
fn service_returns_user_when_found() {
    let mut mock = MockUserRepository::new();
    mock.expect_find_by_id()
        .with(eq(42))
        .times(1)
        .returning(|_| Some(User { id: 42, name: "Alice".into() }));

    let service = UserService::new(Box::new(mock));
    let user = service.get_user(42).unwrap();
    assert_eq!(user.name, "Alice");
}
```

### 覆蓋率

```bash
# 安裝：cargo install cargo-llvm-cov
cargo llvm-cov                    # 摘要
cargo llvm-cov --html             # HTML 報告
cargo llvm-cov --fail-under-lines 80  # 低於門檻則失敗
```

### 測試指令

```bash
cargo test                        # 執行所有測試
cargo test -- --nocapture         # 顯示 println 輸出
cargo test test_name              # 依模式執行測試
cargo test --lib                  # 只執行單元測試
cargo test --test api_test        # 只執行整合測試
cargo test --doc                  # 只執行文件測試
```
