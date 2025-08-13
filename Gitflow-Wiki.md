
# Git Workflow Strategy (GitFlow Model)

> A structured Git branching strategy designed to streamline team collaboration, release management, and CI/CD integration.

---

## Overview Diagram

![GitFlow Diagram](https://miro.medium.com/v2/resize:fit:1100/format:webp/1*tnvRls6Dg7vFt0zGdtfu_w.png)

*(Insert the GitFlow diagram here, or upload it using GitHub Wiki > Images)*

---

## Main Branches

| Branch        | Purpose                                                                 |
|---------------|-------------------------------------------------------------------------|
| `main` / `master` | Production-ready code. Only accepts merges from `release` or `hotfix` branches. |
| `develop`     | Integration branch for features. Used for testing before release.       |
| `feature/*`   | Used for developing new features. Branches off from `develop`.          |
| `release/*`   | Prepares a new production release. Includes minor bug fixes, documentation updates, etc. |
| `hotfix/*`    | Quick fixes for issues in production. Branches off from `main`.         |

---

## Workflow Steps

### 1. Starting a New Feature
```bash
git checkout develop
git checkout -b feature/login>/login-page
```
After development:
```bash
git checkout develop
git merge feature/login>/login-page
git branch -d feature/login>/login-page
```

---

### 2. Creating a Release
```bash
git checkout develop
git checkout -b release/v1.0.0
```
In the release branch:
- Fix minor bugs
- Update version and documentation
- Do not add new features

When ready to release:
```bash
git checkout main
git merge release/v1.0.0
git tag v1.0.0

git checkout develop
git merge release/v1.0.0
git branch -d release/v1.0.0
```

---

### 3. Hotfixes in Production
```bash
git checkout main
git checkout -b hotfix/web/fix-login-bug
```
After fixing:
```bash
git commit -am "Fix login bug"
git checkout main
git merge hotfix/web/fix-login-bug
git tag v1.0.1

git checkout develop
git merge hotfix/web/fix-login-bug
git branch -d hotfix/web/fix-login-bug
```

---

## Branch Naming Conventions

| Type     | Suggested Format                     |
|----------|--------------------------------------|
| Feature  | `feature/[scope]/[feature-name]`             |
| Release  | `release/v[version]`                 |
| Hotfix   | `hotfix/[scope]/[short-description]`         |

Examples:
- `feature/web/register-form`
- `release/v2.0.0`
- `hotfix/web/fix-payment-failure`

---

## Tips and Best Practices

- Never commit directly to `main` or `develop`.
- Always use pull requests and code reviews.
- Use `rebase` if you prefer a cleaner commit history.
- Tag production releases using `git tag vX.X.X`.
- Integrate with CI/CD to automate build, test, and deployment processes.

---

## References

- [GitFlow original article (nvie.com)](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Flow vs GitFlow (Atlassian)](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
