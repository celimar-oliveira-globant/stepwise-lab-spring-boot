# Validation Tools

## Code Quality Validation Tools

### Static Analysis Tools
#### Spotless - Code Formatting
```gradle
// build.gradle
spotless {
    java {
        target project.fileTree(project.rootDir) {
            include '**/*.java'
            exclude 'build/generated/**/*.*', 'build/generated-examples/**/*.*'
        }
        googleJavaFormat()
        removeUnusedImports()
        trimTrailingWhitespace()
        endWithNewline()
    }
}

// CI Validation Task
task validateCodeFormat {
    dependsOn spotlessCheck
    description = 'Validates code formatting across the project'
}
```

#### Checkstyle - Code Style Validation
```gradle
checkstyle {
    toolVersion = '10.12.0'
    configFile = file("$rootDir/config/checkstyle/checkstyle.xml")
    maxWarnings = 0
    maxErrors = 0
}

checkstyleMain {
    source = 'src/main/java'
}

checkstyleTest {
    source = 'src/test/java'
}
```

**Checkstyle Configuration** (`config/checkstyle/checkstyle.xml`):
```xml
<?xml version="1.0"?>
<!DOCTYPE module PUBLIC
    "-//Checkstyle//DTD Checkstyle Configuration 1.3//EN"
    "https://checkstyle.org/dtds/configuration_1_3.dtd">

<module name="Checker">
    <property name="charset" value="UTF-8"/>
    <property name="severity" value="warning"/>
    <property name="fileExtensions" value="java, properties, xml"/>
    
    <module name="TreeWalker">
        <!-- Naming conventions -->
        <module name="ConstantName"/>
        <module name="LocalVariableName"/>
        <module name="MemberName"/>
        <module name="MethodName"/>
        <module name="ParameterName"/>
        <module name="TypeName"/>
        
        <!-- Code complexity -->
        <module name="CyclomaticComplexity">
            <property name="max" value="10"/>
        </module>
        <module name="NPathComplexity">
            <property name="max" value="200"/>
        </module>
        
        <!-- Design violations -->
        <module name="HideUtilityClassConstructor"/>
        <module name="InterfaceIsType"/>
        <module name="MutableException"/>
        
        <!-- Best practices -->
        <module name="FallThrough"/>
        <module name="MultipleVariableDeclarations"/>
        <module name="NestedIfDepth">
            <property name="max" value="3"/>
        </module>
        <module name="OneStatementPerLine"/>
        <module name="StringLiteralEquality"/>
        <module name="UnnecessaryParentheses"/>
    </module>
</module>
```

#### PMD - Source Code Analyzer
```gradle
pmd {
    toolVersion = '6.53.0'
    ruleSetFiles = files("$rootDir/config/pmd/ruleset.xml")
    ruleSets = []
    ignoreFailures = false
    consoleOutput = true
}

pmdMain {
    source = 'src/main/java'
}

pmdTest {
    source = 'src/test/java'
}
```

**PMD Ruleset** (`config/pmd/ruleset.xml`):
```xml
<?xml version="1.0"?>
<ruleset name="Custom Rules"
         xmlns="http://pmd.sourceforge.net/ruleset/2.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://pmd.sourceforge.net/ruleset/2.0.0
                           https://pmd.sourceforge.io/ruleset_2_0_0.xsd">
    
    <description>
        Custom PMD rules for the RealWorld Spring Boot application
    </description>
    
    <rule ref="category/java/bestpractices.xml" />
    <rule ref="category/java/codestyle.xml" />
    <rule ref="category/java/design.xml" />
    <rule ref="category/java/errorprone.xml" />
    <rule ref="category/java/performance.xml" />
    <rule ref="category/java/multithreading.xml" />
    
    <!-- Custom rules for this project -->
    <rule ref="category/java/design.xml/TooManyMethods">
        <properties>
            <property name="max" value="15"/>
        </properties>
    </rule>
    
    <rule ref="category/java/codestyle.xml/LongVariable">
        <properties>
            <property name="max" value="30"/>
        </properties>
    </rule>
</ruleset>
```

