# Architecture Standards

## Current Architecture
- **Pattern**: Domain Driven Design (DDD) with layered architecture
- **Layers**: 
  - `api` - Web layer (Spring MVC controllers)
  - `core` - Business entities and services
  - `application` - High-level query services (DTOs)
  - `infrastructure` - Technical implementations

## Design Patterns
- **Data Access**: MyBatis (migrating to Spring Data/JPA/Hibernate)
- **Command/Query Separation**: CQRS pattern implementation
- **Database**: SQLite (migrating from in-memory H2 for persistence)
- **Security**: Spring Security with JWT token authentication

## Migration Architecture
- **Service Adaptation**: Gradual migration from MyBatis to JPA repositories
- **Data Store Migration**: SQLite → (Potential database modernization)
- **Framework Evolution**: Spring Boot 2.6.3 → 4.0.3 compatibility layer design

## Architectural Constraints
- Maintain DDD layer separation during migration
- Preserve CQRS pattern while updating data access layer
- Ensure backward compatibility during Java version migration (11 → 25)
- Support both REST and GraphQL APIs simultaneously

## System Boundaries
- **API Gateway**: Dual REST/GraphQL endpoints maintained
- **Security Context**: JWT-based authentication preserved
- **Data Consistency**: Eventual consistency model for cached reading time data
- **Error Handling**: Centralized exception handling across layers