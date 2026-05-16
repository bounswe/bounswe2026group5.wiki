# Mehmet Ali Özdemir - Individual Testing Report

This page lists my individual testing contributions for the final milestone. For each entry, I provide the associated pull request (or feature context), a description of the testing effort, and the relevant test files.

## 1. [#601](https://github.com/bounswe/bounswe2026group5/pull/601) - Backend Coverage Expansion
- **Description:** Targeted effort to increase backend test coverage across core modules including mentorship, profiles, and accounts.
- **Associated Files:**
  - [backend/accounts/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/tests.py)
  - [backend/mentorship/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/tests.py)
  - [backend/profiles/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/profiles/tests.py)
  - [backend/notifications/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/notifications/tests.py)

## 2. [#563](https://github.com/bounswe/bounswe2026group5/pull/563) - Quality Stabilization & E2E Fixes
- **Description:** Resolved failing tests in the final milestone, focusing on meeting session management and mentorship matching logic.
- **Associated Files:**
  - [web/e2e/tests/AT-003-meeting-session-management.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-003-meeting-session-management.spec.ts)
  - [web/e2e/tests/AT-006-mentorship-requests-matching.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-006-mentorship-requests-matching.spec.ts)
  - [mobile/__tests__/components/connections/ConnectionActionsSheet.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/components/connections/ConnectionActionsSheet.test.tsx)
  - [web/src/routes/_authorized/__tests__/connections.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/connections.test.tsx)

## 3. [#494](https://github.com/bounswe/bounswe2026group5/pull/494) - AT-001 Authentication & Onboarding
- **Description:** Implemented the end-to-end acceptance test for the user authentication and onboarding journey.
- **Associated Files:**
  - [web/e2e/tests/AT-001-auth-onboarding.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-001-auth-onboarding.spec.ts)
  - [backend/accounts/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/tests.py)

## 4. [#546](https://github.com/bounswe/bounswe2026group5/pull/546) - Messaging & Notifications E2E
- **Description:** Implemented E2E tests for real-time messaging and notification delivery.
- **Associated Files:**
  - [web/e2e/tests/AT-002-notifications.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-002-notifications.spec.ts)
  - [web/e2e/tests/AT-005-messaging.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/tests/AT-005-messaging.spec.ts)

## 5. [#497](https://github.com/bounswe/bounswe2026group5/pull/497) - Admin Moderation Suite Tests
- **Description:** Added unit and integration tests for the admin moderation features, including report management and user paging.
- **Associated Files:**
  - [web/src/routes/_authorized/__tests__/admin-moderation.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/__tests__/admin-moderation.test.tsx)
  - [web/src/components/__tests__/ReportUserDialog.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/__tests__/ReportUserDialog.test.tsx)

## 6. [#521](https://github.com/bounswe/bounswe2026group5/pull/521) - Firestore & Messaging Logic
- **Description:** Added comprehensive unit tests for Firestore messaging hooks and real-time synchronization logic.
- **Associated Files:**
  - [mobile/__tests__/hooks/useFirestoreMessages.test.ts](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/hooks/useFirestoreMessages.test.ts)
  - [web/src/hooks/useFirestoreMessages.test.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/hooks/useFirestoreMessages.test.ts)
  - [backend/messaging/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/messaging/tests.py)

## 7. [#417](https://github.com/bounswe/bounswe2026group5/pull/417) - Mobile Test Stabilization
- **Description:** Fixed regressions and stabilized mobile tests after core refactors.
- **Associated Files:**
  - [mobile/__tests__/app/profile.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/profile.test.tsx)
  - [mobile/__tests__/app/register.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/register.test.tsx)
  - [mobile/__tests__/lib/queries/googleAuth.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/lib/queries/googleAuth.test.tsx)

## 8. [#389](https://github.com/bounswe/bounswe2026group5/pull/389) - Unit & Integration Deep Dive
- **Description:** Broad addition of unit and integration tests for mentorship and messaging services to ensure robustness against refactors.
- **Associated Files:**
  - [backend/mentorship/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/tests.py)
  - [backend/profiles/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/profiles/tests.py)
  - [mobile/__tests__/app/messages/helpers.test.ts](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/__tests__/app/messages/helpers.test.ts)

## 9. Miscellaneous Quality Fixes
- **Description:** Continuous maintenance and fixes for CI/CD pipeline test failures, including race conditions and timezone issues.
- **Associated Files:**
  - [.github/workflows/frontend-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/frontend-tests.yml)
  - [web/src/routes/_unauthorized/__tests__/login.test.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/__tests__/login.test.tsx)
  - [backend/profiles/tests.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/profiles/tests.py) (Fixing visibility checks)
