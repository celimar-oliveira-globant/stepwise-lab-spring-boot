# Test Standards

## Testing Strategy and Pyramid

### Test Pyramid Structure
```
    🔺 E2E Tests (5%)
        - Critical user journeys
        - Browser automation with Playwright
        - Full stack validation
    
    ⬟ Integration Tests (25%)
        - API contract tests
        - Database integration
        - Component interactions
    
    ⬜ Unit Tests (70%)
        - Pure function testing
        - Business logic validation
        - Fast feedback loop
```

## Unit Testing Standards

### Test Structure and Naming
```java
@ExtendWith(MockitoExtension.class)
class ArticleServiceTest {
    
    @Mock
    private ArticleRepository articleRepository;
    
    @Mock
    private ReadingTimeCalculator readingTimeCalculator;
    
    @InjectMocks
    private ArticleService articleService;
    
    @Test
    @DisplayName("Should create article with calculated reading time")
    void createArticle_ValidRequest_ReturnsArticleWithReadingTime() {
        // Arrange
        CreateArticleRequest request = CreateArticleRequest.builder()
            .title("Test Article")
            .description("Test Description")
            .body("Test body content with multiple words for reading time calculation")
            .tagList(Arrays.asList("Java", "Testing"))
            .build();
        
        User user = TestDataHelper.createTestUser();
        
        Article expectedArticle = TestDataHelper.createTestArticle();
        expectedArticle.setReadingTime(5); // Expected reading time
        
        when(readingTimeCalculator.calculateReadingTime(request.getBody()))
            .thenReturn(5);
        when(articleRepository.save(any(Article.class)))
            .thenReturn(expectedArticle);
        
        // Act
        Article result = articleService.createArticle(request, user.getId());
        
        // Assert
        assertThat(result.getReadingTime()).isEqualTo(5);
        assertThat(result.getTitle()).isEqualTo(request.getTitle());
        assertThat(result.getBody()).isEqualTo(request.getBody());
        
        verify(readingTimeCalculator).calculateReadingTime(request.getBody());
        verify(articleRepository).save(any(Article.class));
    }
    
    @Test
    @DisplayName("Should throw exception when creating article with empty title")
    void createArticle_EmptyTitle_ThrowsValidationException() {
        // Arrange
        CreateArticleRequest request = CreateArticleRequest.builder()
            .title("")
            .description("Test Description")
            .body("Test body")
            .build();
        
        User user = TestDataHelper.createTestUser();
        
        // Act & Assert
        assertThrows(ValidationException.class, 
            () -> articleService.createArticle(request, user.getId()));
    }
    
    @ParameterizedTest
    @NullAndEmptySource
    @ValueSource(strings = {"  ", "\t", "\n"})
    @DisplayName("Should throw exception for invalid article titles")
    void createArticle_InvalidTitle_ThrowsValidationException(String invalidTitle) {
        // Arrange
        CreateArticleRequest request = CreateArticleRequest.builder()
            .title(invalidTitle)
            .description("Valid Description")
            .body("Valid body")
            .build();
        
        User user = TestDataHelper.createTestUser();
        
        // Act & Assert
        assertThrows(ValidationException.class, 
            () -> articleService.createArticle(request, user.getId()));
    }
}
```

### Test Data Standards
```java
public class TestDataHelper {
    
    public static final String DEFAULT_USER_ID = "test-user-id";
    public static final String DEFAULT_ARTICLE_ID = "test-article-id";
    
    public static User createTestUser() {
        return User.builder()
            .id(DEFAULT_USER_ID)
            .username("testuser")
            .email("test@example.com")
            .password("encodedPassword")
            .role(UserRole.USER)
            .createdAt(LocalDateTime.now())
            .build();
    }
    
    public static Article createTestArticle() {
        return Article.builder()
            .id(DEFAULT_ARTICLE_ID)
            .slug("test-article")
            .title("Test Article")
            .description("Test Description")
            .body("Test body content with multiple words")
            .userId(DEFAULT_USER_ID)
            .readingTime(2)
            .isDeleted(false)
            .createdAt(LocalDateTime.now())
            .updatedAt(LocalDateTime.now())
            .build();
    }
    
    public static CreateArticleRequest createCreateArticleRequest() {
        return CreateArticleRequest.builder()
            .title("New Article")
            .description("New Description")
            .body("New body content")
            .tagList(Arrays.asList("Java", "Spring"))
            .build();
    }
}
```

