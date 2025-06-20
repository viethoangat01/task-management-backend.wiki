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

```
com.personal.taskmanagement
├── config
│   └── aop
├── controller
├── entity
├── model
│   ├── constant
│   ├── dto
│   ├── exception
│   └── vo
├── repository
├── security
├── service
├── util
└── TaskManagementApplication.java

```
---

### Help

* Refer to this page or official guides
* Ask CODEOWNERS if unsure

---
