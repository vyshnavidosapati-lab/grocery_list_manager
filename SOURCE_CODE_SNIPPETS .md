# Grocery List Manager (Gather) – Source Code Snippets

Every snippet below is copied directly from this repository's current source, so it matches the project exactly. Stack: **React 18 + Vite** (frontend), **Spring Boot 3.5 / Java 25** (backend), **MySQL 8** via Spring Data JPA, **JWT + BCrypt** security.

**Contents**

1. Project structure
2. Configuration (pom, application.properties)
3. Entities (database tables)
4. Repositories
5. DTOs and validation
6. Security (JWT, CORS, filter)
7. Authentication service
8. Grocery items: controller and service
9. Budget calculation
10. Error handling
11. Backend unit test
12. Frontend: API client and authentication
13. Frontend: routing and protected routes
14. Frontend: items page (CRUD calls)

---

## 1. Project structure

```text
frontend/src/{components,context,pages,services}
backend/src/main/java/com/smartgrocery/{config,controller,dto,entity,exception,repository,security,service}
backend/src/main/resources/application.properties
database/schema.sql
```

## 2. Configuration

`backend/pom.xml – dependencies` (lines 20–29)
```xml
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-security</artifactId></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
    <dependency><groupId>com.mysql</groupId><artifactId>mysql-connector-j</artifactId><scope>runtime</scope></dependency>
    <dependency><groupId>io.jsonwebtoken</groupId><artifactId>jjwt-api</artifactId><version>${jjwt.version}</version></dependency>
    <dependency><groupId>io.jsonwebtoken</groupId><artifactId>jjwt-impl</artifactId><version>${jjwt.version}</version><scope>runtime</scope></dependency>
    <dependency><groupId>io.jsonwebtoken</groupId><artifactId>jjwt-jackson</artifactId><version>${jjwt.version}</version><scope>runtime</scope></dependency>
    <dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-test</artifactId><scope>test</scope></dependency>
    <dependency><groupId>org.springframework.security</groupId><artifactId>spring-security-test</artifactId><scope>test</scope></dependency>
```

`backend/src/main/resources/application.properties`
```properties
spring.application.name=grocery-manager

server.port=8080

# MySQL Configuration
spring.datasource.url=${MYSQL_URL:jdbc:mysql://localhost:3306/grocery_manager?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC}
spring.datasource.username=${MYSQL_USER:grocery_app}
spring.datasource.password=${MYSQL_PASSWORD:}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.open-in-view=false
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# JWT Configuration
app.jwt.secret=${JWT_SECRET}
app.jwt.expiration-ms=86400000

# CORS Configuration
app.cors.allowed-origin=${FRONTEND_ORIGIN:http://localhost:5173}
```

## 3. Entities (database tables)

Hibernate (`ddl-auto=update`) creates six tables from these entities: `users`, `categories`, `grocery_lists`, `grocery_items`, `budgets`, `reminders`. Every row is tied to a user through `user_id`.

`backend/src/main/java/com/smartgrocery/entity/AppUser.java`
```java
package com.smartgrocery.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "users")
public class AppUser {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 60)
    private String username;
    @Column(nullable = false, unique = true, length = 190)
    private String email;
    @Column(nullable = false)
    private String passwordHash;

    protected AppUser() {}
    public AppUser(String username, String email, String passwordHash) {
        this.username = username;
        this.email = email;
        this.passwordHash = passwordHash;
    }
    public Long getId() { return id; }
    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getPasswordHash() { return passwordHash; }
    public void setPasswordHash(String passwordHash) { this.passwordHash = passwordHash; }
}
```

`backend/src/main/java/com/smartgrocery/entity/Category.java`
```java
package com.smartgrocery.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "categories", uniqueConstraints = @UniqueConstraint(columnNames = {"user_id", "name"}))
public class Category {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 60)
    private String name;
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private AppUser user;

    protected Category() {}
    public Category(String name, AppUser user) { this.name = name; this.user = user; }
    public Long getId() { return id; }
    public String getName() { return name; }
    public AppUser getUser() { return user; }
}
```

`backend/src/main/java/com/smartgrocery/entity/GroceryList.java`
```java
package com.smartgrocery.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "grocery_lists")
public class GroceryList {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 100)
    private String name;
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private AppUser user;

    protected GroceryList() {}
    public GroceryList(String name, AppUser user) { this.name = name; this.user = user; }
    public Long getId() { return id; }
    public String getName() { return name; }
}
```

