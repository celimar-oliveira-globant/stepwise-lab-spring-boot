# Security

## Security Architecture

### Authentication Model
- **Primary**: JWT (JSON Web Tokens) based authentication
- **Framework**: Spring Security integration with custom JWT filter
- **Token Lifecycle**: 24-hour expiration with refresh capability
- **Storage**: Stateless token-based auth (no server-side session storage)

## Authentication Implementation

### JWT Configuration
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Value("${jwt.secret}")
    private String jwtSecret;
    
    @Value("${jwt.expiration}")
    private long jwtExpiration;
    
    @Bean
    public JwtAuthenticationFilter jwtAuthenticationFilter() {
        return new JwtAuthenticationFilter(jwtSecret);
    }
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/users/login", "/api/users").permitAll()
                .requestMatchers("/api/articles/**", "/api/tags/**").permitAll()
                .requestMatchers("/graphql").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthenticationFilter(), 
                UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```

### JWT Token Service
```java
@Service
public class JwtTokenService {
    
    private final String secret;
    private final long expiration;
    
    public JwtTokenService(@Value("${jwt.secret}") String secret,
                          @Value("${jwt.expiration}") long expiration) {
        this.secret = secret;
        this.expiration = expiration;
    }
    
    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("sub", userDetails.getUsername());
        claims.put("iat", System.currentTimeMillis());
        claims.put("exp", System.currentTimeMillis() + expiration);
        
        return Jwts.builder()
            .setClaims(claims)
            .signWith(SignatureAlgorithm.HS512, secret)
            .compact();
    }
    
    public boolean validateToken(String token) {
        try {
            Jwts.parser().setSigningKey(secret).parseClaimsJws(token);
            return true;
        } catch (JwtException | IllegalArgumentException e) {
            return false;
        }
    }
    
    public String getUsernameFromToken(String token) {
        Claims claims = Jwts.parser()
            .setSigningKey(secret)
            .parseClaimsJws(token)
            .getBody();
        return claims.getSubject();
    }
}
```

## Authorization Model

### Role-Based Access Control
```java
public enum UserRole {
    USER,
    ADMIN
}

@Getter
@Setter
@Entity
@Table(name = "users")
public class UserEntity implements UserDetails {
    
    @Id
    private String id;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(unique = true, nullable = false)
    private String username;
    
    @Column(nullable = false)
    private String password;
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private UserRole role = UserRole.USER;
    
    @Column(name = "is_deleted")
    private Boolean isDeleted = false;
    
    // UserDetails implementation
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
    }
    
    @Override
    public boolean isAccountNonExpired() { return true; }
    
    @Override
    public boolean isAccountNonLocked() { return !isDeleted; }
    
    @Override
    public boolean isCredentialsNonExpired() { return true; }
    
    @Override
    public boolean isEnabled() { return !isDeleted; }
}
```

### Method-Level Security
```java
@RestController
@RequestMapping("/api/admin")
@PreAuthorize("hasRole('ADMIN')")
public class AdminController {
    
    @DeleteMapping("/users/{userId}")
    @PreAuthorize("hasRole('ADMIN') or @userService.isCurrentUser(#userId)")
    public ResponseEntity<Void> deleteUser(@PathVariable String userId) {
        userService.softDeleteUser(userId);
        return ResponseEntity.ok().build();
    }
}
```

## Data Security

### Password Security
```java
@Service
public class PasswordService {
    
    private final BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder(12);
    
    public String encodePassword(String rawPassword) {
        if (rawPassword == null || rawPassword.trim().isEmpty()) {
            throw new IllegalArgumentException("Password cannot be null or empty");
        }
        return passwordEncoder.encode(rawPassword);
    }
    
    public boolean validatePassword(String rawPassword, String encodedPassword) {
        return passwordEncoder.matches(rawPassword, encodedPassword);
    }
    
    public boolean isPasswordStrong(String password) {
        // Minimum 8 characters, at least one uppercase, one lowercase, one digit
        Pattern pattern = Pattern.compile(
            "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d).{8,}$"
        );
        return pattern.matcher(password).matches();
    }
}
```

### Input Validation
```java
@RestControllerAdvice
public class SecurityControllerAdvice {
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationExceptions(
            MethodArgumentNotValidException ex) {
        
        List<String> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .collect(Collectors.toList());
        
        ErrorResponse errorResponse = new ErrorResponse(
            "VALIDATION_ERROR", 
            "Input validation failed", 
            errors
        );
        
        return ResponseEntity.badRequest().body(errorResponse);
    }
}

@Validated
public class UserRegistrationRequest {
    
    @NotBlank
    @Email
    @Size(max = 100)
    private String email;
    
    @NotBlank
    @Size(min = 3, max = 20)
    @Pattern(regexp = "^[a-zA-Z0-9_]*$", message = "Username can only contain letters, numbers, and underscores")
    private String username;
    
    @NotBlank
    @Size(min = 8, max = 100)
    @Pattern(regexp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d).{8,}$", 
             message = "Password must contain at least one uppercase, one lowercase, and one digit")
    private String password;
}
```

## API Security

### CORS Configuration
```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsConfigurationSource corsConfigurationSource(
            @Value("${cors.allowed-origins:http://localhost:3000}") String allowedOrigins) {
        
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOrigins(Arrays.asList(allowedOrigins.split(",")));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);
        configuration.setMaxAge(3600L);
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", configuration);
        source.registerCorsConfiguration("/graphql", configuration);
        
        return source;
    }
}
```

### Rate Limiting
```java
@Component
public class RateLimitingFilter extends OncePerRequestFilter {
    
