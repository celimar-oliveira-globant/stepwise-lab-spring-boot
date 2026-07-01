# Domain

## Business Domain: Blog/Content Management Platform
A RealWorld-compliant application that provides article publishing, user management, and social interaction features.

## Core Domain Entities

### Article Domain
**Purpose**: Content creation and management
**Key Attributes**:
- `id`: Unique identifier
- `slug`: URL-friendly identifier
- `title`: Article title
- `description`: Article summary
- `body`: Full article content
- `createdAt`: Creation timestamp
- `updatedAt`: Last modification timestamp
- `readingTime`: Computed reading time (new feature)
- `isDeleted`: Soft delete flag (new feature)

**Business Rules**:
- Reading time calculated at 200 words per minute
- Reading time cached with lazy update strategy
- Soft delete preserves article data and relationships
- Slugs must be unique and URL-friendly

### User Domain
**Purpose**: User authentication and profile management
**Key Attributes**:
- `id`: Unique identifier
- `username`: Unique username
- `email`: Email address (unique)
- `password`: Encrypted password
- `bio`: User biography
- `image`: Profile image URL
- `createdAt`: Account creation timestamp

**Business Rules**:
- JWT tokens for authentication
- Email uniqueness constraint
- Password strength requirements
- Profile visibility controls

### Tag Domain
**Purpose**: Content categorization
**Key Attributes**:
- `id`: Unique identifier
- `name`: Tag name (unique)
- `createdAt`: Creation timestamp

**Business Rules**:
- Tag names are case-insensitive unique
- Articles can have multiple tags
- Unused tags may be cleaned up periodically

### Comment Domain
**Purpose**: User engagement and discussion
**Key Attributes**:
- `id`: Unique identifier
- `body`: Comment content
- `createdAt`: Creation timestamp
- `updatedAt`: Last modification timestamp
- `isDeleted`: Soft delete flag

**Business Rules**:
- Comments belong to articles
- Users can only edit their own comments
- Soft delete preserves discussion context

## Domain Services

### Reading Time Service
**Purpose**: Calculate and cache article reading times
**Operations**:
- Calculate reading time based on word count
- Cache computed values
- Lazy update for uncached articles
- Force recalculation for updated content

### Content Management Service
**Purpose**: Article lifecycle management
**Operations**:
- Create articles with automatic slug generation
- Update articles with timestamp tracking
- Soft delete with audit trail
- Content search and filtering

### User Authentication Service
**Purpose**: Identity and access management
**Operations**:
- User registration and validation
- Login with JWT token generation
- Token refresh and validation
- Password reset management

## Business Rules and Invariants

### Article Invariants
- Articles must have a unique slug
- Published articles must have title and body
- Reading time cannot be negative
- Soft deleted articles are excluded from queries by default

### User Invariants
- Email addresses must be unique and valid
- Username must be unique and meet format requirements
- Users cannot follow themselves
- JWT tokens must expire within defined timeframes

### Comment Invariants
- Comments must belong to existing articles
- Users can only comment on published articles
- Comment bodies cannot be empty
- Soft deleted comments are excluded by default

## Integration Patterns

### CQRS Implementation
**Command Model**: Write operations for articles, users, comments
**Query Model**: Read-optimized projections for API responses

### Event-Driven Updates
- Reading time calculation triggered by article updates
- Cache invalidation on content changes
- Audit trail updates for soft deletes

### Cross-Cutting Concerns
- Authentication required for write operations
- Rate limiting for API endpoints
- Content moderation with soft delete workflow

## Migration Considerations
### MyBatis to JPA Migration
- Preserve domain model during data access layer changes
- Maintain business logic separation
- Ensure query performance is maintained or improved

### Feature Integration
- Reading time calculation integrates with existing article workflow
- Soft delete preserves existing query patterns with default filters
- New cache layer transparent to existing API consumers