# Spring Boot TDD 工作流程

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:springboot-tdd`

## 描述功能

提供 Spring Boot 服務的測試驅動開發（TDD）指南，使用 JUnit 5、Mockito、MockMvc、Testcontainers 和 JaCoCo，確保 80%+ 覆蓋率（單元 + 整合測試）。

## 設計理念

- 先寫測試（應失敗） → 實作最小程式碼（通過）→ 有測試通過時重構 → JaCoCo 強制覆蓋率
- 使用 Arrange-Act-Assert 模式
- 避免部分 Mock；偏好明確的 Stub
- 使用 `@ParameterizedTest` 處理變體
- 偏好 AssertJ（`assertThat`）而非 JUnit 斷言

## 使用情境

- 新功能或端點
- Bug 修復或重構
- 新增資料存取邏輯或安全規則

## 使用範例

### 單元測試（JUnit 5 + Mockito）

```java
@ExtendWith(MockitoExtension.class)
class MarketServiceTest {
  @Mock MarketRepository repo;
  @InjectMocks MarketService service;

  @Test
  void createsMarket() {
    CreateMarketRequest req = new CreateMarketRequest("name", "desc",
        Instant.now(), List.of("cat"));
    when(repo.save(any())).thenAnswer(inv -> inv.getArgument(0));

    Market result = service.create(req);

    assertThat(result.name()).isEqualTo("name");
    verify(repo).save(any());
  }
}
```

### Web 層測試（MockMvc）

```java
@WebMvcTest(MarketController.class)
class MarketControllerTest {
  @Autowired MockMvc mockMvc;
  @MockBean MarketService marketService;

  @Test
  void returnsMarkets() throws Exception {
    when(marketService.list(any())).thenReturn(Page.empty());

    mockMvc.perform(get("/api/markets"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.content").isArray());
  }
}
```

### 整合測試（SpringBootTest + Testcontainers）

```java
@SpringBootTest
@Testcontainers
class UserRepositoryIntegrationTest {

  @Container
  static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
      .withDatabaseName("testdb");

  @DynamicPropertySource
  static void configureProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
  }

  @Autowired private UserRepository userRepository;

  @Test
  void findByEmail_existingUser_returnsUser() {
    userRepository.save(new User("Alice", "alice@example.com"));
    var found = userRepository.findByEmail("alice@example.com");
    assertThat(found).isPresent();
  }
}
```

### 覆蓋率設定（JaCoCo Maven）

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.14</version>
  <executions>
    <execution>
      <goals><goal>prepare-agent</goal></goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>verify</phase>
      <goals><goal>report</goal></goals>
    </execution>
  </executions>
</plugin>
```

### CI 指令

```bash
# Maven
mvn -T 4 test
mvn verify

# Gradle
./gradlew test jacocoTestReport
```