`backend/src/main/java/com/smartgrocery/entity/GroceryItem.java`
```java
package com.smartgrocery.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDate;

@Entity
@Table(name = "grocery_items")
public class GroceryItem {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 100)
    private String name;
    @Column(nullable = false, length = 60)
    private String category;
    @Column(nullable = false)
    private Integer quantity;
    @Column(nullable = false, length = 20)
    private String unit;
    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal price;
    @Column(nullable = false, length = 20)
    private String priority;
    @Column(nullable = false)
    private boolean purchased;
    private LocalDate purchaseDate;
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private AppUser user;
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    @JoinColumn(name = "list_id", nullable = false)
    private GroceryList groceryList;

    public GroceryItem() {}
    public Long getId() { return id; }
    public String getName() { return name; }
    public String getCategory() { return category; }
    public Integer getQuantity() { return quantity; }
    public String getUnit() { return unit; }
    public BigDecimal getPrice() { return price; }
    public String getPriority() { return priority; }
    public boolean isPurchased() { return purchased; }
    public LocalDate getPurchaseDate() { return purchaseDate; }
    public void update(String name, String category, Integer quantity, String unit, BigDecimal price, String priority, boolean purchased, LocalDate purchaseDate) {
        this.name = name; this.category = category; this.quantity = quantity; this.unit = unit;
        this.price = price; this.priority = priority; this.purchased = purchased; this.purchaseDate = purchased ? (purchaseDate == null ? LocalDate.now() : purchaseDate) : null;
    }
    public void assign(AppUser user, GroceryList list) { this.user = user; this.groceryList = list; }
}
```

`backend/src/main/java/com/smartgrocery/entity/Budget.java`
```java
package com.smartgrocery.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "budgets", uniqueConstraints = @UniqueConstraint(columnNames = {"user_id", "month_key"}))
public class Budget {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(name = "month_key", nullable = false, length = 7)
    private String monthKey;
    @Column(name = "monthly_limit", nullable = false, precision = 10, scale = 2)
    private BigDecimal monthlyLimit;
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private AppUser user;

    protected Budget() {}
    public Budget(String monthKey, BigDecimal monthlyLimit, AppUser user) { this.monthKey = monthKey; this.monthlyLimit = monthlyLimit; this.user = user; }
    public Long getId() { return id; }
    public String getMonthKey() { return monthKey; }
    public BigDecimal getMonthlyLimit() { return monthlyLimit; }
    public void setMonthlyLimit(BigDecimal monthlyLimit) { this.monthlyLimit = monthlyLimit; }
}
```

`backend/src/main/java/com/smartgrocery/entity/Reminder.java`
```java
package com.smartgrocery.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "reminders")
public class Reminder {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, length = 120)
    private String title;
    @Column(name = "due_at", nullable = false)
    private LocalDateTime dueAt;
    @Column(nullable = false)
    private boolean completed;
    @ManyToOne(optional = false, fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private AppUser user;

    protected Reminder() {}
    public Reminder(String title, LocalDateTime dueAt, boolean completed, AppUser user) { this.title = title; this.dueAt = dueAt; this.completed = completed; this.user = user; }
    public Long getId() { return id; }
    public String getTitle() { return title; }
    public LocalDateTime getDueAt() { return dueAt; }
    public boolean isCompleted() { return completed; }
    public void update(String title, LocalDateTime dueAt, boolean completed) { this.title = title; this.dueAt = dueAt; this.completed = completed; }
}
```

## 4. Repositories

Every lookup used by the services is scoped by `userId`, which is what enforces per-user ownership.

`backend/src/main/java/com/smartgrocery/repository/UserRepository.java`
```java
package com.smartgrocery.repository;
import com.smartgrocery.entity.AppUser;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;
public interface UserRepository extends JpaRepository<AppUser, Long> {
    Optional<AppUser> findByEmailIgnoreCase(String email);
    boolean existsByEmailIgnoreCase(String email);
}
```

`backend/src/main/java/com/smartgrocery/repository/GroceryItemRepository.java`
```java
package com.smartgrocery.repository;
import com.smartgrocery.entity.GroceryItem;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
import java.util.Optional;
public interface GroceryItemRepository extends JpaRepository<GroceryItem, Long> {
    List<GroceryItem> findAllByUserIdOrderByIdDesc(Long userId);
    Optional<GroceryItem> findByIdAndUserId(Long id, Long userId);
    List<GroceryItem> findAllByUserIdAndPurchasedTrue(Long userId);
}
```

