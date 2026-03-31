# MVP Launchpad: Campus-Neighborhood Mentorship Network

**Target Deployment Date:** 06/04/2026 | **Status:** 🟡 Pending

## 1. Executive Summary & Success Criteria
The Minimum Viable Product (MVP) release focuses on delivering the foundational end-to-end flow of the application. Our primary goal is to establish a functional, stable, and deployable baseline without complex secondary features (like scheduling, live messaging, or maps).

**🏆 The MVP is successful when:**
1. A user can successfully register and manage a secure session.
2. A user can create a customizable profile with dual Mentor/Mentee capabilities and privacy toggles.
3. A guest or user can discover mentors via a search/filter system based on unstructured skills.
4. A mentee can request a mentorship package (with an optional cover letter).
5. A mentor can accept or reject that request.
6. The entire flow occurs on a clean, working, and publicly accessible deployed environment.

---

## 2. Scope Matrix (In vs. Out)

To ensure we hit our baseline goals, we are strictly scoping the MVP. Everything outside of the core connection workflow is deferred to v1.1 or later.

| Feature Area | ✅ MVP Scope (Foundation & Core Flow) | ❌ Deferred (Post-MVP) |
| :--- | :--- | :--- |
| **Authentication** | Email/Password, Hashing, Session Routing, 3 Access Levels (Guest, User, Admin). | OAuth (Google, Apple, etc.). |
| **User Profiles** | Dual roles (Mentor/Mentee), bio, visibility toggles (public/hidden, initials vs. full name). | Profile picture uploads. |
| **Discovery** | Search & filter mentors by unstructured skills/topics. Guest browsing. | Map interface, Geolocation filters, Forums. |
| **Connections** | Mentor packages/listings, Mentorship requests (w/ optional cover letters), Accept/Reject workflow, limit of 1 active request per mentor. | Direct messaging, file sharing, note-taking. |
| **Logistics** | *None. The MVP ends at the successful match.* | Scheduling, Calendars, Workshops, Feedback/Ratings, Notifications, Reporting. |
| **Infrastructure** | Repo setup, CI/CD pipeline, DB schema, basic Admin UI, staging/prod deployment. | WCAG strict audits, Mobile App deployment. |

---

## 3. Execution Phases

Instead of strict weekly sprints, the MVP is divided into sequential phases. A phase must be functionally complete before the team shifts focus to the next.

### Phase 1: Groundwork & Infrastructure
*   **Repo & CI/CD:** Initialize repository, issue templates, and automated build/test pipelines.
*   **Database Setup:** Design and provision initial schema (Users, Profiles, MentorshipPackages, Requests).
*   **Auth System:** Build `Register`, `Login`, and `Logout` endpoints. Implement password hashing and JWT/Session management.
*   **Routing & Roles:** Implement basic frontend routing and backend middleware for Guest, User, and Admin access.

### Phase 2: Profiles & Discovery Engine
*   **Profile Management:** Build frontend forms and backend CRUD for user profiles (supporting dual Mentor/Mentee states).
*   **Privacy Engine:** Implement logic for visibility toggles (public/private fields, initials masking).
*   **Mentorship Packages:** Allow mentors to create specific listings detailing academic/skill levels.
*   **Search Interface:** Build a search bar and filter system allowing guests and users to query unstructured skills/topics.

### Phase 3: The Connection Workflow
*   **Request System:** Build the flow for mentees to request a package. Include the optional cover letter text field.
*   **Spam Prevention:** Enforce the backend constraint: 1 active/pending request per mentee-mentor pair.
*   **Response Workflow:** Build the Mentor dashboard UI to view, accept, or reject incoming requests.

### Phase 4: Polish & Launch
*   **Deployment:** Push backend, frontend, and DB to a live staging/production environment.
*   **Testing:** Run integration tests on the core flow. 
*   **UI/UX Pass:** Ensure the interface is clean, responsive, and handles error states (e.g., bad passwords, empty search results) gracefully.

---

## 4. Requirements Traceability

*A quick map of the SRS document to our MVP scope.*

| Req ID | Description | MVP Status |
| :--- | :--- | :--- |
| **1.1.1.x** | Roles (Guests, Users, Admins) | ✅ Included |
| **1.1.2.1-4** | Email Auth, Logout, Secure Passwords | ✅ Included |
| **1.1.2.5** | OAuth Integration | ❌ Deferred |
| **1.1.3.x** | Profiles, Visibility Toggles, Initials Display | ✅ Included (Except Pictures) |
| **1.1.4.x** | Mentor Packages, Requests, Accept/Reject, Spam limit | ✅ Included |
| **1.1.5.x** | Direct Messaging & File Sharing | ❌ Deferred |
| **1.1.6.x** | Feedback & Ratings | ❌ Deferred |
| **1.1.7 - 1.1.9** | Notifications, Scheduling, Workshops | ❌ Deferred |
| **1.2.1.1-4** | Search & Filtering | ✅ Included |
| **1.2.1.5-6** | Map Interface & Geolocation | ❌ Deferred |

---

## 5. Launch Pad (QA & Definition of Done)

### Testing Targets
*   **Auth Constraints:** Unique email enforcement, password strength validation, strict route guarding for non-logged-in users trying to send requests.
*   **Privacy Logic:** Ensure guests viewing a profile only see fields marked `public` and see initials if the user opted out of full-name display.
*   **Workflow Constraints:** Verify a mentee cannot spam a mentor with multiple pending requests.

### Deployment Checklist
- [ ] CI/CD pipeline runs without failing.
- [ ] Database is hosted and connected to the live backend.
- [ ] Frontend is deployed and successfully communicating with the live backend API.
- [ ] Application is secured via HTTPS.
- [ ] Dummy/test data is seeded for the initial production launch so the search isn't empty.

### Definition of Done
A phase or feature is "Done" when:
1. Code is peer-reviewed and merged into the main branch.
2. It is deployed to the staging/production environment.
3. It passes the core manual smoke test (e.g., creating a user from scratch and testing the new feature).