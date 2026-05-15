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
    *   **Components**: [`ReportUserDialog.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/__tests__/ReportUserDialog.test.tsx), [`MentorAvailabilityModal.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/dashboard/__tests__/MentorAvailabilityModal.test.tsx), [`ExpertiseEditModal.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/dashboard/__tests__/ExpertiseEditModal.test.tsx), [`AuthorizedHeader.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/__test__/AuthorizedHeader.test.tsx), [`AvailabilityCalendar.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/__tests__/AvailabilityCalendar.test.tsx), [`ProfilePageView.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/__tests__/ProfilePageView.test.tsx).
    *   **Logic & Queries**: [`MentorshipQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/MentorshipQueries.test.ts), [`AuthQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/AuthQueries.test.ts), [`DiscoverQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/DiscoverQueries.test.ts), [`MessagingQueries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/__tests__/MessagingQueries.test.ts), [`apiError.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/__tests__/apiError.test.ts), [`useFirestoreMessages.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/hooks/useFirestoreMessages.test.ts).

*   **Mobile Unit & UI Tests (Jest)**:
    *   **Screens**: [`dashboard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/dashboard.test.tsx), [`discover.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/discover.test.tsx), [`messages/conversation.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/messages/conversation.test.tsx), [`community-detail.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/community-detail.test.tsx), [`connection-journey.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/connection-journey.test.tsx), [`profile.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/profile.test.tsx).
    *   **Components**: [`SessionCard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/dashboard/SessionCard.test.tsx), [`WorkshopCard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/community/WorkshopCard.test.tsx), [`TimelineEventCard.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/timeline/TimelineEventCard.test.tsx), [`NotificationBell.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/notifications/NotificationBell.test.tsx), [`EditSkillsModal.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/profile/EditSkillsModal.test.tsx), [`ProfilePostComposer.test.tsx`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/profile/ProfilePostComposer.test.tsx).
    *   **Library**: [`mentorship-queries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/mentorship-queries.test.ts), [`workshops-queries.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/workshops-queries.test.ts), [`notifications.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/notifications.test.ts), [`uploads.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/uploads.test.ts), [`useFirestoreMessages.test.ts`](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/hooks/useFirestoreMessages.test.ts).

## 3. Impact Analysis

### Coverage
The tests implemented in this milestone provide high coverage for the most critical user-facing changes:
*   **Community Interactions**: 100% coverage for "Join/Leave Community" and "Post to Community" logic.
*   **Workshop Lifecycle**: Exhaustive testing of edge cases for workshop capacity, including simultaneous "Join" requests.
*   **Privacy Controls**: Verified that private location data and full names are correctly hidden according to user settings in all API responses.
*   **Detailed Coverage Reports**:
    *   [Backend Coverage (HTML)](file:///home/cydonia01/Desktop/bounswe2026group5%20backup/reports/coverage/backend/index.html)
    *   [Frontend Coverage (LCOV)](file:///home/cydonia01/Desktop/bounswe2026group5%20backup/reports/coverage/web/lcov-report/index.html)

### Bug Detection
The rigorous testing suite identified and resolved several critical issues before the final release:

1.  **Workshop Capacity Overrun**: An initial race condition was discovered where multiple users could join a workshop at the same millisecond, exceeding the `max_participants` limit. This was caught by our concurrent integration tests and resolved by adding a database-level constraint and an atomic `F()` expression check in the backend view.
2.  **Tag Search FieldError**: A complex query bug was caught where filtering mentors by multiple community tags simultaneously resulted in a Django `FieldError`. The tests ensured that the normalization logic for many-to-many query parameters is now robust.
3.  **Notification Actor Linkage**: Automated E2E tests identified that certain notifications (like "New Participant Joined") were missing the `actor` data, preventing the mobile UI from showing the participant's name. This was fixed by updating the Notification Serializer.

### Readiness
The current test suite confirms that the system is stable and ready for an **Official Release**:
*   **Regression Protection**: All features from Milestones 1 and 2 remain functional and verified.
*   **Production Parity**: Tests were executed against a containerized environment mirroring the production deployment, ensuring that storage (Google Cloud) and authentication (Google OAuth) work as expected under load.
*   **UX Consistency**: The passing E2E tests across both Web and Mobile platforms demonstrate a cohesive experience for the "Mentorship Journey" and "Community" features.

---

## Appendix: Report Generation Guide

To generate the reports linked above, execute the following commands in your local environment:

### Backend Reports
To generate reports inside the Docker container:
```bash
# 1. Ensure dependencies are installed (one-time or rebuild)
docker compose exec backend pip install pytest-django pytest-html pytest-cov

# 2. Run tests and generate self-contained HTML
docker compose exec backend python -m pytest --html=reports/backend_report.html --self-contained-html --junitxml=reports/backend_report.xml --cov=. --cov-report=html:reports/coverage
```
### Web Reports
To generate reports inside the Docker container:
```bash
# Portable Single-File Report
# This now uses the built-in 'html' reporter with 'singleFile: true' configured in vite.config.ts
docker compose exec frontend npm run test -- --coverage

# Interactive SPA Report (For local deep-dive)
docker compose exec frontend npm run test -- --reporter=html --reporter=junit --outputFile.junit=reports/web_report.xml --outputFile.html=reports/test-results/index.html --coverage

# Playwright E2E reports
# 1. Install browsers inside the container (Required for first run in Docker)
docker compose exec frontend npx playwright install --with-deps chromium

# 2. Run the tests
docker compose exec frontend npx playwright test --reporter=html,junit
```

**Viewing Web Reports (Test & Coverage):**
The HTML reports (both Test Results and Coverage) are interactive applications and **must be served** via a web server to load data correctly.

1. **Reclaim Ownership** (if generated via Docker):
```bash
sudo chown -R $USER:$USER web/reports
```

2. **Serve and View**:
```bash
# To view Test Results
npx serve web/reports/test-results

# To view Coverage Reports
npx serve web/reports/coverage
```

3. **Sharing Reports**:
If you need to send these reports to someone else, the best method is to **zip the folder** first to preserve the interactive assets:
```bash
zip -r web_coverage_report.zip web/reports/coverage
```
Alternatively, if running locally:
```bash
cd web
# Unit/Integration reports
npm run test -- --reporter=html --reporter=junit --outputFile=reports/web_report.xml --coverage
# Playwright E2E reports
npx playwright test --reporter=html,junit
```

### Mobile Reports
To generate reports locally:
```bash
cd mobile
# 1. Install required reporters
npm install --save-dev jest-html-reporter jest-junit

# 2. Run Jest with HTML test results and Coverage reports
npm test -- --reporters=default --reporters=jest-html-reporter --reporters=jest-junit --coverage --coverageDirectory=reports/coverage
```

**Generated Artifacts:**
- **Test Result HTML**: `mobile/test-report.html`
- **JUnit XML**: `mobile/junit.xml`
- **Coverage HTML**: `mobile/reports/coverage/lcov-report/index.html`
