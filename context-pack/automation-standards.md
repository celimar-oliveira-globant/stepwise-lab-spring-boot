# Automation Standards

## Build Automation
- **Gradle Version**: 9.3.1+ with zero deprecation warnings
- **Build Tasks**: 
  - `./gradlew bootRun` for development
  - `./gradlew test` for unit tests
  - `./gradlew bootBuildImage` for containerization
- **Code Formatting**: Spotless with Google Java Format
- **Dependency Management**: Gradle dependency management plugin

## CI/CD Pipeline
- **Trigger**: GitHub Actions on push/PR
- **Java Compatibility**: Multi-version testing across Java 11-25
- **Test Execution**: Automated test suite with coverage reporting
- **Container Registry**: Automated Docker image builds and pushes

## Code Quality Automation
- **Mutation Testing**: Stryker/Pitest with 95% coverage threshold
- **Static Analysis**: Integrated into build pipeline
- **Security Scanning**: Dependency vulnerability assessment
- **Code Coverage**: JaCoCo reports with minimum coverage gates

## Deployment Automation
- **Docker Compose**: Multi-service orchestration
- **Environment Management**: Automated configuration injection
- **Health Checks**: Startup and readiness probes
- **Rollback Automation**: Automatic fallback on deployment failure

## Database Migration Automation
- **Schema Management**: Flyway migrations for database changes
- **Data Migration**: Automated MyBatis → JPA data conversion
- **Backup Strategy**: Automated database snapshots before major changes
- **Rollback Scripts**: Automated schema/data rollback procedures

## Monitoring Automation
- **Metrics Collection**: LGTM stack integration with endpoint counters
- **Log Aggregation**: Centralized logging with startup/exit triggers
- **Trace Collection**: Distributed tracing enabled across services
- **Alert Automation**: Threshold-based alerting for system health