`backend/src/main/java/com/smartgrocery/repository/BudgetRepository.java`
```java
package com.smartgrocery.repository;
import com.smartgrocery.entity.Budget;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;
public interface BudgetRepository extends JpaRepository<Budget, Long> {
    Optional<Budget> findByUserIdAndMonthKey(Long userId, String monthKey);
}
```

## 5. DTOs and validation

`backend/src/main/java/com/smartgrocery/dto/ApiDtos.java`
```java
package com.smartgrocery.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.List;
import java.util.Map;

public final class ApiDtos {
    private ApiDtos() {}
    public record RegisterRequest(@NotBlank @Size(max = 60) String username, @NotBlank @Email @Size(max = 190) String email, @NotBlank @Size(min = 8, max = 72) String password) {}
    public record LoginRequest(@NotBlank @Email String email, @NotBlank String password) {}
    public record UserResponse(Long id, String username, String email) {}
    public record AuthResponse(String token, UserResponse user) {}
    public record ProfileUpdateRequest(@NotBlank @Size(max = 60) String username, @NotBlank @Email @Size(max = 190) String email) {}
    public record CategoryRequest(@NotBlank @Size(max = 60) String name) {}
    public record PasswordUpdateRequest(@NotBlank String currentPassword, @NotBlank @Size(min = 8, max = 72) String newPassword) {}
    public record ItemRequest(@NotBlank @Size(max = 100) String name, @NotBlank @Size(max = 60) String category, @NotNull @Min(1) @Max(10000) Integer quantity, @NotBlank @Size(max = 20) String unit, @NotNull @DecimalMin("0.00") @Digits(integer = 8, fraction = 2) BigDecimal price, @NotBlank @Pattern(regexp = "(?i)low|medium|high") String priority, boolean purchased, LocalDate purchaseDate) {}
    public record ItemResponse(Long id, String name, String category, Integer quantity, String unit, BigDecimal price, String priority, boolean purchased, LocalDate purchaseDate) {}
    public record CategoryResponse(Long id, String name) {}
    public record BudgetRequest(@NotNull @DecimalMin("0.01") @Digits(integer = 8, fraction = 2) BigDecimal monthlyLimit, @Pattern(regexp = "\\d{4}-\\d{2}") String month) {}
    public record BudgetResponse(String month, BigDecimal monthlyLimit, BigDecimal spent, BigDecimal remaining, double utilizationPercent) {}
    public record ReminderRequest(@NotBlank @Size(max = 120) String title, @NotNull LocalDateTime dueAt, boolean completed) {}
    public record ReminderResponse(Long id, String title, LocalDateTime dueAt, boolean completed) {}
    public record AnalyticsResponse(long totalItems, long purchasedItems, long pendingItems, BigDecimal totalSpent, Map<String, BigDecimal> categorySpending, Map<String, BigDecimal> monthlySpending, BigDecimal monthlyBudget) {}
    public record DashboardResponse(long totalItems, long purchasedItems, long pendingItems, BigDecimal totalSpent, BigDecimal monthlyBudget, BigDecimal remainingBudget, List<ItemResponse> recentItems, List<ReminderResponse> upcomingReminders) {}
}
```

## 6. Security

### 6.1 Stateless security chain, BCrypt and CORS

`backend/src/main/java/com/smartgrocery/config/SecurityConfig.java`
```java
package com.smartgrocery.config;

import com.smartgrocery.security.JwtAuthenticationFilter;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.MediaType;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import jakarta.servlet.http.HttpServletResponse;
import java.util.List;

@Configuration
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http, JwtAuthenticationFilter jwtFilter) throws Exception {
        return http.csrf(csrf -> csrf.disable())
                .cors(cors -> {})
                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
                        .requestMatchers("/api/auth/register", "/api/auth/login").permitAll()
                        .anyRequest().authenticated())
                .exceptionHandling(exceptions -> exceptions.authenticationEntryPoint((request, response, exception) -> {
                    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                    response.setContentType(MediaType.APPLICATION_JSON_VALUE);
                    response.getWriter().write("{\"message\":\"Authentication required\"}");
                }))
                .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
                .build();
    }
    @Bean PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
    @Bean CorsConfigurationSource corsConfigurationSource(@Value("${app.cors.allowed-origin}") String origin) {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of(origin));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
        config.setAllowCredentials(false);
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return source;
    }
}
```

### 6.2 JWT creation and verification