### Assertion Standards
```java
@Test
void updateArticle_ValidUpdates_ReturnsUpdatedArticle() {
    // Arrange & Act
    Article result = articleService.updateArticle(articleId, updateRequest, userId);
    
    // Assert - Comprehensive validation
    assertAll("Updated article properties",
        () -> assertThat(result.getTitle()).isEqualTo(updateRequest.getTitle()),
        () -> assertThat(result.getDescription()).isEqualTo(updateRequest.getDescription()),
        () -> assertThat(result.getBody()).isEqualTo(updateRequest.getBody()),
        () -> assertThat(result.getUpdatedAt()).isAfter(originalArticle.getUpdatedAt()),
        () -> assertThat(result.getSlug()).isNotEqualTo(originalArticle.getSlug()),
        () -> assertThat(result.getUserId()).isEqualTo(originalArticle.getUserId()),
        () -> assertThat(result.getTags()).containsExactlyElementsOf(expectedTags)
    );
    
    // Verifications
    verify(repository).findById(articleId);
    verify(repository).save(any(Article.class));
    verifyNoMoreInteractions(repository);
}
```

## Integration Testing Standards

### API Integration Tests
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@TestMethodOrder(OrderAnnotation.class)
class ArticleApiIntegrationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private ArticleRepository articleRepository;
    
    private String jwtToken;
    private User testUser;
    
    @BeforeEach
    void setUp() {
        setupTestData();
        jwtToken = authenticateTestUser();
    }
    
    @Test
    @Order(1)
    @DisplayName("Should create article via API")
    void createArticle_ValidRequest_ReturnsCreatedArticle() {
        // Arrange
        CreateArticleRequest request = CreateArticleRequest.builder()
            .title("Integration Test Article")
            .description("Integration test description")
            .body("Integration test body with multiple words")
            .tagList(Arrays.asList("Integration", "Testing"))
            .build();
        
        HttpHeaders headers = new HttpHeaders();
        headers.setBearerAuth(jwtToken);
        HttpEntity<CreateArticleRequest> entity = new HttpEntity<>(request, headers);
        
        // Act
        ResponseEntity<ArticleResponse> response = restTemplate.postForEntity(
            "/api/articles", entity, ArticleResponse.class);
        
        // Assert
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(response.getBody().getArticle().getTitle()).isEqualTo(request.getTitle());
        assertThat(response.getBody().getArticle().getReadingTime()).isGreaterThan(0);
        
        // Verify database state
        Optional<Article> savedArticle = articleRepository.findBySlug(response.getBody().getArticle().getSlug());
        assertThat(savedArticle).isPresent();
        assertThat(savedArticle.get().getIsDeleted()).isFalse();
    }
    
    @Test
    @DisplayName("Should return 401 for unauthorized article creation")
    void createArticle_Unauthorized_Returns401() {
        // Arrange
        CreateArticleRequest request = TestDataHelper.createCreateArticleRequest();
        
        // Act
        ResponseEntity<ErrorResponse> response = restTemplate.postForEntity(
            "/api/articles", request, ErrorResponse.class);
        
        // Assert
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.UNAUTHORIZED);
        assertThat(response.getBody().getMessage()).contains("unauthorized");
    }
}
```

### Database Integration Tests
```java
@DataJpaTest
@TestPropertySource(properties = {
    "spring.jpa.hibernate.ddl-auto=create-drop",
    "spring.liquibase.enabled=false"
})
class ArticleRepositoryIntegrationTest {
    
    @Autowired
    private TestEntityManager entityManager;
    
    @Autowired
    private ArticleRepository articleRepository;
    
    @Test
    @DisplayName("Should find articles by user ID excluding deleted articles")
    void findByUserId_ExcludingDeleted_ReturnsActiveArticles() {
        // Arrange
        User user =TestDataHelper.createTestUser();
        entityManager.persistAndFlush(user);
        
        Article activeArticle = TestDataHelper.createTestArticle(user.getId());
        activeArticle.setIsDeleted(false);
        
        Article deletedArticle = TestDataHelper.createTestArticle(user.getId());
        deletedArticle.setIsDeleted(true);
        deletedArticle.setSlug("deleted-article");
        
        entityManager.persistAndFlush(activeArticle);
        entityManager.persistAndFlush(deletedArticle);
        
        // Act
        List<Article> result = articleRepository.findByUserIdAndIsDeletedFalseOrderByCreatedAtDesc(user.getId());
        
        // Assert
        assertThat(result).hasSize(1);
        assertThat(result.get(0).getId()).isEqualTo(activeArticle.getId());
        assertThat(result.get(0).getIsDeleted()).isFalse();
    }
    
