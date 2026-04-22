# Milestone 2 Review

## Project Status

**Campus Neighborhood Mentorship Network** (Neighborship) has concluded its second major development milestone. Building upon the core scheduling and discovery foundations established in the MVP, this milestone focused on enriching the mentorship lifecycle with communication channels, dynamic discovery, user feedback, and comprehensive system notifications across both Web and Mobile platforms.

### Project-wide Decisions

The core tech stack remains identical to the MVP (React/TanStack for Web, React Native for Mobile, Django/PostgreSQL for Backend). However, specific architectural and infrastructural decisions were made during this milestone:

  * **Domain Architecture Refactor:** A full-stack domain architecture refactor was finalized and validated to ensure cleaner separation of concerns between modules (e.g., messaging, scheduling, profiles).
  * **CI/CD Enhancements:** Mobile test workflows were integrated into GitHub Actions, ensuring that all three codebases (Backend, Web, Mobile) now have automated CI gates preventing regressions.

### Milestone Specific Decisions

For Milestone 2, the team prioritized features that transition the platform from a simple booking tool into a continuous mentorship environment. The implemented core features include:

  * **Messaging System:** Real-time and persistent private messaging interfaces for matched users on both web and mobile, supported by a robust backend module.
  * **Notification Engine:** Implementation of structured notification history and in-app notification triggers for core interactions (booking, cancellation, messages) across all platforms.
  * **Feedback and Rating:** A mutual user rating system featuring threshold-based public ratings (to preserve anonymity) and written feedback capabilities.
  * **Dynamic Discovery:** Enhancements to the discovery pages on Web and Mobile to dynamically display "New Mentors" and "Popular Mentors."
  * **Advanced Session Management:** APIs and UI flows for session rescheduling, match deactivation (ending relationships), and viewing past/completed sessions histories.
  * **Account Customization & Moderation:** Introduction of manual username selection during onboarding and the creation of the initial Admin Panel interface.

## Deliverables

