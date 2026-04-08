# AGENTS.md - en Blueprint Project

## Project Type
- **Language**: Java 21
- **Build**: Gradle (wrapper: `gradlew`)
- **Framework**: Spring Boot 3.5.14-SNAPSHOT

## Build Commands

```bash
./gradlew build          # Build project
./gradlew test           # Run tests
./gradlew bootRun       # Run application
./gradlew bootJar       # Package as JAR
```

## Project Structure

```
src/main/java/open/kind/enBlueprint/
├── EnBlueprintApplication.java    # Main entrypoint
└── [packages]                    # Add new code here

src/test/java/open/kind/enBlueprint/
└── [packages]                   # Add tests here
```

## Dependencies
| Starter | Purpose |
|----------|---------|
| spring-boot-starter-web | REST API |
| spring-boot-starter-webflux | Reactive |
| spring-boot-starter-data-jpa | Database |
| spring-boot-starter-data-redis | Redis |
| spring-boot-starter-validation | Validation |

## Database
- **Runtime**: MySQL (mysql-connector-j)

## Key Conventions
- Package root: `open.kind.enBlueprint`
- Spring Boot application class: `@SpringBootApplication`
- Tests: JUnit Platform (`useJUnitPlatform()`)

## Notes
- Gradle wrapper is executable (`chmod +x gradlew`)
- Spring snapshot repo required: `https://repo.spring.io/snapshot`
- DevTools enabled (developmentOnly)