## Security Validation Tools

### OWASP Dependency Check
```gradle
dependencyCheck {
    failBuildOnCVSS = 7.0
    suppressionFile = 'dependency-check-suppressions.xml'
    analyzedTypes = ['jar', 'war', 'ear', 'zip']
    formats = ['HTML', 'XML', 'JSON', 'CSV', 'sarif']
}

dependencyCheckAnalyze.dependsOn test
check.dependsOn dependencyCheckAnalyze
```

### Trivy - Container Security Scanner
```bash
#!/bin/bash
# scripts/security-scan.sh

echo "Running security vulnerability scans..."

# Build Docker image
echo "Building Docker image..."
docker build -t realworld-app:latest .

# Scan with Trivy
echo "Scanning Docker image with Trivy..."
trivy image realworld-app:latest

# Scan dependencies with OWASP
echo "Scanning dependencies with OWASP..."
./gradlew dependencyCheckAnalyze

# Run Snyk if available
if command -v snyk &> /dev/null; then
    echo "Running Snyk security scan..."
    snyk test --all-projects
fi

echo "Security scan completed."
```

### SonarQube Integration
```gradle
plugins {
    id "org.sonarqube" version "4.2.1.3168"
}

sonarqube {
    properties {
        property "sonar.projectKey", "spring-boot-realworld-example-app"
        property "sonar.organization", "your-github-username"
        property "sonar.host.url", "https://sonarcloud.io"
        property "sonar.login", System.getenv("SONAR_TOKEN")
        
        // Coverage exclusions
        property "sonar.coverage.exclusions", 
            "**/dto/**,**/config/**,**/exception/**,**/*Application.java"
        
        // Quality gates
        property "sonar.qualitygate.wait", true
    }
}

// SonarQube runs after tests
tasks.sonarqube.dependsOn test, jacocoTestReport, pitest
```

## Test Quality Validation Tools

### Mutation Testing with Pitest
```gradle
pitest {
    targetClasses = ['io.spring.core.**', 'io.spring.application.**']
    targetTests = ['io.spring.core.**', 'io.spring.application.**']
    outputFormats = ['HTML', 'XML']
    timestampedReports = false
    mutationThreshold = 95
    coverageThreshold = 95
    
    excludedClasses = [
        'io.spring.**.*DTO',
        'io.spring.**.*Config',
        'io.spring.**.*Exception',
        'io.spring.**.*Controller'
    ]
    
    exportPoints = [
        'io.spring.core.article.ArticleService.createArticle'
    ]
    
    mutationEngines = ['gregor']
    
    features = ['FLUENCY', 'STRONGER']
}

// Generate pitest report in CI
task pitestReport {
    dependsOn pitest
    description = 'Generate and validate mutation testing report'
    
    doLast {
        def report = file("${buildDir}/reports/pitest/mutations.xml")
        if (report.exists()) {
            def xml = new XmlParser().parse(report)
            def mutationScore = xml.@mutationScore.toDouble()
            
            if (mutationScore < 95.0) {
                throw new GradleException("Mutation test coverage ${mutationScore}% is below required 95%")
            }
            
            println "Mutation test coverage: ${mutationScore}% - PASSED"
        } else {
            throw new GradleException("Mutation test report not found")
        }
    }
}
```