| Deliverable | Status |
| :--- | :--- |
| [Software Requirements Specification](https://github.com/bounswe/bounswe2026group5/wiki/Requirements) | ☑️ |
| [Class Diagram](Class-Diagram)                        | ☑️ |
| [Use Case Diagram](Use-Case-Diagram-(Final))                     | ☑️ |
| [Sequence Diagrams](Sequence-Diagrams)                    | ☑️ |
| [Prerelease (0.2.0-alpha)](https://github.com/bounswe/bounswe2026group5/releases/tag/milestone-2) | ☑️ |
| [Milestone 2 Review](https://github.com/bounswe/bounswe2026group5/wiki/Milestone-2-Review) | ☑️ |

## Requirements

The following table highlights the key requirements that were targeted, advanced, or completed during Milestone 2.

| Number | Description | Status |
| :--- | :--- | :--- |
| 1.1.1.3.1 | Admins shall be able to manage user accounts (e.g., suspend/ban). | Partially Implemented (Admin Panel created) |
| 1.1.3.5 | Users shall be able to edit their profile information (Username selection). | Implemented |
| 1.1.5.1 | Users shall be able to exchange messages with other users. | Implemented |
| 1.1.5.2 | Messages shall be private between the communicating users. | Implemented |
| 1.1.6.1 | The system shall allow mentors and mentees to provide feedback to each other. | Implemented |
| 1.1.6.3 | The system shall update and display a mentor's average public rating only after a defined threshold. | Implemented |
| 1.1.7.1 | The system shall provide a notification mechanism to inform users about relevant events. | Implemented |
| 1.1.8.3 | Users shall be able to reschedule their upcoming mentorship sessions from the calendar. | Implemented |
| 1.1.11.2 | The system shall support a clear request lifecycle with status transitions (Match Deactivation added). | Implemented |
| 1.1.13.1 | The system shall provide clear success and failure notifications (API response to UI mapping). | Implemented |
| 1.2.1.7 | The system shall feature dynamic UI lists to improve discovery (New/Popular). | Implemented |
| 1.2.2.1 | The system shall provide admins with a report review interface (Admin Panel). | Partially Implemented |

## Testing

### Test plan & strategy

Building upon the MVP strategy, Milestone 2 placed a heavy emphasis on aggressively expanding test coverage across all domains. Significant effort was allocated to explicitly increasing Web and Mobile test coverage, as well as adding comprehensive Backend integration tests for the newly introduced complex modules (Discovery, Mentorship Request Flow, Feedback & Rating, Session Scheduling, and Private Messaging). Mobile tests are now successfully integrated into GitHub Actions, achieving CI parity with the backend and web environments.

### Test Execution Reports

All HTML/XML test report artifacts are included in the prerelease assets.

**Backend API**

  * Test Environment and Tools: Executed locally in Docker Compose with a PostGIS test database using Django test runner. Validated in GitHub Actions.
  * Test Results Summary: Total **379**, Pass **379**, Fail **0**, Skip **0**.
  * Execution Time: **423.741s**.

**Web App**

  * Test Environment and Tools: Executed locally with Vitest and coverage reporters. Validated in GitHub Actions.
  * Test Results Summary: Total **135**, Pass **135**, Fail **0**, Skip **0**.
  * Execution Time: **20.84s**.

**Mobile App**

  * Test Environment and Tools: Executed locally using Jest in CI mode. Now validated in GitHub Actions via the newly added Mobile Test Workflow.
  * Test Results Summary: Total **227**, Pass **227**, Fail **0**, Skip **0**.
  * Execution Time: **15.842s**.

---

### Detailed Coverage Metrics

To ensure a high standard of code quality and maintainability, test coverage was measured across four key metrics: Statements, Branches, Functions, and Lines. The detailed breakdown for each platform is provided below.

#### Web Application Coverage
*Generated via Vitest coverage reporters.*

| Scope | Metric | Coverage (%) | Passed / Total |
| :--- | :--- | :--- | :--- |
| **Lines** | Execution of executable lines of code | **53.05%** | 3313 / 6245 |
| **Statements** | Execution of individual code statements | **53.05%** | 3313 / 6245 |
| **Functions** | Execution of defined functions/methods | **60.31%** | 152 / 252 |
| **Branches** | Execution of control structures (if/else, switch) | **79.15%** | 448 / 566 |

#### Mobile Application Coverage
*Generated via Jest (jest-expo) coverage reporters.*

| Scope | Metric | Coverage (%) | Passed / Total |
| :--- | :--- | :--- | :--- |
| **Lines** | Execution of executable lines of code | **72.49%** | 1336 / 1843 |
| **Statements** | Execution of individual code statements | **72.01%** | 1377 / 1912 |
| **Functions** | Execution of defined functions/methods | **63.5%** | 348 / 548 |
| **Branches** | Execution of control structures (if/else, switch) | **60.46%** | 930 / 1538 |

#### Backend API Coverage
*Generated via Coverage.py.*

| Scope | Statistics |
| :--- | :--- |
| **Total** | **97.47%** |
| **Covered lines** | 2093 |
| **Missing lines** | 41 |
| **Statements** | 2134 |

### Impact Analysis

**Coverage Enhancements:**

  * **Backend API:** Coverage remains exceptionally high (**97.47%**). Dedicated suites were added for endpoints handling dynamic discovery lists, session rescheduling, match deactivation, and messaging, ensuring that edge cases in authorization and data integrity are thoroughly protected.
  * **Web & Mobile Apps:** Targeted efforts were made to increase meaningful test coverage on the frontend. The conversion of raw API responses to user-friendly UI messages and complex state changes (like the pending/booked slot indicators) are now verified programmatically.

**Bug Detection & Resolution:**
During the milestone, several critical workflow bugs were identified and patched before the release:

1.  Fixed a broken cancellation flow on the web frontend.
2.  Resolved mobile navigation state issues where the back button broke the account registration flow and allowed access after logout.
3.  Addressed UI clipping issues (e.g., the Discover Page search bar height on mobile).

## Planning and Team Process

### Description

The team maintained the weekly synchronization meetings via Google Meet and the heavily utilized WhatsApp groups (General, Frontend, Backend). With the foundational architecture established in the MVP, the team shifted towards a more concurrent development model. Frontend and Backend developers collaborated closely on API payload structures, specifically for complex integrations like the structured notification history and the threshold-based rating system.

#### Evaluation

**What Went Well**

  * **Testing Infrastructure:** Integrating the Mobile App into GitHub actions and systematically addressing the technical debt in our test coverage gave the team much higher confidence during merges.
  * **Complex Feature Delivery:** The successful implementation of real-time-like features (polling for global notifications, messaging) across both web and mobile simultaneously demonstrates strong cross-team alignment.
  * **Issue Resolution:** The team was proactive in logging and resolving UX/UI bugs (navigation breaks, height issues) alongside feature development, leading to a much more polished end-user experience.

**Challenges**

  * **API Contract Iterations:** Features like the dynamic discovery lists and messaging required a few iterations to get the data payloads optimized for both web and mobile clients.
  * **State Management Complexity:** Handling the UI states for slots changing from "available" to "pending/booked", and gracefully handling reschedules required significant frontend logic adjustments.

**Action Items for the Next Milestone**

* **Implement External Integrations (OAuth, Maps, and Calendar):** Prioritize third-party integrations to elevate the platform's core UX. This includes setting up OAuth for seamless authentication (Google, Apple, Facebook), integrating mapping APIs (e.g., Google Maps or OpenStreetMap) for radius-based mentor discovery, and syncing availability with external services like Google Calendar.
* **Develop the "Time Tunnel" Experience:** Design and implement a dedicated chronological journey log UI for matched users. This feature will visualize their mentorship history, allowing them to track specific academic/skill achievements (e.g., "Finished React Basics") and human-dimension milestones (e.g., "First Coffee Meeting").
* **Expand Platform Scope (Group Sessions & Community Forum):** Transition beyond strictly 1-on-1 interactions by introducing group sessions and workshops with customizable participant thresholds. Additionally, implement a community forum (with community tags/public groups) to facilitate broader discussions and bridge virtual communities.
* **Upgrade Communication & Moderation Tools:** Enhance the existing messaging infrastructure to support Markdown formatting and in-chat file sharing (PDFs, images, audio). Concurrently, finalize the Admin Panel to provide a robust moderation interface for reviewing user reports while strictly maintaining private message encapsulation.
* **Ensure Production Readiness & Final Polish:** Shift focus toward final product delivery. This entails generating comprehensive, production-grade API documentation, implementing mentee overload warnings for accountability, and conducting rigorous final testing (potentially including E2E tests) to ensure all external API integrations and advanced features operate seamlessly before the final handoff.