    private final RateLimiter rateLimiter = RateLimiter.create(100.0); // 100 requests per second
    private final Map<String, RateLimiter> userRateLimiters = new ConcurrentHashMap<>();
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                   HttpServletResponse response, 
                                   FilterChain filterChain) throws ServletException, IOException {
        
        String clientIp = getClientIp(request);
        
        if (!rateLimiter.tryAcquire()) {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.getWriter().write("Rate limit exceeded");
            return;
        }
        
        // User-specific rate limiting for authenticated users
        String username = getUsernameFromRequest(request);
        if (username != null) {
            RateLimiter userLimiter = userRateLimiters.computeIfAbsent(
                username, k -> RateLimiter.create(10.0) // 10 requests per second per user
            );
            
            if (!userLimiter.tryAcquire()) {
                response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
                response.getWriter().write("User rate limit exceeded");
                return;
            }
        }
        
        filterChain.doFilter(request, response);
    }
}
```

## Database Security

### Data Encryption
```java
@Configuration
public class EncryptionConfig {
    
    @Value("${encryption.key}")
    private String encryptionKey;
    
    @Bean
    public AESUtil aesUtil() {
        return new AESUtil(encryptionKey);
    }
}

@Component
public class SensitiveDataEncryption {
    
    private final AESUtil aesUtil;
    
    public SensitiveDataEncryption(AESUtil aesUtil) {
        this.aesUtil = aesUtil;
    }
    
    @EventListener
    public void handleUserCreation(UserCreatedEvent event) {
        // Encrypt sensitive user data before storage
        String encryptedEmail = aesUtil.encrypt(event.getUser().getEmail());
        // Store encrypted data
    }
}
```

### Soft Delete Security
```java
@Where(clause = "is_deleted = false")
@Entity
public class Article {
    
    // ... existing fields ...
    
    @Column(name = "is_deleted", nullable = false)
    private Boolean isDeleted = false;
    
    @PreRemove
    public void preRemove() {
        // Prevent physical deletion
        throw new IllegalStateException("Cannot physically delete. Use soft delete instead.");
    }
    
    public void softDelete() {
        this.isDeleted = true;
        this.updatedAt = LocalDateTime.now();
    }
}
```

## Security Testing

### Security Test Cases
```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityTests {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private JwtTokenService jwtTokenService;
    
    @Test
    void testUnauthorizedAccess() throws Exception {
        mockMvc.perform(get("/api/user"))
            .andExpect(status().isUnauthorized());
    }
    
    @Test
    void testAuthorizedAccess() throws Exception {
        String token = jwtTokenService.generateToken(
            org.springframework.security.core.userdetails.User
                .withUsername("testuser")
                .password("password")
                .authorities("ROLE_USER")
                .build()
        );
        
        mockMvc.perform(get("/api/user")
                .header("Authorization", "Bearer " + token))
            .andExpect(status().isOk());
    }
    
    @Test
    void testInvalidJwtToken() throws Exception {
        mockMvc.perform(get("/api/user")
                .header("Authorization", "Bearer invalid.token.here"))
            .andExpect(status().isUnauthorized());
    }
}
```

## Security Monitoring

### Security Event Logging
```java
@Component
public class SecurityEventLogger {
    
    private static final Logger logger = LoggerFactory.getLogger(SecurityEventLogger.class);
    
    @EventListener
    public void handleAuthenticationSuccess(AuthenticationSuccessEvent event) {
        logger.info("User {} logged in successfully at {}", 
                   event.getAuthentication().getName(), 
                   LocalDateTime.now());
    }
    
    @EventListener
    public void handleAuthenticationFailure(AuthenticationFailureEvent event) {
        logger.warn("Failed login attempt for user {} at {}", 
                   event.getAuthentication().getName(), 
                   LocalDateTime.now());
    }
    
    @EventListener
    public void handleAuthorizationFailure(AuthorizationFailureEvent event) {
        logger.warn("Unauthorized access attempt by user {} to resource {} at {}", 
                   event.getAuthentication().getName(),
                   event.getConfigAttributes(),
                   LocalDateTime.now());
    }
}
```

### Security Metrics
```java
@Component
public class SecurityMetrics {
    
    private final MeterRegistry meterRegistry;
    private final Counter loginSuccessCounter;
    private final Counter loginFailureCounter;
    private final Counter unauthorizedAccessCounter;
    
    public SecurityMetrics(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.loginSuccessCounter = Counter.builder("security.login.success")
            .description("Successful login attempts")
            .register(meterRegistry);
        this.loginFailureCounter = Counter.builder("security.login.failure")
            .description("Failed login attempts")
            .register(meterRegistry);
        this.unauthorizedAccessCounter = Counter.builder("security.unauthorized")
            .description("Unauthorized access attempts")
            .register(meterRegistry);
    }
    
    public void recordLoginSuccess() {
        loginSuccessCounter.increment();
    }
    
    public void recordLoginFailure() {
        loginFailureCounter.increment();
    }
    
    public void recordUnauthorizedAccess() {
        unauthorizedAccessCounter.increment();
    }
}
```

## Security Best Practices

### Configuration Security
- Use environment variables for secrets
- Implement proper CORS policies
- Enable security headers (HSTS, CSP, etc.)
- Regular security dependency updates
- Security scanning in CI/CD pipeline

### Development Security
- Input validation for all user inputs
- SQL injection prevention (JPA/Hibernate helps)
- XSS prevention with proper output encoding
- CSRF protection (disabled for API, enabled for web)
- Secure password policies

### Operational Security
- Regular security audits
- Penetration testing
- Security incident response plan
- Access logging and monitoring
- Backup security with encryption