# Rust 開發模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:rust-patterns`

## 描述功能

提供慣用 Rust 模式與最佳實踐，用於建構安全、高效且可維護的應用程式。涵蓋所有權與借用、`Result`/`?` 錯誤傳播、列舉與窮舉模式匹配、Trait 與泛型、安全並發，以及最小化 `pub` 介面。

## 設計理念

- 透過所有權系統在編譯時防止資料競爭和記憶體錯誤
- 使用 `Result` 和 `?` 傳播錯誤，生產程式碼中永不使用 `unwrap()`
- 使用列舉讓非法狀態無法表示（Make Illegal States Unrepresentable）
- 使用 Newtype 模式防止參數交換錯誤
- 最小化 `pub` 介面，使用 `pub(crate)` 進行內部共享

## 使用情境

- 撰寫新 Rust 程式碼
- 審查 Rust 程式碼
- 重構現有 Rust 程式碼
- 設計 Crate 結構和模組佈局

## 使用範例

### 所有權與借用

```rust
// 好：傳遞引用（不需要所有權時）
fn process(data: &[u8]) -> usize {
    data.len()
}

// 好：只在需要儲存或消耗時取得所有權
fn store(data: Vec<u8>) -> Record {
    Record { payload: data }
}
```

### 錯誤處理

```rust
// 程式庫：結構化型別錯誤
use thiserror::Error;

#[derive(Debug, Error)]
pub enum StorageError {
    #[error("record not found: {id}")]
    NotFound { id: String },
    #[error("connection failed")]
    Connection(#[from] std::io::Error),
}

// 應用程式：靈活的錯誤處理
use anyhow::{Context, Result};

fn load_config(path: &str) -> Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config from {path}"))?;
    let config: Config = toml::from_str(&content)
        .with_context(|| format!("failed to parse config from {path}"))?;
    Ok(config)
}
```

### 列舉模式匹配

```rust
// 好：非法狀態無法表示
enum ConnectionState {
    Disconnected,
    Connecting { attempt: u32 },
    Connected { session_id: String },
    Failed { reason: String, retries: u32 },
}

// 窮舉匹配（不使用通配符）
match command {
    Command::Start => start_service(),
    Command::Stop => stop_service(),
    Command::Restart => restart_service(),
    // 新增變體時強制處理
}
```

### Newtype 模式

```rust
// 防止參數交換
struct UserId(u64);
struct OrderId(u64);

fn get_order(user: UserId, order: OrderId) -> Result<Order> {
    // 不可能意外交換參數
    todo!()
}
```

### 並發

```rust
use std::sync::{Arc, Mutex};

let counter = Arc::new(Mutex::new(0));
let handles: Vec<_> = (0..10).map(|_| {
    let counter = Arc::clone(&counter);
    std::thread::spawn(move || {
        let mut num = counter.lock().expect("mutex poisoned");
        *num += 1;
    })
}).collect();
```

### Rust 慣用語速查

| 慣用語 | 說明 |
|-------|------|
| 借用，不複製 | 傳 `&T` 而非複製（除非需要所有權）|
| 讓非法狀態無法表示 | 用列舉模型化有效狀態 |
| `?` 優於 `unwrap()` | 傳播錯誤，勿在程式庫/生產碼中 panic |
| Parse，不 Validate | 在邊界將非結構化資料轉換為型別化結構 |
| Newtype 保障型別安全 | 包裝原始型別防止參數交換 |
| 優先使用迭代器 | 宣告式鏈結通常更清晰且更快 |
| 最小化 `pub` 介面 | 使用 `pub(crate)` 進行內部 API |
