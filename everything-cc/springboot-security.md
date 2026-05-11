# Spring Boot 安全最佳實踐

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:springboot-security`

## 描述功能

提供 Java Spring Boot 服務的安全最佳實踐，涵蓋認證/授權、輸入驗證、CSRF、機密管理、安全標頭、速率限制和依賴套件安全。

## 設計理念

- 預設拒絕（Deny by Default）— 只暴露必要的範圍
- 驗證所有輸入 — Bean Validation + 自訂驗證器
- 最小特權原則（Least Privilege）
- 組態安全優先（Secure-by-Configuration First）

## 使用情境

- 新增認證（JWT、OAuth2、Session-based）
- 實作授權（`@PreAuthorize`、角色存取控制）
- 驗證使用者輸入（Bean Validation）
- 設定 CORS、CSRF 或安全標頭
- 管理機密（Vault、環境變數）
- 新增速率限制或暴力破解防護
- 掃描依賴套件中的 CVE

## 使用範例

### JWT 認證 Filter

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {
  @Override
  protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
      FilterChain chain) throws ServletException, IOException {
    String header = request.getHeader(HttpHeaders.AUTHORIZATION);
    if (header != null && header.startsWith("Bearer ")) {
      String token = header.substring(7);
      Authentication auth = jwtService.authenticate(token);
      SecurityContextHolder.getContext().setAuthentication(auth);
    }
    chain.doFilter(request, response);
  }
}
```

### 授權（方法層級安全性）

```java
@EnableMethodSecurity
// ...

@PreAuthorize("hasRole('ADMIN')")
@GetMapping("/users")
public List<UserDto> listUsers() {
    return userService.findAll();
}

@PreAuthorize("@authz.isOwner(#id, authentication)")
@DeleteMapping("/users/{id}")
public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
    userService.delete(id);
    return ResponseEntity.noContent().build();
}
```

### 機密管理

```yaml
# 錯誤：硬編碼在 application.yml
spring:
  datasource:
    password: mySecretPassword123

# 正確：環境變數佔位符
spring:
  datasource:
    password: ${DB_PASSWORD}
```

### CORS 設定

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
  CorsConfiguration config = new CorsConfiguration();
  config.setAllowedOrigins(List.of("https://app.example.com"));  // 不使用 *
  config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
  config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
  config.setAllowCredentials(true);
  config.setMaxAge(3600L);

  UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
  source.registerCorsConfiguration("/api/**", config);
  return source;
}
```

### 密碼編碼

```java
@Bean
public PasswordEncoder passwordEncoder() {
  return new BCryptPasswordEncoder(12);  // 成本因子 12
}

// 在 Service 中
public User register(CreateUserDto dto) {
  String hashedPassword = passwordEncoder.encode(dto.password());
  return userRepository.save(new User(dto.email(), hashedPassword));
}
```

### 發布前安全清單

- [ ] Token 已驗證並正確過期
- [ ] 每個敏感路徑都有授權守衛
- [ ] 所有輸入已驗證和清理
- [ ] 無字串串接的 SQL
- [ ] CSRF 狀態正確（對應用類型）
- [ ] 機密已外部化，無任何提交
- [ ] 安全標頭已設定
- [ ] API 上有速率限制
- [ ] 依賴套件已掃描並更新
- [ ] 日誌中無敏感資料
