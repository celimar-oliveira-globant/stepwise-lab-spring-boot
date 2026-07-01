
Java
Migrate MyBatis to Spring Data/JPA/Hibernate
Migrate to Java 25
Migrate to Spring Boot 4.0.3
Migrate to Gradle 9.3.1 or newer with no deprecation warnings
Introduce record types when possible
Add the feature of soft delete, change the delete behaviour to use a is_deleted flag
Add a feature to estimate article reading time based on word count eg 200 words per minute
Add a feature to cache the reading time of articles and lazy update data on read for articles with no information

General
Tracking of issues using github issues, templates integrated with repositories, definition of ready and definition of done documented per repo adjusted to team preferences
Create issues before working, reference changes to repo to issues
Create integration tests for the current contract
Containerize using docker and compose
Test with Playwright
Update to the most recent version of the framework
Document current API contract with OpenAPI/Swagger
Add Stryker, Pitest or similar mutation test, cover to 95%
Add integration tests
Not necessarily in that order
User Conventional Commits for all commits
Code and commits with Coda
Add integration tests
Add end-to-endend to end tests
A branch with functional tests broken and a branch with the functional test working using Playwright
Add LGTM stack into Composecompose, validate each artifact has a counter metric on each endpoint that increases by one for each call, a log for startup and when exiting the app and traces are enabled.
Python script start the app in Docker and validate the startup log and exit log work.
Document prompts for each step, document skills used or needed, comment with others
