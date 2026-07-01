# Test Data Policy

## Test Data Strategy

### Test Data Environments
#### Development Environment
- **Database**: SQLite with development dataset
- **Data Source**: Hand-crafted realistic test data
- **Volume**: Limited dataset for development efficiency
- **Refresh**: Manual refresh as needed during development

#### Testing Environment
- **Database**: In-memory database (H2) for test isolation
- **Data Source**: Programmatically generated test fixtures
- **Volume**: Minimal datasets for fast test execution
- **Isolation**: Complete isolation between test runs

#### Integration/E2E Environment
- **Database**: SQLite with comprehensive test dataset
- **Data Source**: Automated data generation with real-world complexity
- **Volume**: Production-like dataset for comprehensive testing
- **Refresh**: Automated refresh before each test suite

## Test Data Classification

### Data Categories
#### Master Data
- **Users**: Test user accounts with various roles and permissions
- **Tags**: Standardized tag taxonomy for consistent article categorization
- **Categories**: Predefined categories for content organization

#### Transactional Data
- **Articles**: Articles with varying lengths, tags, and author relationships
- **Comments**: Comments with threading, different user interactions
- **User Interactions**: Follows, favorites, and other user relationships

### Data Generators

### User Data Generator
```java
@Component
public class UserDataGenerator {
    
    private final Faker faker = new Faker();
    
    public User generateTestUser(UserRole role) {
        return User.builder()
            .id(UUID.randomUUID().toString())
            .username(faker.internet().username() + "_" + System.currentTimeMillis())
            .email(faker.internet().emailAddress())
            .password("TestPassword123!") // Standardized test password
            .bio(faker.lorem().paragraph())
            .image(faker.internet().avatar())
            .role(role)
            .createdAt(LocalDateTime.now())
            .build();
    }
    
    public List<User> generateMultipleUsers(int count, UserRole defaultRole) {
        return IntStream.range(0, count)
            .mapToObj(i -> generateTestUser(defaultRole))
            .collect(Collectors.toList());
    }
}
```

### Article Data Generator
```java
@Component
public class ArticleDataGenerator {
    
    private final Faker faker = new Faker();
    private final ReadingTimeCalculator readingTimeCalculator;
    
    public Article generateTestArticle(String userId, List<Tag> tags) {
        String body = faker.lorem().paragraphs(faker.number().numberBetween(1, 10));
        
        return Article.builder()
            .id(UUID.randomUUID().toString())
            .slug(generateSlug(faker.lorem().sentence(3)))
            .title(faker.lorem().sentence())
            .description(faker.lorem().sentence())
            .body(body)
            .userId(userId)
            .tags(tags)
            .readingTime(readingTimeCalculator.calculateReadingTime(body))
            .isDeleted(false)
            .createdAt(LocalDateTime.now().minusDays(faker.number().numberBetween(0, 30)))
            .updatedAt(LocalDateTime.now())
            .build();
    }
    
    private String generateSlug(String title) {
        return title.toLowerCase()
            .replaceAll("[^a-z0-9\\s-]", "")
            .replaceAll("\\s+", "-")
            .replaceAll("-+", "-")
            .trim();
    }
}
```

### Comment Data Generator
```java
@Component
public class CommentDataGenerator {
    
    private final Faker faker = new Faker();
    
    public Comment generateTestComment(String articleId, String userId) {
        return Comment.builder()
            .id(UUID.randomUUID().toString())
            .body(faker.lorem().paragraphs(faker.number().numberBetween(1, 3)))
            .articleId(articleId)
            .userId(userId)
            .createdAt(LocalDateTime.now().minusDays(faker.number().numberBetween(0, 7)))
            .updatedAt(LocalDateTime.now())
            .isDeleted(false)
            .build();
    }
}
```

## Test Data Fixtures

