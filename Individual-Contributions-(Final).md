# Individual Contributions — Final Milestone

> **Scope.** Only contributions made **since the previous milestone (MVP / `mvp-milestone`, 2026-04-07)** are listed. This covers Milestone 2 and the Final Milestone. Subsections are sorted alphabetically by surname. All references are GitHub PRs or Issues that landed in the final product on `main`.

---

## Barkın Akkol (Backend)

_TODO — to be filled in by Barkın._

---

## Mehmet Emin Algül (Frontend)

_TODO — to be filled in by Mehmet Emin._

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
  - [Issue #428](https://github.com/bounswe/bounswe2026group5/issues/428): Community Tags (Public Groups) API — built the public-groups data model and CRUD surface; later extended with PATCH, member list, popular tags, and notifications via [Issues #432–#435](https://github.com/bounswe/bounswe2026group5/issues/432). Closed by [PRs #436](https://github.com/bounswe/bounswe2026group5/pull/436), [#437](https://github.com/bounswe/bounswe2026group5/pull/437), [#438](https://github.com/bounswe/bounswe2026group5/pull/438), [#439](https://github.com/bounswe/bounswe2026group5/pull/439), [#440](https://github.com/bounswe/bounswe2026group5/pull/440).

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

## Ebubekir Sıddık Erden (Mobile)

_TODO — to be filled in by Ebubekir._

---

## Turgut Gürel (Web Frontend)

_TODO — to be filled in by Turgut._

---

## İnan Kazancı (Frontend)

_TODO — to be filled in by İnan._

---

## Mehmet Ali Özdemir (Backend / Full-stack)

_TODO — to be filled in by Mehmet Ali._

---

## Enes Öztürk (Mobile, Web)

_TODO — to be filled in by Enes._
