# Utilized Standards Report

The final milestone release of the Neighborship project was evaluated against the team’s documented standards using the following two sources:

- The project wiki standards pages:
  - [Project Standards & Workflow](https://github.com/bounswe/bounswe2026group5/wiki/Project-Standards-&-Workflow)
  - [Use of Standards](https://github.com/bounswe/bounswe2026group5/wiki/Use-of-Standards)
- Repository evidence from the final codebase, configuration files, automated tests, and pull requests.

The document distinguishes between standards that were planned in the wiki and standards that are demonstrably implemented in the final release. This prevents overstating compliance.

## 1. Summary

The following standards are implemented and evidenced in the final milestone release:

| Standard | Status in Final Release | Main Evidence |
| --- | --- | --- |
| HTML5 semantic structure | Implemented | semantic landmark usage in web routes and layouts |
| WAI-ARIA 1.2 | Implemented | `aria-label`, `aria-hidden`, `aria-modal`, `role="dialog"`, `role="status"` across web UI |
| WCAG 2.1 AA-oriented accessibility practices | Implemented | accessibility linting, runtime axe checks, Playwright + axe audit suite, generated HTML accessibility reports, contrast/accessibility PRs |
| OpenAPI 3.0-compatible API documentation | Implemented | `drf-spectacular`, `/api/schema/`, `/api/docs/`, wiki sync workflow |
| OAuth 2.0 and JWT-based authentication | Implemented | Google OAuth integration, JWT auth classes, token refresh/blacklist flow |
| ISO 8601 date-time exchange and timezone handling | Implemented | UTC-aware backend handling, localized serializers, `toISOString()` usage in clients |
| PEP 8 Python code style | Implemented | `flake8`, `black`, `isort`, backend editor/workflow configuration |
| ECMAScript/TypeScript linting conventions | Implemented | ESLint configuration, `jsx-a11y`, TypeScript-oriented frontend rules |
| SonarQube / SonarLint code-quality workflow | Used during development | SonarLint IDE recommendations and PRs explicitly resolving SonarQube findings |

The following standards appear in the wiki but are not listed as implemented in the final release because repository evidence is not sufficient:

- JSON-LD / Schema.org structured data
- Ruff as an actively configured backend linter

## 2. Deep Dive: Web and W3C-Oriented Standards

### 2.1 HTML5 Semantic Structure

**Standard followed:** HTML5 semantic structure and landmark-oriented page composition.

**Development artifacts:**

- [PR #198: Discover page with search, filters, and profile navigation](https://github.com/bounswe/bounswe2026group5/pull/198)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)
- [PR #572: workshop and group session support on web](https://github.com/bounswe/bounswe2026group5/pull/572)

**Code coverage:**

- [web/src/routes/_public/route.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/route.tsx)
- [web/src/routes/_authorized/route.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/route.tsx)
- [web/src/routes/_unauthorized/about.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/about.tsx)
- [web/src/components/layout/AuthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/AuthorizedHeader.tsx)
- [web/src/components/layout/UnauthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedHeader.tsx)
- [web/src/components/layout/UnauthorizedFooter.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedFooter.tsx)
- [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)

**Reasoning:**

The web frontend does not rely solely on generic `<div>` containers. Instead, it uses meaningful structural landmarks such as `<main>`, `<nav>`, and `<section>` in route shells, headers, footers, profile views, and public pages. This improves document structure for screen readers, browser accessibility tools, and automated auditing tools. The final implementation therefore aligns with the semantic HTML expectations described in the project wiki and in W3C-oriented frontend practice.

### 2.2 WAI-ARIA 1.2

**Standard followed:** WAI-ARIA 1.2 for accessible rich interactive components in a single-page application.

**Development artifacts:**

- [PR #553: implement accessibility report generation](https://github.com/bounswe/bounswe2026group5/pull/553)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)

**Code coverage:**

- [web/src/routes/_public/communities.$communitySlug.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/communities.$communitySlug.tsx)
- [web/src/routes/_authorized/messages.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/messages.tsx)
- [web/src/routes/_authorized/connections.$matchId.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/connections.$matchId.tsx)
- [web/src/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/EditProfileModal.tsx)
- [web/src/components/profile/AvailabilityCalendar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/AvailabilityCalendar.tsx)
- [mobile/app/login.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/login.tsx)
- [mobile/components/ui/ToastProvider.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/ui/ToastProvider.tsx)
- [mobile/components/profile/RegistrationProfileSetupSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/RegistrationProfileSetupSheet.tsx)

**Reasoning:**

The project uses ARIA and native accessibility semantics in places where plain markup alone is not enough. On the web side, the codebase includes `aria-label`, `aria-hidden`, `aria-invalid`, `aria-expanded`, `aria-busy`, `aria-modal`, and labeled loading regions such as `role="status"`. Dialog-like interaction surfaces are exposed with explicit modal semantics and accessible close controls. On the mobile side, React Native components use `accessibilityRole`, `accessibilityLabel`, `accessibilityState`, and `accessibilityLiveRegion` to support VoiceOver and TalkBack. This is a clear application of the accessibility communication model expected by WAI-ARIA-style interfaces.

### 2.3 WCAG 2.1 Level AA

**Standard followed:** WCAG 2.1 Level AA-oriented accessibility practices.

**Development artifacts:**

- [PR #553: implement accessibility report generation](https://github.com/bounswe/bounswe2026group5/pull/553)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)
- [PR #211: mobile login with WCAG AA-compliant contrast note](https://github.com/bounswe/bounswe2026group5/pull/211)

**Code coverage:**

- [web/.eslintrc.cjs](https://github.com/bounswe/bounswe2026group5/blob/main/web/.eslintrc.cjs)
- [web/package.json](https://github.com/bounswe/bounswe2026group5/blob/main/web/package.json)
- [web/e2e/accessibility.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/accessibility.spec.ts)
- [web/src/main.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/main.tsx)
- [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- [web/src/routes/_authorized/messages.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/messages.tsx)

**Reasoning:**

The project does not merely mention accessibility as a design goal; it includes dedicated enforcement and auditing mechanisms. The web frontend extends ESLint with `plugin:jsx-a11y/recommended`, includes `@axe-core/react` for development-time checks, and defines a Playwright accessibility suite that audits major routes with `@axe-core/playwright`. That suite also uses `axe-html-reporter` to generate per-route HTML accessibility reports under `web/accessibility-reports/html/`, which turns accessibility checks into reviewable artifacts rather than only console output. In addition, PR #567 documents explicit contrast and screen-reader improvements, including color contrast corrections, button labeling, icon hiding, and form feedback changes. This does not justify claiming formal external certification, but it is strong evidence that WCAG 2.1 AA requirements were actively implemented and verified in the final release.

**Audit findings and mitigation:**

Accessibility violations have been minimized as much as possible across the platform. While the automated suite is used for continuous verification, any minor violations identified in the final release candidate are a result of small feature additions and UI polish applied after the last comprehensive accessibility audit (which previously yielded zero issues). The team remains committed to resolving these minor regressions to maintain the high standard established during primary development.

**Full Accessibility Audit Artifacts:**

For a detailed review of the audit findings, the full report suite (including individual route evaluations) is available as a consolidated archive:

- **Download Full Accessibility Audit Reports (ZIP):** [accessibility_reports.zip](https://github.com/user-attachments/files/27818236/accesbility-reports.zip)

### 2.4 OpenAPI 3.0-Compatible API Documentation

**Standard followed:** OpenAPI 3.0-compatible backend documentation.

**Development artifacts:**

- [PR #100: authentication API endpoints with `/api/docs`](https://github.com/bounswe/bounswe2026group5/pull/100)
- [PR #197: workflow generating API documentation](https://github.com/bounswe/bounswe2026group5/pull/197)
- [PR #392: auto generation of API documentation in wiki](https://github.com/bounswe/bounswe2026group5/pull/392)
- [PR #511: workshops API with OpenAPI validation notes](https://github.com/bounswe/bounswe2026group5/pull/511)

**Code coverage:**

- [backend/requirements.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements.txt)
- [backend/core/urls.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/urls.py)
- [backend/core/settings.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/settings.py)
- [backend/accounts/schema.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/schema.py)
- [.github/workflows/api-docs-wiki.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/api-docs-wiki.yml)

**Reasoning:**

The backend includes `drf-spectacular`, exposes `/api/schema/` and `/api/docs/`, and customizes schema generation through `SPECTACULAR_SETTINGS` and authentication schema extensions. The repository also contains an automated workflow that regenerates and synchronizes API documentation to the wiki. This directly satisfies the project requirement for OpenAPI-compatible documentation and demonstrates that API standardization was part of the implemented delivery, not just a written intention.

## 3. Complementary Standards and Engineering Quality Controls

### 3.1 OAuth 2.0 and JWT Authentication

**Standard followed:** OAuth 2.0 for third-party sign-in and JWT for stateless authenticated API access.

**Development artifacts:**

- [PR #100: JWT-based authentication endpoints](https://github.com/bounswe/bounswe2026group5/pull/100)
- [PR #461: full-stack Google OAuth integration](https://github.com/bounswe/bounswe2026group5/pull/461)

**Code coverage:**

- [backend/requirements.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements.txt)
- [backend/accounts/authentication.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/authentication.py)
- [backend/accounts/schema.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/schema.py)
- [backend/core/settings.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/settings.py)
- [web/src/routes/__root.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/__root.tsx)
- [web/src/hooks/useGoogleLoginSafe.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/hooks/useGoogleLoginSafe.ts)
- [mobile/app/login.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/login.tsx)

**Reasoning:**

Although OAuth 2.0 and JWT are not W3C standards, they are explicitly listed in the team standards and are clearly implemented in the final product. The backend uses `djangorestframework-simplejwt` for access and refresh tokens, rotation, and blacklisting. The web and mobile clients integrate Google login and exchange Google credentials for local JWTs through the backend. This combination provides a standards-based authentication architecture appropriate for a multi-client system.

### 3.2 ISO 8601 Date-Time Exchange and Timezone Handling

**Standard followed:** ISO 8601 date-time exchange with explicit timezone handling.

**Development artifacts:**

- [PR #409: fixed timezone issues by adding middleware](https://github.com/bounswe/bounswe2026group5/pull/409)
- [PR #462: timeline events with ISO 8601 UTC timestamps](https://github.com/bounswe/bounswe2026group5/pull/462)
- [PR #283: dashboard and schedule API integration with timezone-safe handling](https://github.com/bounswe/bounswe2026group5/pull/283)

**Code coverage:**

- [backend/core/settings.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/settings.py)
- [backend/core/middleware.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/middleware.py)
- [backend/core/utils/timezone.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/utils/timezone.py)
- [backend/mentorship/views.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/views.py)
- [web/src/components/community/CreateWorkshopDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/CreateWorkshopDialog.tsx)
- [mobile/components/community/WorkshopEditorSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/WorkshopEditorSheet.tsx)

**Reasoning:**

Mentorship scheduling, workshops, and timeline events are all time-sensitive workflows, so consistent temporal representation is critical. The backend is configured with `USE_TZ = True`, activates the configured timezone per request, and centralizes localization helpers. Multiple endpoints and timeline responses are explicitly documented in ISO 8601 UTC form. On the client side, timestamps are generated and transmitted via `toISOString()`. This is a direct and necessary use of ISO 8601 for interoperability and reliable scheduling behavior.

### 3.3 PEP 8 Python Code Style

**Standard followed:** PEP 8 Python style guidance, enforced through linting and formatting tools.

**Development artifacts:**

- [PR #93: made Flake8 and Black consistent](https://github.com/bounswe/bounswe2026group5/pull/93)
- [PR #605: resolve remaining Pylance and SonarQube issues](https://github.com/bounswe/bounswe2026group5/pull/605)

**Code coverage:**

- [backend/.flake8](https://github.com/bounswe/bounswe2026group5/blob/main/backend/.flake8)
- [backend/pyproject.toml](https://github.com/bounswe/bounswe2026group5/blob/main/backend/pyproject.toml)
- [backend/requirements-dev.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements-dev.txt)
- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)

**Reasoning:**

The backend uses `flake8`, `black`, and `isort` as the concrete enforcement tools for Python coding standards. The project editor configuration points Flake8 to the backend config and Black to the agreed line length. PR #605 also explicitly notes PEP 8 compliance work in backend tests and refactors. The wiki mentions Ruff as part of the intended toolset, but the repository evidence for the final release shows Flake8, Black, and isort as the active implementation path. Therefore, the correct claim is PEP 8 compliance through these tools, not through Ruff specifically.

### 3.4 ECMAScript / TypeScript Linting Conventions

**Standard followed:** ECMAScript and TypeScript frontend coding conventions with lint-based enforcement.

**Development artifacts:**

- [PR #394: increased branch coverage and resolved SonarQube/Pylance issues](https://github.com/bounswe/bounswe2026group5/pull/394)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)

**Code coverage:**

- [web/.eslintrc.cjs](https://github.com/bounswe/bounswe2026group5/blob/main/web/.eslintrc.cjs)
- [mobile/eslint.config.js](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/eslint.config.js)
- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)

**Reasoning:**

The web frontend extends recommended ESLint rules for TypeScript, React hooks, and JSX accessibility, while the mobile project uses Expo's ESLint configuration. Editor settings also enable automated ESLint fixes and import organization. This shows that JavaScript/TypeScript style and consistency were operationalized through tooling rather than left informal. Even though ECMAScript is not a W3C standard, it is part of the project's declared engineering standard set and is visibly applied in the repository.

### 3.5 SonarQube / SonarLint Code Quality Standards

**Standard followed:** SonarQube-informed static analysis and SonarLint-assisted local code review.

**Development artifacts:**

- [PR #394: resolved SonarQube and Pylance issues](https://github.com/bounswe/bounswe2026group5/pull/394)
- [PR #403: serializer refactors resolving SonarQube issues](https://github.com/bounswe/bounswe2026group5/pull/403)
- [PR #605: resolve remaining Pylance and SonarQube issues](https://github.com/bounswe/bounswe2026group5/pull/605)

**Code coverage:**

- [.vscode/extensions.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/extensions.json)
- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)
- [.github/copilot-instructions.md](https://github.com/bounswe/bounswe2026group5/blob/main/.github/copilot-instructions.md)

**Reasoning:**

The repository does not contain a dedicated committed Sonar scanner configuration such as `sonar-project.properties`, so no repository-level SonarQube CI pipeline is claimed here. However, the development workflow clearly used SonarQube/SonarLint as a code-quality reference. The recommended VS Code extensions include SonarLint, the workspace settings define SonarLint behavior for test files, and multiple PRs explicitly state that SonarQube findings were addressed. SonarQube is therefore represented as an actively used quality-control standard during development, but not as a standalone committed CI standard.

## 4. Standards Mentioned in the Wiki but Not Claimed as Implemented

### 4.1 JSON-LD / Schema.org Structured Data

The wiki's “Use of Standards” page includes JSON-LD and Schema.org as a planned SEO-oriented standard. However, no repository evidence was found in the final release for injected `<script type="application/ld+json">` blocks, structured data generation, or page-head management for public semantic markup. For that reason, JSON-LD is intentionally excluded from the implemented standards summary.

### 4.2 Ruff as an Active Backend Linter

The wiki's “Project Standards & Workflow” page mentions Ruff in the backend linting/tooling discussion. In the final repository, the active backend linting and formatting configuration is expressed through Flake8, Black, and isort instead. No committed Ruff configuration or workflow evidence was found, so Ruff is not listed as an implemented standard in this report.

## 5. Commands and Pipelines Supporting Standards Compliance

The repository includes both direct standards-verification mechanisms and broader automation that supports standards-sensitive functionality through regression protection.

### 5.1 Accessibility Commands and Pipeline

**Available command:**

- `cd web && npm run test:access`

**Repository evidence:**

- [web/package.json](https://github.com/bounswe/bounswe2026group5/blob/main/web/package.json)
- [web/e2e/accessibility.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/accessibility.spec.ts)
- [web/playwright.config.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/playwright.config.ts)

**What it does:**

This command runs the dedicated Playwright accessibility project, scans major routes with axe, and writes HTML reports through `axe-html-reporter`. It is the clearest direct standards-verification command in the repository because it directly produces reviewable accessibility artifacts.

### 5.2 API Documentation Generation Pipeline

**Available pipeline:**

- GitHub Actions workflow: `api-docs-wiki.yml`

**Repository evidence:**

- [.github/workflows/api-docs-wiki.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/api-docs-wiki.yml)
- [backend/core/urls.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/urls.py)

**What it does:**

This workflow regenerates OpenAPI-based backend documentation when API view or URL files change, then syncs the generated output into the project wiki. It is a direct automation layer for the OpenAPI documentation standard.

### 5.3 Frontend and Mobile Test Pipelines Supporting Quality and Accessibility

**Available pipelines:**

- GitHub Actions workflow: `frontend-tests.yml`
- GitHub Actions workflow: `mobile-tests.yml`
- GitHub Actions workflow: `playwright.yml`

**Repository evidence:**

- [.github/workflows/frontend-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/frontend-tests.yml)
- [.github/workflows/mobile-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/mobile-tests.yml)
- [.github/workflows/playwright.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/playwright.yml)

**What they do:**

These workflows are not standards-specific by themselves. They are included because they provide automated regression protection for frontend and mobile implementations where accessibility semantics, form behavior, and other standards-sensitive UI interactions are implemented. In addition to functional testing, both the frontend and mobile pipelines are configured to report statement and branch coverage directly within the GitHub Actions job summary, providing immediate visibility into test depth during the integration process.

### 5.4 Backend Quality and Coverage Pipeline

**Available pipeline:**

- GitHub Actions workflow: `backend-tests.yml`

**Repository evidence:**

- [.github/workflows/backend-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/backend-tests.yml)
- [backend/requirements-dev.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements-dev.txt)

**What it does:**

This workflow runs backend tests with coverage in CI and reports the results (including percentage-based statement coverage) in the GitHub Actions job summary. It supports quality assurance for standards-sensitive backend concerns such as authorization, API behavior, time handling, and data integrity. However, it is not a direct standards-enforcement pipeline in the same sense as the accessibility command or API documentation workflow.

### 5.5 Local IDE Enforcement for Formatting and Static Analysis

**Available local tooling:**

- VS Code auto-format and code actions on save
- Flake8 configuration in workspace settings
- SonarLint extension recommendation

**Repository evidence:**

- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)
- [.vscode/extensions.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/extensions.json)

**What it does:**

The repository includes editor-level automation for formatting, ESLint fixes, import organization, Python formatting, Flake8 configuration, and SonarLint recommendation. This is meaningful evidence that standards were supported continuously during development, even where a dedicated CI lint workflow is not committed in the repository.

### 5.6 Scope of Automation in the Final Release

The final release includes direct automation for two standards-heavy areas: accessibility verification and API documentation generation. Accessibility verification is supported by a dedicated command and HTML report generation flow, while API documentation is supported by a GitHub Actions workflow that regenerates and synchronizes OpenAPI-based documentation.

In addition, the repository includes broader quality-assurance automation through frontend, mobile, backend, and Playwright-based test workflows. These workflows primarily serve regression protection, but they also support standards compliance by continuously exercising interfaces and backend behaviors where accessibility, API consistency, time handling, and authorization rules are implemented.

Formatting, linting, and static-analysis support are also present at the editor level through committed workspace settings and extension recommendations. This includes automated formatting, ESLint-assisted fixes, Flake8 configuration, and SonarLint guidance during development.

In the final release, Flake8 and SonarLint support are visible primarily through committed development tooling and repository configuration, while JSON-LD does not appear as an implemented automation or content-generation layer in the delivered codebase.

## 6. Conclusion

The strongest W3C-oriented standards implemented in the final release are semantic HTML structure, WAI-ARIA usage, and WCAG 2.1 AA-oriented accessibility practices, all of which are supported by concrete code and PR evidence. In addition, the project applies complementary engineering standards that materially affect interoperability and maintainability, especially OpenAPI 3.0, OAuth 2.0, JWT, ISO 8601, PEP 8, ESLint-based frontend linting, and SonarQube/SonarLint-guided quality cleanup.

Overall, the final release demonstrates a standards-aware implementation strategy grounded in repository evidence. Implemented standards are supported with concrete code, configuration, tests, and pull requests, while planned but unimplemented standards are intentionally excluded from the implementation claims.