`backend/src/main/java/com/smartgrocery/security/JwtService.java`
```java
package com.smartgrocery.security;

import com.smartgrocery.entity.AppUser;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.security.Keys;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.Date;

@Service
public class JwtService {
    private final SecretKey key;
    private final long expirationMs;
    public JwtService(@Value("${app.jwt.secret}") String secret, @Value("${app.jwt.expiration-ms}") long expirationMs) {
        if (secret.getBytes(StandardCharsets.UTF_8).length < 32) throw new IllegalArgumentException("JWT_SECRET must be at least 32 bytes");
        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
        this.expirationMs = expirationMs;
    }
    public String createToken(AppUser user) {
        long now = System.currentTimeMillis();
        return Jwts.builder().subject(user.getId().toString()).claim("email", user.getEmail())
                .issuedAt(new Date(now)).expiration(new Date(now + expirationMs)).signWith(key).compact();
    }
    public Long userId(String token) {
        return Long.valueOf(Jwts.parser().verifyWith(key).build().parseSignedClaims(token).getPayload().getSubject());
    }
}
```

### 6.3 Request filter (reads the Bearer token)

`backend/src/main/java/com/smartgrocery/security/JwtAuthenticationFilter.java`
```java
package com.smartgrocery.security;

import io.jsonwebtoken.JwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;
import org.springframework.lang.NonNull;
import org.springframework.web.filter.OncePerRequestFilter;
import java.io.IOException;
import java.util.List;

@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private static final Logger log = LoggerFactory.getLogger(JwtAuthenticationFilter.class);
    private final JwtService jwtService;
    public JwtAuthenticationFilter(JwtService jwtService) { this.jwtService = jwtService; }
    @Override
    protected void doFilterInternal(@NonNull HttpServletRequest request, @NonNull HttpServletResponse response,
                                    @NonNull FilterChain chain) throws ServletException, IOException {
        String header = request.getHeader("Authorization");
        if (header != null && header.startsWith("Bearer ")) {
            try {
                Long userId = jwtService.userId(header.substring(7));
                SecurityContextHolder.getContext().setAuthentication(new UsernamePasswordAuthenticationToken(userId, null, List.of()));
            } catch (JwtException | IllegalArgumentException exception) {
                log.debug("Rejected invalid bearer token");
            }
        }
        chain.doFilter(request, response);
    }
}
```

## 7. Authentication service

Registration also creates the eight default categories and the user's private grocery list.

`backend/src/main/java/com/smartgrocery/service/AuthService.java`
```java
package com.smartgrocery.service;

import com.smartgrocery.dto.ApiDtos.*;
import com.smartgrocery.entity.*;
import com.smartgrocery.repository.*;
import com.smartgrocery.security.JwtService;
import org.springframework.http.HttpStatus;
import org.springframework.lang.NonNull;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;
import java.util.List;
import java.util.Locale;

@Service
public class AuthService {
    private static final List<String> DEFAULT_CATEGORIES = List.of("Vegetables", "Fruits", "Dairy Products", "Bakery", "Beverages", "Snacks", "Household Items", "Others");
    private final UserRepository users;
    private final CategoryRepository categories;
    private final GroceryListRepository lists;
    private final PasswordEncoder encoder;
    private final JwtService jwt;
    public AuthService(UserRepository users, CategoryRepository categories, GroceryListRepository lists, PasswordEncoder encoder, JwtService jwt) {
        this.users = users; this.categories = categories; this.lists = lists; this.encoder = encoder; this.jwt = jwt;
    }
    @Transactional
    public AuthResponse register(RegisterRequest request) {
        String email = request.email().trim().toLowerCase(Locale.ROOT);
        if (users.existsByEmailIgnoreCase(email)) throw new ResponseStatusException(HttpStatus.CONFLICT, "An account with this email already exists");
        AppUser user = users.save(new AppUser(request.username().trim(), email, encoder.encode(request.password())));
        DEFAULT_CATEGORIES.forEach(name -> categories.save(new Category(name, user)));
        lists.save(new GroceryList("My grocery list", user));
        return response(user);
    }
    public AuthResponse login(LoginRequest request) {
        AppUser user = users.findByEmailIgnoreCase(request.email().trim()).orElseThrow(() -> new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid email or password"));
        if (!encoder.matches(request.password(), user.getPasswordHash())) throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid email or password");
        return response(user);
    }
    public UserResponse currentUser(@NonNull Long userId) { return toUser(findUser(userId)); }
    public AppUser findUser(@NonNull Long id) { return users.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "User not found")); }
    private AuthResponse response(AppUser user) { return new AuthResponse(jwt.createToken(user), toUser(user)); }
    public static UserResponse toUser(AppUser user) { return new UserResponse(user.getId(), user.getUsername(), user.getEmail()); }
}
```

