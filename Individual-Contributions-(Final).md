# Individual Contributions — Final Milestone

> **Scope.** Only contributions made **since the previous milestone (MVP / `mvp-milestone`, 2026-04-07)** are listed. This covers Milestone 2 and the Final Milestone. Subsections are sorted alphabetically by surname. All references are GitHub PRs or Issues that landed in the final product on `main`.

---

## Barkın Akkol (Backend)

### 1. Responsibilities

- Backend developer responsible for the **messaging**, **notifications**, **mentorship journey / Time Tunnel**, **community posts**, **profile posts**, **reviews**, and **workshops** API surfaces.
- Designing the data models and endpoints behind the social/timeline features used by both clients.

### 2. Main Contributions

Since MVP, delivered the **private messaging API** and the **in-app notification trigger system** with structured payloads, the **mentorship journey / Time Tunnel** (mentorship journey log, manually-created timeline events), the **community posts** endpoints and profile cross-posting, **public profile reviews**, and the **workshops API** including reschedule/cancellation notifications to participants.

### 3. Significant Issues

- **Code-Related:**
  - [Issue #181](https://github.com/bounswe/bounswe2026group5/issues/181): Implement Private Messaging API for matched users.
  - [Issue #443](https://github.com/bounswe/bounswe2026group5/issues/443): Unified Time Tunnel Timeline API combining journey logs, milestones, and posts.
  - [Issue #554](https://github.com/bounswe/bounswe2026group5/issues/554): Workshops API with lifecycle and participant notifications.
- **Non-Code-Related:**
  - [Issue #352](https://github.com/bounswe/bounswe2026group5/issues/352): Create the Project Retrospective for Lab 8.
  - [Issue #330](https://github.com/bounswe/bounswe2026group5/issues/330): Create the Milestone Review page on the wiki.
  - [Issue #291](https://github.com/bounswe/bounswe2026group5/issues/291): Finalize Non-Functional Deliverables.

### 4. Pull Requests

- [PR #595](https://github.com/bounswe/bounswe2026group5/pull/595) — Extend notification handling in the UI for workshop cancel & reschedule. — Due to the deadline closing in, I handled the frontend portion of issue #590 directly to allow for better notification presentation. This is my only direct contribution to frontend development.
- [PR #590](https://github.com/bounswe/bounswe2026group5/pull/590) — Workshop reschedule/cancellation notifications to participants.
- [PR #557](https://github.com/bounswe/bounswe2026group5/pull/557) — Workshop API. — There existed another Workshop API implementation that drifted apart from what the group envisioned from the Workshop feature, so a separate implementation was required from scratch.
- [PR #562](https://github.com/bounswe/bounswe2026group5/pull/562) — View and control workshops from profile.
- [PR #509](https://github.com/bounswe/bounswe2026group5/pull/509), [PR #506](https://github.com/bounswe/bounswe2026group5/pull/506), [PR #465](https://github.com/bounswe/bounswe2026group5/pull/465), [PR #462](https://github.com/bounswe/bounswe2026group5/pull/462), [PR #459](https://github.com/bounswe/bounswe2026group5/pull/459), [PR #445](https://github.com/bounswe/bounswe2026group5/pull/445) — Posts feature (automatically-generated and manually-created milestone events, profile posts, and community posts) — At a certain point, the expectations of the frontend and the assumptions made by me diverged, leading to a different implementation than what was needed for the project. I rectified this after direct feedback from the frontend team, alligning implementation details with system requirements.
- [PR #377](https://github.com/bounswe/bounswe2026group5/pull/377) — Profile Reviews. — Due to the considerations of anonymity, I implemented a system-wide configurable batch feature (in the live version the batch size is set to 1 for better showcase of the reviews feature, effectively making batching irrelevant). This feature allowed for greater anonymity but came at a cost of it being harder to implement. A simple batch implementation would result in deleted reviews to cause its entire batch to fall out of view together, causing non-deleted already-shown reviews to be hidden errouneously. I had to come up with a different approach.
- [PR #386](https://github.com/bounswe/bounswe2026group5/pull/386) — Extended notification coverage. — The previous notification system was created as a sort-of demo of the notification system, therefore needed more coverage. I worked with the frontend team, incorporating their expectations and requirements in my work.
- [PR #348](https://github.com/bounswe/bounswe2026group5/pull/348) — In-app notification triggers.
- [PR #347](https://github.com/bounswe/bounswe2026group5/pull/347) — Private messaging API.

### 5. AI Transparency & Documentation

- **Approach:** AI tools were used as assistive aids only; all generated output was reviewed and validated before use.
- **Prompts:** No structured prompt log was maintained, but I used the "Plan" and "Ask" modes to plan my implementations and to understand how other developers' backend implementations worked.
- **Tool Summary**:
  - **Github Copilot:** Used for Django REST Framework view/serializer boilerplate, debugging, and reviewing backend logic before PR submission.
  - **ChatGPT (OpenAI):** Used for one-off debugging of environment/setup issues.
  - **Claude AI (Anthropic):** Used to assist document creation, such as turning data into a markdown table format for better visual style.

### 6. Individual Testing Efforts

Backend tests for messaging, notifications, journey (timeline), and community-posts modules were added alongside the corresponding feature PRs. All tests are in the following tests.py files:
- backend/profiles/tests.py
- backend/messaging/tests.py
- backend/notifications/tests.py
- backend/mentorship/tests.py
- backend/timeline/tests.py

### 7. Additional Information

I aimed to be more active following the MVP milestone. I had direct communication with the frontend team while implementing certain features and modified the issues according to the feedback I got. I had help from other backend team members on certain implementations and how to best implement them.

---

## Mehmet Emin Algül (Frontend)

_TODO — to be filled in by Mehmet Emin. (No pull requests were merged in the post-MVP window; please add any issues, documentation, or review efforts here.)_

---

## Göksel Deniz Çelik (Backend)

### 1. Responsibilities

- Backend developer focused on the **authentication**, **profiles / communities**, and **mentorship** API surfaces.
- Implementing and unit/integration testing backend endpoints required by the web and mobile clients.
- Reviewing backend pull requests and resolving cross-branch merge conflicts on owned modules.

### 2. Main Contributions

Since MVP, delivered the full **password-recovery and email-verification flow** (token issuance, validation, gating mentorship request creation on verified email), the **mentorship lifecycle endpoints** the dashboards depend on (session cancel/reschedule, match deactivation, mentor & mentee upcoming/past sessions, threshold-based public rating from feedback), the **dynamic discovery endpoints** (recently-added and popular mentors), and the **Community Tags (Public Groups)** API surface (list, PATCH, members list, popular tags, tag-membership notifications). Each endpoint shipped with unit and integration tests covering authentication, permission, and edge-case paths.

### 3. Significant Issues (Top 3 per category)

- **Code-Related:**
  - [Issue #226](https://github.com/bounswe/bounswe2026group5/issues/226): Forgot & Reset Password API endpoints — designed the token storage, expiry, and the email-driven password-reset flow used by both clients. Closed by [PR #426](https://github.com/bounswe/bounswe2026group5/pull/426).
  - [Issue #228](https://github.com/bounswe/bounswe2026group5/issues/228): Email Verification Token & API — implemented the token-issued verification flow and gated mentorship request creation on a verified email. Closed by [PR #431](https://github.com/bounswe/bounswe2026group5/pull/431) and the follow-up flag-honoring fix [PR #512](https://github.com/bounswe/bounswe2026group5/pull/512).
  - [Issue #428](https://github.com/bounswe/bounswe2026group5/issues/428): Community Tags (Public Groups) API — designed the public-groups data model and shipped the CRUD surface (list, create, detail) that the web and mobile community features build on. Closed by [PR #436](https://github.com/bounswe/bounswe2026group5/pull/436).

- **Non-Code-Related:**
  - [Issue #291](https://github.com/bounswe/bounswe2026group5/issues/291): Finalize Non-Functional Deliverables — coordinated and authored the non-functional requirements documentation required for milestone submission.
  - [Issue #352](https://github.com/bounswe/bounswe2026group5/issues/352): Project Retrospective for Lab 8 — wrote up the team's retrospective notes and posted them to the wiki.
  - [Issue #615](https://github.com/bounswe/bounswe2026group5/issues/615): Build Final Milestone team contribution RAM table — curated the project's full merged-PR history into a per-member major-contributions table sorted by surname, and published it on the wiki. Page: [Progress Based on Teamwork](https://github.com/bounswe/bounswe2026group5/wiki/Progress-Based-on-Teamwork).

### 4. Pull Requests

- [PR #512](https://github.com/bounswe/bounswe2026group5/pull/512) — `feat(auth)`: honor `REQUIRE_EMAIL_VERIFICATION` flag in `IsEmailVerified` so the verification gate can be toggled per environment.
- [PR #440](https://github.com/bounswe/bounswe2026group5/pull/440) — `feat(profiles)`: Community Tag notifications — emits notifications when members join, leave, or are mentioned in a tag.
- [PR #439](https://github.com/bounswe/bounswe2026group5/pull/439) — `feat(profiles)`: Community Tag update (PATCH) API.
- [PR #438](https://github.com/bounswe/bounswe2026group5/pull/438) — `feat(profiles)`: Popular Community Tags API with windowing and ordering.
- [PR #437](https://github.com/bounswe/bounswe2026group5/pull/437) — `feat(profiles)`: Community Tag members list endpoint.
- [PR #436](https://github.com/bounswe/bounswe2026group5/pull/436) — `feat(profiles)`: Community Tags (Public Groups) API surface — base list/create/detail endpoints.
- [PR #431](https://github.com/bounswe/bounswe2026group5/pull/431) — `feat(auth)`: email verification token flow + gate mentorship request creation on verified email.
- [PR #426](https://github.com/bounswe/bounswe2026group5/pull/426) — `feat(auth)`: forgot and reset password endpoints with token storage and expiry.
- [PR #331](https://github.com/bounswe/bounswe2026group5/pull/331) — `feat(mentorship)`: mentor past sessions history endpoint.
- [PR #333](https://github.com/bounswe/bounswe2026group5/pull/333) — `feat(mentorship)`: match deactivation endpoint (end-mentorship workflow).
- [PR #332](https://github.com/bounswe/bounswe2026group5/pull/332) — `feat(mentorship)`: mentor-side upcoming sessions API endpoint.
- [PR #322](https://github.com/bounswe/bounswe2026group5/pull/322) — `feat(mentorship)`: feedback module + threshold-based public rating computation.
- [PR #320](https://github.com/bounswe/bounswe2026group5/pull/320) — `feat(mentorship)`: session cancel and reschedule API endpoints with state machine validation.
- [PR #319](https://github.com/bounswe/bounswe2026group5/pull/319) — `feat(profiles)`: recently-added and popular mentor discovery endpoints.

**Reviewed (selected):**
- [PR #444](https://github.com/bounswe/bounswe2026group5/pull/444) (BrKn001 — fix: stale mentee count) and infra/CI merges [#446](https://github.com/bounswe/bounswe2026group5/pull/446), [#342](https://github.com/bounswe/bounswe2026group5/pull/342), [#336](https://github.com/bounswe/bounswe2026group5/pull/336), [#334](https://github.com/bounswe/bounswe2026group5/pull/334) (Cydonia01).

### 5. Conflict Resolution

Resolved merge conflicts that arose when rebasing long-lived feature branches onto `dev` during the mentorship-lifecycle work (see commits `a4c372f`, `c488fe3`, `efff294` on branch `temp/check-333`). The conflicts were primarily in `backend/mentorship/views.py` and the migration chain after a parallel-PR landed a competing migration; resolved by keeping the union of view changes and rewriting the conflicting migration to depend on the latest head, then re-running the test suite locally before re-pushing.

### 6. AI Transparency & Documentation

- **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, tests, documentation) was reviewed, understood, and validated locally (test suite + manual API exercise via Postman / `curl`) before being committed. Final design decisions, data-model choices, and merge-strategy calls remained with the team member.
- **Prompt Logs:** No structured prompt log was maintained during the project. Going forward, prompts will be saved alongside the relevant feature branch.
- **Claude Code (Anthropic):** Primary AI assistant used during the post-MVP period. Applied for: generating Django REST Framework view/serializer boilerplate for the mentorship lifecycle endpoints (session cancel/reschedule, match deactivation, upcoming/past sessions) and for the Community Tags (Public Groups) API surface (list, PATCH, members, popular, notifications); scaffolding `accounts` and `profiles` `tests.py` test classes (parametrized happy-path + permission/edge cases for email verification, password reset, tag windowing); drafting OpenAPI / `drf-spectacular` schema annotations for the new endpoints; debugging a migration conflict during the `temp/check-333` rebase onto `dev`; reviewing feedback-rating threshold logic for correctness before PR submission; and curating the team RAM table (Progress Based on Teamwork wiki page) from raw `gh pr list` output.
- **Google Gemini:** Used rarely, as an occasional second-opinion lookup for Django ORM / PostgreSQL query patterns when Claude Code's suggestion needed cross-validation. Output was always cross-checked against the official Django and PostgreSQL documentation before adoption.

### 7. Individual Testing Efforts

All test additions live in the three Django apps owned by this work:

- [`backend/accounts/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/tests.py) — email verification flow (token issue/consume, expiry, idempotency) and password reset token flow.
- [`backend/mentorship/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/tests.py) — session cancel/reschedule state-machine paths, match deactivation, mentor upcoming / past sessions, feedback + threshold-based rating computation, request gating on verified email.
- [`backend/profiles/tests.py`](https://github.com/bounswe/bounswe2026group5/blob/main/backend/profiles/tests.py) — Community Tag listing, PATCH, members list, popular-tag ordering & windowing, tag-membership notifications.

Each shipped PR includes its corresponding tests in the same diff (no test-debt PRs).

### 8. Additional Information

- Owned the **Final Milestone "Progress Based on Teamwork"** deliverable: pulled the project's full merged-PR history, curated the major-contributions RAM table per member (sorted by surname, reverse-chronological within member), and published it on the wiki — see [Progress Based on Teamwork](https://github.com/bounswe/bounswe2026group5/wiki/Progress-Based-on-Teamwork).
- Reviewed cross-branch CI/mobile-build PRs (above) to keep the deployment workflow stable while mentorship-lifecycle work was in flight.

---

## Ebubekir Sıddık Erden (Mobile / Testing)

### 1. **Responsibilities:**  
I primarily contributed to the project’s mobile development and quality-assurance efforts. My responsibilities included implementing mobile UI and user flows for mentoring-related features, extending workshop and community functionality, and contributing to acceptance and end-to-end testing for key product scenarios.

### 2. **Main Contributions:**  
During this milestone, I worked on both mobile feature development and testing-oriented tasks. On the mobile side, I contributed to workshop support, journey/timeline/post interfaces, community and discovery-related experiences, and user-facing systems such as notifications, feedback, reporting, media upload, markdown support, and error handling. In parallel, I helped prepare and implement acceptance and end-to-end test scenarios to improve release confidence ahead of the final demo.

### 3. **Significant Issues (Top 3 per category):**

- **Code-Related:**  
  - [#239](https://github.com/bounswe/bounswe2026group5/issues/239): I contributed to the mobile workshops experience by supporting UI and flow design for group sessions and workshop bookings, helping extend the mentoring experience beyond one-to-one interactions.  
  - [#362](https://github.com/bounswe/bounswe2026group5/issues/362): I contributed to the mobile community/forum interface, enabling users to browse discussions, view thread details, and create posts from the mobile application.  
  - [#486](https://github.com/bounswe/bounswe2026group5/issues/486): I contributed to the implementation and planning of a Playwright-based acceptance test for meeting session management, covering important flows such as session viewing, rescheduling, and cancellation.

- **Non-Code-Related:**  
  - [#571](https://github.com/bounswe/bounswe2026group5/issues/571): I helped define and structure advanced acceptance-test scenarios for newer platform capabilities, ensuring that important product flows were documented and could later be validated systematically.  
  - [#356](https://github.com/bounswe/bounswe2026group5/issues/356): I contributed to project documentation and quality practices by helping document platform standards and accessibility expectations more clearly.

### 4. **Pull Requests:**  
- [#581](https://github.com/bounswe/bounswe2026group5/pull/581): Expanded acceptance/end-to-end coverage by adding AT-009 through AT-013 scenarios and stabilizing the advanced test suite for communities, posts, journey flows, messaging, and workshops.  
- [#564](https://github.com/bounswe/bounswe2026group5/pull/564): Implemented major parts of the mobile workshops experience, including workshop-related UI surfaces, creation and management flows, participation behavior, and integration with profile, dashboard, and schedule views.  
- [#561](https://github.com/bounswe/bounswe2026group5/pull/561): Improved the mobile emulator push-notification workflow and development stability by adding pull-to-refresh support, restoring Android tab icons, and strengthening local mobile testing behavior.  
- [#538](https://github.com/bounswe/bounswe2026group5/pull/538): Completed mobile location-based mentor discovery and improved related profile and messaging UX, including radius-based filtering, optional location-sharing controls, lightweight markdown-style formatting, and profile/post presentation refinements.  
- [#519](https://github.com/bounswe/bounswe2026group5/pull/519): Added mobile reporting functionality and ban-enforcement handling, enabling users to report profiles and messages while also improving app-wide handling of banned-account responses.  
- [#510](https://github.com/bounswe/bounswe2026group5/pull/510): Added mobile media-upload support, including profile avatar uploads, post attachments, community creation support, and image/PDF attachment handling in messaging flows.  
- [#501](https://github.com/bounswe/bounswe2026group5/pull/501), [#500](https://github.com/bounswe/bounswe2026group5/pull/500), [#499](https://github.com/bounswe/bounswe2026group5/pull/499), [#498](https://github.com/bounswe/bounswe2026group5/pull/498): Added Playwright-based end-to-end coverage for mentorship requests and matching flow, session management, availability and booking systems, and discovery. 
- [#466](https://github.com/bounswe/bounswe2026group5/pull/466): Developed mobile UI support for journey, timeline, profile-post, and community-post systems, together with related frontend structure, reusable components, and edge-case handling.  
- [#450](https://github.com/bounswe/bounswe2026group5/pull/450): Implemented the end-to-end community flow in the mobile app, including community discovery, community detail/member flows, community-based mentor filtering, and supporting verification and notification-routing improvements.  

Across these pull requests, when scope overlaps or merge conflicts arose, they were resolved by reviewing ownership boundaries, synchronizing with the latest shared branch state, and adapting implementations to the evolving shared project structure.

### 5. **AI Transparency & Documentation:**  

1. **Tool summary:**  
   1. **ChatGPT:** Used mainly for pull request review, bug identification, technical explanations, and documentation support.  
   2. **Gemini:** Used for planning, architectural clarification, scope and branching decisions, and implementation reasoning.  
   3. **Codex:** Used for repository inspection, code generation/refactoring, debugging, and mobile development support.  

2. **Prompts:**  
   Prompt logging was not fully systematic from the beginning of the project, but all preserved records currently available have been documented on a separate page: [Individual Prompt Log Page](https://github.com/bounswe/bounswe2026group5/wiki/Prompt-Log-%E2%80%90-Ebubekir-S%C4%B1dd%C4%B1k-Erden).

Final decisions, verification, testing, and responsibility for submitted work remained with me.

### 6. **Individual Testing Efforts:**  
1. **AT-003 Meeting Session Management, [PR #500](https://github.com/bounswe/bounswe2026group5/pull/500):** I contributed Playwright-based acceptance coverage for meeting session viewing, rescheduling, and cancellation flows.  
2. **AT-008 Feedback and Reviews, [PR #533](https://github.com/bounswe/bounswe2026group5/pull/533):** I contributed end-to-end coverage for feedback and review behavior.  
3. **AT-009 to AT-013 Advanced Acceptance Flows, [PR #581](https://github.com/bounswe/bounswe2026group5/pull/581):** I contributed advanced acceptance/end-to-end scenarios and related stabilization work for communities, posts, journey, messaging, and workshops.  
4. **Mobile workshop and journey/post test coverage, [PR #564](https://github.com/bounswe/bounswe2026group5/pull/564) and [PR #466](https://github.com/bounswe/bounswe2026group5/pull/466):** I contributed mobile screen, component, and query-level tests related to workshops, journey/timeline flows, and post systems.

For the full detailed list of my testing contributions, see: [Individual Tests Log Page](https://github.com/bounswe/bounswe2026group5/wiki/Tests-Log-%E2%80%90-Ebubekir-S%C4%B1dd%C4%B1k-Erden).

### 7. **Additional Information:**  
My contributions were concentrated on mobile product development, user-facing workflow support, and improving confidence in the system through acceptance/end-to-end testing and project documentation. I also contributed to demo preparation and planning, and during the demo I took the role of mobile presenter.

---

## Turgut Gürel (Web Frontend)

### 1. Responsibilities

- Web frontend developer working on dashboard slot-state UX and registration-flow fixes.

### 2. Main Contributions

Since MVP, added the **pending/booked state display for requested slots** on the dashboard, **friendly error messages** across forms, and a **register back-button fix**. Also contributed to keeping milestone planning documentation in sync with customer feedback.

### 3. Significant Issues (Top 3 per category)

- **Code-Related:**
  - [Issue #374](https://github.com/bounswe/bounswe2026group5/issues/374): Display "pending/booked" state for requested slots.
- **Non-Code-Related:**
  - [Issue #355](https://github.com/bounswe/bounswe2026group5/issues/355): Update the Milestone Roadmap based on Customer Meeting 2 decisions.
  - [Issue #353](https://github.com/bounswe/bounswe2026group5/issues/353): Update Requirements based on Customer Meeting 2 feedback.

### 4. Pull Requests

- [PR #415](https://github.com/bounswe/bounswe2026group5/pull/415) — Friendly error messages.
- [PR #411](https://github.com/bounswe/bounswe2026group5/pull/411) — Register back-button fix.
- [PR #407](https://github.com/bounswe/bounswe2026group5/pull/407) — Display pending/booked state for requested slots.

5. Conflict Resolution
During this milestone, the main coordination challenges I encountered were merge conflicts on the web codebase as multiple PRs touched the same query and toast-handling files in parallel. To resolve these without losing work:
- I rebased my feature branches onto the latest `dev` before opening pull requests instead of merging `dev` in, which kept the history linear and made review easier for the team.
- For PR #415 (friendly error messages), my branch fell behind after the dashboard slot-state changes landed; rather than producing a messy merge commit, I created a fresh branch from the up-to-date `dev`, re-applied my changes cleanly, and force-pushed with `--force-with-lease` so the CI re-ran on a clean baseline.
- When CI failures appeared on PR #411 due to a backend test referencing a missing import, I traced the failure, confirmed it was unrelated to my frontend-only changes, and flagged it to the backend members instead of trying to patch it myself — avoiding scope creep on the PR.
- For requirement-level disagreements (Issue #353, #355), I cross-checked the wiki against Customer Meeting 2 notes before pushing changes and aligned with teammates on the wording in chat before editing the source-of-truth pages.

6. AI Transparency & Documentation
Approach: AI tools were used as assistive aids only; all generated output was reviewed and validated before use.
Prompt Logs: No structured prompt log was maintained.
Claude Code (Anthropic): Used for React component boilerplate and debugging form/validation behavior.

7. Individual Testing Efforts
Beyond shipping features, I contributed actively to the web frontend's test coverage:
- Authored the unit test suite for the new error-mapping utility at `web/src/lib/__tests__/apiError.test.ts`, covering 8 scenarios including known-detail mapping, unknown passthroughs, field-level validation errors, non-JSON responses, login failure mapping, permission errors, duplicate-email mapping, and the mentee-only request error.
- Updated query-layer test suites to reflect the new friendly error contract: `AuthQueries.test.ts`, `MentorshipQueries.test.ts`, and `DiscoverQueries.test.ts` — adjusting failure-path assertions to expect the centralized message instead of hard-coded backend strings.
- Updated `dashboard.test.tsx` so the `respondToRequest` error path asserts a single-argument `toast.error(message)` call, matching the simplified toast contract introduced in PR #415.
- Confirmed locally that the full web test suite (128 tests) passed on the rebased branch before pushing, ensuring no regressions were introduced by the error-handling refactor.
- For PR #407 (pending/booked slot state), I exercised the feature manually in the browser against the dockerized backend, including the past-slot disabled state and the duplicate-request guard, before requesting review.

8. Additional Information
- Acted as a secondary reviewer on teammates' frontend pull requests during the milestone, focusing on UX consistency (toast wording, button states, loading indicators) and on catching cases where backend error strings were leaking into the UI.
- Maintained a strict "frontend-only" scope on this milestone per team agreement, deferring any backend fixes I discovered (e.g., a pre-existing import issue surfaced by CI) to the responsible team members rather than expanding the PR scope.
- Contributed to the Lab 9 acceptance testing deliverable by drafting acceptance tests for the Availability & Booking, Mentorship Requests & Matching, and Messaging epics in the required tabular format, mapping each step back to specific SRS requirement IDs.
- Helped keep the wiki aligned with Customer Meeting 2 decisions (Issues #353 and #355) so that requirements and milestone roadmap reflected the latest customer expectations going into the final milestone.


## İnan Kazancı (Frontend)

### 1. Responsibilities

- Main Web frontend developer responsible for connecting React pages to the backend APIs. community, posting/timeline, messaging, notifications, feedback, and file upload. Also, any stylish decision in web given by me.

### 2. Main Contributions

Since MVP, delivered the **web community interface** and **community posting**, the **profile posts / timeline UI**, the **web messaging interface**, the **notification system** and dashboard UI updates, the **user feedback & rating system**, **file-upload support**, **global form validation**, and the **guest-view** role experience.

### 3. Significant Issues (Top 3 per category)

- **Code-Related:**
  - [Issue #479](https://github.com/bounswe/bounswe2026group5/issues/479): Web — add Community interface.
  - [Issue #381](https://github.com/bounswe/bounswe2026group5/issues/381): Web messaging interface and its backend connection.
  - [Issue #516](https://github.com/bounswe/bounswe2026group5/issues/382): Web, Notification System for mentee and mentor
- **Non-Code-Related:**
  - [Issue #356](https://github.com/bounswe/bounswe2026group5/issues/356): Document Platform Standards & Accessibility Guidelines.
  - [Issue #354](https://github.com/bounswe/bounswe2026group5/issues/354): Create the Use of Standards wiki page.

### 4. Pull Requests

- [PR #567](https://github.com/bounswe/bounswe2026group5/pull/567) — Web UI enhancements.
- [PR #556](https://github.com/bounswe/bounswe2026group5/pull/556) — Web form validation.
- [PR #555](https://github.com/bounswe/bounswe2026group5/pull/555) — Web guest view.
- [PR #550](https://github.com/bounswe/bounswe2026group5/pull/550) — Web file upload.
- [PR #549](https://github.com/bounswe/bounswe2026group5/pull/549) — Web community posting.
- [PR #507](https://github.com/bounswe/bounswe2026group5/pull/507) — Web profile posting + timeline.
- [PR #481](https://github.com/bounswe/bounswe2026group5/pull/481) — Web community.
- [PR #419](https://github.com/bounswe/bounswe2026group5/pull/419) — Mentee-to-mentor rating system + profile changes.
- [PR #414](https://github.com/bounswe/bounswe2026group5/pull/414) — Web patch username.
- [PR #402](https://github.com/bounswe/bounswe2026group5/pull/402) — Notifications + dashboard UI changes.
- [PR #388](https://github.com/bounswe/bounswe2026group5/pull/388) — Web messaging.
- [PR #385](https://github.com/bounswe/bounswe2026group5/pull/385) — Discover popular/new mentors.
- [PR #384](https://github.com/bounswe/bounswe2026group5/pull/384) — User feedback system.

### 5. Conflict Resolution

After milestone, most of the web frontend (I think roughly 80%) code is implemented by me. So, I did not face much conflicts, simply because I was the only one changing those files. There were some conflictings regarding routing from time to time, but they are trivial to solve since they occur due to new pages in repo, and you should just accept the existence of new pages. Conflict resolution is not a problem because your code cannot conflict with your own code history :D
### 6. AI Transparency & Documentation

- **Approach:** AI tools were used as assistive aids only; all generated output was reviewed and validated before use.
- **Prompt Logs:** I could not retrieve every prompt of mine. But all prompts, related to final milestone (I want to indicate our final milestone, as you know we have 2nd milestone of our own, those are not incldued here) can be found [here](https://github.com/bounswe/bounswe2026group5/wiki/Prompt-Log-%E2%80%90-%C4%B0nan-Kazanc%C4%B1)
- **Claude Code (Anthropic):** Until milestone, I barely used any AI, other than asking how to implement a certain feature, or just branstorming about components. But after milestone, we became best buddies with Claude Code

  ### 7. Individual Testing Efforts

  Throughout the development process, unit tests were typically updated and
  committed alongside their corresponding features to ensure immediate
  validation. The dedicated test commits listed below represent both initial
  coverage efforts and continuous upkeep to keep tests aligned with evolving
  features.


  1. **Test Suite Refactor — Removing Mock Data, [PR 
  [#274](https://github.com/bounswe/bounswe2026group5/pull/274), 
  [#283](https://github.com/bounswe/bounswe2026group5/pull/283), 
  [#284](https://github.com/bounswe/bounswe2026group5/pull/284)]**: Refactored
  all existing tests to remove hardcoded mock data and replace them with
  realistic API response shapes, making tests meaningful rather than
  always-passing stubs. Rewrote `schedule`, `dashboard`, `AuthorizedHeader`, and
   `connections` tests. Updated `connections` test after page integration.

  2. **Feature-Driven Test Updates, [PR 
  [#388](https://github.com/bounswe/bounswe2026group5/pull/388), 
  [#402](https://github.com/bounswe/bounswe2026group5/pull/402), 
  [#414](https://github.com/bounswe/bounswe2026group5/pull/414), 
  [#419](https://github.com/bounswe/bounswe2026group5/pull/419),
  [#481](https://github.com/bounswe/bounswe2026group5/pull/481),
  [#507](https://github.com/bounswe/bounswe2026group5/pull/507),
  [#550](https://github.com/bounswe/bounswe2026group5/pull/550),
  [#555](https://github.com/bounswe/bounswe2026group5/pull/555)]**: Kept the
  test suite continuously in sync with feature work — updated `discover` tests
  for infinite scroll behavior; `messages` tests for the `conversationId` search
   param introduced with messaging; `AvailabilityCalendar` and `ProfilePageView`
   tests for new backend data types; and minor fixes across `discover`,
  `connections`, and `messages` tests after community, timeline, file-upload,
  and guest-view routing changes.



---

## Mehmet Ali Özdemir (Backend, DevOps, Testing)

### 1. Responsibilities

- **Full-stack Orchestration:** Leading the end-to-end integration of advanced features across backend, web, and mobile platforms, ensuring feature parity and architectural consistency.
- **Infrastructure & DevOps:** Managing Google Cloud Platform (GCP) resources, including Compute Engine, Cloud Storage (GCS) integration, and Firestore for real-time services.
- **Quality Assurance Leadership:** Initializing and maintaining the Playwright E2E testing framework, while enforcing strict backend type safety and code quality standards (SonarQube/Pylance).
- **Security & Compliance:** Implementing third-party OAuth (Google) flows and ensuring accessibility compliance across the web platform with automated report generation.
- **Administrative Systems:** Designing the platform's moderation suite to handle user reports, content management, and system-wide governance.

### 2. Main Contributions

Since the MVP milestone, I have focused on transforming the platform into a production-ready application by delivering both the core **Firestore-based real-time messaging** system and a robust **multi-channel notification** framework (Push & In-App). My direct backend contributions include the design and implementation of the **`MeetingSession` table** and the **Admin Moderation API suite**, which provided the foundation for platform governance. I also architected the **Google Cloud Storage** integration for scalable media handling and implemented **advanced profile features** including video/audio introductions and **location-based discovery APIs**. On the infrastructure side, I modernized the **Docker build environment**, automated **API documentation workflows**, and led a **major architecture refactor** that normalized the API surface and model schemas across all clients (e.g., replacing redundant boolean flags with state-driven status models). Finally, I ensured system reliability by increasing **backend test coverage** and resolving critical **Pylance and SonarQube** debt for the final release.

### 3. Significant Issues (Top 3 per category)

- **Code-Related:**
  - [Issue #545](https://github.com/bounswe/bounswe2026group5/issues/545): **Real-time Messaging Pipeline.** Transitioned the messaging system from REST polling to a Firestore-based real-time synchronization, resolving latency issues and enabling instant read-status updates.
  - [Issue #520](https://github.com/bounswe/bounswe2026group5/issues/520): **Notification Multi-channel Delivery.** Implemented a unified notification service that handles Firebase Push Notifications with a fallback to in-app delivery, ensuring users never miss critical mentorship updates.
  - [Issue #371](https://github.com/bounswe/bounswe2026group5/issues/371): **Global Architecture Refactor.** Led the normalization of API endpoints and data models to resolve inconsistencies between web and mobile clients, significantly reducing integration friction in the final weeks.
- **Non-Code-Related:**
  - [Issue #390](https://github.com/bounswe/bounswe2026group5/issues/390): **Automated API Documentation.** Configured a CI/CD pipeline to automatically update the project Wiki with the latest OpenAPI specifications, ensuring the documentation remains a "living" source of truth.
  - [Issue #518](https://github.com/bounswe/bounswe2026group5/issues/518): **Accessibility Compliance & Reporting.** Developed a suite of accessibility audit scripts and established a standardized reporting format to meet project-wide accessibility criteria.
  - [Issue #404](https://github.com/bounswe/bounswe2026group5/issues/404): **Milestone 2 Resource Management.** Orchestrated the documentation and resource allocation for the second milestone, including release notes and technical dependency tracking.

### 4. Pull Requests
- [PR #605](https://github.com/bounswe/bounswe2026group5/pull/605) — **Resolve remaining Pylance & SonarQube issues.** Cleaned up type-checking errors and quality smells for the final production build. - *Conflict Resolution: Resolved integration conflicts with late-stage refactors by merging `dev` and validating type safety.*
- [PR #575](https://github.com/bounswe/bounswe2026group5/pull/575) — **Advanced profile introduction (video, audio, LinkedIn).** Implemented backend and mobile support for rich media introductions. - *Conflict Resolution: Merged the latest `dev` branch to align with updated profile privacy models.*
- [PR #573](https://github.com/bounswe/bounswe2026group5/pull/573) — **Location-based Filtering.** Integrated proximity-based discovery by coordinating geolocation data across backend and mobile, enabling radius-based searches. - *Conflict Resolution: Resolved spatial query conflicts by merging `dev` and validating the filtering logic against the unified profile schema.*
- [PR #546](https://github.com/bounswe/bounswe2026group5/pull/546) — **Firestore-based real-time messaging.** End-to-end integration of the real-time chat feature. - *Conflict Resolution: Synchronized with `dev` to resolve conflicts in the authentication middleware and real-time listeners.*
- [PR #521](https://github.com/bounswe/bounswe2026group5/pull/521) — **Multi-channel Push Notifications.** Integration of Firebase Cloud Messaging across web and mobile. - *Conflict Resolution: Resolved manifest and dependency conflicts by merging `dev` and verifying notification triggers locally.*
- [PR #497](https://github.com/bounswe/bounswe2026group5/pull/497) — **Admin Moderation Suite.** Developed the API and Web UI for platform administrators to manage reports and users.
- [PR #474](https://github.com/bounswe/bounswe2026group5/pull/474) — **GCS Cloud File Upload.** Integrated Google Cloud Storage to handle persistent user media and attachments.
- [PR #461](https://github.com/bounswe/bounswe2026group5/pull/461) — **OAuth Integration (Google/Apple).** Implemented the unified authentication flow for third-party providers.
- [PR #372](https://github.com/bounswe/bounswe2026group5/pull/372) — **Architecture Normalization.** Massive refactor to align backend services with frontend/mobile requirements.

#### Conflict Resolution:
My approach to conflict resolution combined GitHub’s online tools with local validation for complex structural changes. For major feature branches (e.g., #573, #546, and #521), I proactively merged the `dev` branch to address integration issues early. For non-trivial conflicts, I performed the merges locally to verify that the integrated code did not break existing functionality or spatial logic. Following every merge, I monitored GitHub Actions; in cases where the merge caused CI test failures, I debugged the issues in my local environment and pushed corrective commits to restore build stability.

### 5. AI Transparency & Documentation

1. **Tool Summary:**
    1. **Antigravity (GitHub Copilot Extension):** Primarily used with **Gemini 3 Flash** and **Gemini 1.5 Pro/Gemini 3.5 Sonnet** models. This tool served as a primary pair-programming assistant for implementing features, architecting tests, resolving environment configurations (Docker/GCP), production deployment stabilization, accessibility auditing, and sanitizing the repository for final distribution.
    2. **Google Gemini (Browser):** Used for general conceptual questions and high-level architectural inquiries; did not contribute directly to the production codebase.
    3. **VS Code GitHub Copilot:** Used sporadically (1-2 times) in the final 1.5 months; earlier logs were lost due to a hardware transition and are not included.
2. **Prompts:** [Link to Prompt Logs](https://github.com/bounswe/bounswe2026group5/wiki/Prompt-Log-‐-Mehmet-Ali-Özdemir). Only the prompt logs for **Antigravity’s GitHub Copilot** are uploaded as they represent the vast majority of AI-assisted contributions.

### 6. Individual Testing Efforts

Throughout the development process, unit tests were typically implemented and committed alongside their corresponding features to ensure immediate validation; as a result, many contributions do not have separate "test-only" commits. The dedicated test commits listed below primarily represent targeted efforts to increase branch and line coverage by addressing previously absent unit and integration tests.

1. **Acceptance Testing (Playwright), [Commit [#01ba74e](https://github.com/bounswe/bounswe2026group5/commit/01ba74e1203e50e19e2a4b7a2f4c0ea845919583), [#f027d98](https://github.com/bounswe/bounswe2026group5/commit/f027d980b261386afe13213e50481b490b7f744a), [#69d2045](https://github.com/bounswe/bounswe2026group5/commit/69d20452c217b92bdf006a6fce7f10dc82e055d5) ]**: Implemented and stabilized **AT-001 (Auth & Onboarding)**, **AT-002 (Notifications)**, and **AT-005 (Messaging)**, ensuring end-to-end reliability for core user flows.
2. **Backend Coverage Expansion, [PR [#601](https://github.com/bounswe/bounswe2026group5/pull/601), [#389](https://github.com/bounswe/bounswe2026group5/pull/389) ]**: Executed a comprehensive effort to increase backend test coverage, specifically targeting mentorship session lifecycles, profile visibility, and community participation logic.
3. **Admin Suite Testing, [Commit [#0418d9f](https://github.com/bounswe/bounswe2026group5/commit/0418d9f0413d565cc240e82e5cdbf113a20076e9) ]**: Implemented unit and integration tests for the admin moderation suite, including data seeding and pagination validation.

**Detailed Testing Log:** A complete list of test-related commits and associated files can be found in the [Detailed Individual Testing Report](https://github.com/bounswe/bounswe2026group5/wiki/Tests-Log-%E2%80%90-Mehmet-Ali-%C3%96zdemir).

### 7. Additional Information

*   **Team Maintainer & Lead Reviewer:** Acted as the primary gatekeeper for the repository, coordinating feature integrations across 8 members and conducting rigorous Pull Request (PR) reviews to enforce code quality and architectural standards.
*   **Documentation & UML Lead:** Continuously updated and organized project documentation, requirements, and UML diagrams on the team Wiki to ensure the documentation reflected the actual system implementation.
*   **Mobile Release Engineering:** Dedicated significant effort to ensuring the health of the mobile APK, resolving environment variable conflicts, optimizing the build process within the CI/CD pipeline, and verifying the stability of the final release build.
*   **Backend & API Governance:** Beyond direct feature implementation, I served as the primary reviewer for nearly all backend model changes and API endpoint additions, ensuring data integrity across the platform.
*   **Accessibility Lead:** Conducted the final accessibility audit of the web application, ensuring compliance with WCAG standards and generating necessary reports.
*   **Agile Process Management:** Continued to maintain the GitHub Projects board and organized synchronization meetings, ensuring all final milestone tasks were tracked and completed before the deadline.

---

## Enes Öztürk (Web / Mobile)

### 1. **Responsibilities:**
I contributed to both web and mobile frontend development, focusing on authentication flows, group session and workshop experiences, in-app messaging, session management, and unit-test coverage. My work spanned the full user-facing stack — from page-level routing and API integration to reusable UI components and query layers.

### 2. **Main Contributions:**
During this milestone, I implemented the authentication recovery flows (forgot/reset password) on both web and mobile, including security-conscious patterns like anti-enumeration responses and JWT-safe session clearing. I built the email verification UI and API integration for the web, covering all four verification states and an inline reminder banner. I extended the web frontend with full workshop and group session support, surfacing workshops across community pages, profiles, the dashboard, and the schedule. I also implemented session reschedule and cancel functionality on the web dashboard, delivered the in-app messaging screens and navigation for mobile, and raised unit-test coverage on both platforms through targeted test suites for auth, messaging, and mobile components.

### 3. **Significant Issues (Top 3 per category):**

- **Code-Related:**
  - [#566](https://github.com/bounswe/bounswe2026group5/issues/566): I added full workshop and group session support to the web frontend, including reusable WorkshopCard, WorkshopDetailModal, and CreateWorkshopDialog components, a complete query layer for all workshop endpoints, and integration across community pages, profiles, the dashboard, and the schedule.
  - [#229](https://github.com/bounswe/bounswe2026group5/issues/229): I implemented the web email verification UI and API integration, including a dedicated `/verify-email` route handling all four verification states, an inline banner for unverified users in the authorized layout, and 65 unit tests covering all branches, error conditions, and timing behavior.
  - [#422](https://github.com/bounswe/bounswe2026group5/issues/422): I built session rescheduling and cancellation on the web dashboard through a `SessionManagementModal` with an inline week-by-week slot picker, API integration, toast feedback, and query invalidation on both actions.

- **Non-Code-Related:**
  - [#341](https://github.com/bounswe/bounswe2026group5/issues/341): I helped conduct the second customer meeting with the TAs, gathering structured feedback on the platform's mentoring and session management features.
  - [#329](https://github.com/bounswe/bounswe2026group5/issues/329): I contributed to the milestone report wiki page, documenting the team's progress, decisions, and deliverables for the milestone review.
  - [#532](https://github.com/bounswe/bounswe2026group5/issues/532): I created and maintained the weekly meeting wiki page, keeping a record of agenda items and decisions from team meetings.

### 4. **Pull Requests:**
- [#612](https://github.com/bounswe/bounswe2026group5/pull/612): Updated `README.md`, `backend/.env.example`, and `mobile/.env.example` for final milestone submission, adding step-by-step setup instructions, default demo credentials, a network config table for emulator/simulator/physical device targets, and APK build guidance.
- [#604](https://github.com/bounswe/bounswe2026group5/pull/604): Added 22 web unit tests across the forgot/reset password pages and the messaging fetch layer, growing the test suite from 201 to 223 across 27 files.
- [#603](https://github.com/bounswe/bounswe2026group5/pull/603): Added 24 mobile unit tests for `WorkshopCard`, `DiscoverSearchBar`, `usePushNotifications`, and `useRefreshControl`, following behavior-driven naming conventions without modifying any source files.
- [#593](https://github.com/bounswe/bounswe2026group5/pull/593): Fixed community page UI — guest users now see the members sidebar with a login prompt, improved empty-state messaging, adjusted the info panel layout, and fixed a visual bug in the edit post dialog.
- [#572](https://github.com/bounswe/bounswe2026group5/pull/572): Delivered full workshop and group session support for the web frontend, including a complete query layer, reusable `WorkshopCard`, `WorkshopDetailModal`, and `CreateWorkshopDialog` components, and integration across the community, profile, dashboard, and schedule pages.
- [#565](https://github.com/bounswe/bounswe2026group5/pull/565): Implemented the mobile forgot/reset password flow with API integration, Android/iOS deep linking, anti-enumeration security, JWT-safe session clearing on reset, and 7 unit tests for the query functions.
- [#544](https://github.com/bounswe/bounswe2026group5/pull/544): Built the web email verification flow — a four-state `/verify-email` route, an inline amber banner for unverified users in the authorized layout, `AuthQueries.ts` additions, and 65 unit tests covering all branches and edge cases.
- [#528](https://github.com/bounswe/bounswe2026group5/pull/528): Added the web forgot/reset password pages with client-side validation, `URLSearchParams` token parsing to preserve base64 padding, anti-enumeration success responses, auth-state clearing on reset, and TanStack Router integration.
- [#424](https://github.com/bounswe/bounswe2026group5/pull/424): Implemented session reschedule and cancel in the web dashboard's `SessionManagementModal` — week-by-week slot picker for rescheduling, toast feedback, loading/disabled states, and query invalidation on both actions.
- [#413](https://github.com/bounswe/bounswe2026group5/pull/413): Expanded mobile test coverage with 219 new/updated tests across screens, connection components (MentorCard, MenteeCard, MessageCard, PendingRequestCard), dashboard components (SessionDetailsModal, RescheduleBottomSheet, FeedbackBottomSheet), and profile components (BookingModal, EditAvailabilityModal, SkillsCloud), with minor `testID` additions only.
- [#410](https://github.com/bounswe/bounswe2026group5/pull/410): Implemented mobile in-app messaging — conversations list screen, conversation screen with message bubbles and date separators, a `MessagingQueries.ts` query layer, and navigation wired from the connections page and mentor/mentee card buttons.

### 5. **Conflict Resolution:**
A representative example occurred during [PR #544](https://github.com/bounswe/bounswe2026group5/pull/544) (web email verification). My `feat/web-email-verification` branch had added the `EmailVerificationBanner` component and injected it into `web/src/routes/_authorized/route.tsx`, while the `dev` branch had independently reformatted the same `AuthorizedLayout` function — changing the background utility from `bg-black/2` to the correct Tailwind arbitrary-value syntax `bg-black/[0.02]`. The conflict was resolved by keeping the banner injection from my branch and adopting the corrected background value from `dev`, producing a layout that was both functionally complete and correctly styled. More broadly, conflicts on shared files (layout routes, query files, dashboard) were resolved by rebasing onto the latest `dev` state, manually reconciling the overlapping changes, and verifying that all affected tests still passed before merging.

### 6. **AI Transparency & Documentation:**

1. **Tool summary:**
   1. **Claude Code (Anthropic):** Used for React / React Native screen boilerplate, debugging navigation and form flows, and scaffolding unit tests. All generated output was reviewed and validated before use.

2. **Prompts:**
   Prompt logging was not systematically maintained from the beginning of the project. Final decisions, verification, testing, and responsibility for all submitted work remained with me.

### 7. **Individual Testing Efforts:**
1. **Web auth flow coverage, [PR #604](https://github.com/bounswe/bounswe2026group5/pull/604):** Added 22 unit tests covering the forgot-password and reset-password pages and the messaging fetch layer (`fetchConversations`, `fetchMessages`), growing the total web test count from 201 to 223.
2. **Mobile component and hook coverage, [PR #603](https://github.com/bounswe/bounswe2026group5/pull/603):** Added 24 unit tests for `WorkshopCard`, `DiscoverSearchBar`, `usePushNotifications`, and `useRefreshControl`, covering all status variants, edge cases, and lifecycle behavior.
3. **Web email verification coverage, [PR #544](https://github.com/bounswe/bounswe2026group5/pull/544):** Added 65 unit tests across the `/verify-email` route, email verification banner, and `AuthQueries` additions, covering all branches, error conditions, and timing behavior.
4. **Mobile screen and component coverage, [PR #413](https://github.com/bounswe/bounswe2026group5/pull/413):** Delivered 219 new/updated mobile tests across screens, connection components, dashboard components, and profile components, with timezone-agnostic date handling in booking tests.

### 8. **Additional Information:**
My contributions were concentrated on user-facing authentication, session management, group-session and workshop experiences, and in-app communication across both web and mobile platforms. I also invested in platform quality by building targeted unit-test suites for critical flows and components. During the demo, I contributed as a web and mobile presenter.

