## Branch & Commit Message Convention

> Applies to: All team members

> Purpose: Ensure consistency, traceability, and clean Git history

> Task ID: Use **GitHub Issue number** (e.g. `#45`)

---

### Branch Naming Convention

Follow this format:

```
<type>/<task-id>-<short-description>
```

#### Examples:

| Type       | Branch Name                         |
| ---------- | ----------------------------------- |
| `feature`  | `feature/123-user-login`       |
| `bugfix`   | `bugfix/145-fix-token-refresh` |
| `refactor` | `refactor/88-optimize-query`   |

> Use lowercase, hyphen-separated words for readability

> All changes must be submitted via Pull Requests

> Direct commit to `main` or `develop` is not allowed

---

### Accepted Branch `<type>`

| Type       | Usage Example               |                                 |
| ---------- | --------------------------- | ------------------------------- |
| `feature`  | New feature implementation  | `feature/99-user-authentication`   |
| `bugfix`   | Fixing a bug                | `bugfix/98-fix-login-crash`        |
| `hotfix`   | Urgent production fix       | `hotfix/97-fix-prod-nullpointer`   |
| `refactor` | Code structure improvements | `refactor/96-user-service-cleanup` |
| `chore`    | Non-functional changes      | `chore/95-update-readme`           |
| `test`     | Adding or updating tests    | `test/94-add-user-service-tests`   |

---

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) with task ID included.

#### Format:

```
<type>(optional-scope): #<task-id> <short-summary> 

[optional body]

[optional footer]
```

#### Examples:

```
feat(auth): #123 implement JWT-based login 
fix(user): #45 prevent NPE on null email 
docs(readme): #200 update setup guide 
refactor(service): #88 split method for readability 
```

> Use `#45` for GitHub issues

> Keep summary in **present tense**, max 50 chars

> Do not end with a period

> Wrap the body at 72 characters if included

---

### Accepted Commit `<type>`

| Type       | Use for...                             |
| ---------- | -------------------------------------- |
| `feat`     | New feature                            |
| `fix`      | Bug fix                                |
| `docs`     | Documentation changes                  |
| `style`    | Code formatting only (no logic change) |
| `refactor` | Refactoring without functional changes |
| `test`     | Adding/modifying tests                 |
| `chore`    | Build scripts, configs, minor chores   |
| `perf`     | Performance improvements               |
| `build`    | Build system changes                   |
| `ci`       | CI/CD pipeline updates                 |
| `revert`   | Revert a previous commit               |

---

### Sample Workflow

#### 1. Create branch:

```bash
git checkout -b feature/123-user-login
```

#### 2. Commit changes:

```bash
git commit -m "feat(auth): #123 implement login API"
```

#### 3. Create Pull Request:

> Title: `feat: #123 implement login API`

> Target: `develop`

---

### Branch Protection

| Branch    | Rule                     |
| --------- | ------------------------ |
| `main`    | Protected, PR + review   |
| `develop` | Protected, PR + review   |
| others    | Follow naming convention |
