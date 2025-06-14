## Java Coding Convention

> **Goal**: Ensure clean, consistent, and maintainable code across the team

> **Reference**: [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html), [Spring Code Style](https://github.com/spring-projects/spring-framework/wiki/Code-Style)

---

### Naming Conventions

| Element  | Format       | Example             |
| -------- | ------------ | ------------------- |
| Class    | PascalCase   | `UserService`       |
| Method   | camelCase    | `processOrder()`    |
| Variable | camelCase    | `userRepository`    |
| Constant | UPPER\_SNAKE | `MAX_RETRY_COUNT`   |
| Package  | lowercase    | `com.example.order` |

---

### Spring-Specific Practices

| Area          | Best Practice                               |
| ------------- | ------------------------------------------- |
| DI            | Use constructor injection                   |
| Controller    | Only handle HTTP requests, no logic         |
| DTOs          | Use for I/O, avoid exposing entities        |
| Exception     | Use `@ControllerAdvice` for global handling |
| Tests         | Use JUnit 5 + Mockito                       |
| Configuration | Externalize to `application.yml`            |

---

### Checklist Before Committing

* [ ] Code is formatted and clean
* [ ] No logic in controller
* [ ] Proper layer separation (Controller → Service → Repo)
* [ ] Tests are written and pass
* [ ] Follows naming + style conventions

---

### Recommended Structure

```text
src/main/java/com/example/project/
├── config/          # Spring configuration classes (e.g., CORS, Swagger)
├── controller/      # REST controllers
├── dto/             # Request and response DTOs
├── entity/          # JPA entities
├── exception/       # Custom exceptions and global handlers
├── repository/      # Spring Data JPA repositories
├── security/        # Security config (filters, JWT, UserDetails, etc.)
├── service/         # Business logic and interfaces
├── util/            # Utility/helper classes
```

---

### Help

* Refer to this page or official guides
* Ask CODEOWNERS if unsure

---