    @Test
    @DisplayName("Should cascade soft delete to comments")
    void softDeleteArticle_ShouldCascadeToComments() {
        // Arrange
        Article article = TestDataHelper.createTestArticle();
        entityManager.persistAndFlush(article);
        
        Comment comment = Comment.builder()
            .id("comment-id")
            .articleId(article.getId())
            .userId("user-id")
            .body("Test comment")
            .createdAt(LocalDateTime.now())
            .isDeleted(false)
            .build();
        entityManager.persistAndFlush(comment);
        
        // Act
        articleRepository.softDelete(article.getId());
        entityManager.clear();
        
        // Assert
        Article deletedArticle = entityManager.find(Article.class, article.getId());
        assertThat(deletedArticle.getIsDeleted()).isTrue();
        
        List<Comment> comments = entityManager.createQuery(
            "SELECT c FROM Comment c WHERE c.articleId = :articleId AND c.isDeleted = false", Comment.class)
            .setParameter("articleId", article.getId())
            .getResultList();
        
        assertThat(comments).isEmpty();
    }
}
```

## End-to-End Testing Standards

### Playwright E2E Tests
```typescript
import { test, expect } from '@playwright/test';
import { testData } from '../fixtures/testData';

test.describe('Article Management E2E', () => {
  
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/login');
    await page.fill('[data-testid=email]', testData.users.standardUser.email);
    await page.fill('[data-testid=password]', testData.users.standardUser.password);
    await page.click('[data-testid=login-button]');
    await expect(page.locator('[data-testid=user-profile]')).toBeVisible();
  });

  test('should create and view article with reading time', async ({ page }) => {
    // Navigate to create article
    await page.click('[data-testid=New Article]');
    await expect(page).toHaveURL('/editor');

    // Fill article form
    await page.fill('[data-testid=article-title]', testData.articles.sampleArticle.title);
    await page.fill('[data-testid=article-description]', testData.articles.sampleArticle.description);
    await page.fill('[data-testid=article-body]', testData.articles.sampleArticle.body);
    
    // Add tags
    for (const tag of testData.articles.sampleArticle.tags) {
      await page.fill('[data-testid=tag-input]', tag);
      await page.press('[data-testid=tag-input]', 'Enter');
    }

    // Publish article
    await page.click('[data-testid=publish-article]');
    await expect(page.locator('[data-testid=article-title]')).toContainText(testData.articles.sampleArticle.title);
    
    // Verify reading time is displayed
    await expect(page.locator('[data-testid=reading-time]')).toBeVisible();
    
    // Verify tags are displayed
    for (const tag of testData.articles.sampleArticle.tags) {
      await expect(page.locator(`[data-testid=tag-${tag}]`)).toBeVisible();
    }
  });

  test('should soft delete article', async ({ page }) => {
    // Navigate to existing article
    await page.goto('/article/test-article-slug');
    
    // Verify article exists
    await expect(page.locator('[data-testid=article-title]')).toBeVisible();
    
    // Delete article
    await page.click('[data-testid=delete-article]');
    await page.click('[data-testid=confirm-delete]');
    
    // Verify redirect to home and article is not visible
    await expect(page).toHaveURL('/');
    await page.goto('/article/test-article-slug');
    await expect(page.locator('[data-testid=article-not-found]')).toBeVisible();
  });

  test('should update reading time cache', async ({ page }) => {
    // Monitor metrics endpoint
    const metricsPromise = page.waitForResponse('/actuator/prometheus');
    
    // Load article
    await page.goto('/article/test-article-slug');
    await expect(page.locator('[data-testid=reading-time]')).toBeVisible();
    
    // Verify metrics were recorded
    const metricsResponse = await metricsPromise;
    const metricsText = await metricsResponse.text();
    expect(metricsText).toContain('http_requests_total');
    expect(metricsText).toContain('api_hits');
  });
});
```

## Mutation Testing Standards

### Pitest Configuration
```xml
<plugin>
    <groupId>org.pitest</groupId>
    <artifactId>pitest-maven</artifactId>
    <version>1.11.0</version>
    <configuration>
        <targetClasses>
            <param>io.spring.core.**</param>
            <param>io.spring.application.**</param>
        </targetClasses>
        <targetTests>
            <param>io.spring.core.**</param>
            <param>io.spring.application.**</param>
        </targetTests>
        <coverageThreshold>95</coverageThreshold>
        <mutationThreshold>95</mutationThreshold>
        <timestampedReports>false</timestampedReports>
        <outputFormats>
            <outputFormat>HTML</outputFormat>
            <outputFormat>XML</outputFormat>
        </outputFormats>
        <excludedClasses>
            <param>io.spring.**.*DTO</param>
            <param>io.spring.**.*Config</param>
            <param>io.spring.**.*Exception</param>
        </excludedClasses>
    </configuration>
