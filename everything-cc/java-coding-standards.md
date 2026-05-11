# Java Coding Standards（Java 程式碼規範）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:java-coding-standards`

## 描述功能

針對 Spring Boot 服務的 Java（17+）程式碼撰寫標準，涵蓋命名規範、不可變性設計、`Optional` 使用、Stream 最佳實踐、例外處理、泛型型別安全及專案目錄結構。

## 設計理念

- **清晰優先於巧妙**：寫出可讀性高、易於維護的程式碼，而非炫技的複雜寫法。
- **預設不可變（Immutable by Default）**：盡量減少共享可變狀態，優先使用 Record 和 final 欄位。
- **快速失敗（Fail Fast）**：在邊界處使用有意義的例外，而非讓錯誤默默傳播。
- **一致性**：命名和套件結構要整個專案保持一致。

## 使用情境

- 撰寫或審查 Spring Boot 專案的 Java 程式碼
- 執行命名、不可變性或例外處理規範
- 使用 Java 17+ 的 Record、Sealed Class 或 Pattern Matching
- 審查 Optional、Stream 或泛型的使用方式
- 規劃套件結構與專案目錄

## 使用範例

### 命名規範

```java
// 類別/Record：PascalCase
public class MarketService {}
public record Money(BigDecimal amount, Currency currency) {}

// 方法/欄位：camelCase
private final MarketRepository marketRepository;
public Market findBySlug(String slug) {}

// 常數：UPPER_SNAKE_CASE
private static final int MAX_PAGE_SIZE = 100;
```

### 不可變性設計

```java
// 優先使用 Record（Java 16+）
public record MarketDto(Long id, String name, MarketStatus status) {}

// 普通類別：只有 getter，沒有 setter
public class Market {
    private final Long id;
    private final String name;
    // 只提供 getters
}
```

### Optional 正確用法

```java
// 好的：map/flatMap 取代 get()
Optional<Market> market = marketRepository.findBySlug(slug);
return market
    .map(MarketResponse::from)
    .orElseThrow(() -> new EntityNotFoundException("Market not found"));

// 避免：直接 .get() 可能拋出 NoSuchElementException
```

### Stream 最佳實踐

```java
// 好的：短小的管線轉換
List<String> names = markets.stream()
    .map(Market::name)
    .filter(Objects::nonNull)
    .toList();

// 避免：複雜的巢狀 Stream，改用迴圈更清楚
```

### 例外處理

```java
// 定義領域專屬例外
throw new MarketNotFoundException(slug);

// 不要廣泛 catch，除非要重新拋出或集中記錄
// 避免：catch (Exception ex) { /* 吞掉 */ }
```

### 推薦專案結構（Maven/Gradle）

```
src/main/java/com/example/app/
  config/          # Spring 設定類別
  controller/      # REST 控制器
  service/         # 業務邏輯
  repository/      # 資料存取
  domain/          # 領域模型
  dto/             # 資料傳輸物件
  util/            # 共用工具

src/main/resources/
  application.yml

src/test/java/...  # 鏡像 main 結構
```

### 程式碼壞味道（避免）

- 長參數列表 → 改用 DTO/Builder
- 深層巢狀 → 提早回傳（Early Return）
- 魔術數字 → 命名常數
- 靜態可變狀態 → 優先使用依賴注入
- 空的 catch 區塊 → 記錄並處理或重新拋出

### 日誌記錄

```java
private static final Logger log = LoggerFactory.getLogger(MarketService.class);
log.info("fetch_market slug={}", slug);
log.error("failed_fetch_market slug={}", slug, ex);
```

### 測試規範

- JUnit 5 + AssertJ 進行流暢的斷言
- Mockito 進行 Mock；避免部分 Mock（Partial Mock）
- 確定性測試，不允許隱藏的 `sleep`
