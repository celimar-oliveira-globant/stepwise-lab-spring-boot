# Project Inventory

## Application Components

### Core Domain Components
- **Article Entity** (`io.spring.core.article.Article`)
- **User Entity** (`io.spring.core.user.User`)
- **Tag Entity** (`io.spring.core.tag.Tag`)
- **Comment Entity** (`io.spring.core.comment.Comment`)

### API Layer Components
- **Article Controllers** (`io.spring.api.ArticleApi`, `io.spring.api.ArticlesApi`)
- **User Controllers** (`io.spring.api.CurrentUserApi`, `io.spring.api.UsersApi`)
- **Comment Controllers** (`io.spring.api.CommentsApi`)
- **Tag Controllers** (`io.spring.api.TagsApi`)
- **Profile Controllers** (`io.spring.api.ProfilesApi`)

### Service Layer Components
- **Article Service** (`io.spring.core.article.ArticleService`)
- **User Service** (`io.spring.core.user.UserService`)
- **Authentication Service** (`io.spring.infrastructure.security.JwtTokenUtil`)
- **Tag Service** (`io.spring.core.tag.TagService`)

### Infrastructure Components
- **MyBatis Mappers** (converting to JPA Repositories):
  - `ArticleMapper` → `ArticleRepository`
  - `UserMapper` → `UserRepository`
  - `TagMapper` → `TagRepository`
  - `CommentMapper` → `CommentRepository`
- **JWT Implementation** (`io.spring.infrastructure.security`)
- **GraphQL Components** (`io.spring.graphql`)

## Technology Stack Inventory

### Core Technologies
- **Java**: 11 → 25
- **Spring Boot**: 2.6.3 → 4.0.3
- **Gradle**: Current → 9.3.1+
- **Database**: SQLite
- **ORM**: MyBatis → Spring Data/JPA/Hibernate

### API Technologies
- **REST**: Spring MVC
- **GraphQL**: DGS Framework
- **Documentation**: OpenAPI/Swagger

### Testing Technologies
- **Unit Testing**: JUnit 5
- **Integration Testing**: Spring Boot Test
- **API Testing**: Rest-Assured
- **Browser Testing**: Playwright (new)
- **Mutation Testing**: Stryker/Pitest (new)

### Security Technologies
- **Authentication**: Spring Security + JWT
- **Authorization**: Method-level security
- **Password Encoding**: BCrypt

### Build and Deployment
- **Build**: Gradle
- **Containerization**: Docker + Docker Compose
- **CI/CD**: GitHub Actions

### Monitoring and Observability
- **Metrics**: Micrometer + Prometheus
- **Logging**: SLF4J + Logback
- **Tracing**: Spring Cloud Sleuth
- **Dashboard**: Grafana (LGTM Stack)

## Database Schema

### Current Tables
- `articles`
- `users`
- `tags`
- `comments`
- `article_tags` (join table)
- `followers` (join table)
- `favorites` (join table)

### New Tables/Columns (Migration)
- `articles.reading_time` (new column)
- `articles.is_deleted` (new column)
- `articles.reading_time_updated_at` (new column)
- `article_metrics` (new table)

## Configuration Files

### Build Configuration
- `build.gradle` (main build file)
- `settings.gradle` (project settings)
- `gradle.properties` (gradle properties)

### Application Configuration
- `application.properties` (main configuration)
- `application-dev.properties` (development)
- `application-test.properties` (testing)
- `application-prod.properties` (production)

### Infrastructure Configuration
- `Dockerfile` (container build)
- `docker-compose.yml` (local development)
- `docker-compose.prod.yml` (production)

### Monitoring Configuration
- `prometheus.yml` (metrics collection)
- `grafana-dashboard.json` (visualization)
- `logback-spring.xml` (logging configuration)

## Documentation Assets

### API Documentation
- `README.md` (project overview)
- GraphQL schema (`schema.graphqls`)
- OpenAPI specification (auto-generated)

### Development Documentation
- `CONTRIBUTING.md` (contribution guidelines)
- `CHANGELOG.md` (version history)
- `DEFINITION_OF_DONE.md` (DoD criteria)
- `DEFINITION_OF_READY.md` (DoR criteria)

### Architecture Documentation
- Architecture diagrams
- Database schema diagrams
- Deployment architecture diagrams

## Test Assets

### Test Data
- `TestHelper.java` (test utilities)
- Test fixtures and sample data
- Database migration test scripts

### Test Scenarios
- API contract tests
- User journey E2E tests (Playwright)
- Performance test scenarios
- Security test scenarios

## Migration Assets

### Data Migration Scripts
- MyBatis → JPA entity mappings
- Database schema migration scripts
- Data validation scripts
- Rollback procedures

### Feature Migration
- Reading time calculation implementation
- Soft delete feature implementation
- Cache integration for reading times
- Metrics collection implementation

## External Dependencies

### Core Dependencies
- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa` (new)
- `spring-boot-starter-validation`
- `spring-boot-starter-security`
- `mybatis-spring-boot-starter` (removing)
- `spring-boot-starter-actuator`

### GraphQL Dependencies
- `graphql-dgs-spring-boot-starter`
- `graphql-dgs-codegen`

### Testing Dependencies
- `spring-boot-starter-test`
- `rest-assured`
- `playwright-java` (new)
- `pitest` (new)

### Database Dependencies
- `sqlite-jdbc`
- `flyway-core`
- `h2` (for testing)

### Monitoring Dependencies
- `micrometer-registry-prometheus`
- `spring-boot-starter-actuator`
- `spring-cloud-sleuth-zipkin`

## Integration Points

### External Systems
- GitHub (issue tracking, CI/CD)
- Docker Hub (image registry)
- LGTM stack (monitoring)

### API Consumers
- Existing frontend applications
- External API integrations
- Mobile applications

## Asset Management

### Version Control
- Git repository with conventional commits
- Branch strategy with feature branches
- Tagged releases

### Artifact Management
- Docker image versioning
- Gradle artifact publishing
- Documentation versioning

### Backup Strategy
- Database backups
- Configuration backups
- Asset repository backups