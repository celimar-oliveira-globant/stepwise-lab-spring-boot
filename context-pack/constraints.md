# Constraints

## Technical Constraints
### Technology Stack
- **Java Version**: Must migrate from Java 11 to Java 25
- **Spring Boot**: Must upgrade from 2.6.3 to 4.0.3
- **Gradle**: Must upgrade to 9.3.1+ with zero deprecation warnings
- **Database**: SQLite (current) with potential future database modernization
- **Build System**: Gradle (maintaining, not switching to Maven)

### Migration Constraints
- **MyBatis → JPA**: Must migrate all data access layer while maintaining functionality
- **Backward Compatibility**: API contracts must remain stable during migration
- **Zero Downtime**: Database migrations must be backward compatible
- **Record Types**: Use records where possible but maintain existing class interfaces

## Architectural Constraints
### Layer Separation
- **DDD Compliance**: Must maintain domain-driven design principles
- **CQRS Pattern**: Must preserve command/query separation
- **API Duality**: Must support both REST and GraphQL simultaneously
- **Security Model**: JWT-based authentication must be preserved

### Performance Constraints
- **Reading Time**: Must support 200 words/minute calculation baseline
- **Caching Strategy**: Lazy update pattern for reading time metadata
- **Response Times**: API response times must remain under 200ms
- **Memory Usage**: Must not exceed current memory footprint significantly

## Process Constraints
### Development Workflow
- **Issue Tracking**: All changes must reference GitHub issues
- **Conventional Commits**: Strict commit message format enforcement
- **Code Reviews**: All changes require PR review before merge
- **Branch Strategy**: Feature branches with clear issue references

### Testing Constraints
- **Coverage Requirements**: Minimum 95% mutation coverage via Stryker/Pitest
- **Test Types**: Must maintain unit, integration, and E2E test suites
- **Browser Testing**: Playwright tests for critical user journeys
- **CI/CD Pipeline**: All tests must pass before deployment

## Security Constraints
- **JWT Standards**: Must maintain existing JWT token format and validation
- **Data Validation**: Input validation must be comprehensive
- **Authentication**: Spring Security integration must be preserved
- **Secret Management**: No secrets in code or configuration files

## Deployment Constraints
- **Container Requirements**: Must support Docker and Docker Compose
- **Monitoring**: LGTM stack integration is mandatory
- **Logging**: Must include startup, exit, and endpoint call logs
- **Health Checks**: Must expose health and readiness endpoints

## Compatibility Constraints
- **API Contracts**: Existing REST endpoints must remain functional
- **GraphQL Schema**: Must maintain backward compatibility
- **Database Schema**: Changes must be cumulative and reversible
- **Client Applications**: Must support existing client integrations

## Quality Constraints
- **Code Style**: Google Java Format enforced by Spotless
- **Static Analysis**: Zero critical violations allowed
- **Security Scanning**: No high-severity vulnerabilities permitted
- **Dependency Management**: No vulnerable dependencies allowed