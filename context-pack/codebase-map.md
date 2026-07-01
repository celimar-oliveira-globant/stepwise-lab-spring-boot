# Codebase Map

## Project Structure
```
spring-boot-realworld-example-app/
├── src/
│   ├── main/
│   │   ├── java/io/spring/
│   │   │   ├── api/              # Web layer (Spring MVC)
│   │   │   ├── core/             # Domain entities and services
│   │   │   │   ├── article/     # Article domain
│   │   │   │   ├── user/        # User domain
│   │   │   │   ├── tag/         # Tag domain
│   │   │   │   └── comment/     # Comment domain
│   │   │   ├── application/     # Query services and DTOs
│   │   │   └── infrastructure/  # Technical implementations
│   │   │       ├── persistence/ # MyBatis mappers → JPA repositories
│   │   │       ├── security/    # JWT handling
│   │   │       └── graphql/     # DGS framework components
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── schema/schema.graphqls
│   │       └── db/migration/    # Flyway migrations
│   └── test/
│       ├── java/io/spring/
│       │   ├── api/            # API integration tests
│       │   ├── core/           # Domain unit tests
│       │   └── TestHelper.java
│       └── resources/
├── build.gradle                 # Build configuration (migrating to Gradle 9.3.1+)
├── docker-compose.yml          # Multi-service orchestration (to be added)
└── Dockerfile                  # Container configuration (to be enhanced)
```

## Key Components

### Domain Entities (core/)
- `Article`: Main content entity with reading time metadata
- `User`: User management with authentication data
- `Tag`: Content categorization system
- `Comment`: User interaction tracking

### Migration Target Areas
- **MyBatis Mappers** → **JPA Repositories**:
  - `ArticleMapper` → `ArticleRepository`
  - `UserMapper` → `UserRepository`
  - `TagMapper` → `TagRepository`
  - `CommentMapper` → `CommentRepository`

### Testing Structure
- **Unit Tests**: Domain logic validation
- **Integration Tests**: API contract validation
- **E2E Tests**: Playwright browser automation
- **Mutation Tests**: Stryker/Pitest coverage validation

### Configuration Files
- `application.properties`: Environment-specific settings
- `build.gradle`: Dependency and plugin configuration
- `schema.graphqls`: GraphQL type definitions
- Flyway migrations: Database schema evolution

## Technology Stack Evolution
- **Java**: 11 → 25 (record types adoption)
- **Spring Boot**: 2.6.3 → 4.0.3
- **Gradle**: Current → 9.3.1+ (no deprecation warnings)
- **Data Access**: MyBatis → Spring Data/JPA/Hibernate
- **Testing**: JUnit + Rest-Assured → + Playwright + Stryker/Pitest