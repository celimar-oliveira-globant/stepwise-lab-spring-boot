# Infrastructure

## Current Infrastructure
### Technology Stack
- **Application Server**: Embedded Tomcat (Spring Boot)
- **Database**: SQLite (file-based)
- **Build Tool**: Gradle (upgrading to 9.3.1+)
- **Java Runtime**: OpenJDK 11 (migrating to 25)
- **Containerization**: Docker support (enhancing)

### Data Layer Architecture
- **ORM**: MyBatis (migrating to JPA/Hibernate)
- **Schema Management**: Flyway migrations
- **Connection Pooling**: HikariCP (Spring Boot default)
- **Database**: SQLite with file-based persistence

## Target Architecture

### Application Infrastructure
```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: 
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_URL=jdbc:sqlite:/data/app.db
      - JWT_SECRET=${JWT_SECRET}
    volumes:
      - app_data:/data
      - app_logs:/app/logs
    depends_on:
      - lgtm-stack
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  lgtm-stack:
    image: grafana/loki-stack:latest
    ports:
      - "3000:3000"  # Grafana
      - "3100:3100"  # Loki
      - "9200:9200"  # Tempo
    volumes:
      - loki_data:/loki
      - grafana_data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
    restart: unless-stopped

volumes:
  app_data:
  app_logs:
  loki_data:
  grafana_data:
  prometheus_data:
```

### Docker Configuration
```dockerfile
# Multi-stage Dockerfile
FROM gradle:8-jdk25 AS build
WORKDIR /app
COPY --chown=gradle:gradle . .
RUN gradle clean bootJar --no-daemon

# Runtime stage
FROM openjdk:25-jre-slim

# Install monitoring dependencies
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create application user
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Set up directories
RUN mkdir -p /app/logs /app/data && \
    chown -R appuser:appuser /app

# Copy application
COPY --from=build /app/build/libs/*.jar /app/app.jar
COPY --chown=appuser:appuser docker-entrypoint.sh /app/

# Switch to non-root user
USER appuser

WORKDIR /app

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

EXPOSE 8080

ENTRYPOINT ["/app/docker-entrypoint.sh"]
CMD ["java", "-jar", "/app/app.jar"]
```

### Database Infrastructure
```sql
-- Enhanced schema with new features
CREATE TABLE articles (
    id TEXT PRIMARY KEY,
    slug TEXT UNIQUE NOT NULL,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    body TEXT NOT NULL,
    user_id TEXT NOT NULL,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    reading_time INTEGER DEFAULT NULL, -- New field for cached reading time
    is_deleted BOOLEAN DEFAULT FALSE, -- New field for soft delete
    reading_time_updated_at DATETIME DEFAULT NULL -- Track when reading time was last calculated
);

CREATE INDEX idx_articles_slug ON articles(slug);
CREATE INDEX idx_articles_user_id ON articles(user_id);
CREATE INDEX idx_articles_is_deleted ON articles(is_deleted);
CREATE INDEX idx_articles_updated_at ON articles(updated_at);

-- Article metrics for LGTM integration
CREATE TABLE article_metrics (
    id TEXT PRIMARY KEY,
    article_id TEXT NOT NULL,
    endpoint_hits INTEGER DEFAULT 0,
    last_accessed DATETIME,
    FOREIGN KEY (article_id) REFERENCES articles(id)
);
```

## Monitoring Infrastructure (LGTM Stack)

### Prometheus Configuration
```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'realworld-app'
    static_configs:
      - targets: ['app:8080']
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s

  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

rule_files:
  - "alert_rules.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets: []
```

### Grafana Dashboard Configuration
```json
{
  "dashboard": {
    "title": "RealWorld Application Metrics",
    "panels": [
      {
        "title": "API Endpoint Hits",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m])) by (uri)",
            "legendFormat": "{{uri}}"
          }
        ]
      },
      {
        "title": "Application Health",
        "type": "stat",
        "targets": [
          {
            "expr": "up{job=\"realworld-app\"}",
            "legendFormat": "Application Status"
          }
        ]
      },
      {
        "title": "Database Connections",
        "type": "graph",
        "targets": [
          {
            "expr": "hikaricp_connections_active",
            "legendFormat": "Active Connections"
          }
        ]
      }
    ]
  }
}
```

## Security Infrastructure

### Docker Security
```dockerfile
# Security best practices
FROM openjdk:25-jre-slim
# ... previous content ...

# Remove potential security vulnerabilities
RUN apt-get update && apt-get remove -y \
    man-pages \
    docs \
    && apt-get autoremove -y \
    && apt-get clean
```

### Network Security
```yaml
# docker-compose security section
networks:
  app-network:
    driver: bridge
    internal: false
  monitoring-network:
    driver: bridge
    internal: true

services:
  app:
    networks:
      - app-network
      - monitoring-network
  
  prometheus:
    networks:
      - monitoring-network
```

## Performance Infrastructure

### Caching Layer
```java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager cacheManager = new CaffeineCacheManager();
        cacheManager.setCaffeine(Caffeine.newBuilder()
            .expireAfterWrite(Duration.ofHours(1))
            .maximumSize(1000));
        return cacheManager;
    }
}
```

### Connection Pooling
```properties
# Production database configuration
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.connection-timeout=20000
spring.datasource.hikari.max-lifetime=1200000
```

## Deployment Infrastructure

### CI/CD Pipeline
```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 25
        uses: actions/setup-java@v3
        with:
          java-version: '25'
          distribution: 'temurin'
      - name: Run tests
        run: ./gradlew test
      - name: Run mutation tests
        run: ./gradlew pitest

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Build Docker image
        run: docker build -t realworld-app .
      - name: Run security scan
        run: docker run --rm -v "$PWD":/app securecodewarrior/docker-security-scan

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to production
        run: |
          docker-compose -f docker-compose.prod.yml up -d
```

## Observability Infrastructure

### Log Aggregation
```java
@Component
public class ApplicationLogger {
    
    private static final Logger logger = LoggerFactory.getLogger(ApplicationLogger.class);
    
    @EventListener
    public void handleApplicationStarted(ApplicationStartedEvent event) {
        logger.info("Application started successfully at {}", LocalDateTime.now());
    }
    
    @PreDestroy
    public void onShutdown() {
        logger.info("Application shutting down at {}", LocalDateTime.now());
    }
    
    @EventListener
    public void handleHttpRequest(HttpServletRequestEvent event) {
        logger.info("HTTP Request: {} {}", event.getMethod(), event.getRequestURI());
    }
}
```

### Metrics Collection
```java
@RestControllerAdvice
public class MetricsControllerAdvice {
    
    private final MeterRegistry meterRegistry;
    
    @EventListener
    public void handleApiHit(ApiHitEvent event) {
        meterRegistry.counter("api.hits", 
            "endpoint", event.getEndpoint(),
            "method", event.getMethod())
            .increment();
    }
}
```

## Backup and Recovery

### Database Backup Strategy
```bash
#!/bin/bash
# backup.sh
BACKUP_DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)
DB_FILE="/app/data/app.db"

# Create backup
cp $DB_FILE $BACKUP_DIR/app_backup_$DATE.db

# Clean old backups (keep last 7 days)
find $BACKUP_DIR -name "app_backup_*.db" -mtime +7 -delete

echo "Backup completed: app_backup_$DATE.db"
```

### Disaster Recovery Plan
1. **Database Recovery**: Restore from automated backups
2. **Application Recovery**: Redeploy from Docker registry
3. **Configuration Recovery**: Restore from version control
4. **Monitoring Recovery**: Restore LGTM stack configuration