# Entity Relationship Diagram Design
- <img width="847" alt="image" src="https://github.com/user-attachments/assets/80c6ba8f-bed8-42ba-a4ac-1c16df3a724c" />

- Link to ERD Source File: https://drive.google.com/file/d/1w3R4XdvJpS9NXa7n-T1uBzw_Vi_TYMjO/view?usp=sharing

# Entity Attributes
## 1. **User**

Represents a user of the system (can be Admin, Member, etc.)

| Field       | Type     | Description                  |
| ----------- | -------- | ---------------------------- |
| `id`        | Long     | Primary Key                  |
| `name`      | String   | Full name                    |
| `email`     | String   | Unique login email           |
| `password`  | String   | Hashed password              |
| `role`      | Enum     | Role: `ADMIN`, `MEMBER`      |
| `createdAt` | DateTime | When the user was registered |
| `updatedAt` | DateTime | Last profile update          |

---

## 2. **Project**

A collection of related tasks, usually shared by multiple users.

| Field         | Type      | Description                         |
| ------------- | --------- | ----------------------------------- |
| `id`          | Long      | Primary Key                         |
| `name`        | String    | Project title                       |
| `description` | String    | Project details                     |
| `startDate`   | Date      | Project start date                  |
| `endDate`     | Date      | Project deadline                    |
| `ownerId`     | Long (FK) | Reference to `User` (Project Owner) |
| `createdAt`   | DateTime  | When the project was created        |

**Relationship:**

* `User` 1\:N `Project` (a user owns many projects)
* `Project` N\:N `User` (project members)

---

## 3. **Task**

Represents a task to be completed under a project.

| Field         | Type      | Description                      |
| ------------- | --------- | -------------------------------- |
| `id`          | Long      | Primary Key                      |
| `title`       | String    | Short title of the task          |
| `description` | String    | Details of the task              |
| `status`      | Enum      | `TODO`, `IN_PROGRESS`, `DONE`    |
| `priority`    | Enum      | `LOW`, `MEDIUM`, `HIGH`          |
| `dueDate`     | Date      | Deadline                         |
| `projectId`   | Long (FK) | Reference to `Project`           |
| `assigneeId`  | Long (FK) | Reference to `User` (task owner) |
| `createdAt`   | DateTime  | Creation timestamp               |
| `updatedAt`   | DateTime  | Last modified timestamp          |

**Relationship:**

* `Project` 1\:N `Task`
* `User` 1\:N `Task` (assignee)

---

## 4. **Comment**

Used to comment on a task (collaboration).

| Field       | Type      | Description               |
| ----------- | --------- | ------------------------- |
| `id`        | Long      | Primary Key               |
| `taskId`    | Long (FK) | Related Task              |
| `userId`    | Long (FK) | Comment author            |
| `content`   | String    | The comment content       |
| `createdAt` | DateTime  | When the comment was made |

**Relationship:**

* `Task` 1\:N `Comment`
* `User` 1\:N `Comment`

---

## 5. **ProjectMember** (Join Table for N\:N)

Tracks users assigned to projects.

| Field       | Type      | Description                      |
| ----------- | --------- | -------------------------------- |
| `id`        | Long      | Primary Key                      |
| `userId`    | Long (FK) | Reference to `User`              |
| `projectId` | Long (FK) | Reference to `Project`           |
| `role`      | Enum      | `PROJECT_MANAGER`, `MEMBER`      |
| `joinedAt`  | DateTime  | When the user joined the project |

**Relationship:**

* `User` N\:N `Project` via `ProjectMember`

---
