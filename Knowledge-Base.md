# Campus-Neighborhood Mentorship Network Knowledge Base

## Tech Stack

### Core Development Layers

#### 1. Frontend (Web)

- **Core Framework:** React (TypeScript)
- **Routing:** TanStack Router (For type-safe navigation)
- **Data Management (Server State):** TanStack Query (Fetching & Caching)
- **Schema Validation:** Zod (For validating data from the API)
- **Styling:** TailwindCSS
- **UI Components:** Shadcn UI (Tailwind-based customizable components)
- **Styling Helpers:** Tailwind Merge, CLSX, CN

#### 2. Mobile

- **Core Framework:** React Native (TypeScript)
- **Consistency:** Business logic from the web side (Zod schemas and some Query structures) will be shared to ensure consistency.

#### 3. Backend

- **Language & Framework:** Python & Django REST Framework (DRF)
- **Database:** PostgreSQL
- **API Documentation:** drf-spectacular in OpenAPI 3.0 standard (with Swagger UI and Redoc interfaces).

### Testing and Quality Assurance (QA)

#### 1. Testing Tools

- **Unit Test (Frontend):** Vitest (Fast and modern Jest alternative)
- **Unit Test (Backend):** Django Unittest
- **E2E (End-to-End) Test:** Playwright (Simulation of user scenarios)

#### 2. Code Quality and Standards

- **Static Analysis:** SonarQube (For security vulnerabilities and code smells)
- **Linting & Formatting:**
  - Frontend: ESLint, Prettier
  - Backend: Flake8, Black, Isort
- **Standard Compliance:** W3C Standards (Accessibility and HTML structure)

#### 3. Accessibility and Security

- **Accessibility:** axe DevTools (During development), WAVE (Final visual inspection)
- **Security:** OWASP ZAP (Penetration and vulnerability testing)

### DevOps, Monitoring, and Infrastructure

- **Containerization:** Docker & Docker Compose (Especially to ensure PostgreSQL and Backend run identically on every machine)
- **CI/CD:** GitHub Actions (Automatic execution of tests and linting processes on every push)
- **Error Tracking (Logging):** Sentry (For real-time tracking of errors in production)

---

## Developer Roles:

| Field | Team Member |
| -- | -- |
| Frontend | Ebubekir Erden, Turgut Gürel, İnan Kazancı, Enes Öztürk, Mehmet Emin Algül |
| Backend | Barkın Akkol, Göksel Deniz Çelik, Mehmet Ali Özdemir  |
| Mobile | İnan Kazancı, Enes Öztürk, Ebubekir Erden, Mehmet Emin Algül |
| DevOps & Infrastructure | Göksel Deniz Çelik, Turgut Gürel, Mehmet Ali Özdemir |
| Testing | Ebubekir Erden, Mehmet Ali Özdemir |

---

## Resources

### NotebookLM Slides

- [Tech Stack Slide](https://github.com/user-attachments/files/25397267/TechStack.pdf)
- [Request from frontend to backend](https://github.com/user-attachments/files/25396925/Query.pdf)
- [Repo Setup Slide](https://github.com/user-attachments/files/25916466/Repo_Setup.pdf)

### Markdown

- [Markdown Guide](https://www.markdownguide.org/)
- [Usage Guide (Turkish)](https://github.com/kaymal/Markdown)

### React, Typescript

- [React Official Page](https://react.dev/)
- [Typescript Official Page](https://www.typescriptlang.org/)

### Django

- [Django Official Page](https://www.djangoproject.com/)

### PostgreSQL

- [PostgreSQL Official Page](https://www.postgresql.org/)

### Docker, GitHub Actions

- [Docker Official Page](https://www.docker.com/)
- [GitHub Actions Official Page](https://github.com/features/actions)

### Miscellaneous

- [Watch this if you know HTML](https://www.youtube.com/watch?v=Cifkb-ZVps4)
- [CodeAesthetic Youtube](https://www.youtube.com/@CodeAesthetic/videos)
- [Refactoring UI book](https://attachments.are.na/4857939/8724ae996f4390f885086d121a70e40a.pdf?1566258799)
- [Refactoring Guru](https://refactoring.guru/)
- [Design Patterns Book](https://github.com/GunterMueller/Books-3/blob/master/Design%20Patterns%20Elements%20of%20Reusable%20Object-Oriented%20Software.pdf)
- [Clean Code Book](https://github.com/Gatjuat-Wicteat-Riek/clean-code-book/blob/master/Clean%20Code%20(%20PDFDrive.com%20).pdf)
- [The Clean Coder Book](https://github.com/mrbajaj/books/blob/master/clean-coder-conduct-professional-programmers.pdf)
- [The Pragmatic Programmer Book](https://github.com/agrism/books/blob/master/The%20Pragmatic%20Programmer%20(%20PDFDrive%20).pdf)
- [Backend API Documentation Guide](https://github.com/bounswe/bounswe2026group5/wiki/Backend-API-Documentation-Guide)
- [Query Workflow](https://github.com/user-attachments/assets/aca3ab60-29f0-452a-a3b4-94c05cb28b7e)
- [Situational Leadership](https://www.volkandurak.com.tr/durumsal-liderlik-modeli-situational-leadership/)
- [Skill Shapes](https://www.linkedin.com/pulse/skill-shapes-tixm-gaurav-mundra/)