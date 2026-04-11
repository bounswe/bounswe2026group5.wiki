# D6. Milestone Review
## D6.1 Project Status
**Campus Neighborhood Mentorship Network**, or shortly **Neighborship** (from "Neighborhood Mentorship"), is a web and mobile platform that connects users interested in learning new things (*mentees*) with experts (*mentors*). The platform aims to facilitate information transfer between these two groups with its features.

### Project-wide Decisions
The tech stack for the project has been decided as:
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

### Milestone Specific Decisions
For the first Milestone, it was decided for the core features to be implemented. These core features were:
- Profile Editing, where mentors and mentees can edit their profile information.
- Mentor Availability Setting, where a mentor chooses time slots where they are able to accept mentorship meetings.
- Discovery Page, where mentees can search for a topic and see the mentors willing to teach about it.
- Sending/Accepting/Rejecting Mentorship Requests, where a mentee candidate can request the mentorship service from a mentor at a specific time using a cover letter.
- Booking Available Slots, where a previously accepted mentee can book available slots from the mentor's available times list.
- The platform shall function both on web and on mobile.

### Milestone Demo Reflection
Following the presentation of the MVP Demo to the customers, several feedbacks were noted. While the extended feedback can be found at the linked page [here](Milestone-Feedback-Report), a summary is provided below:

- Richer profiles: Mentees should be able to showcase progress, mentorship history, and background to help with the mentee selection process. Mentors should be able to track mentee progress.
- Rating system: Mentees should be able to rate and review mentors.
- Network visibility: Mentees should see other mentors connected to their current mentor.
- Push notifications: The mobile app needs real-time alerts for cancellations and rescheduling.
- Historical data visuals: Better visual representation of a user's journey and background.

## D6.2 Deliverables

