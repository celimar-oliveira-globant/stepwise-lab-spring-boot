# Configuration Management Rules

## Environment Configuration
- **Development**: Local SQLite database with debug logging
- **Testing**: In-memory database with isolated test data
- **Production**: External database with optimized settings
- **Container**: Environment variable injection for Docker containers

## Configuration Files
### application.properties Structure
```properties
# Application
spring.application.name=realworld-app
server.port=8080

# Database (migrating from MyBatis to JPA)
spring.datasource.url=jdbc:sqlite:dev.db
spring.datasource.driver-class-name=org.sqlite.JDBC
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false

# Security
jwt.secret=${JWT_SECRET:default-secret-key}
jwt.expiration=86400000

# LGTM Stack Integration
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=when-authorized
management.tracing.enabled=true
```

### Docker Environment Variables
- `DB_URL`: Database connection string
- `JWT_SECRET`: JWT signing key
- `LOG_LEVEL`: Application logging level
- `METRICS_ENABLED`: Enable/disable metrics collection

## Configuration Rules
1. **Secret Management**: Never commit secrets to version control
2. **Environment-Specific**: Use Spring profiles for different environments
3. **Default Values**: Provide sensible defaults for all configurations
4. **Validation**: Validate required configuration at startup
5. **Documentation**: Document all configuration properties in code

## Docker Configuration
### Multi-Stage Dockerfile
```dockerfile
# Build stage
FROM gradle:8-jdk25 AS build
COPY --chown=gradle:gradle . /home/gradle/src
WORKDIR /home/gradle/src
RUN gradle bootJar

# Runtime stage
FROM openjdk:25-jre-slim
COPY --from=build /home/gradle/src/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### docker-compose.yml Structure
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_URL=jdbc:sqlite:/data/app.db
    volumes:
      - ./data:/data
    depends_on:
      - lgtm-stack

  lgtm-stack:
    image: grafana/loki-stack:latest
    ports:
      - "3000:3000"
      - "3100:3100"
```

## Configuration Validation
- **Startup Checks**: Validate all required configuration before starting
- **Health Endpoints**: Include configuration status in health checks
- **Error Handling**: Clear error messages for missing/invalid configuration
- **Documentation**: Auto-generate configuration documentation

## Migration Configuration
- **MyBatis → JPA**: Parallel configuration during migration
- **Database Migration**: Flyway configuration for schema updates
- **Feature Flags**: Toggle between old/new implementations
- **Rollback Configuration**: Ability to revert configuration changes quickly