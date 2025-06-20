**Base Structure:**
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

**Package Responsibilities:**
| Package           | Description                                                                                |
| ----------------- | ------------------------------------------------------------------------------------------ |
| `config`          | Contains global application configurations (e.g., CORS, Swagger, Beans, etc.)              |
| `config.aop`      | Handles aspect-oriented programming (AOP) logic such as logging, auditing, and profiling   |
| `controller`      | Defines REST API endpoints (exposes application functionalities to clients)                |
| `entity`          | JPA entity classes mapped to database tables                                               |
| `exception`       | Global exception handler and custom exceptions for centralized error processing            |
| `model.constant`  | Constants and enums (e.g., roles, status codes, priorities)                                |
| `model.dto`       | Data Transfer Objects used for receiving requests and returning responses                  |
| `model.exception` | Response DTOs specifically designed for error representation (used in exception handling)  |
| `model.vo`        | View Objects — simplified or transformed data structures used in API responses or UI views |
| `repository`      | Spring Data JPA repositories for data access (CRUD, query methods)                         |
| `security`        | Contains JWT authentication, token filter, entry point, and security configurations        |
| `service`         | Business logic layer: service interfaces and their implementations                         |
| `util`            | Utility classes and helper methods (e.g., validation, formatting, converters)              |
