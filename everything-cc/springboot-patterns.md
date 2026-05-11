# Spring Boot 開發模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:springboot-patterns`

## 描述功能

提供 Spring Boot 架構與 API 模式，用於建構可擴展的生產級服務。涵蓋 REST API 結構、Repository 模式、Service 層、DTO 驗證、例外處理、快取、非同步處理、日誌記錄、Middleware、分頁和速率限制。

## 設計理念

- Controller 薄、Service 專注、Repository 簡單、錯誤集中處理
- 優先使用建構子注入，避免欄位注入
- 使用 `@Transactional(readOnly = true)` 用於查詢操作
- Spring Boot 3+ 啟用 `spring.mvc.problemdetails.enabled=true` 以支援 RFC 7807 錯誤

## 使用情境

- 使用 Spring MVC 或 WebFlux 建構 REST API
- 構建 Controller → Service → Repository 層次結構
- 設定 Spring Data JPA、快取或非同步處理
- 新增驗證、例外處理或分頁
- 針對開發/測試/生產環境設定 Profile
- 實作事件驅動模式（Spring Events 或 Kafka）

## 使用範例

### REST API 結構

```java
@RestController
@RequestMapping("/api/markets")
@Validated
class MarketController {
  private final MarketService marketService;

  MarketController(MarketService marketService) {
    this.marketService = marketService;
  }

  @GetMapping
  ResponseEntity<Page<MarketResponse>> list(
      @RequestParam(defaultValue = "0") int page,
      @RequestParam(defaultValue = "20") int size) {
    Page<Market> markets = marketService.list(PageRequest.of(page, size));
    return ResponseEntity.ok(markets.map(MarketResponse::from));
  }

  @PostMapping
  ResponseEntity<MarketResponse> create(@Valid @RequestBody CreateMarketRequest request) {
    Market market = marketService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(MarketResponse.from(market));
  }
}
```

### Service 層（含交易）

```java
@Service
public class MarketService {
  private final MarketRepository repo;

  @Transactional
  public Market create(CreateMarketRequest request) {
    MarketEntity entity = MarketEntity.from(request);
    MarketEntity saved = repo.save(entity);
    return Market.from(saved);
  }
}
```

### DTO 與驗證

```java
public record CreateMarketRequest(
    @NotBlank @Size(max = 200) String name,
    @NotBlank @Size(max = 2000) String description,
    @NotNull @FutureOrPresent Instant endDate,
    @NotEmpty List<@NotBlank String> categories) {}
```

### 全域例外處理

```java
@ControllerAdvice
class GlobalExceptionHandler {
  @ExceptionHandler(MethodArgumentNotValidException.class)
  ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex) {
    String message = ex.getBindingResult().getFieldErrors().stream()
        .map(e -> e.getField() + ": " + e.getDefaultMessage())
        .collect(Collectors.joining(", "));
    return ResponseEntity.badRequest().body(ApiError.validation(message));
  }
}
```

### 快取（需 `@EnableCaching`）

```java
@Cacheable(value = "market", key = "#id")
public Market getById(Long id) {
    return repo.findById(id)
        .map(Market::from)
        .orElseThrow(() -> new EntityNotFoundException("Market not found"));
}

@CacheEvict(value = "market", key = "#id")
public void evict(Long id) {}
```

### 非同步處理（需 `@EnableAsync`）

```java
@Async
public CompletableFuture<Void> sendAsync(Notification notification) {
    // 發送電子郵件/SMS
    return CompletableFuture.completedFuture(null);
}
```

### 生產預設值

- 偏好建構子注入，避免欄位注入
- 啟用 `spring.mvc.problemdetails.enabled=true`（Spring Boot 3+）
- 為工作負載設定 HikariCP 池大小和超時
- 查詢使用 `@Transactional(readOnly = true)`