### Test Coverage Validation
```gradle
jacoco {
    toolVersion = "0.8.8"
}

jacocoTestReport {
    dependsOn test
    
    reports {
        xml.required = true
        html.required = true
        
        // Generate detailed report
        xml.destination file("${buildDir}/reports/jacoco/test/jacocoTestReport.xml")
        html.destination file("${buildDir}/reports/jacoco/html")
    }
    
    afterEvaluate {
        classDirectories.setFrom(files(classDirectories.files.collect {
            fileTree(dir: it, exclude: [
                '**/*DTO.class',
                '**/*Config.class',
                '**/*Exception.class',
                '**/*Application.class'
            ])
        }))
    }
}

// Enforce coverage thresholds
task validateCoverage {
    dependsOn jacocoTestReport
    description = 'Validate test coverage meets minimum thresholds'
    
    doLast {
        def report = file("${buildDir}/reports/jacoco/test/jacocoTestReport.xml")
        if (!report.exists()) {
            throw new GradleException("JaCoCo report not found")
        }
        
        def xml = new XmlParser().parse(report)
        def counterList = xml.counter.findAll { it.'@type' == 'LINE' }
        
        if (counterList.isEmpty()) {
            throw new GradleException("No line coverage found in JaCoCo report")
        }
        
        def covered = counterList[0].'@covered' as double
        def missed = counterList[0].'@missed' as double
        def total = covered + missed
        def coverage = (covered / total) * 100
        
        println "Test coverage: ${coverage.round(2)}%"
        
        if (coverage < 90.0) {
            throw new GradleException("Test coverage ${coverage.round(2)}% is below required 90%")
        }
    }
}
```

## API Contract Validation

### OpenAPI Validation
```gradle
springdoc {
    apiDocsUrl = "/v3/api-docs"
    swaggerUiUrl = "/swagger-ui.html"
    
    // Validate against OpenAPI spec
    validateSpec = true
    displayDocExtension = true
}

task validateOpenApi {
    description = 'Validate OpenAPI specification'
    
    doLast {
        def apiUrl = "http://localhost:8080${springdoc.apiDocsUrl}"
        def specUrl = "http://localhost:8080${springdoc.swaggerUiUrl}.json"
        
        // Run swagger-codegen to validate spec
        exec {
            commandLine 'curl', '-f', specUrl
            ignoreExitValue = false
        }
        
        // Validate spec using swagger-codegen
        exec {
            commandLine 'docker', 'run', '--rm', 
                '-v', "${projectDir}:/local",
                'swaggerapi/swagger-codegen-cli',
                'generate', '-i', specUrl, '-l', 'openapi', '-o', '/local/temp'
        }
        
        // Clean up
        file('temp').deleteDir()
        
        println 'OpenAPI specification validation: PASSED'
    }
}
```

### API Contract Testing
```java
@ExtendWith(SpringExtension.class)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = {
    "springdoc.api-docs.enabled=true"
})
class ApiContractValidationTest {
    
    @Autowired
    private TestRestTemplate restTemplate;
    
    @Value("${local.server.port}")
    private int port;
    
    @Autowired
    private ObjectMapper objectMapper;
    
    @Test
    @DisplayName("Should conform to OpenAPI specification")
    void validateApiContract() throws Exception {
        // Get OpenAPI spec
        ResponseEntity<String> specResponse = restTemplate.getForEntity(
            "/v3/api-docs", String.class);
        
        assertEquals(HttpStatus.OK, specResponse.getStatusCode());
        
        // Parse spec
        JsonNode spec = objectMapper.readTree(specResponse.getBody());
        
        // Validate required paths exist
        assertTrue(spec.has("paths"));
        JsonNode paths = spec.get("paths");
        
        // Validate article endpoints
        assertTrue(paths.has("/api/articles"));
        assertTrue(paths.has("/api/articles/{slug}"));
        
        // Validate user endpoints
        assertTrue(paths.has("/api/users/login"));
        assertTrue(paths.has("/api/users"));
        assertTrue(paths.has("/api/user"));
        
        // Validate schema definitions
        assertTrue(spec.has("components"));
        assertTrue(spec.get("components").has("schemas"));
    }
    
    @ParameterizedTest
    @ValueSource(strings = {
        "/api/articles",
        "/api/tags",
        "/api/users/login",
        "/api/articles/test-article"
    })
    @DisplayName("Should have consistent response format")
    void validateResponseStructure(String endpoint) {
        try {
            ResponseEntity<String> response = restTemplate.getForEntity(endpoint, String.class);
            
            // Skip 401/404 responses for structure validation
            if (response.getStatusCode() == HttpStatus.UNAUTHORIZED || 
                response.getStatusCode() == HttpStatus.NOT_FOUND) {
                return;
            }
            
            assertEquals(HttpStatus.OK, response.getStatusCode());
            
            // Parse response
            JsonNode responseJson = objectMapper.readTree(response.getBody());
            
            // Validate JSON structure (no unhandled exceptions)
            assertFalse(responseJson.has("error"));
            assertFalse(responseJson.has("exception"));
            assertFalse(responseJson.has("message"));
            
        } catch (Exception e) {
            fail("Endpoint " + endpoint + " failed with exception: " + e.getMessage());
        }
    }
}
```

