# Project Standards & Workflow

## 1. Branching Strategy

We use a **Feature Branch Workflow** to keep the main branch stable. Don't push directly to `main` – use a standard naming convention so everyone knows what a branch contains at a glance.

### Branch Naming Convention

* **`main`**: Production-ready code only. No direct commits.
* **`dev`**: The integration branch where features are combined and tested.
* **`feat/feature-name`**: For new features (e.g., `feat/user-login`, `feat/mentor-matching`)
* **`fix/bug-name`**: For bug fixes (e.g., `fix/header-overlap`, `fix/auth-token-error`)
* **`docs/update-name`**: For documentation updates (e.g., `docs/update-readme`)
* **`refactor/description`**: For code refactoring (e.g., `refactor/cleanup-logic`)
* **`chore/chore-name`**: For configuration, tooling, and scaffolding that doesn't directly change production feature logic

## 2. Pull Request (PR) Process

All code must enter `dev` via a Pull Request. No direct commits to `main` or `dev`.

### Workflow Steps

1. **Sync Local**: `git checkout dev && git pull origin dev`
2. **Create Branch**: `git checkout -b feat/your-task-name`
3. **Commit Often**: Use descriptive commit messages (see convention below).
4. **Open PR**: Target the `dev` branch, not `main`.
5. **Review**: At least one teammate must approve the PR before merging.
6. **Merge**: After approval, merge the PR into `dev`.

## 3. Commit Message Convention

We follow the **Conventional Commits** standard to keep our history readable.

### Format

```
<type>: <description>

```

### Types

* **`feat:`** New feature for the user (e.g., `feat: add search bar to homepage`)
* **`fix:`** Bug fix (e.g., `fix: resolve crash on logout`)
* **`docs:`** Changes to documentation (e.g., `docs: update API endpoints`)
* **`style:`** Formatting, missing semi-colons, etc; no production code change.
* **`refactor:`** Refactoring production code (e.g., `refactor: rename variable for clarity`)
* **`chore:`** Updating build tasks, package manager configs, scaffolding, or tooling. No production code changes for the user. (e.g., chore: update dependencies, chore: configure ESLint)

## 4. Definition of Done (DoD)

A task is only considered "Done" when:

* Code is pushed to a feature branch.
* Pull Request is opened and linked to the relevant Issue.
* Code has been reviewed and approved by a teammate.
* The branch is successfully merged into `dev`.
* **Code complies with project security and accessibility standards (See Sections 7 & 8).**

## 5. Coding Standards

To avoid arguments about formatting and to maintain a clean codebase, we enforce the following tools:

* **Linters**: ESLint for JavaScript/TypeScript (React frontend), Ruff for Python (Django backend).
* **Formatters**: Prettier (Frontend), Black/Ruff (Backend).

This ensures that no matter who writes the code, it looks consistent and prevents "noise" in PRs where the only changes are whitespace formatting.

## 6. Code Quality

Install **SonarQube** (SonarLint) on your IDE. This will act as a first line of defense against bugs, vulnerabilities, and code smells before you even commit.

---

## 7. Web Standards & Accessibility

To ensure the mentorship platform is accessible and performs well across all devices, we adhere strictly to industry web standards.

### W3C Standards

* **Semantic HTML**: Use proper HTML5 elements (`<nav>`, `<main>`, `<article>`, `<section>`) instead of nested `<div>` tags. This improves SEO and machine readability.
* **Valid Code**: Ensure all HTML, CSS (Tailwind), and TypeScript are strictly typed and pass standard validation checks without errors.

### WCAG 2.1 AA (Accessibility)

Our platform must be usable by everyone.

* **Color Contrast**: Maintain a minimum contrast ratio of 4.5:1 for normal text and 3:1 for large text.
* **Keyboard Navigation**: All interactive elements (forms, buttons, modals) must be fully navigable using only the `Tab` key. Focus states must be clearly visible.
* **Screen Reader Support**: Use ARIA attributes (`aria-label`, `aria-hidden`) appropriately. Ensure all images have descriptive `alt` text.

## 8. Security Standards (OWASP Top 10)

Security is a primary concern, especially when handling user data and mentorship communications. We follow the **OWASP Top 10** guidelines. Key focus areas include:

* **Broken Access Control**: Ensure strict authorization checks in Django views/API endpoints. Users should never be able to access or modify data belonging to other users.
* **Cryptographic Failures**: Passwords must be hashed using Django's default secure hashers (PBKDF2). All data in transit must be encrypted via HTTPS.
* **Injection Flaws**: Prevent SQL Injection by exclusively using Django's ORM. Never construct raw SQL queries with user input. Prevent XSS (Cross-Site Scripting) by ensuring React safely escapes all dynamically rendered data.
* **Security Misconfiguration**: Keep `DEBUG=False` in production. Ensure proper CORS policies and HTTP security headers are set up.