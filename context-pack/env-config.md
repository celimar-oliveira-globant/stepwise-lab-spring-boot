# Environment Configuration

## Environment Profiles

### Development Environment (dev)
```properties
# Application
spring.profiles.active=dev
server.port=8080
debug=true

# Database
spring.datasource.url=jdbc:sqlite:dev.db
spring.datasource.driver-class-name=org.sqlite.JDBC
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# MyBatis (during migration)
mybatis.mapper-locations=classpath:mapper/*.xml
mybatis.configuration.map-underscore-to-camel-case=true

# Security
jwt.secret=dev-secret-key-change-in-production
jwt.expiration=86400000

# Logging
logging.level.io.spring=DEBUG
logging.level.org.springframework=INFO

# LGTM Stack (development)
management.endpoints.web.exposure.include=*
management.endpoint.health.show-details=always
```

### Testing Environment (test)
```properties
# Application
spring.profiles.active=test
server.port=0

# Database (in-memory for tests)
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.show-sql=false

# Testing configurations
jwt.secret=test-secret-key
jwt.expiration=1000

# Test-specific
logging.level.io.spring=WARN
```

### Production Environment (prod)
```properties
# Application
spring.profiles.active=prod
server.port=${PORT:8080}

# Database (environment-specific)
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME:}
spring.datasource.password=${DB_PASSWORD:}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false

# Security (environment variables)
jwt.secret=${JWT_SECRET}
jwt.expiration=${JWT_EXPIRATION:86400000}

# Production optimizations
spring.jmx.enabled=false
spring.output.ansi.enabled=never

# Logging (JSON format for production)
logging.pattern.console=%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
logging.file.name=/app/logs/application.log

# LGTM Stack Production
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=when-authorized
management.metrics.tags.application=${spring.application.name}
management.tracing.enabled=true
management.tracing.sampling.probability=1.0
```

## Docker Environment Variables

### Required Environment Variables
- `JWT_SECRET`: JWT token signing key (required for production)
- `DB_URL`: Database connection string (required for production)

### Optional Environment Variables
- `DB_USERNAME`: Database username (default: empty)
- `DB_PASSWORD`: Database password (default: empty)
- `JWT_EXPIRATION`: JWT token expiration in milliseconds (default: 86400000)
- `LOG_LEVEL`: Application logging level (default: INFO)
- `METRICS_ENABLED`: Enable/disable metrics collection (default: true)
- `TRACING_ENABLED`: Enable/disable distributed tracing (default: true)

## Configuration Classes

### Application Properties
```java
@ConfigurationProperties(prefix = "app")
@Configuration
public class ApplicationProperties {
    
    @NotNull
    private Security security = new Security();
    
    public static class Security {
        @NotNull
        private String secret;
        private long expiration = 86400000;
        
        // getters and setters
    }
    
    @NotNull
    private ReadingTime readingTime = new ReadingTime();
    
    public static class ReadingTime {
        private int wordsPerMinute = 200;
        private boolean cachingEnabled = true;
        private long cacheRefreshInterval = 3600000; // 1 hour
        
        // getters and setters
    }
}
```

### Web Configuration
```java
@Configuration
@EnableWebMvc
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins(environment.getProperty("cors.allowed-origins"))
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowCredentials(true);
    }
}
```

## Database Configuration

### JPA Configuration
```java
@Configuration
@EnableJpaRepositories(basePackages = "io.spring.infrastructure.persistence")
public class JpaConfig {
    
    @Bean
    public JpaTransactionManager transactionManager(EntityManagerFactory entityManagerFactory) {
        return new JpaTransactionManager(entityManagerFactory);
    }
    
    @Bean
    public LocalContainerEntityManagerFactoryBean entityManagerFactory(
            DataSource dataSource, JpaProperties jpaProperties) {
        
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
        em.setDataSource(dataSource);
        em.setPackagesToScan("io.spring.core");
        
        HibernateJpaVendorAdapter vendorAdapter = new HibernateJpaVendorAdapter();
        em.setJpaVendorAdapter(vendorAdapter);
        
        Map<String, Object> properties = new HashMap<>();
        properties.putAll(jpaProperties.getHibernateProperties(dataSource));
        em.setJpaPropertyMap(properties);
        
        return em;
    }
}
```

## Monitoring Configuration

### Metrics Configuration
```java
@Configuration
public class MetricsConfig {
    
    @Bean
    public Timer.Sample sample() {
        return Timer.start();
    }
    
    @EventListener
    public void handleApplicationReady(ApplicationReadyEvent event) {
        Metrics.counter("application.startup").increment();
    }
    
    @PreDestroy
    public void onShutdown() {
        Metrics.counter("application.shutdown").increment();
    }
}
```

### Tracing Configuration
```java
@Configuration
public class TracingConfig {
    
    @Bean
    public BraveTracer braveTracer() {
        return BraveTracer.create(Tracing.newBuilder()
                .localServiceName("realworld-app")
                .build());
    }
}
```

## Configuration Validation

### Startup Validation
```java
@Component
@Validated
public class ConfigurationValidator {
    
    @EventListener
    public void handleApplicationReady(ApplicationReadyEvent event) {
        validateRequiredProperties();
        validateDatabaseConnection();
        validateJwtConfiguration();
    }
    
    private void validateRequiredProperties() {
        // Validate JWT secret is set in production
    }
    
    private void validateDatabaseConnection() {
        // Validate database connectivity
    }
    
    private void validateJwtConfiguration() {
        // Validate JWT configuration is valid
    }
}
```

## Environment-Specific Features
- **Development**: Debug logging, auto-reload, local database
- **Testing**: In-memory database, minimal logging, test data
- **Production**: Structured logging, metrics, tracing, security hardening
- **Container**: Environment variable injection, health checks, readiness probes