### Base Test Data
```java
@Data
@Component
public class TestDataFixtures {
    
    private List<User> testUsers;
    private List<Article> testArticles;
    private List<Comment> testComments;
    private List<Tag> testTags;
    
    @PostConstruct
    public void initializeFixtures() {
        generateBaseFixtures();
    }
    
    private void generateBaseFixtures() {
        // Generate standardized tags
        testTags = Arrays.asList(
            new Tag("Technology"),
            new Tag("Java"),
            new Tag("Spring Boot"),
            new Tag("Software Engineering"),
            new Tag("Testing"),
            new Tag("DevOps"),
            new Tag("Architecture"),
            new Tag("Microservices")
        );
        
        // Generate test users with different roles
        testUsers = new ArrayList<>();
        testUsers.add(createStandardUser("john.doe", UserRole.USER));
        testUsers.add(createStandardUser("jane.smith", UserRole.USER));
        testUsers.add(createStandardUser("admin.user", UserRole.ADMIN));
        
        // Generate articles with varying content
        testArticles = new ArrayList<>();
        for (int i = 0; i < 20; i++) {
            User randomUser = testUsers.get(i % testUsers.size());
            List<Tag> randomTags = selectRandomTags(testTags, faker.number().numberBetween(1, 4));
            testArticles.add(generateTestArticle(randomUser.getId(), randomTags));
        }
        
        // Generate comments
        testComments = new ArrayList<>();
        for (Article article : testArticles) {
            int commentCount = faker.number().numberBetween(0, 5);
            for (int i = 0; i < commentCount; i++) {
                User randomUser = testUsers.get(faker.number().numberBetween(0, testUsers.size()));
                testComments.add(generateTestComment(article.getId(), randomUser.getId()));
            }
        }
    }
    
    private User createStandardUser(String username, UserRole role) {
        return User.builder()
            .id(UUID.randomUUID().toString())
            .username(username)
            .email(username + "@test.com")
            .password("TestPassword123!")
            .bio("Test user bio for " + username)
            .image("https://api.dicebear.com/7.x/avataaars/svg?seed=" + username)
            .role(role)
            .createdAt(LocalDateTime.now().minusDays(30))
            .build();
    }
}
```

## Test Data Management

### Test Data Setup
```java
@TestConfiguration
public class TestDataConfig {
    
    @Bean
    @Primary
    public DataSource testDataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .setName("testdb")
            .build();
    }
    
    @Bean
    public TestDataLoader testDataLoader(
            UserDataGenerator userDataGenerator,
            ArticleDataGenerator articleDataGenerator,
            CommentDataGenerator commentDataGenerator,
            TestDataFixtures fixtures) {
        return new TestDataLoader(
            userDataGenerator, 
            articleDataGenerator, 
            commentDataGenerator, 
            fixtures
        );
    }
}

@Component
public class TestDataLoader {
    
    private final UserDataGenerator userDataGenerator;
    private final ArticleDataGenerator articleDataGenerator;
    private final CommentDataGenerator commentDataGenerator;
    private final TestDataFixtures fixtures;
    
    @PostConstruct
    public void loadTestData() {
        if (shouldLoadTestData()) {
            loadBaseData();
            loadGeneratedData();
        }
    }
    
    private void loadBaseData() {
        // Load base fixtures
        userRepository.saveAll(fixtures.getTestUsers());
        tagRepository.saveAll(fixtures.getTestTags());
        articleRepository.saveAll(fixtures.getTestArticles());
        commentRepository.saveAll(fixtures.getTestComments());
    }
    
    private void loadGeneratedData() {
        // Generate additional test data for comprehensive testing
        List<User> additionalUsers = userDataGenerator.generateMultipleUsers(50, UserRole.USER);
        userRepository.saveAll(additionalUsers);
        
        List<Article> additionalArticles = new ArrayList<>();
        for (User user : additionalUsers) {
            int articleCount = faker.number().numberBetween(1, 5);
            for (int i = 0; i < articleCount; i++) {
                additionalArticles.add(articleDataGenerator.generateTestArticle(
                    user.getId(), 
                    selectRandomTags(fixtures.getTestTags(), 3)
                ));
            }
        }
        articleRepository.saveAll(additionalArticles);
    }
}
```

### Test Data Cleanup
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@TestExecutionListeners(
    listeners = TestDataCleanupListener.class,
    mergeMode = TestExecutionListeners.MergeMode.MERGE_WITH_DEFAULTS
)
public @interface WithCleanTestData {
}

public class TestDataCleanupListener extends AbstractTestExecutionListener {
    
    @Override
    public void beforeTestMethod(TestContext testContext) {
        if (testContext.getTestMethod().isAnnotationPresent(WithCleanTestData.class)) {
            cleanupTestData(testContext);
        }
    }
    
