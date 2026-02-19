# Learning

This project demonstrates small examples in Java/Spring Boot and includes:
- An `S3Service` that can create an S3 bucket using AWS SDK v2
- A refactored `StreamsExamples.countVowels(String)` method
- Cucumber BDD tests that exercise the vowel-counting logic

Prerequisites
- Java 17 JDK installed
- Apache Maven installed and on PATH (mvn command) to build and run tests
- Optional: AWS credentials configured (~/.aws/credentials or environment variables) to use S3 operations

Run tests (Windows cmd.exe)

```bat
cd /d "D:\Apps\Java Programs\Learning\Learning"
mvn test
```

If Maven is not available in your environment, install it or run the project in an IDE (Eclipse/IntelliJ) that can download dependencies.

Run the app and create an S3 bucket (will only run when env vars are set):

```bat
set CREATE_S3_BUCKET=true
set S3_BUCKET_NAME=my-unique-bucket-name-12345
REM Ensure AWS credentials are available via environment or ~/.aws/credentials
mvn -DskipTests package
java -jar target\Learning-0.0.1-SNAPSHOT.jar
```

Notes on environment/IDE warnings
- If your IDE shows XML errors about downloading resources or missing artifacts, it typically means the IDE cannot download external schemas or Maven hasn't fetched dependencies. Running `mvn` locally will populate the Maven repository and resolve those warnings.
- The Cucumber dependencies are test-scoped; they won't affect production code.

Next steps (optional)
- Add unit tests for `S3Service` using LocalStack or Mockito to avoid hitting real AWS in CI
- Add integration tests for S3 file upload/read
- Improve error handling and resource lifecycle for `S3Service` (e.g., close S3Client)

If you want, I can try to run `mvn test` here — but the environment currently doesn't have Maven installed. If you install Maven or want me to run the commands locally, tell me and I'll run them and fix any failing tests."