</plugin>
```

### Mutation Testing Best Practices
- **Coverage Threshold**: Minimum 95% mutation coverage
- **Surviving Mutants**: Investigate and eliminate all surviving mutants
- **Test Quality**: Focus on business logic critical paths
- **Regular Execution**: Run mutation tests in CI/CD pipeline
- **Exclusions**: Only exclude DTOs, configs, and truly trivial code

## Performance Testing Standards

### Load Testing Scenarios
```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureTestDatabase
class ArticleApiPerformanceTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Test
    @DisplayName("Should handle concurrent article creation")
    void createArticle_ConcurrentRequests_PerformsWithinLimits() {
        int threadCount = 50;
        int requestsPerThread = 10;
        CountDownLatch latch = new CountDownLatch(threadCount);
        ExecutorService executor = Executors.newFixedThreadPool(threadCount);
        AtomicInteger successCount = new AtomicInteger(0);
        
        for (int i = 0; i < threadCount; i++) {
            executor.submit(() -> {
                try {
                    for (int j = 0; j < requestsPerThread; j++) {
                        CreateArticleRequest request = TestDataHelper.createCreateArticleRequest();
                        ResponseEntity<ArticleResponse> response = restTemplate.postForEntity(
                            "/api/articles", request, ArticleResponse.class);
                        
                        if (response.getStatusCode() == HttpStatus.CREATED) {
                            successCount.incrementAndGet();
                        }
                    }
                } finally {
                    latch.countDown();
                }
            });
        }
        
        assertDoesNotThrow(() -> latch.await(30, TimeUnit.SECONDS));
        
        // Performance assertions
        assertThat(successCount.get()).isEqualTo(threadCount * requestsPerThread);
        // Add response time and throughput assertions
    }
}
```

## Test Environment Standards

### Test Configuration
```java
@TestConfiguration
@Profile("test")
public class TestConfig {
    
    @Bean
    @Primary
    public DataSource testDataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.H2)
            .setName("testdb")
            .addScript("schema-test.sql")
            .build();
    }
    
    @Bean
    public Battery powerSupply() {
        return new Battery(20.0, 100);
    }
}
```

### Test Data Management
```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = {TestApplication.class, TestConfig.class})
@Transactional
@Rollback
abstract class BaseIntegrationTest {
    
    @Autowired
    protected TestDataLoader testDataLoader;
    
    @BeforeEach
    void setUpTestData() {
        testDataLoader.loadBaseTestData();
    }
    
    @AfterEach
    void cleanupTestData() {
        testDataLoader.cleanupTestData();
    }
}
```

## Test Execution Standards

### Continuous Integration Testing
```yaml
# .github/workflows/test.yml
name: Test Suite

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 25
        uses: actions/setup-java@v3
        with:
          java-version: '25'
          distribution: 'temurin'
      - name: Run unit tests
        run: ./gradlew test
      - name: Generate test report
        run: ./gradlew jacocoTestReport
      - name: Run mutation tests
        run: ./gradlew pitest

  integration-tests:
    needs: unit-tests
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_USER: test
          POSTGRES_DB: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 25
        uses: actions/setup-java@v3
        with:
          java-version: '25'
          distribution: 'temurin'
      - name: Run integration tests
        run: ./gradlew integrationTest
        env:
          SPRING_PROFILES_ACTIVE: test
          DB_URL: jdbc:postgresql://localhost:5432/test

  e2e-tests:
    needs: integration-tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install Playwright
        run: npm ci && npx playwright install
      - name: Start application
        run: ./gradlew bootRun &
      - name: Wait for application
        run: timeout 60 bash -c 'until curl -f http://localhost:8080/actuator/health; do sleep 2; done'
      - name: Run E2E tests
        run: npx playwright test
      - name: Stop application
        run: pkill -f "spring-boot:run"
```

## Quality Gates and Standards

### Test Coverage Requirements
- **Unit Test Coverage**: Minimum 90% line coverage
- **Integration Test Coverage**: Minimum 80% API endpoint coverage
- **Mutation Testing**: Minimum 95% mutation score
- **E2E Test Coverage**: All critical user journeys covered

### Test Execution Standards
- **Fast Feedback**: Unit tests complete within 5 minutes
- **Comprehensive Validation**: Integration tests complete within 15 minutes
- **Realistic Scenarios**: E2E tests complete within 30 minutes
- **Parallel Execution**: Test suites run in parallel where possible

### Test Quality Standards
- **Deterministic**: Tests produce consistent results
- **Isolated**: Tests don't depend on external state
- **Maintainable**: Clear test structure and documentation
- **Valuable**: Tests validate business requirements and edge cases