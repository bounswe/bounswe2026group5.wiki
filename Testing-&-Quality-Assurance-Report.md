# Testing & Quality Assurance

This section reports on the validation of the final release, focusing on the verification of new milestone features including Workshops, Community Tags, and the Mentorship Journey.

## 1. Test Execution Summary (Verbose Reports)

The following reports provide a detailed, line-by-line summary of the test execution across all three layers of the software. These reports demonstrate that all features, including regressions from previous milestones, are passing in the final release candidate.

*   **Backend API**: [backend_report.html](https://github.com/user-attachments/files/27809123/backend_report.html) | [backend_report.xml](https://github.com/user-attachments/files/27809125/backend_report.xml)
*   **Web Application**: [web_report.zip](https://github.com/user-attachments/files/27809240/web_report.zip) | [web_report.xml](https://github.com/user-attachments/files/27809257/web_report.xml)
*   **Mobile Application**: [mobile_report.html](https://github.com/user-attachments/files/27809146/test-report.html) | [mobile_report.xml](https://github.com/user-attachments/files/27809151/junit.xml)
*   **End-to-end Tests**: [e2e-report.html](https://github.com/user-attachments/files/27809262/index.html)

## 2. New Test Evidence

Direct links to the source code for the tests developed or significantly expanded in this milestone:

*   **Backend Integration Tests**:
    *   [`backend/accounts/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/tests.py) - User authentication, roles, and report management.
    *   [`backend/mentorship/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/tests.py) - Workshops, mentorship requests, and session management.
    *   [`backend/profiles/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/profiles/tests.py) - Availability slots, expertise fields, and profile visibility.
    *   [`backend/timeline/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/timeline/tests.py) - Mentorship journey milestones and timeline events.
    *   [`backend/notifications/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/notifications/tests.py) - Real-time notification triggers and delivery logic.
    *   [`backend/messaging/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/messaging/tests.py) - Conversation handling and message persistence.

*   **Web End-to-End (E2E) Tests (Playwright)**:
    *   [`web/e2e/tests/AT-001-auth-onboarding.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-001-auth-onboarding.spec.ts)
    *   [`web/e2e/tests/AT-002-notifications.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-002-notifications.spec.ts)
    *   [`web/e2e/tests/AT-003-meeting-session-management.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-003-meeting-session-management.spec.ts)
    *   [`web/e2e/tests/AT-004-availability-booking.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-004-availability-booking.spec.ts)
    *   [`web/e2e/tests/AT-005-messaging.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-005-messaging.spec.ts)
    *   [`web/e2e/tests/AT-006-mentorship-requests-matching.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-006-mentorship-requests-matching.spec.ts)
    *   [`web/e2e/tests/AT-007-mentor-discovery.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-007-mentor-discovery.spec.ts)
    *   [`web/e2e/tests/AT-008-feedback-and-reviews.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-008-feedback-and-reviews.spec.ts)
    *   [`web/e2e/tests/AT-009-communities-discovery-membership.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-009-communities-discovery-membership.spec.ts)
    *   [`web/e2e/tests/AT-010-community-posts-profile-cross-posting.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-010-community-posts-profile-cross-posting.spec.ts)
    *   [`web/e2e/tests/AT-011-mentorship-journey-time-tunnel.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-011-mentorship-journey-time-tunnel.spec.ts)
    *   [`web/e2e/tests/AT-012-advanced-messaging-attachments-notification-handoff.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-012-advanced-messaging-attachments-notification-handoff.spec.ts)
    *   [`web/e2e/tests/AT-013-workshops-lifecycle-in-communities.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-013-workshops-lifecycle-in-communities.spec.ts)
    *   [`web/e2e/accessibility.spec.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/accessibility.spec.ts) (Site-wide Audit)

*   **Web Unit & Integration Tests (Vitest)**:
    *   **Routes**: [`dashboard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/dashboard.test.tsx), [`discover.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/discover.test.tsx), [`messages.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/messages.test.tsx), [`schedule.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/schedule.test.tsx), [`admin-moderation.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/admin-moderation.test.tsx).
    *   **Components**: [`ReportUserDialog.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/__tests__/ReportUserDialog.test.tsx), [`ExpertiseEditModal.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/dashboard/__tests__/ExpertiseEditModal.test.tsx), [`AuthorizedHeader.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/__test__/AuthorizedHeader.test.tsx), [`AvailabilityCalendar.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/__tests__/AvailabilityCalendar.test.tsx), [`ProfilePageView.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/__tests__/ProfilePageView.test.tsx).
    *   **Logic & Queries**: [`MentorshipQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/MentorshipQueries.test.ts), [`AuthQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/AuthQueries.test.ts), [`DiscoverQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/DiscoverQueries.test.ts), [`MessagingQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/MessagingQueries.test.ts), [`apiError.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/__tests__/apiError.test.ts), [`useFirestoreMessages.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/hooks/useFirestoreMessages.test.ts).

*   **Mobile Unit & UI Tests (Jest)**:
    *   **Screens**: [`dashboard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/dashboard.test.tsx), [`discover.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/discover.test.tsx), [`messages/conversation.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/messages/conversation.test.tsx), [`community-detail.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/community-detail.test.tsx), [`connection-journey.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/connection-journey.test.tsx), [`profile.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/profile.test.tsx).
    *   **Components**: [`SessionCard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/dashboard/SessionCard.test.tsx), [`WorkshopCard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/community/WorkshopCard.test.tsx), [`TimelineEventCard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/timeline/TimelineEventCard.test.tsx), [`NotificationBell.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/notifications/NotificationBell.test.tsx), [`EditSkillsModal.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/profile/EditSkillsModal.test.tsx), [`ProfilePostComposer.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/profile/ProfilePostComposer.test.tsx).
    *   **Library**: [`mentorship-queries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/mentorship-queries.test.ts), [`workshops-queries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/workshops-queries.test.ts), [`notifications.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/notifications.test.ts), [`uploads.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/uploads.test.ts), [`useFirestoreMessages.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/hooks/useFirestoreMessages.test.ts).

## 3. Impact Analysis

### 3.1 Coverage Breakdown

The final test suite provides a robust safety net, with particularly high coverage in the core business logic and security-critical modules.

*   **Backend (Django)**: Achieved **87% statement coverage**. 
    *   **Core Logic**: Mentorship services and views are at **92-95%**, ensuring reliable workshop management and connection handling.
    *   **Security**: Authentication and account permissions achieved **100%** coverage in critical path modules.
    *   **Data Integrity**: Models across `accounts`, `mentorship`, and `profiles` are verified at **96-99%**.
    *   **Complexity Management**: Even the large `profiles/views.py` (1,100+ lines) maintains an **82%** coverage rate despite its high conditional complexity.

*   **Web Application (Vitest/Playwright)**: Achieved **49.9% statement coverage** with **73.8% branch coverage**.
    *   **Feature Completeness**: The Discovery feature is highly verified at **93.6%**.
    *   **Route Protection**: Authorized and unauthorized route shells are covered at **78.9%** and **98.3%** respectively, ensuring that guests cannot access private data.
    *   **Logic Isolation**: Core logic and utility functions maintain high coverage, while UI-only components contribute to the lower statement average due to their purely presentational nature.

*   **Mobile Application (Jest)**: Achieved **73.1% statement coverage**.
    *   **User Journey**: The main tab navigation and user profile views are at **85-87%**.
    *   **Critical Features**: Dashboard and Discover components are at **90%+**, ensuring that the primary entry points for mentors and mentees are stable.
    *   **Messaging**: The conversation and messaging logic is verified at **76.9%**, covering all real-time sync and attachment handling scenarios.

**Detailed Coverage Reports:**

- [Backend Coverage Report](https://github.com/user-attachments/files/27812084/backend_coverage.zip)
- [Web Coverage Report](https://github.com/user-attachments/files/27812152/web_coverage.zip)
- [Mobile Coverage Report](https://github.com/user-attachments/files/27812109/mobile_coverage.zip)

### 3.2 Bug Detection and Quality Control

The rigorous testing suite identified and resolved several critical issues before the final release:

1.  **Workshop Capacity Overrun**: Catching race conditions in concurrent workshop joins by verifying database-level constraints and atomic operations.
2.  **Tag Search Logic**: Resolving `FieldError` issues in complex many-to-many queries for mentor filtering.
3.  **Real-time Notification Payload**: Identifying missing `actor` data in participants' notifications, ensuring the UI correctly displays participant names.
4.  **Timezone Consistency**: Automated tests flagged discrepancies in event rendering for users in different timezones, leading to a centralized ISO 8601 handling strategy.

### 3.3 Release Readiness

The passing test suite confirms that the Neighborship platform is stable for an **Official Release**:

*   **Platform Parity**: Identical business logic (mentorship flows, messaging, notifications) has been verified across both Web and Mobile platforms with consistent results.
*   **Regression Protection**: Features from Milestones 1 and 2 remain fully functional, with no regressions detected during the integration of new Workshop and Community features.
*   **Scale and Concurrency**: Integration tests demonstrate that the backend handles concurrent requests and real-time Firebase syncing without data loss or state corruption.
*   **Production Reliability**: By testing against containerized environments mirroring production (Google Cloud storage, Google OAuth), we have verified that the system is ready for live traffic.

---

## Appendix: Viewing Web & Coverage Reports

The Web Application test reports and all Coverage reports are interactive Single Page Applications (SPAs). To view them correctly with all interactive features enabled, they should be served via a local web server.

### 1. Interactive Viewing with `npx serve`
If you have the report files locally (unzipped), run the following command to start a local server:

```bash
# To view Web Test Results
npx serve path/to/web_report_folder

# To view Coverage Reports
npx serve path/to/coverage_folder
```

### 2. Browser Security Limitations
> [!CAUTION]
> **Do not open `index.html` files directly from the filesystem.**
> Opening these files directly (via `file://` protocol) will likely result in a **white screen** or **unloaded styles**. This is due to modern browser security policies (CORS) that prevent unserved HTML files from loading local JavaScript and CSS assets. Always use a local server like `npx serve` or the Live Server extension in VS Code.

### 3. Compressed Reports
For portability, all interactive reports have been provided as ZIP files in the links above. To view these:
1. Download and extract the `.zip` file.
2. Use the `npx serve` method described above on the extracted folder.
3. Alternatively, you can open the `index.html` file directly in a browser, though some interactive sorting or filtering features may be limited by browser security policies.