`backend/src/main/java/com/smartgrocery/controller/AuthController.java`
```java
package com.smartgrocery.controller;

import com.smartgrocery.dto.ApiDtos.*;
import com.smartgrocery.service.AuthService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {
    private final AuthService auth;
    public AuthController(AuthService auth) { this.auth = auth; }
    @PostMapping("/register") @ResponseStatus(HttpStatus.CREATED)
    public AuthResponse register(@Valid @RequestBody RegisterRequest request) { return auth.register(request); }
    @PostMapping("/login")
    public AuthResponse login(@Valid @RequestBody LoginRequest request) { return auth.login(request); }
}
```

## 8. Grocery items

`backend/src/main/java/com/smartgrocery/controller/GroceryItemController.java`
```java
package com.smartgrocery.controller;

import com.smartgrocery.dto.ApiDtos.*;
import com.smartgrocery.service.GroceryService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.lang.NonNull;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("/api/items")
public class GroceryItemController {
    private final GroceryService groceries;
    public GroceryItemController(GroceryService groceries) { this.groceries = groceries; }
    @GetMapping public List<ItemResponse> list(@AuthenticationPrincipal Long userId, @RequestParam(required = false) String search,
                                                @RequestParam(required = false) String category, @RequestParam(required = false) String sort) {
        return groceries.list(userId, search, category, sort);
    }
    @PostMapping @ResponseStatus(HttpStatus.CREATED)
    public ItemResponse create(@AuthenticationPrincipal @NonNull Long userId, @Valid @RequestBody ItemRequest request) { return groceries.create(userId, request); }
    @PutMapping("/{id}")
    public ItemResponse update(@AuthenticationPrincipal Long userId, @PathVariable Long id, @Valid @RequestBody ItemRequest request) { return groceries.update(userId, id, request); }
    @PatchMapping("/{id}/status")
    public ItemResponse status(@AuthenticationPrincipal Long userId, @PathVariable Long id, @RequestParam boolean purchased) { return groceries.setPurchased(userId, id, purchased); }
    @DeleteMapping("/{id}") @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@AuthenticationPrincipal Long userId, @PathVariable Long id) { groceries.delete(userId, id); }
}
```

