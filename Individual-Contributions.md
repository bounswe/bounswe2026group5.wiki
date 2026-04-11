## Barkın Akkol (Backend)
### 1. Responsibilities:
- Implementing APIs for backend-frontend communication.
- Extensive testing of backend pull requests against bugs.

### 2. Main Contributions:

### 3. Significant Issues (Top 3 per category):

  - **Code-Related:**
    - [Issue #105](https://github.com/bounswe/bounswe2026group5/pull/205): Implemented role based access control.
    - [Issue #176](https://github.com/bounswe/bounswe2026group5/issues/176): Implemented mentor search & discovery.
    - [Issue #212](https://github.com/bounswe/bounswe2026group5/pull/212): Discovered a migration bug caused by duplicate database constraints after migration.

  - **Non-Code-Related:**
    - [Issue #61](https://github.com/bounswe/bounswe2026group5/pull/61): Created the sequence diagram for the Admin Ban Flow.
    - [Issue #46](https://github.com/bounswe/bounswe2026group5/pull/46): Created the Scenario: Mentor Already Registered.
    - [Issue #328](https://github.com/bounswe/bounswe2026group5/pull/291): Created the milestone demo backup videos in case of technical glitches during the presentation.

### 4. Pull Requests:

  - [PR #266](https://github.com/bounswe/bounswe2026group5/pull/266): This update implemented mentor search & discovery backend API. - There was a problem with duplicate returns, which I fixed per my teammate's review.
    - The test coverage includes: Unauthenticated requests, filtering by fields/profile information, profile ordering - [Link to test file](https://github.com/bounswe/bounswe2026group5/blob/main/backend/profiles/tests.py)

- [PR #209](https://github.com/bounswe/bounswe2026group5/pull/209): This PR complements the Pull Request template by adding a notes section to communicate various situations that do not already have a dedicated field to strengthen intergroup communication.

- [PR #205](https://github.com/bounswe/bounswe2026group5/pull/205): This update adds backend role-based access controls for the quest, user, and admin roles. It defines the user access levels, confines guests in pages open to the public, allows for non-guest users to access mentorship-specific requests, and allows user setting editing. Additionally, restricts access to admin pages for non-admin users. Standard error codes are returned upon unauthorized access attempts. Banned accounts are also partially dealt with in this PR.
  - The test coverage includes: Admin-only access to admin endpoints, token refresh for banned users, profile editing requiring authentication. - [Link to test file](https://github.com/bounswe/bounswe2026group5/backend/accounts/tests.py).

### Additional Information

- I spent the first week researching the technologies used in our project as this project is the first of its kind for me.
- I was an active participant during the deliverable creation process of the demo.
- I tested the web and mobile components for bugs that could harm the demo. I shared my findings with the rest of the team for them to be fixed.
- I acted as the presentor during the milestone demo presentation, introduced the project and answered questions.

---

## Göksel Deniz Çelik (Backend)
### 1. Responsibilities:
- Implementing APIs for backend-frontend communication.
- Extensive testing of backend pull requests against bugs.

### 2. Main Contributions:

Developed backend infrastructure and APIs to communicate with the frontend, and contributed to milestone documentation deliverables.
### 3. Significant Issues (Top 3 per category):

  - **Code-Related:**
       
    - [Issue #103](https://github.com/bounswe/bounswe2026group5/issues/103) & [Issue #104](https://github.com/bounswe/bounswe2026group5/issues/104): Set up the GitHub Actions CI/CD pipeline for automated backend and frontend testing, and added the PR template adopted as the team standard.
    - [Issue #161](https://github.com/bounswe/bounswe2026group5/issues/161): Converted the profile location field from a plain text field to a PostGIS PointField with GIS dependencies, a custom serializer, and seed coordinates.
    - [Issue #137](https://github.com/bounswe/bounswe2026group5/issues/137): Implemented the mentorship request and match workflow API endpoints including request creation, mentor accept/reject flow, and active match listing.

  - **Non-Code-Related:**
    - [Issue #289](https://github.com/bounswe/bounswe2026group5/issues/289): Created the Communication Plan documenting team channels, meeting cadence, and escalation paths.
    - [Issue #292](https://github.com/bounswe/bounswe2026group5/issues/292): Co-authored the Project Plan document covering milestone timelines and deliverables.
    - [Issue #293](https://github.com/bounswe/bounswe2026group5/issues/293): Co-authored the Responsibility Assignment Matrix tracking contributor and reviewer assignments across all MVP issues and PRs.

### 4. Pull Requests:

  - [PR #130](https://github.com/bounswe/bounswe2026group5/pull/130): Added GitHub Actions CI pipeline with parallel backend (PostgreSQL service container + Django tests) and frontend (Node.js build + tests) jobs. Fixed Python 3.12 and Node.js 20 compatibility in a follow-up commit.


  - [PR #231](https://github.com/bounswe/bounswe2026group5/pull/231): Replaced the plain-text location field with a geography-enabled PostGIS PointField. Added GIS dependencies to Docker, CI, and Django settings, and a custom `LocationField` serializer for `{latitude, longitude}` JSON input.

  - [PR #242](https://github.com/bounswe/bounswe2026group5/pull/242): Implemented four mentorship request and match API endpoints with serializers, permission and workflow validation, and OpenAPI documentation. Includes 35 unit and integration tests covering authentication, edge cases, and constraint errors.
    - Test file: [backend/mentorship/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/tests.py)

### Additional Information

- Took on the mentor role during the milestone demo presentation and answered audience questions. Reviewed a lot of PR's carefully.
---
## Mehmet Ali Özdemir (Backend)
### 1. Responsibilities:

### 2. Main Contributions:

### 3. Significant Issues (Top 3 per category):

  - **Code-Related:**

    - [Issue #ID]: [Brief explanation]

    - [Issue #ID]: [Brief explanation]

  - **Non-Code-Related:**

    - [Issue #ID]: [Brief explanation]

### 4. Pull Requests:

  - [PR #ID]: [Description] - [Conflict Resolution if applicable]

    - [Description of test] - [Link to test file]

### Additional Information

[Listing contributions which may be technical or non-technical that helped your team perform well during the demo could be a good idea]

---

## Ebubekir Sıddık Erden (Frontend)
### 1. Responsibilities:
- Creating designs of dashboard and schedule pages of website
- Creating designs of profile, dashboard, discovery, schedule, and getting to know you pages in mobile app
- Integrating backend with mobile app, writing react queries
- Ensuring connections between pages and flows in mobile app

### 2. Main Contributions:

I mostly worked at mobile development. Initialized mobile folder with according to our tech stack, designed modular profile, schedule, dashboard, discovery, settings and getting to know you pages in mobile. Also, write react queries to connect them to common backend. I added test files where applicable. In website, I did the initial designs of schedule and dashboard pages. I also helped class diagram initialization, preparing sequence, use case diagrams and scenarios with mock images. 

### 3. Significant Issues (Top 3 per category):

  - **Code-Related:**

    - [Issue #282](https://github.com/bounswe/bounswe2026group5/issues/282): Wiring backend integrations to ensure mvp demo flow works: finding mentor through discovery page, analyzing profile page, sending request, and getting a response
    - [Issue #179](https://github.com/bounswe/bounswe2026group5/issues/179): Creating modular profile page design for mobile page, including availability slot selector/editor, profile name/bio editor, settings page, skills showcases specialized by role and its editor.
    - [Issue #111](https://github.com/bounswe/bounswe2026group5/issues/111): Created initial design of schedule page, including local calendar and session tracker components. Applied similar design for mobile app as well

  - **Non-Code-Related:**

    - [Issue #53](https://github.com/bounswe/bounswe2026group5/issues/53): Created initial class diagrams and relations.
    - [Issue #60](https://github.com/bounswe/bounswe2026group5/issues/60): Created sequence diagram for login/logout flows
    - [Issue #34](https://github.com/bounswe/bounswe2026group5/issues/34): Created mentor already registered scenario

### 4. Pull Requests:

  - [PR #262](https://github.com/bounswe/bounswe2026group5/pull/262): This update integrates the React mobile app with the Django backend, replacing mock data with real API flows for the mentorship MVP. It implements secure JWT authentication, an end-to-end mentor discovery experience with multi-select skill filtering, and dynamic dashboard and scheduling features powered by React Query. To validate these complex workflows—including the two-phone mentor/mentee verification process—the PR also introduces robust, Docker-based seeding scripts for realistic demo data alongside expanded unit testing coverage.

    - Discover page unit tests - [discover.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/dev/mobile/__tests__/app/discover.test.tsx)
    - Discover filter component unit test - [DiscoverFilterModal.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/dev/mobile/__tests__/components/DiscoverFilterModal.test.tsx)
  - [PR #144](https://github.com/bounswe/bounswe2026group5/pull/144): Initialized mobile folder architecture, including root tree, jtest, tailwind, expo, and babel configs, layout and more.
  - [PR #141](https://github.com/bounswe/bounswe2026group5/pull/141): Introducing a dedicated, dual-mode /schedule route to handle scheduling tasks. The new page features a responsive, interactive calendar with color-coded session chips and dynamic day-filtering for the session data table. 
    - Schedule page unit test - [schedule.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/schedule.test.tsx)
     

### Additional Information
I helped the team by navigating through mobile app features from computer during presentation to ensure seamless cooperation between presentation and speakers.

--- 

## Turgut Gürel (Web Frontend)

**Responsibilities:**
Web frontend developer and infrastructure contributor. Responsible for Docker Compose setup, session management modal, and admin panel scaffolding.

**Main Contributions:**
Set up the Dockerized local development environment (Docker Compose with PostgreSQL, Django, and Vite containers), implemented the Session Management Modal for the mentor dashboard view, and scaffolded the admin panel page structure. 4 commits and 3 merged PRs.

**Significant Issues (Top 3 per category):**

**Code-Related:**
- [Issue #140](https://github.com/bounswe/bounswe2026group5/issues/140): Implemented Session Management Modal (Mentor View) — meeting link input, reschedule/cancel actions
- [Issue #174](https://github.com/bounswe/bounswe2026group5/issues/174): Created Admin Panel Page — stats overview and user management table scaffolding
- [Issue #102](https://github.com/bounswe/bounswe2026group5/issues/102): Setup Docker Compose and Dockerfiles for containerized development

**Non-Code-Related:**
- [Issue #169](https://github.com/bounswe/bounswe2026group5/issues/169): Updated past issue information to reflect current standards
- [Issue #165](https://github.com/bounswe/bounswe2026group5/issues/165): Created future backend issues for sprint planning
- [Issue #59](https://github.com/bounswe/bounswe2026group5/issues/59): Created Sequence Diagram for Search and Filter flow

**Pull Requests:**
- [PR #121](https://github.com/bounswe/bounswe2026group5/pull/121): Add dockerized local development setup — Docker Compose with db, backend, frontend services (6 files)
- [PR #166](https://github.com/bounswe/bounswe2026group5/pull/166): Add SessionManagementModal to mentor dashboard — meeting link management and session actions (3 files)


**Tests:**
- Session Management Modal is covered by the mentor dashboard test suite — [dashboard.test.tsx](web/src/routes/_authorized/__tests__/dashboard.test.tsx)

**Additional Information**
The Docker Compose setup became the standard development workflow adopted by the entire team, enabling consistent environments across different machines and OSes.

---

## İnan Kazancı (Frontend)

### 1. Responsibilities:
Main responsible person from frontend. I choose the frameworks and tools to use in both mobile and web. Did plenty of work both in reviewing and coding.

### 2. Main Contributions:
I initialized the frontend with TanStack Router and React, and also installed React Query later. I laid the ground for the web (made the first page) and set up the Typography system, ShadCN UI component system, and the first queries in the web. Implemented the profile page and login page in web. Additionally, every page, data, and system in the frontend was connected to the backend by me (search functionality, available slots, profile, etc.). Also played a significant role in reviewing implementations in web frontend and mobile. Throughout the process, I was in close contact with Mehmet Ali, and pushed him to revise quite a few backend endpoints. :)

### 3. Significant Issues (Top 3 per category):

- **Code-Related:**

  - [Issue #172](https://github.com/bounswe/bounswe2026group5/issues/172): Profile page updated to reflect its true purpose. Varying views depending on whether the user is a mentor or mentee, edit modals, availability slot view (Availability Calendar component), and title displayed as expected.
  - [Issue #177](https://github.com/bounswe/bounswe2026group5/issues/177): Most challenging issue, probably. Implemented persistent auth. It's not overly complex, but it's tricky since it sets the foundation for how React Query is used throughout the app.
  - [Issue #227](https://github.com/bounswe/bounswe2026group5/issues/227): Connected the web application with the relevant search endpoint and made a couple of UI adjustments along the way.

- **Non-Code-Related:**

  - [Issue #17](https://github.com/bounswe/bounswe2026group5/issues/17): Created the meeting notes template.
  - [Issue #45](https://github.com/bounswe/bounswe2026group5/issues/45): Finalized the use case diagram and merged it with Mehmet Ali and Ebubekir.
  - [Issue #62](https://github.com/bounswe/bounswe2026group5/issues/62): Created the sequence diagram for the edit profile use case.

### 4. Pull Requests:
(writing only 1 for the sake of simplicity)
- [PR #287](https://github.com/bounswe/bounswe2026group5/pull/287): *(Related to [Issue #227](https://github.com/bounswe/bounswe2026group5/issues/227))* Connected the discover page with the backend API.
  - Manually tested by populating the database and filtering/searching through mentors.

### Additional Information

I reviewed a lot of PRs. Even though I didn't have the time or energy to write all of the frontend myself, I wanted to be *aware* of every aspect of it. Especially in web, where I didn't want any code in the repo that wasn't written or reviewed by me, so I could debug quickly if needed.

---

## Enes Öztürk (Frontend)
### 1. Responsibilities:
- Creating designs of first part of the register page connections, and discover pages of website

- Creating designs of register, login, connections pages in mobile app

- Integrating backend with mobile app's connections, register and login pages; writing react queries

### 2. Main Contributions:
Helped in web development and mobile development. Created register page which is before the getting to know part of registration process, discover page, and connections page in the web. Also created register, login, connections pages with backend connections in the mobile app.


### 3. Significant Issues (Top 3 per category):

- **Code Related:**
	- [Issue #246](https://github.com/bounswe/bounswe2026group5/issues/246): Implementing the connection page in the mobile app which mentees can see their mentors and mentors can see their mentees also their messages. Also connecting the page with backend API's via the React queries.
	- [Issue #168](https://github.com/bounswe/bounswe2026group5/issues/168): Implementing the discover page in the web which users can see other mentees or mentors based on their relevant skills. There is also a filter mechanism in terms of name, surname, skills field.
	- [Issue #178](https://github.com/bounswe/bounswe2026group5/issues/178): Implementing the login page in the mobile app.

- **Non-Code-Related:**
	- [Issue #41](https://github.com/bounswe/bounswe2026group5/issues/41): Participating the customer meeting and updating the wiki page based on taken notes during the meeting.

### 4. Pull Requests:

- [PR #243](https://github.com/bounswe/bounswe2026group5/pull/243): This update implements the comprehensive connections interface, enabling users to view their entire mentorship network in one place. The update features dynamic skill filtering and 'Load More' pagination. 
	- Connections page Unit test - [connections.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/dev/web/src/routes/_authorized/__tests__/connections.test.tsx)

### Additional Information

- I took the notes about feedback and customer reactions during the milestone demo presentation.
- I participated in the stakeholder meeting and asked relevant questions regarding the project requirements.

---

## Mehmet Emin Algül (Frontend)
### 1. Responsibilities:
- Designing and implementing the core user profile interface for the web platform.
- Developing the mentee-side mentorship booking workflow, including request modals and session viewing.
- Maintaining project documentation and weekly progress tracking on the wiki.

### 2. Main Contributions:
Contributed to the frontend by building the foundational Profile Page, ensuring it supports the dual role requirements (Mentee-Mentor).

### 3. Significant Issues (Top 3 per category):

  - **Code-Related:**

    - [Issue #109](https://github.com/bounswe/bounswe2026group5/issues/109): Designed and implemented the initial Profile Page UI, creating a clean layout for user bios, skills, and roles.

  - **Non-Code-Related:**

    - [Issue #113](https://github.com/bounswe/bounswe2026group5/issues/113): Managed the creation and population of the Weekly Meeting 5 wiki page, documenting team decisions and progress.
 
    - [Issue #163](https://github.com/bounswe/bounswe2026group5/issues/163): Drafted the technical requirements and task breakdown for Profile Edit functionality.
   
    - [Issue #249](https://github.com/bounswe/bounswe2026group5/issues/249): Participated in the review and testing of the final Profile Edit implementation to ensure UI consistency.

### 4. Pull Requests:

  - [PR #152](https://github.com/bounswe/bounswe2026group5/pull/152): Developed and integrated the foundational Profile Page for the web platform, supporting both authenticated and guest viewing modes. (4 files)


### Additional Information

- Active in the deliverable preparation phase for Milestone 1, focusing on ensuring the web UI was polished for the live demo.
- Contributed to the "Lab 7: MVP Demo Plan" by defining user scenarios for the profile setup flow.
---