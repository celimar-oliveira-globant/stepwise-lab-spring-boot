# Coding Standards

## Java Standards
- **Language Version**: Java 25 with record types where applicable
- **Code Style**: Google Java Format (enforced by Spotless)
- **Naming Conventions**: 
  - Classes: PascalCase
  - Methods: camelCase
  - Constants: UPPER_SNAKE_CASE
  - Packages: lowercase with dots
- **Access Modifiers**: Default to package-private, explicit public/private when needed

## Spring Boot Standards
- **Version**: 4.0.3 with compatible dependencies
- **Configuration Properties**: Type-safe configuration with `@ConfigurationProperties`
- **Bean Naming**: Explicit bean naming for clarity
- **Dependency Injection**: Constructor injection preferred over field injection
- **Exception Handling**: `@ControllerAdvice` for global exception handling

## Data Access Standards (JPA Migration)
- **Repository Pattern**: Spring Data JPA repositories extending `JpaRepository`
- **Entity Design**: JPA entities with proper annotations and relationships
- **Query Methods**: Spring Data query method naming conventions
- **Transaction Management**: `@Transactional` at service layer boundaries
- **Soft Delete**: `@Where` clause with `is_deleted = false` for default queries

## Testing Standards
- **Test Structure**: AAA pattern (Arrange, Act, Assert)
- **Naming**: `methodName_condition_expectedResult`
- **Mocking**: Mockito for unit tests, Spring Boot test slices for integration
- **Assertions**: AssertJ for readable assertions
- **Test Coverage**: Minimum 95% mutation coverage (Stryker/Pitest)

## API Standards
- **REST Controllers**: Follow REST principles with proper HTTP methods
- **GraphQL**: DGS framework with type-safe datafetchers
- **OpenAPI**: Auto-generated documentation with complete schemas
- **Validation**: Bean validation annotations for request bodies
- **Error Responses**: Consistent error response format across APIs

## Security Standards
- **JWT**: Standard token format with proper expiration handling
- **Authentication**: Spring Security with custom JWT filter
- **Authorization**: Method-level security with `@PreAuthorize`
- **Password Security**: BCrypt encoding for user passwords
- **CORS**: Configured for production security requirements

## Database Standards
- **Naming**: snake_case for table/column names
- **Migrations**: Flyway migration files with descriptive names
- **Indexing**: Appropriate indexes for query performance
- **Constraints**: Database constraints for data integrity
- **Relationships**: Proper foreign key relationships and cascade rules

## Logging Standards
- **Framework**: SLF4J with Logback implementation
- **Levels**: ERROR, WARN, INFO, DEBUG, TRACE used appropriately
- **Structured Logging**: JSON format for production environments
- **Sensitive Data**: Never log passwords, tokens, or PII
- **Performance**: Avoid logging in performance-critical loops