`backend/src/main/java/com/smartgrocery/service/GroceryService.java`
```java
package com.smartgrocery.service;

import com.smartgrocery.dto.ApiDtos.*;
import com.smartgrocery.entity.*;
import com.smartgrocery.repository.*;
import org.springframework.http.HttpStatus;
import org.springframework.lang.NonNull;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.server.ResponseStatusException;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;
import java.util.Objects;

@Service
public class GroceryService {
    private final GroceryItemRepository items;
    private final GroceryListRepository lists;
    private final CategoryRepository categories;
    private final AuthService auth;
    public GroceryService(GroceryItemRepository items, GroceryListRepository lists, CategoryRepository categories, AuthService auth) {
        this.items = items; this.lists = lists; this.categories = categories; this.auth = auth;
    }
    public List<ItemResponse> list(Long userId, String search, String category, String sort) {
        var stream = items.findAllByUserIdOrderByIdDesc(userId).stream();
        if (search != null && !search.isBlank()) {
            String term = search.trim().toLowerCase(Locale.ROOT);
            stream = stream.filter(item -> item.getName().toLowerCase(Locale.ROOT).contains(term));
        }
        if (category != null && !category.isBlank()) stream = stream.filter(item -> item.getCategory().equalsIgnoreCase(category));
        if ("price".equalsIgnoreCase(sort)) stream = stream.sorted(Comparator.comparing((@NonNull GroceryItem item) -> item.getPrice()));
        else if ("name".equalsIgnoreCase(sort)) stream = stream.sorted(Comparator.comparing((@NonNull GroceryItem item) -> item.getName(), String.CASE_INSENSITIVE_ORDER));
        return stream.map(GroceryService::toResponse).toList();
    }
    @Transactional
    public ItemResponse create(@NonNull Long userId, ItemRequest request) {
        AppUser user = auth.findUser(userId);
        GroceryList list = lists.findFirstByUserIdOrderByIdAsc(userId).orElseGet(() -> lists.save(new GroceryList("My grocery list", user)));
        GroceryItem item = new GroceryItem();
        item.assign(user, list);
        item.update(request.name().trim(), validCategory(userId, request.category()), request.quantity(), request.unit().trim(),
                request.price(), request.priority().toLowerCase(Locale.ROOT), request.purchased(), request.purchaseDate());
        return toResponse(items.save(item));
    }
    @Transactional
    public ItemResponse update(Long userId, Long itemId, ItemRequest request) {
        GroceryItem item = ownedItem(userId, itemId);
        item.update(request.name().trim(), validCategory(userId, request.category()), request.quantity(), request.unit().trim(),
                request.price(), request.priority().toLowerCase(Locale.ROOT), request.purchased(), request.purchaseDate());
        return toResponse(item);
    }
    @Transactional
    public ItemResponse setPurchased(Long userId, Long itemId, boolean purchased) {
        GroceryItem item = ownedItem(userId, itemId);
        item.update(item.getName(), item.getCategory(), item.getQuantity(), item.getUnit(), item.getPrice(), item.getPriority(), purchased, null);
        return toResponse(item);
    }
    @Transactional
    public void delete(Long userId, Long itemId) { items.delete(ownedItem(userId, itemId)); }
    public List<ItemResponse> all(Long userId) { return items.findAllByUserIdOrderByIdDesc(userId).stream().map(GroceryService::toResponse).toList(); }
    public GroceryList listDetails(Long userId) {
        return lists.findFirstByUserIdOrderByIdAsc(userId).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Grocery list not found"));
    }
    public static ItemResponse toResponse(GroceryItem item) {
        return new ItemResponse(item.getId(), item.getName(), item.getCategory(), item.getQuantity(), item.getUnit(),
                item.getPrice(), item.getPriority(), item.isPurchased(), item.getPurchaseDate());
    }
    private String validCategory(Long userId, String category) {
        String clean = category.trim();
        boolean found = categories.findAllByUserIdOrderByName(userId).stream().anyMatch(c -> c.getName().equalsIgnoreCase(clean));
        if (!found) throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Choose one of your saved categories");
        return clean;
    }
    private @NonNull GroceryItem ownedItem(Long userId, Long itemId) {
        return Objects.requireNonNull(items.findByIdAndUserId(itemId, userId)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "Grocery item not found")));
    }
}
```

## 9. Budget calculation

Spending for a month = sum of `price × quantity` for purchased items whose `purchaseDate` falls in that month.

`backend/src/main/java/com/smartgrocery/service/BudgetService.java`
```java
package com.smartgrocery.service;

import com.smartgrocery.dto.ApiDtos.*;
import com.smartgrocery.entity.Budget;
import com.smartgrocery.repository.BudgetRepository;
import com.smartgrocery.repository.GroceryItemRepository;
import org.springframework.lang.NonNull;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.YearMonth;

@Service
public class BudgetService {
    private final BudgetRepository budgets;
    private final GroceryItemRepository items;
    private final AuthService auth;
    public BudgetService(BudgetRepository budgets, GroceryItemRepository items, AuthService auth) { this.budgets = budgets; this.items = items; this.auth = auth; }
    public BudgetResponse get(Long userId, String month) { return response(userId, month == null || month.isBlank() ? YearMonth.now().toString() : month); }
    @Transactional
    public BudgetResponse save(@NonNull Long userId, BudgetRequest request) {
        String month = request.month() == null || request.month().isBlank() ? YearMonth.now().toString() : request.month();
        YearMonth.parse(month);
        Budget budget = budgets.findByUserIdAndMonthKey(userId, month).orElseGet(() -> new Budget(month, request.monthlyLimit(), auth.findUser(userId)));
        budget.setMonthlyLimit(request.monthlyLimit());
        return response(userId, budgets.save(budget).getMonthKey());
    }
    private BudgetResponse response(Long userId, String month) {
        YearMonth period = YearMonth.parse(month);
        BigDecimal spent = items.findAllByUserIdOrderByIdDesc(userId).stream()
                .filter(item -> item.isPurchased() && item.getPurchaseDate() != null && YearMonth.from(item.getPurchaseDate()).equals(period))
                .map(item -> item.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())))
                .reduce(BigDecimal.ZERO, (left, right) -> left.add(right)).setScale(2, RoundingMode.HALF_UP);
        BigDecimal limit = budgets.findByUserIdAndMonthKey(userId, month).map(budget -> budget.getMonthlyLimit()).orElse(BigDecimal.ZERO.setScale(2));
        BigDecimal remaining = limit.subtract(spent).setScale(2, RoundingMode.HALF_UP);
        double utilization = limit.signum() == 0 ? 0 : spent.multiply(BigDecimal.valueOf(100)).divide(limit, 1, RoundingMode.HALF_UP).doubleValue();
        return new BudgetResponse(month, limit, spent, remaining, utilization);
    }
}
```

