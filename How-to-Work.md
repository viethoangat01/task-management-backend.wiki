
# How to Work with GitHub Project Tasks

> This document explains the standard workflow for managing and progressing tasks within our GitHub Project Kanban board. Following this ensures consistency, visibility, and traceability across the team.

---

## Project Workflow Stages

We use the following Kanban columns:

| Status        | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| `To Do`       | Tasks that are approved and ready to be worked on            |
| `In Progress` | Tasks currently being implemented by a team member           |
| `Code Review` | Code has been pushed and is under peer review (via PR)       |
| `Done`        | Task is complete and merged into the main development branch |

---

## Task Workflow – Step-by-Step

### 1. Pick a Task from `To Do`

* Choose a task that is assigned to you or unassigned but within your domain.
* If not assigned, leave a comment and inform the tech lead before claiming.

### 2. Move Task to `In Progress`

* Go to GitHub Project Board.
* Drag the task from `To Do` to `In Progress`.
* Assign yourself as the **Assignee** in the GitHub Issue.
* Link the task to the correct **Milestone** if not already linked.

> Tip: You can do this directly from the Project Board or inside the Issue via the right-hand sidebar.

### 3. Create a Branch

Follow our branch naming convention:

```
<type>/<task-id>-<short-description>
e.g. feature/123-login-api
```

> Use GitHub Issue number (`#45`).

### 4. Commit with Proper Message

Commit message format:

```
<type>(scope): #task-id short description
```

Example:

```
feat(auth): #45 implement login API 
```

### 5. Push Code & Create Pull Request

* Open a Pull Request (PR) to merge your feature branch into `develop` (or target branch).
* Use the task ID in the PR title and description.
* Link the PR to the GitHub Issue using `Fixes #45`.
* Add appropriate reviewers.

### 6. Move Task to `Code Review`

Once the PR is created:

* Move the task to `Code Review`.
* Keep track of comments and address all requested changes.

### 7. Move Task to `Done`

After the PR is approved and merged:

* Move the task to `Done`.
* Confirm the related Issue is closed automatically (if not, close it manually).
* Make sure all deliverables (code/docs/test cases) are committed.

---

## Milestone Tracking

* Every task **must** be associated with a Milestone.
* Milestones represent feature sprints, modules, or short-term releases (e.g., `ERD Design`, `v1.0 - Auth Module`).
* Always check due dates and priorities before picking tasks.

---

## Task Example

| Task                           | Action                                                                                                         |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Task: `Design ERD for Project` | Move to `In Progress` → Upload `.dbml` file → PR with diagram → Move to `Code Review` → Merge → Move to `Done` |

---

## Best Practices

* Keep task status updated daily.
* Keep commits small and meaningful.
* Use draft PRs if work is still ongoing but needs early feedback.
* Link everything: issues ↔ branches ↔ pull requests ↔ milestones.