|Deliverable|Status|
|--------------------------------------|---|
| [Software Requirements Specification](Requirements) | ☑️ |
| [Class Diagram](Class-Diagram)                        | ☑️ |
| [Use Case Diagram](Use-Case-Diagram-(Final))                     | ☑️ |
| [Sequence Diagrams](Sequence-Diagrams)                    | ☑️ |
| [Scenario: Mentee New Register](Mentee-New-Register)        | ☑️ |
| [Scenario: Mentee Already Registered](Mentee-Already-Registered)  | ☑️ |
| [Scenario: Mentor Already Registered](Mentor-Already-Registered)  | ☑️ |
| [Project Plan](Project-Plan)                         | ☑️ |
| [Communication Plan](Project-Plan)                   | ☑️ |
| [Responsibility Assignment Matrix](Responsibility-Assignment-Matrix)     | ☑️ |
| [Prerelease](https://github.com/bounswe/bounswe2026group5/releases/tag/mvp-milestone)                           | ☑️ |
| Milestone Review                     |   |
| [Individual Contributions](Individual-Contributions)             |   |

Requirements, class diagrams, and scenarios were created during lab hours, while the project plan, communication plan, and RAM were created as part of the milestone deliverables due to them not being directly covered in the lab.

The prerelease contains the unaltered version of the app shown during the milestone demo.

## D6.3 Requirements

Number | Description | Status 
-- | -- | --
1.1.1.1 | There shall be 3 types of users: guests, users, and admins. | Partially Implemented 
1.1.1.1.1 | Guests shall not be able to initiate communication (e.g., messages) with registered users. |  Implemented
1.1.1.1.2 | Guests shall be able to register as a user account. |  Implemented
1.1.1.2.1 | Users shall be able to authenticate using an email and password. |  Implemented
1.1.1.2.2 | Users shall be able to act as a mentor, a mentee, or both simultaneously. |  Partially Implemented
1.1.1.2.3 | Users shall be able to have multiple mentorship relationships concurrently. |  Implemented
1.1.2.1 | Users shall be able to sign up by providing an email address and a password. |  Implemented
1.1.2.2 | Email addresses shall be unique across all accounts. |  Implemented
1.1.2.3 | User passwords shall meet minimum safety criteria. |  Implemented
1.1.2.4 | Users shall be able to log in and log out of the system. |  Implemented 
1.1.3.1 | Users shall have profile pages. |  Implemented
1.1.3.2 | Users shall be able to provide profile information including a description/about section. |  Implemented
1.1.3.3 | The system shall support profile fields with visibility settings (public vs. hidden/optional). |  Partially Implemented
1.1.3.4 | Guests shall be able to view only the public parts of user profiles. |  Implemented
1.1.3.5 | Users shall be able to edit their profile information. |  Implemented
1.1.4.1 | The system shall support many-to-many mentorship relationships (a user may have multiple mentors and multiple mentees). |  Implemented
1.1.4.3 | The system shall support mentorship topics/skills as metadata for matching and discovery. |  Implemented
1.1.4.4 | The system shall allow users to send mentorship requests to mentors. |  Implemented
1.1.4.5 | The system shall allow mentors to accept or reject received mentorship requests. | Implemented 
1.1.4.7 | The system shall allow mentees to include a text-based introductory note (cover letter) when submitting a mentorship request, but shall accept submissions where this field is left empty (an empty string). |  Implemented
1.1.4.8 | The system shall restrict mentees to having only one active or pending mentorship request per mentor at any given time to prevent spam. |  Implemented 
1.1.8.1 | Users shall be able to create and manage availability schedules. |  Implemented
1.1.8.2 | Users shall be able to view their upcoming mentorship sessions in the form of a calendar. |  Implemented
1.1.8.4 | Users shall be able to cancel their upcoming mentorship sessions from the calendar. |  Implemented
1.1.8.7 | The system shall support scheduling for both one-time meetings and recurring mentorship sessions. | Partially Implemented  
1.1.10.1 | The system shall allow authenticated users to retrieve their current account context (e.g., id, email, role/mode flags). |   Implemented 
1.1.11.1 | The system shall prevent users from sending mentorship requests to themselves. |  Implemented
1.1.11.2 | The system shall support a clear request lifecycle with status transitions (at minimum: pending, accepted, rejected). |  Implemented
1.1.11.3 | When a mentor accepts a mentorship request tied to a specific slot, the system shall mark that slot as booked. | Implemented 
1.1.11.4 | When a mentorship request is accepted, the system shall create a corresponding match record linking mentor and mentee. |  Implemented
1.1.11.5 | When a mentorship request is rejected, the system shall not create a match. |  Implemented
1.1.12.1 | The system shall reject availability slots where end time is earlier than or equal to start time. |  Implemented
1.1.12.2 | The system shall prevent overlapping availability slots for the same mentor. |  Implemented
1.1.12.3 | The system shall not allow booking of an already booked slot. |  Implemented
1.1.12.4 | The system shall allow cancellation of booked slots only by authorized users (e.g., booked mentee and/or slot owner). |  Implemented
1.1.12.5 | The system shall preserve booking metadata (e.g., who booked and when booked) for booked slots. | Partially Implemented
1.2.1.1 | The system shall allow searching mentors by skill/topic. |  Implemented
1.2.1.2 | The system shall allow viewing mentor profiles as search results. |  Implemented
1.2.4.1 | The system shall provide a web application interface. |  Implemented
1.2.4.2 | The system shall provide a mobile application interface. |  Implemented
1.2.6.1 | The system shall issue both access and refresh tokens upon successful authentication. |  Implemented
1.2.6.2 | The system shall allow users to refresh expired access tokens using a valid refresh token. |  Implemented
1.2.6.3 | The system shall allow admins to view a manageable list of user accounts for moderation workflows. |  Implemented
1.2.7.1 | The system shall provide OpenAPI-compatible API documentation for backend endpoints. |  Implemented
1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. |  Implemented
2.1.1 | The system shall not include monetization features. |  Implemented
2.1.2 | The system shall not include skill verification mechanisms (e.g., certification checks). |  Implemented
2.1.3 | All third-party libraries used in the project shall be open-source. |  Implemented
2.3.1 | User passwords shall be stored as hashed in the database. |  Implemented
2.3.2 | The system shall ensure that one email corresponds to one account. |  Implemented
2.4.1 | The system shall comply with the WCAG 2.1 AA accessibility standards. |  Partially Implemented

## D6.4 Testing
### D6.4.1 Test plan & strategy

The detailed test plan & strategy can be found [here](Test-Plan-&-Coverage).

For this milestone review, tests were re-executed for all three codebases, and report artifacts were generated from the same execution set.

- **Backend API (Django/DRF):** `coverage run manage.py test` with PostGIS-backed test database in Docker, then `coverage html` and `coverage xml`.
- **Web App (React):** `vitest run` with coverage reporters (`html`, `cobertura`) and JUnit XML output.
- **Mobile App (React Native/Expo):** `jest` in CI mode with coverage reporters (`html`, `cobertura`).

This strategy combines functional regression verification (pass/fail outcomes) with maintainability indicators (coverage and warning/error signals).

### D6.4.2 Test Execution Reports

All HTML/XML test report artifacts are included in the prerelease assets. It can be downloaded via clicking [this](https://release-assets.githubusercontent.com/github-production-release-asset/1148153502/fea8385e-b208-4bb0-a8d7-51c865eb90dc?sp=r&sv=2018-11-09&sr=b&spr=https&se=2026-04-11T14%3A18%3A24Z&rscd=attachment%3B+filename%3Dtest-reports.zip&rsct=application%2Foctet-stream&skoid=96c2d410-5711-43a1-aedd-ab1947aa7ab0&sktid=398a6654-997b-47e9-b12b-9515b896b4de&skt=2026-04-11T13%3A17%3A26Z&ske=2026-04-11T14%3A18%3A24Z&sks=b&skv=2018-11-09&sig=EPGBT4lpyqorM60cFZhicQ0rPpls9YFPLkQTgNm3%2Fps%3D&jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmVsZWFzZS1hc3NldHMuZ2l0aHVidXNlcmNvbnRlbnQuY29tIiwia2V5Ijoia2V5MSIsImV4cCI6MTc3NTkxNDAxNSwibmJmIjoxNzc1OTEzNzE1LCJwYXRoIjoicmVsZWFzZWFzc2V0cHJvZHVjdGlvbi5ibG9iLmNvcmUud2luZG93cy5uZXQifQ.dbHTvSEia_0cIXAQQJ-n0oYThaXHTv8HFzLnzTl7T3s&response-content-disposition=attachment%3B%20filename%3Dtest-reports.zip&response-content-type=application%2Foctet-stream) link.

Backend API

- Test Results Summary: Total **136**, Pass **136**, Fail **0**, Skip **0**.
- Test Environment and Tools: Executed locally in Docker Compose with a PostGIS test database using Django test runner (`manage.py test`) and [Coverage.py](https://coverage.readthedocs.io/en/7.13.5/); additionally validated in GitHub Actions via [backend-tests workflow](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/backend-tests.yml).
- Execution Time: **124.980s**.

Web App

- Test Results Summary: Total **78**, Pass **78**, Fail **0**, Skip **0**.
- Test Environment and Tools: Executed locally with Vitest (`vitest run`) and coverage reporters; additionally validated in GitHub Actions via [frontend-tests workflow](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/frontend-tests.yml).
- Execution Time: **33.39s**.

Mobile App

- Test Results Summary: Total **42**, Pass **37**, Fail **5**, Skip **0**.
- Test Environment and Tools: Executed locally (Windows) using Jest (`jest-expo` preset) in CI mode with Cobertura and HTML coverage reporters.
- Execution Time: **37.786s**.

### D6.4.3 Impact Analysis

Coverage:

- **Backend API:** 136/136 tests passed in 124.980s. Total coverage is **90%** (2806 statements, 284 missed). Core milestone logic, including mentorship request lifecycle management and slot booking/cancellation constraints, is strongly protected through model and API tests (particularly in mentorship and profiles domains).
- **Web App:** 78/78 tests passed in 33.39s with **32.16%** total statement coverage. Critical user flows (discover, schedule, connections, and registration) are covered by route/component tests, while some UI/shared layers (notably profile page components and utility primitives) remain comparatively under-covered.
- **Mobile App:** 37/42 tests passed (5 failed), 10/13 suites passed (3 failed), with a run time of 37.786s and **44.69%** total statement coverage. Auth storage/state and API client paths are meaningfully tested, but profile and discover screen integration scenarios require further stabilization.

Bug Detection:

1. A mentorship request validation issue related to optional cover letter handling (Requirement 1.1.4.7) was identified via automated request tests and corrected so that empty-string submissions are accepted while preserving validation behavior for other fields.
2. Double-booking prevention for the same mentor slot (Requirement 1.1.12.3) was reinforced during API/integration testing, preventing concurrent or repeated booking conflicts.
3. The current rerun also highlighted residual quality items for tracking: mobile test harness mismatches (URL expectation, missing QueryClient provider, discover timeout) and duplicate React key warnings in web connections rendering.

Readiness:

- **MVP prerelease readiness conclusion:** Core milestone features are validated by passing backend and web automated suites, and these suites are also enforced in GitHub Actions for continuous verification. Based on this evidence, the platform is considered stable for milestone demo and initial user testing.
- **Follow-up quality gate:** Mobile automated suite stabilization and broader UI coverage expansion remain planned improvements before a broader production rollout.

## D6.5 Planning and Team Process
[Description]

[Evaluation]

[Links to screenshots, documents]
