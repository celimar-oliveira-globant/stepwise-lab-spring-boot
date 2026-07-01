# Best Practices

## Code Development
- **Java Records**: Use records for immutable data structures where applicable
- **Conventional Commits**: Strict adherence to commit message standards
- **Code Reviews**: Required for all changes via GitHub PRs
- **Issue Tracking**: Create GitHub issues before any code changes
- **Branch Strategy**: Feature branches with clear Issue references

## Design Principles
- **DDD Compliance**: Maintain domain layer purity and separation
- **CQRS Pattern**: Separate read/write operations consistently
- **Soft Delete Pattern**: Use `is_deleted` flag instead of physical deletion
- **Caching Strategy**: Lazy updates for computationally expensive operations
- **API Design**: Maintain both REST and GraphQL API consistency

## Testing Practices
- **Test Pyramid**: Unit → Integration → E2E in appropriate ratios
- **Test Coverage**: Minimum 95% mutation coverage via Stryker/Pitest
- **Contract Testing**: OpenAPI/Swagger documentation validation
- **Browser Testing**: Playwright for end-to-end user flows
- **Test Data**: Isolated test data environments

## Performance Practices
- **Reading Time Estimation**: 200 words per minute calculation
- **Caching Strategy**: Lazy update pattern for article reading metadata
- **Database Optimization**: JPA query optimization and N+1 prevention
- **Resource Management**: Proper connection and memory management

## Security Practices
- **JWT Handling**: Secure token management and validation
- **Input Validation**: Comprehensive request sanitization
- **Authentication**: Spring Security integration with proper role management
- **Secret Management**: Environment-based configuration for sensitive data

## Documentation Practices
- **API Documentation**: Auto-generated OpenAPI/Swagger specs
- **Code Documentation**: Comprehensive Javadoc for public APIs
- **Process Documentation**: Definition of Ready/Definition of Done
- **Skill Documentation**: Document prompts and AI/automation tools used