## Performance Validation Tools

### JMeter Performance Testing
```bash
#!/bin/bash
# scripts/performance-test.sh

JMeter_HOME="/opt/apache-jmeter-5.6"
TEST_PLAN="performance-tests/api-load-test.jmx"
RESULTS_DIR="performance-results"

# Create results directory
mkdir -p $RESULTS_DIR

echo "Running performance tests..."

# Run performance test
$JMeter_HOME/bin/jmeter -n -t $TEST_PLAN -l $RESULTS_DIR/results.jtl -e -o $RESULTS_DIR/report

# Parse results and enforce thresholds
python scripts/analyze-performance.py $RESULTS_DIR/results.jtl

echo "Performance tests completed. Report available in $RESULTS_DIR/report/"
```

**Performance Analysis** (`scripts/analyze-performance.py`):
```python
#!/usr/bin/env python3

import sys
import xml.etree.ElementTree as ET

def analyze_performance(jtl_file):
    tree = ET.parse(jtl_file)
    root = tree.getroot()
    
    # Define performance thresholds
    THRESHOLDS = {
        'response_time_95pct': 2000,  # 95th percentile < 2 seconds
        'response_time_90pct': 1000,  # 90th percentile < 1 second
        'error_rate': 0.01,           # Error rate < 1%
        'throughput_min': 100         # Minimum 100 TPS
    }
    
    # Parse results
    samples = root.findall('.//httpSample')
    
    response_times = []
    errors = 0
    total_time = 0
    
    for sample in samples:
        timestamp = int(sample.get('ts'))
        elapsed = int(sample.get('t'))
        success = sample.get('s') == 'true'
        
        response_times.append(elapsed)
        total_time += elapsed
        
        if not success:
            errors += 1
    
    total_samples = len(samples)
    if total_samples == 0:
        print("ERROR: No performance samples found")
        return 1
    
    # Calculate metrics
    response_times.sort()
    error_rate = errors / total_samples
    
    percentiles = {
        '90': response_times[int(len(response_times) * 0.9)],
        '95': response_times[int(len(response_times) * 0.95)]
    }
    
    total_duration = (int(samples[-1].get('ts')) - int(samples[0].get('ts'))) / 1000
    throughput = total_samples / total_duration if total_duration > 0 else 0
    
    print(f"Performance Analysis Results:")
    print(f"  Total Requests: {total_samples}")
    print(f"  Error Rate: {error_rate:.2%}")
    print(f"  90th Percentile: {percentiles['90']}ms")
    print(f"  95th Percentile: {percentiles['95']}ms")
    print(f"  Throughput: {throughput:.2f} TPS")
    
    # Validate against thresholds
    failed_checks = []
    
    if error_rate > THRESHOLDS['error_rate']:
        failed_checks.append(f"Error rate {error_rate:.2%} exceeds threshold {THRESHOLDS['error_rate']:.2%}")
    
    if percentiles['95'] > THRESHOLDS['response_time_95pct']:
        failed_checks.append(f"95th percentile {percentiles['95']}ms exceeds threshold {THRESHOLDS['response_time_95pct']}ms")
    
    if percentiles['90'] > THRESHOLDS['response_time_90pct']:
        failed_checks.append(f"90th percentile {percentiles['90']}ms exceeds threshold {THRESHOLDS['response_time_90pct']}ms")
    
    if throughput < THRESHOLDS['throughput_min']:
        failed_checks.append(f"Throughput {throughput:.2f} TPS below threshold {THRESHOLDS['throughput_min']} TPS")
    
    if failed_checks:
        print("\nPerformance Test FAILED:")
        for check in failed_checks:
            print(f"  - {check}")
        return 1
    else:
        print("\nPerformance Test PASSED")
        return 0

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python analyze-performance.py <jtl-file>")
        sys.exit(1)
    
    sys.exit(analyze_performance(sys.argv[1]))
```