## 10. Error handling

`backend/src/main/java/com/smartgrocery/exception/ApiExceptionHandler.java`
```java
package com.smartgrocery.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.server.ResponseStatusException;
import java.util.Map;
import java.time.format.DateTimeParseException;

@RestControllerAdvice
public class ApiExceptionHandler {
    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);
    @ExceptionHandler(ResponseStatusException.class)
    ResponseEntity<Map<String, String>> handleStatus(ResponseStatusException exception) {
        return ResponseEntity.status(exception.getStatusCode()).body(Map.of("message", exception.getReason() == null ? "Request failed" : exception.getReason()));
    }
    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException exception) {
        String message = exception.getBindingResult().getFieldErrors().stream().findFirst().map(error -> error.getField() + ": " + error.getDefaultMessage()).orElse("Invalid request");
        return ResponseEntity.badRequest().body(Map.of("message", message));
    }
    @ExceptionHandler({HttpMessageNotReadableException.class, DateTimeParseException.class})
    ResponseEntity<Map<String, String>> handleMalformedRequest(Exception exception) {
        return ResponseEntity.badRequest().body(Map.of("message", "The request body or date value is invalid"));
    }
    @ExceptionHandler(Exception.class)
    ResponseEntity<Map<String, String>> handleUnexpected(Exception exception) {
        log.error("Unhandled API error", exception);
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(Map.of("message", "An unexpected server error occurred"));
    }
}
```

## 11. Backend unit test

`backend/src/test/java/com/smartgrocery/service/GroceryServiceTest.java`
```java
package com.smartgrocery.service;

import com.smartgrocery.repository.CategoryRepository;
import com.smartgrocery.repository.GroceryItemRepository;
import com.smartgrocery.repository.GroceryListRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.web.server.ResponseStatusException;
import java.util.Optional;
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

class GroceryServiceTest {
    private GroceryItemRepository items;
    private GroceryService service;

    @BeforeEach
    void setUp() {
        items = mock(GroceryItemRepository.class);
        service = new GroceryService(items, mock(GroceryListRepository.class), mock(CategoryRepository.class), mock(AuthService.class));
    }

    @Test
    void cannotDeleteAnItemOutsideTheAuthenticatedUsersScope() {
        when(items.findByIdAndUserId(42L, 7L)).thenReturn(Optional.empty());

        ResponseStatusException exception = assertThrows(ResponseStatusException.class, () -> service.delete(7L, 42L));

        assertEquals(404, exception.getStatusCode().value());
        verify(items).findByIdAndUserId(42L, 7L);
        verifyNoMoreInteractions(items);
    }
}
```

Run with `mvn -f backend/pom.xml test`.

## 12. Frontend: API client and authentication

`frontend/src/services/api.js`
```js
import axios from 'axios'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8080/api',
  headers: { 'Content-Type': 'application/json' },
})

api.interceptors.request.use((config) => {
  const token = localStorage.getItem('gather_token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

export function getErrorMessage(error) {
  return error.response?.data?.message || error.response?.data?.error || error.message || 'Something went wrong. Please try again.'
}

export default api
```

`frontend/src/context/AuthContext.jsx`
```jsx
import { createContext, useContext, useEffect, useMemo, useState } from 'react'
import api from '../services/api'

const AuthContext = createContext(null)

export function AuthProvider({ children }) {
  const [token, setToken] = useState(() => localStorage.getItem('gather_token'))
  const [user, setUser] = useState(() => {
    try { return JSON.parse(localStorage.getItem('gather_user') || 'null') } catch { return null }
  })
  const [ready, setReady] = useState(!token)

  useEffect(() => {
    if (!token) { setReady(true); return }
    api.get('/users/me')
      .then(({ data }) => { setUser(data); localStorage.setItem('gather_user', JSON.stringify(data)) })
      .catch(() => { localStorage.removeItem('gather_token'); localStorage.removeItem('gather_user'); setToken(null); setUser(null) })
      .finally(() => setReady(true))
  }, [])

  async function authenticate(path, credentials) {
    const { data } = await api.post(path, credentials)
    localStorage.setItem('gather_token', data.token)
    localStorage.setItem('gather_user', JSON.stringify(data.user))
    setToken(data.token)
    setUser(data.user)
    setReady(true)
    return data.user
  }
  const value = useMemo(() => ({
    user, ready, isAuthenticated: Boolean(token),
    login: (credentials) => authenticate('/auth/login', credentials),
    register: (credentials) => authenticate('/auth/register', credentials),
    updateUser: (nextUser) => { setUser(nextUser); localStorage.setItem('gather_user', JSON.stringify(nextUser)) },
    logout: () => { localStorage.removeItem('gather_token'); localStorage.removeItem('gather_user'); setToken(null); setUser(null) },
  }), [user, ready, token])
  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>
}

export const useAuth = () => useContext(AuthContext)
```

