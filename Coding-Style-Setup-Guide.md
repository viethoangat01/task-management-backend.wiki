---

## Coding Style Setup Guide — Google Java Style (IntelliJ)

This guide outlines how to configure your IntelliJ IDEA to follow the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) using the `intellij-java-google-style.xml` file for our Spring Boot project.

### Why Follow a Coding Style?

* ✅ Ensures **consistent code formatting** across the team
* 🔍 Improves **code readability** and maintainability
* 👥 Minimizes unnecessary diffs in pull requests
* 🚀 Enables smoother collaboration and faster onboarding

---

### Required File

Download the coding style config file below and place it in a known location (e.g., project root or a shared config repo):

> [`intellij-java-google-style.xml`](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml)

Or clone the official repo:

```bash
wget https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml
```

---

### How to Import in IntelliJ IDEA

> This works with both **Community** and **Ultimate** editions.

1. Open IntelliJ IDEA

2. Go to **Preferences** (macOS) or **Settings** (Windows/Linux):

   * `IntelliJ IDEA → Preferences` (⌘ + ,)
   * `File → Settings` (Ctrl + Alt + S)

3. Navigate to:
   `Editor → Code Style → Java`

4. Click on the gear icon ⚙ in the top-right corner >
   `Import Scheme → IntelliJ IDEA code style XML`

5. Select the downloaded file `intellij-java-google-style.xml`

6. Confirm and apply:
   Set it as the **project default**

---

### Optional: Enable Format on Save

To ensure consistent formatting automatically:

1. Go to `Preferences / Settings → Tools → Actions on Save`
2. Enable:

   * "Reformat code"
   * "Optimize imports"
   * (Optional) Enable **"Run code cleanup"**

---

### Developer Guidelines

* Always format your code before committing:

  * Mac: `⌥ + ⌘ + L`
  * Win/Linux: `Ctrl + Alt + L`
* Run `Reformat Code` before every Pull Request
* Do **not** commit code that doesn't follow the style guide

---

### ❓ Need Help?

If you encounter any issues with formatting or setup:

* Check the official [Google Style Guide](https://google.github.io/styleguide/javaguide.html)
* Contact the **Tech Lead** or **Code Owner** listed in the `CODEOWNERS` file

---