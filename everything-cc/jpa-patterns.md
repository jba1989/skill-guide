# JPA Patterns（JPA/Hibernate 設計模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:jpa-patterns`

## 描述功能

提供 Spring Boot 應用中 JPA/Hibernate 的實體設計、關聯關係、查詢優化、交易管理、稽核、索引、分頁及連線池設定的完整設計模式。

## 設計理念

- **實體精簡**：保持實體類別精煉，避免過多業務邏輯混入。
- **N+1 查詢預防**：預設使用懶載入（Lazy Loading），僅在需要時透過 `JOIN FETCH` 或 DTO Projection 批次抓取。
- **交易短暫化**：避免長時間交易，讀取路徑使用 `@Transactional(readOnly = true)` 優化效能。
- **生產環境必用遷移工具**：絕不依賴 Hibernate 的 `auto` DDL，必須使用 Flyway 或 Liquibase。

## 使用情境

- 設計 JPA 實體與資料表映射
- 定義關聯關係（`@OneToMany`、`@ManyToOne`、`@ManyToMany`）
- 優化查詢（預防 N+1、抓取策略、Projection）
- 設定交易管理、稽核功能或軟刪除
- 實作分頁、排序或自訂 Repository 方法
- 調整 HikariCP 連線池或二級快取

## 使用範例

### 實體設計範本

```java
@Entity
@Table(name = "markets", indexes = {
  @Index(name = "idx_markets_slug", columnList = "slug", unique = true)
})
@EntityListeners(AuditingEntityListener.class)
public class MarketEntity {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String name;

    @Enumerated(EnumType.STRING)
    private MarketStatus status = MarketStatus.ACTIVE;

    @CreatedDate private Instant createdAt;
    @LastModifiedDate private Instant updatedAt;
}

// 啟用稽核
@Configuration @EnableJpaAuditing
class JpaConfig {}
```

### 避免 N+1 查詢

```java
// 使用 JOIN FETCH 一次抓取關聯資料
@Query("select m from MarketEntity m left join fetch m.positions where m.id = :id")
Optional<MarketEntity> findWithPositions(@Param("id") Long id);

// 讀取路徑使用 DTO Projection，避免載入不需要的欄位
public interface MarketSummary {
    Long getId();
    String getName();
    MarketStatus getStatus();
}
Page<MarketSummary> findAllBy(Pageable pageable);
```

### 交易管理

```java
@Transactional
public Market updateStatus(Long id, MarketStatus status) {
    MarketEntity entity = repo.findById(id)
        .orElseThrow(() -> new EntityNotFoundException("Market"));
    entity.setStatus(status);
    return Market.from(entity);
}

// 讀取路徑優化
@Transactional(readOnly = true)
public Page<MarketSummary> findActive(Pageable pageable) {
    return repo.findByStatus(MarketStatus.ACTIVE, pageable);
}
```

### 分頁查詢

```java
PageRequest page = PageRequest.of(pageNumber, pageSize,
    Sort.by("createdAt").descending());
Page<MarketEntity> markets = repo.findByStatus(MarketStatus.ACTIVE, page);
```

### HikariCP 連線池設定

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.validation-timeout=5000
```

### 索引與效能建議

- 為常用篩選條件加索引（`status`、`slug`、外鍵）
- 複合索引需與查詢模式匹配（如 `status, created_at`）
- 避免 `select *`，只投影需要的欄位
- 批次寫入使用 `saveAll` 搭配 `hibernate.jdbc.batch_size`

### 測試資料存取層

```java
// 使用 @DataJpaTest + Testcontainers 模擬生產環境
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class MarketRepositoryTest {
    // 設定 logging 驗證 SQL 效率
    // logging.level.org.hibernate.SQL=DEBUG
}
```