## 13. Frontend: routing and protected routes

`frontend/src/App.jsx`
```jsx
import { Navigate, Route, Routes } from 'react-router-dom'
import AppLayout from './components/AppLayout'
import ProtectedRoute from './components/ProtectedRoute'
import Login from './pages/Login'
import Register from './pages/Register'
import Dashboard from './pages/Dashboard'
import Items from './pages/Items'
import Categories from './pages/Categories'
import Budget from './pages/Budget'
import Reminders from './pages/Reminders'
import Analytics from './pages/Analytics'
import Profile from './pages/Profile'

export default function App() {
  return <Routes>
    <Route path="/login" element={<Login />} />
    <Route path="/register" element={<Register />} />
    <Route element={<ProtectedRoute />}>
      <Route element={<AppLayout />}>
        <Route index element={<Dashboard />} />
        <Route path="items" element={<Items />} />
        <Route path="categories" element={<Categories />} />
        <Route path="budget" element={<Budget />} />
        <Route path="reminders" element={<Reminders />} />
        <Route path="analytics" element={<Analytics />} />
        <Route path="profile" element={<Profile />} />
      </Route>
    </Route>
    <Route path="*" element={<Navigate to="/" replace />} />
  </Routes>
}
```

`frontend/src/components/ProtectedRoute.jsx`
```jsx
import { Navigate, Outlet } from 'react-router-dom'
import { useAuth } from '../context/AuthContext'

export default function ProtectedRoute() {
  const { ready, isAuthenticated } = useAuth()
  if (!ready) return <div className="loading-screen"><span className="spinner" /> Loading your space…</div>
  return isAuthenticated ? <Outlet /> : <Navigate to="/login" replace />
}
```

## 14. Frontend: items page (CRUD calls)

`frontend/src/pages/Items.jsx – load, add/edit, toggle, delete` (lines 25–66)
```jsx
  const load = useCallback(async () => {
    setError('')
    try {
      const [itemsResponse, categoryResponse] = await Promise.all([
        api.get('/items', { params: { search: search || undefined, category: category || undefined, sort: sort || undefined } }),
        api.get('/categories'),
      ])
      setItems(itemsResponse.data)
      setCategories(categoryResponse.data)
    } catch (failure) { setError(getErrorMessage(failure)) }
    finally { setLoading(false) }
  }, [search, category, sort])
  useEffect(() => { load() }, [load])

  function openForm(item = null) {
    setEditing(item?.id ?? null)
    setForm(item ? { ...item, price: String(item.price), purchaseDate: item.purchaseDate || '' } : { ...blankItem(), category: categories[0]?.name || '' })
    setShowModal(true)
  }
  async function submit(event) {
    event.preventDefault()
    setBusy(true)
    try {
      const payload = { ...form, quantity: Number(form.quantity), price: Number(form.price), purchaseDate: form.purchased ? (form.purchaseDate || localDate()) : null }
      if (editing) await api.put(`/items/${editing}`, payload)
      else await api.post('/items', payload)
      toast(editing ? 'Grocery item updated.' : 'Added to your grocery list.')
      setEditing(null)
      setShowModal(false)
      await load()
    } catch (failure) { toast(getErrorMessage(failure), 'error') }
    finally { setBusy(false) }
  }
  async function toggle(item) {
    try { await api.patch(`/items/${item.id}/status`, null, { params: { purchased: !item.purchased } }); toast(item.purchased ? 'Moved back to your list.' : 'Marked as picked up.'); await load() }
    catch (failure) { toast(getErrorMessage(failure), 'error') }
  }
  async function remove(item) {
    if (!window.confirm(`Remove ${item.name} from your list?`)) return
    try { await api.delete(`/items/${item.id}`); toast('Item removed.'); await load() }
    catch (failure) { toast(getErrorMessage(failure), 'error') }
  }
```