## CI/CD Validation Pipeline

### GitHub Actions Workflow
```yaml
# .github/workflows/validation.yml
name: Code Quality and Security Validation

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  code-quality:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up JDK 25
      uses: actions/setup-java@v3
      with:
        java-version: '25'
        distribution: 'temurin'
    
    - name: Cache Gradle packages
      uses: actions/cache@v3
      with:
        path: |
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
        restore-keys: |
          ${{ runner.os }}-gradle-
    
    - name: Run formatting check
      run: ./gradlew spotlessCheck
    
    - name: Run static analysis
      run: ./gradlew checkstyleMain checkstyleTest pmdMain pmdTest
    
    - name: Run unit tests
      run: ./gradlew test
    
    - name: Generate test report
      run: ./gradlew jacocoTestReport
    
    - name: Validate test coverage
      run: ./gradlew validateCoverage
    
    - name: Run mutation testing
      run: ./gradlew pitest pitestReport
    
    - name: Run dependency vulnerability check
      run: ./gradlew dependencyCheckAnalyze
    
    - name: Run SonarQube analysis
      run: ./gradlew sonarqube
      env:
        SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    
    - name: Upload test results
      uses: actions/upload-artifact@v3
      if: always()
      with:
        name: test-results
        path: |
          build/reports/
          build/reports/pitest/
          build/reports/jacoco/
          build/repositories/

  security-scan:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Build Docker image
      run: docker build -t realworld-app:latest .
    
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: 'realworld-app:latest'
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: Upload Trivy scan results
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'trivy-results.sarif'
    
    - name: Run Snyk security scan
      run: |
        npm install -g snyk
        snyk test --all-projects --sarif-file-output=snyk-results.sarif
      env:
        SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
    
    - name: Upload Snyk scan results
      uses: github/codeql-action/upload-sarif@v2
      with:
        sarif_file: 'snyk-results.sarif'

  performance-validation:
    runs-on: ubuntu-latest
    needs: code-quality
    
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
    
    - name: Start application
      run: |
        ./gradlew bootRun &
        sleep 30
      env:
        SPRING_PROFILES_ACTIVE: test
        DB_URL: jdbc:postgresql://localhost:5432/test
    
    - name: Wait for application
      run: timeout 60 bash -c 'until curl -f http://localhost:8080/actuator/health; do sleep 2; done'
    
    - name: Install JMeter
      run: |
        wget https://downloads.apache.org//jmeter/binaries/apache-jmeter-5.6.tgz
        tar -xzf apache-jmeter-5.6.tgz
    
    - name: Run performance tests
      run: ./scripts/performance-test.sh
    
    - name: Stop application
      run: pkill -f "spring-boot:run"
    
    - name: Upload performance report
      uses: actions/upload-artifact@v3
      with:
        name: performance-report
        path: performance-results/
```

## Validation Automation Scripts

### Pre-commit Hooks
```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Running pre-commit validation..."

# Check code formatting
echo "Checking code formatting..."
if ! ./gradlew spotlessCheck > /dev/null 2>&1; then
    echo "Code formatting issues found. Running auto-format..."
    ./gradlew spotlessApply
    echo "Code has been auto-formatted. Please review and commit again."
    exit 1
fi

# Run static analysis
echo "Running static analysis..."
if ! ./gradlew check > /dev/null 2>&1; then
    echo "Static analysis issues found. Please fix before committing."
    ./gradlew check
    exit 1
fi

# Run unit tests
echo "Running unit tests..."
if ! ./gradlew test > /dev/null 2>&1; then
    echo "Unit tests failed. Please fix before committing."
    ./gradlew test
    exit 1
fi

echo "Pre-commit validation passed."
```