    private void cleanupTestData(TestContext testContext) {
        UserRepository userRepository = testContext.getApplicationContext().getBean(UserRepository.class);
        ArticleRepository articleRepository = testContext.getApplicationContext().getBean(ArticleRepository.class);
        CommentRepository commentRepository = testContext.getApplicationContext().getBean(CommentRepository.class);
        
        // Cleanup in dependency order
        commentRepository.deleteAll();
        articleRepository.deleteAll();
        userRepository.deleteAll();
    }
}
```

## Data Privacy and Security

### Test Data Anonymization
```java
@Component
public class TestDataAnonymizer {
    
    public User anonymizeUser(User user) {
        return User.builder()
            .id(user.getId())
            .username(user.getUsername())
            .email("test_" + user.getId() + "@example.com")
            .password("TestPassword123!") // Standardized test password
            .bio("Test user bio")
            .image(null) // Remove real images
            .role(user.getRole())
            .isDeleted(user.isDeleted())
            .createdAt(user.getCreatedAt())
            .updatedAt(user.getUpdatedAt())
            .build();
    }
    
    public Article anonymizeArticle(Article article) {
        return Article.builder()
            .id(article.getId())
            .title("Test Article Title")
            .description("Test article description")
            .body("This is test article content for testing purposes.")
            .userId(article.getUserId())
            .tags(article.getTags())
            .readingTime(article.getReadingTime())
            .isDeleted(article.isDeleted())
            .createdAt(article.getCreatedAt())
            .updatedAt(article.getUpdatedAt())
            .build();
    }
}
```

### Data Handling Policies
#### Classification
- **PII**: Never use real personal data in test environments
- **Sensitive Information**: Anonymize or mock all sensitive data
- **Production Data**: Never use production data in testing

#### Access Control
- **Test Data Access**: Restricted to authorized testing personnel
- **Data Storage**: Encrypted storage for test data containing sensitive information
- **Audit Trail**: Track all test data creation, modification, and access

## Performance Considerations

### Test Data Volume Management
- **Unit Tests**: Minimal datasets for fast execution (< 100 records per entity)
- **Integration Tests**: Moderate datasets for realistic testing (~1000 records per entity)
- **E2E Tests**: Production-like datasets for comprehensive validation (~10,000 records per entity)

### Data Generation Strategies
- **Deterministic**: Consistent test data for reproducible tests
- **Randomized**: Varied data for edge case discovery
- **Realistic**: Data distribution matching production patterns

## Test Data Lifecycle

### Creation
- **Automated**: Test data generated programmatically during test setup
- **Versioned**: Test data versions aligned with test suite versions
- **Documented**: Clear documentation of test data structure and format

### Maintenance
- **Regular Updates**: Periodic refresh of test data scenarios
- **Cleanup**: Automated cleanup of expired test data
- **Validation**: Regular validation of test data integrity

### Retirement
- **Secure Deletion**: Secure deletion of sensitive test data
- **Archival**: Archive test data for historical analysis
- **Compliance**: Ensure compliance with data retention policies

## Integration with Testing Tools

### TestContainers Integration
```java
@TestConfiguration
public class TestContainersConfig {
    
    @Bean
    @Primary
    public DataSource testContainerDataSource() {
        PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15-alpine")
            .withDatabaseName("testdb")
            .withUsername("test")
            .withPassword("test");
        
        postgres.start();
        
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(postgres.getJdbcUrl());
        config.setUsername(postgres.getUsername());
        config.setPassword(postgres.getPassword());
        
        return new HikariDataSource(config);
    }
}
```

### Playwright Test Data
```typescript
// Test data for E2E tests
export const testData = {
  users: {
    standardUser: {
      email: 'test.user@example.com',
      password: 'TestPassword123!',
      username: 'testuser'
    },
    adminUser: {
      email: 'admin@example.com',
      password: 'AdminPassword123!',
      username: 'admin'
    }
  },
  articles: {
    sampleArticle: {
      title: 'Test Article Title',
      description: 'This is a test article description',
      body: 'This is the body of a test article with multiple words to calculate reading time.',
      tags: ['Technology', 'Testing']
    }
  }
};
```