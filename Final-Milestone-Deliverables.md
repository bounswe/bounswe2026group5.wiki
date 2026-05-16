Group Number: 5

## 1. Meeting Notes
<b>Weekly Meetings</b>
<ul>
  <li><a href="Weekly-Meeting-1">Weekly Meeting 1 (18/02/2026)</a></li>
  <li><a href="Weekly-Meeting-2">Weekly Meeting 2 (25/02/2026)</a></li>
  <li><a href="Weekly-Meeting-3">Weekly Meeting 3 (04/03/2026)</a></li>
  <li><a href="Weekly-Meeting-4">Weekly Meeting 4 (11/03/2026)</a></li>
  <li><a href="Weekly-Meeting-5">Weekly Meeting 5 (19/03/2026)</a></li>
  <li><a href="Weekly-Meeting-6">Weekly Meeting 6 (25/03/2026)</a></li>
  <li><a href="Weekly-Meeting-7">Weekly Meeting 7 (01/04/2026)</a></li>
  <li><a href="Weekly-Meeting-8">Weekly Meeting 8 (08/04/2026)</a></li>
  <li><a href="Weekly-Meeting-9">Weekly Meeting 9 (15/04/2026)</a></li>
  <li><a href="Weekly-Meeting-10">Weekly Meeting 10 (22/04/2026)</a></li>
  <li><a href="Weekly-Meeting-11">Weekly Meeting 11 (29/04/2026)</a></li>
  <li><a href="Weekly-Meeting-12">Weekly Meeting 12 (06/05/2026)</a></li>
</ul>

<b>Customer Meetings</b>
<ul>
  <li><a href="Customer-Meeting-1">Customer Meeting 1</a></li>
  <li><a href="Customer-Meeting-2">Customer Meeting 2</a></li>
  <li><a href="Stakeholder-Meeting-Notes">Stakeholder Meeting Notes</a></li>
  <li><a href="Stakeholder-Meeting-2-Notes">Stakeholder Meeting 2 Notes</a></li>
</ul>

<b>Other Meetings</b>
<ul>
  <li><a href="Backend-Meeting">Backend Meeting (12/03/2026)</a></li>
  <li><a href="Front-End-Meeting-1">Frontend Meeting 1 (16/03/2026)</a></li>
</ul>

## 2. Project Documentation
- [Final SRS](https://github.com/bounswe/bounswe2026group5/wiki/Requirements)
- **Final Design:**: [Use Case Diagram](https://github.com/bounswe/bounswe2026group5/wiki/Use-Case-Diagram-(Final)) | [Class Diagram](https://github.com/bounswe/bounswe2026group5/wiki/Class-Diagram) | [Sequence Diagrams](https://github.com/bounswe/bounswe2026group5/wiki/Sequence-Diagrams)
- [Deployed Web App](https://neighborship.app)
- [Mobile Release](https://github.com/bounswe/bounswe2026group5/releases/tag/final-milestone)

## 3. Project Review

### Executive Summary

The project reached a feature-complete final release (1.0.0, tag final-milestone) after progressing through MVP and Milestone 2, where Milestone 2 served as a stepping stone between the MVP and the final milestones, which wasn't required but decided on by the team. The team delivered a full-stack mentorship platform across backend, web, and mobile with production deployment support, CI/CD automation, and expanded testing. Final scope includes messaging, notifications, community and workshop flows, advanced profile/media support, moderation capabilities, and quality hardening before final release.

### 3.1 Project Status Summary

| Phase                     | Status                                      | Evidence from milestone progression                                                                                                                                                                                      |
| ------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| MVP (0.1.0-alpha)         | Completed                                   | Core mentorship foundations delivered: authentication, profiles/discovery, mentorship request and scheduling foundations, initial CI and deployment readiness                                                            |
| Milestone 2 (0.2.0-alpha) | Completed | Lifecycle expansion delivered: messaging, structured notifications, feedback/rating, dynamic discovery, session reschedule/cancel, CI parity including mobile tests                                                      |
| Final Milestone (1.0.0)   | Completed                                   | Feature-complete platform with hardening: OAuth, email verification, push notifications, real-time messaging with fallback, workshop/group support, mentorship tracking through automated and manually created posts, moderation/reporting, file/media improvements, bug and quality fixes |

Project maturity at final release:

| Area          | Final Status                                                       |
| ------------- | ------------------------------------------------------------------ |
| Backend API   | Stable and feature-complete for planned mentorship/community scope |
| Web client    | Stable for final demo and release scope                            |
| Mobile client | Stable for final demo and release scope                            |
| CI/CD         | Active across backend, web, and mobile workflows                   |
| Documentation | Comprehensive wiki and release documentation available             |

### 3.2 Deliverable Status
| Deliverable | Status |
|---|:---:|
| Meeting Notes | Completed |
| Finalized Project Documentation: Final SRS | Completed |
| Finalized Project Documentation: Final Design | Completed |
| Project Review | Completed |
| Progress Based On Teamwork | Completed |
| Individual Contributions | Completed |
| Final Release | Completed |

### 3.3 Final Release Notes.
Release baseline:

| Release     | Tag             | Scope                            |
| ----------- | --------------- | -------------------------------- |
| 1.0.0       | final-milestone | Final milestone release (latest) |
| 0.2.0-alpha | milestone-2     | Milestone 2 prerelease           |
| 0.1.0-alpha | mvp-milestone   | MVP prerelease                   |

Final release notes summary (1.0.0):

| Domain                          | Final release highlights                                                                                                                             |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authentication and Security     | Forgot/reset password, email verification flow with configurable enforcement, OAuth integration, security hardening and moderation/reporting support |
| Communities and Networking      | Community posting flows, community tags APIs, location-based discovery/filtering, membership-related improvements                                    |
| Mentorship and Workshops        | Journey/timeline expansion, workshop/group session lifecycle, booking and session-management improvements, overload warnings                         |
| Communication and Notifications | Real-time messaging integration with fallback behavior, push notifications, broader in-app notification coverage                                     |
| File and Media                  | Cloud storage integration with local fallback and improved upload handling                                                                           |
| UI/UX                           | Web/mobile flow refinements, improved validations and usability fixes                                                                                |
| Infrastructure and DevOps       | Nginx/SSL readiness, Docker improvements, seeded demo data improvements                                                                              |
| Testing and Quality             | Expanded acceptance/E2E suite, increased unit/integration coverage, linter/static-analysis cleanup                                                   |

### 3.4 Process Improvements
   | Improvement Area | MVP / early pain point | Change made in Milestone 2 + Final Milestone | Impact |
   | --- | --- | --- | --- |
   | Architecture boundaries | Cross-module coupling and evolving contracts slowed integration | Full-stack domain architecture refactor and clearer module boundaries | Reduced long-term maintenance friction and improved feature delivery consistency |
   | CI coverage parity | Earlier focus was backend/web pipelines; mobile parity was weaker | Mobile tests integrated into GitHub Actions with cross-codebase CI gates | Higher merge confidence and fewer regression risks across all clients |
   | Testing depth | MVP noted frontend/mobile coverage gaps and stabilization needs | Significant expansion of unit/integration/E2E coverage and acceptance test set | Better release readiness and stronger verification of complex user journeys |
   | API-contract iteration overhead | Frequent backend payload revisions triggered downstream rework | More coordinated backend-frontend collaboration and iterative contract hardening | Fewer blocking mismatches in later stages, faster integration cycles |
   | Quality controls | Static-analysis and lint debt accumulated during rapid iteration | Final-phase cleanup of SonarQube and Pylance issues, plus bug-fix sweeps | Improved code quality baseline and release stability |
   | Documentation continuity | Needed ongoing synchronization under fast delivery pressure | Continued wiki-centric documentation and final deliverables consolidation | Better traceability, handover quality, and milestone auditability |

### 3.5 Final Milestone Demo Reflections

| Reflection Topic | Observation | Lesson learned |
|---|---|---|
| Feature showcase | Mentorship tracking through journey/timeline posts was not showcased clearly during the demo. | The demo should have had a portion dedicated to showcasing how a mentor can track their mentee's progress with other mentors by checking posts showcased on their profile. |
| Schedule page coverage | When the instructor asked whether the schedule page includes a session overview, we had to clarify that overviews currently live only on the dashboard. | The schedule view should expose a lightweight session overview (mentor/mentee, time, status) so users do not need to context-switch to the dashboard to see upcoming sessions. |
| Messaging visibility | The instructor asked whether messaging was implemented, even though the feature is fully working end-to-end. | Implemented features must be more discoverable in the demo flow — a short walkthrough of mentor–mentee messaging would have proactively answered this question and demonstrated the moderation/reporting capability as well. |
| Progress tracking discoverability | A question was raised about how a mentor can track whether they gave good mentorship to a mentee; we answered that this is handled through the timeline feature. | The timeline feature deserves more prominent UX placement so its role as the progress-tracking surface is more discoverable to first-time users and external evaluators. |
| Q&A preparation | Several questions during the demo were about features we had already built but had not surfaced (progress tracking, messaging, session overview). | Future demos should include a "feature map" slide or a guided checklist so the audience sees the full breadth of the platform, not only the linear happy-path scenario. |
| Live demo stability | All core flows (registration, discovery, booking, request acceptance, messaging) ran without runtime errors during the live presentation. | Pre-demo dry runs and pre-seeded demo accounts paid off — this practice should be kept for future presentations, with even richer demo data (longer message history, multiple past sessions) to make scenarios more visually impressive. |
| Business rule visibility | Business rules such as one-active-request-per-mentor, overlap prevention on slot creation, and past-slot blocking were demonstrated successfully and were well received by the audience. | Demonstrating rules *in action* (triggering the actual error states) is more convincing than describing them verbally — we should continue showing both the happy path and the guarded path side by side. |
| Information architecture | The Q&A revealed that users may look for information in places we did not anticipate (e.g., session overview on schedule, progress tracking from the mentor's view of a mentee). | Discoverability is as important as feature completeness — even fully implemented features can feel "missing" if they are not surfaced where users expect them. |
| Audience–team communication | The demo flowed smoothly and the team handled questions confidently, but a few clarifying back-and-forths could have been shortened with better signposting. | Investing a few minutes in pre-demo rehearsal of likely questions (especially around features that are not on the happy path) reduces friction and gives the audience a stronger impression of the team's preparedness. |

### 3.6 What Could Have Been Done Differently
   | What could have been done earlier | Why it matters |
   | --- | --- |
   | Freeze core API and database contracts earlier (with versioned payload specs) | Would have reduced repeated frontend/backend rework caused by evolving response shapes and missing fields |
   | Validate account-role model (single dual-role vs alternative) through an early architecture spike | Would have avoided late-stage complexity from dual-role behavior propagating into API/UI logic |
   | Define PR review service-level targets from day one | Would have minimized 2-3 day review bottlenecks that blocked dependent work |
   | Start mobile CI parity and acceptance-test expansion in the first half of the timeline | Would have surfaced cross-platform regressions earlier and reduced end-loaded stabilization pressure |
   | Introduce stricter integration checkpoints (weekly contract demos across backend/web/mobile) | Would have shortened feedback loops and prevented some late feature-alignment corrections |
   | Reserve explicit contingency windows for academic calendar disruptions | Would have improved predictability during periods of reduced availability |

Overall, the project still converged successfully, but earlier contract discipline, review throughput governance, and integration/testing parity would likely have lowered rework and further improved delivery efficiency.

## 4. Progress Based on Teamwork

> **Scope.** Each team member's **major** contributions merged into the final product (`main`) across the project lifetime. Rows are sorted **alphabetically by surname**, and within each member in **reverse chronological order**. Sync/merge/chore PRs and exploratory work that did not ship are excluded. Linked issues are traceable through each PR.

### 4.1 Team Contribution Summary

#### 4.1.1 Contribution Table

| Member | PR · Date | Description |
|---|---|---|
| Barkın Akkol (`BrKn001`) | [#595](https://github.com/bounswe/bounswe2026group5/pull/595) · 2026-05-11 | feat: Extend Notification Handling in the UI for Workshop Cancel & Reschedule |
| Barkın Akkol (`BrKn001`) | [#590](https://github.com/bounswe/bounswe2026group5/pull/590) · 2026-05-11 | feat: workshop resched and cancellation sends notification to participants |
| Barkın Akkol (`BrKn001`) | [#562](https://github.com/bounswe/bounswe2026group5/pull/562) · 2026-05-09 | feat: View and Control Workshops From Profile |
| Barkın Akkol (`BrKn001`) | [#557](https://github.com/bounswe/bounswe2026group5/pull/557) · 2026-05-09 | feat: workshop API |
| Barkın Akkol (`BrKn001`) | [#506](https://github.com/bounswe/bounswe2026group5/pull/506) · 2026-05-05 | feat: Community Posts Endpoints |
| Barkın Akkol (`BrKn001`) | [#465](https://github.com/bounswe/bounswe2026group5/pull/465) · 2026-05-02 | feat: Profile Posts API |
| Barkın Akkol (`BrKn001`) | [#462](https://github.com/bounswe/bounswe2026group5/pull/462) · 2026-05-02 | feat: Manually Created Timeline Events (MCTE) in Timeline |
| Barkın Akkol (`BrKn001`) | [#459](https://github.com/bounswe/bounswe2026group5/pull/459) · 2026-05-02 | feat: Unify Timeline System with the Proposed Post System |
| Barkın Akkol (`BrKn001`) | [#445](https://github.com/bounswe/bounswe2026group5/pull/445) · 2026-05-01 | feat: mentorship journey |
| Barkın Akkol (`BrKn001`) | [#377](https://github.com/bounswe/bounswe2026group5/pull/377) · 2026-04-21 | feat: Profile Reviews & Review Deletion |
| Barkın Akkol (`BrKn001`) | [#386](https://github.com/bounswe/bounswe2026group5/pull/386) · 2026-04-20 | feat: notifications extended |
| Barkın Akkol (`BrKn001`) | [#348](https://github.com/bounswe/bounswe2026group5/pull/348) · 2026-04-19 | feat: in-app notification triggers |
| Barkın Akkol (`BrKn001`) | [#347](https://github.com/bounswe/bounswe2026group5/pull/347) · 2026-04-19 | feat: private messaging API |
| Barkın Akkol (`BrKn001`) | [#266](https://github.com/bounswe/bounswe2026group5/pull/266) · 2026-04-03 | feat: Implement Mentor Search Discovery |
| Barkın Akkol (`BrKn001`) | [#205](https://github.com/bounswe/bounswe2026group5/pull/205) · 2026-03-29 | feat: Backend RBAC support for guest/user/admin roles and tests |
| Mehmet Algul (`mehmet416`) | [#152](https://github.com/bounswe/bounswe2026group5/pull/152) · 2026-03-27 | feat: profile page — implement profile page |
| Mehmet Algul (`mehmet416`) | [#89](https://github.com/bounswe/bounswe2026group5/pull/89) · 2026-03-12 | feat: implement Button 1 with Random Joke API |
| Göksel Deniz Çelik (`goksel27`) | [#440](https://github.com/bounswe/bounswe2026group5/pull/440) · 2026-04-28 | feat(profiles): Community Tag notifications |
| Göksel Deniz Çelik (`goksel27`) | [#438](https://github.com/bounswe/bounswe2026group5/pull/438) · 2026-04-28 | feat(profiles): Popular Community Tags API |
| Göksel Deniz Çelik (`goksel27`) | [#437](https://github.com/bounswe/bounswe2026group5/pull/437) · 2026-04-26 | feat(profiles): Community Tag members list API |
| Göksel Deniz Çelik (`goksel27`) | [#436](https://github.com/bounswe/bounswe2026group5/pull/436) · 2026-04-26 | feat(profiles): Community Tags (Public Groups) API |
| Göksel Deniz Çelik (`goksel27`) | [#431](https://github.com/bounswe/bounswe2026group5/pull/431) · 2026-04-26 | feat(auth): email verification token flow + gate mentorship requests |
| Göksel Deniz Çelik (`goksel27`) | [#426](https://github.com/bounswe/bounswe2026group5/pull/426) · 2026-04-26 | feat(auth): forgot and reset password endpoints |
| Göksel Deniz Çelik (`goksel27`) | [#331](https://github.com/bounswe/bounswe2026group5/pull/331) · 2026-04-15 | feat(mentorship): past sessions history API endpoint |
| Göksel Deniz Çelik (`goksel27`) | [#333](https://github.com/bounswe/bounswe2026group5/pull/333) · 2026-04-14 | feat(mentorship): match deactivation endpoint |
| Göksel Deniz Çelik (`goksel27`) | [#332](https://github.com/bounswe/bounswe2026group5/pull/332) · 2026-04-14 | feat(mentorship): mentor upcoming sessions API endpoint |
| Göksel Deniz Çelik (`goksel27`) | [#322](https://github.com/bounswe/bounswe2026group5/pull/322) · 2026-04-14 | feat(mentorship): feedback and threshold-based public rating system |
| Göksel Deniz Çelik (`goksel27`) | [#320](https://github.com/bounswe/bounswe2026group5/pull/320) · 2026-04-14 | feat(mentorship): session cancel and reschedule API endpoints |
| Göksel Deniz Çelik (`goksel27`) | [#319](https://github.com/bounswe/bounswe2026group5/pull/319) · 2026-04-14 | feat(profiles): recently-added and popular mentor discovery endpoints |
| Göksel Deniz Çelik (`goksel27`) | [#242](https://github.com/bounswe/bounswe2026group5/pull/242) · 2026-03-31 | feat: implement mentorship request and match flow API endpoints |
| Göksel Deniz Çelik (`goksel27`) | [#231](https://github.com/bounswe/bounswe2026group5/pull/231) · 2026-03-31 | feat: convert profile location from text to PostGIS PointField |
| Göksel Deniz Çelik (`goksel27`) | [#130](https://github.com/bounswe/bounswe2026group5/pull/130) · 2026-03-23 | ci: add GitHub Actions CI pipeline for backend and frontend |
| Ebubekir Erden (`EbubekirErden`) | [#581](https://github.com/bounswe/bounswe2026group5/pull/581) · 2026-05-11 | test: new e2e tests implementations |
| Ebubekir Erden (`EbubekirErden`) | [#564](https://github.com/bounswe/bounswe2026group5/pull/564) · 2026-05-11 | feat: mobile workshop support |
| Ebubekir Erden (`EbubekirErden`) | [#538](https://github.com/bounswe/bounswe2026group5/pull/538) · 2026-05-08 | feat: add location-based mentor discovery and profile UX fixes |
| Ebubekir Erden (`EbubekirErden`) | [#533](https://github.com/bounswe/bounswe2026group5/pull/533) · 2026-05-07 | test: AT-008 feedback and reviews e2e test coverage |
| Ebubekir Erden (`EbubekirErden`) | [#519](https://github.com/bounswe/bounswe2026group5/pull/519) · 2026-05-06 | feat: add mobile reporting and ban enforcement |
| Ebubekir Erden (`EbubekirErden`) | [#510](https://github.com/bounswe/bounswe2026group5/pull/510) · 2026-05-06 | feat: mobile media upload support |
| Ebubekir Erden (`EbubekirErden`) | [#466](https://github.com/bounswe/bounswe2026group5/pull/466) · 2026-05-06 | feat: mobile UI for journey/timeline/post systems |
| Ebubekir Erden (`EbubekirErden`) | [#501](https://github.com/bounswe/bounswe2026group5/pull/501) · 2026-05-05 | test: AT-006 mentorship requests & matching e2e coverage |
| Ebubekir Erden (`EbubekirErden`) | [#500](https://github.com/bounswe/bounswe2026group5/pull/500) · 2026-05-05 | test: AT-003 meeting session management e2e coverage |
| Ebubekir Erden (`EbubekirErden`) | [#450](https://github.com/bounswe/bounswe2026group5/pull/450) · 2026-05-01 | feat: implement end-to-end community flow in mobile app |
| Ebubekir Erden (`EbubekirErden`) | [#430](https://github.com/bounswe/bounswe2026group5/pull/430) · 2026-04-28 | refactor: mobile profile, settings, notifications, and request flows |
| Ebubekir Erden (`EbubekirErden`) | [#396](https://github.com/bounswe/bounswe2026group5/pull/396) · 2026-04-21 | feat: complete structured notifications and recent history in mobile |
| Ebubekir Erden (`EbubekirErden`) | [#321](https://github.com/bounswe/bounswe2026group5/pull/321) · 2026-04-19 | refactor(mobile): unify connections and profile flows |
| Ebubekir Erden (`EbubekirErden`) | [#349](https://github.com/bounswe/bounswe2026group5/pull/349) · 2026-04-17 | feat(mobile): new mentorship endpoints |
| Ebubekir Erden (`EbubekirErden`) | [#303](https://github.com/bounswe/bounswe2026group5/pull/303) · 2026-04-06 | feat: two-step registration flow with profile stats integration |
| Ebubekir Erden (`EbubekirErden`) | [#262](https://github.com/bounswe/bounswe2026group5/pull/262) · 2026-04-06 | feat: integrate React Query and JWT auth for mobile backend APIs |
| Ebubekir Erden (`EbubekirErden`) | [#269](https://github.com/bounswe/bounswe2026group5/pull/269) · 2026-04-04 | feat: mobile discovery flow with mentor profiles and seeded backend data |
| Ebubekir Erden (`EbubekirErden`) | [#221](https://github.com/bounswe/bounswe2026group5/pull/221) · 2026-04-02 | feat(mobile): Manage Offerings composer and global reschedule flow |
| Ebubekir Erden (`EbubekirErden`) | [#202](https://github.com/bounswe/bounswe2026group5/pull/202) · 2026-04-02 | feat(mobile): multi-step booking flow modal with dynamic slots |
| Ebubekir Erden (`EbubekirErden`) | [#191](https://github.com/bounswe/bounswe2026group5/pull/191) · 2026-03-28 | feat: mobile user profile with edit modals for each component |
| Ebubekir Erden (`EbubekirErden`) | [#153](https://github.com/bounswe/bounswe2026group5/pull/153) · 2026-03-28 | feat(mobile): interactive Schedule calendar and Session Details modal |
| Ebubekir Erden (`EbubekirErden`) | [#149](https://github.com/bounswe/bounswe2026group5/pull/149) · 2026-03-27 | feat(mobile): modular Dashboard UI with Request and Session cards |
| Ebubekir Erden (`EbubekirErden`) | [#144](https://github.com/bounswe/bounswe2026group5/pull/144) · 2026-03-26 | chore: Initialize React Native (Expo) and NativeWind |
| Ebubekir Erden (`EbubekirErden`) | [#141](https://github.com/bounswe/bounswe2026group5/pull/141) · 2026-03-25 | feat: schedule page initialization for web |
| Ebubekir Erden (`EbubekirErden`) | [#115](https://github.com/bounswe/bounswe2026group5/pull/115) · 2026-03-22 | feat: web dashboard MVP |
| Turgut Gürel (`Turgut07`) | [#415](https://github.com/bounswe/bounswe2026group5/pull/415) · 2026-04-22 | feat: friendly error messages |
| Turgut Gürel (`Turgut07`) | [#411](https://github.com/bounswe/bounswe2026group5/pull/411) · 2026-04-22 | fix: register back button (#314) |
| Turgut Gürel (`Turgut07`) | [#407](https://github.com/bounswe/bounswe2026group5/pull/407) · 2026-04-21 | feat: display pending/booked state for requested slots (#374) |
| Turgut Gürel (`Turgut07`) | [#166](https://github.com/bounswe/bounswe2026group5/pull/166) · 2026-03-27 | feat: add SessionManagementModal to mentor dashboard |
| Turgut Gürel (`Turgut07`) | [#121](https://github.com/bounswe/bounswe2026group5/pull/121) · 2026-03-21 | chore: add dockerized local development setup |
| İnan Kazancı (`I-Kazanci`) | [#567](https://github.com/bounswe/bounswe2026group5/pull/567) · 2026-05-11 | feat: web UI enhance |
| İnan Kazancı (`I-Kazanci`) | [#556](https://github.com/bounswe/bounswe2026group5/pull/556) · 2026-05-09 | feat: web form validation |
| İnan Kazancı (`I-Kazanci`) | [#555](https://github.com/bounswe/bounswe2026group5/pull/555) · 2026-05-09 | feat: web guest view |
| İnan Kazancı (`I-Kazanci`) | [#550](https://github.com/bounswe/bounswe2026group5/pull/550) · 2026-05-09 | feat: web file upload |
| İnan Kazancı (`I-Kazanci`) | [#549](https://github.com/bounswe/bounswe2026group5/pull/549) · 2026-05-09 | feat: web community posting |
| İnan Kazancı (`I-Kazanci`) | [#507](https://github.com/bounswe/bounswe2026group5/pull/507) · 2026-05-06 | feat: web profile posting + timeline |
| İnan Kazancı (`I-Kazanci`) | [#481](https://github.com/bounswe/bounswe2026group5/pull/481) · 2026-05-05 | feat: web community |
| İnan Kazancı (`I-Kazanci`) | [#419](https://github.com/bounswe/bounswe2026group5/pull/419) · 2026-04-22 | feat: rating system of mentee to mentor + profile changes |
| İnan Kazancı (`I-Kazanci`) | [#414](https://github.com/bounswe/bounswe2026group5/pull/414) · 2026-04-22 | feat: web patch username |
| İnan Kazancı (`I-Kazanci`) | [#402](https://github.com/bounswe/bounswe2026group5/pull/402) · 2026-04-21 | feat: notifications + dashboard UI changes |
| İnan Kazancı (`I-Kazanci`) | [#388](https://github.com/bounswe/bounswe2026group5/pull/388) · 2026-04-20 | feat: web messaging |
| İnan Kazancı (`I-Kazanci`) | [#385](https://github.com/bounswe/bounswe2026group5/pull/385) · 2026-04-20 | feat: discover popular/new mentors |
| İnan Kazancı (`I-Kazanci`) | [#384](https://github.com/bounswe/bounswe2026group5/pull/384) · 2026-04-20 | feat: user feedback system |
| İnan Kazancı (`I-Kazanci`) | [#287](https://github.com/bounswe/bounswe2026group5/pull/287) · 2026-04-06 | feat: discover API integration |
| İnan Kazancı (`I-Kazanci`) | [#284](https://github.com/bounswe/bounswe2026group5/pull/284) · 2026-04-05 | feat: connected connections page |
| İnan Kazancı (`I-Kazanci`) | [#283](https://github.com/bounswe/bounswe2026group5/pull/283) · 2026-04-05 | feat: connect dashboard and schedule pages with API |
| İnan Kazancı (`I-Kazanci`) | [#274](https://github.com/bounswe/bounswe2026group5/pull/274) · 2026-04-04 | feat: connect backend profile front |
| İnan Kazancı (`I-Kazanci`) | [#215](https://github.com/bounswe/bounswe2026group5/pull/215) · 2026-03-31 | feat: login auth with front and React Query setup |
| İnan Kazancı (`I-Kazanci`) | [#155](https://github.com/bounswe/bounswe2026group5/pull/155) · 2026-03-27 | feat: GettingToKnowYou page (post-register) and SkillPicker component |
| İnan Kazancı (`I-Kazanci`) | [#95](https://github.com/bounswe/bounswe2026group5/pull/95) · 2026-03-15 | feat: setup overall theme, rules, and login page |
| Mehmet Ali Özdemir (`Cydonia01`) | [#605](https://github.com/bounswe/bounswe2026group5/pull/605) · 2026-05-12 | refactor: resolve remaining Pylance and SonarQube issues |
| Mehmet Ali Özdemir (`Cydonia01`) | [#601](https://github.com/bounswe/bounswe2026group5/pull/601) · 2026-05-12 | test: increased backend test coverage meaningfully |
| Mehmet Ali Özdemir (`Cydonia01`) | [#575](https://github.com/bounswe/bounswe2026group5/pull/575) · 2026-05-11 | feat: implement advanced introduction (video, audio & LinkedIn) |
| Mehmet Ali Özdemir (`Cydonia01`) | [#573](https://github.com/bounswe/bounswe2026group5/pull/573) · 2026-05-11 | feat: implement location-based filtering |
| Mehmet Ali Özdemir (`Cydonia01`) | [#570](https://github.com/bounswe/bounswe2026group5/pull/570) · 2026-05-11 | feat: implement push notification fallback behavior |
| Mehmet Ali Özdemir (`Cydonia01`) | [#568](https://github.com/bounswe/bounswe2026group5/pull/568) · 2026-05-11 | feat: implement overload warnings and quality-based prioritization |
| Mehmet Ali Özdemir (`Cydonia01`) | [#552](https://github.com/bounswe/bounswe2026group5/pull/552) · 2026-05-09 | test: implement AT-005 messaging & double report prevention |
| Mehmet Ali Özdemir (`Cydonia01`) | [#546](https://github.com/bounswe/bounswe2026group5/pull/546) · 2026-05-09 | feat: integrate Firestore-based real-time messaging |
| Mehmet Ali Özdemir (`Cydonia01`) | [#521](https://github.com/bounswe/bounswe2026group5/pull/521) · 2026-05-07 | feat: implement push notifications |
| Mehmet Ali Özdemir (`Cydonia01`) | [#497](https://github.com/bounswe/bounswe2026group5/pull/497) · 2026-05-05 | feat: admin moderation API endpoints and web UI |
| Mehmet Ali Özdemir (`Cydonia01`) | [#494](https://github.com/bounswe/bounswe2026group5/pull/494) · 2026-05-05 | test: implemented AT-001 Authentication & Onboarding acceptance test |
| Mehmet Ali Özdemir (`Cydonia01`) | [#493](https://github.com/bounswe/bounswe2026group5/pull/493) · 2026-05-05 | chore: initialized Playwright environment |
| Mehmet Ali Özdemir (`Cydonia01`) | [#474](https://github.com/bounswe/bounswe2026group5/pull/474) · 2026-05-04 | feat: cloud-based file upload system with GCS integration |
| Mehmet Ali Özdemir (`Cydonia01`) | [#461](https://github.com/bounswe/bounswe2026group5/pull/461) · 2026-05-02 | feat: implement OAuth integration (backend/web/mobile) |
| Mehmet Ali Özdemir (`Cydonia01`) | [#398](https://github.com/bounswe/bounswe2026group5/pull/398) · 2026-04-21 | workflow: API documentation auto-update workflow |
| Mehmet Ali Özdemir (`Cydonia01`) | [#389](https://github.com/bounswe/bounswe2026group5/pull/389) · 2026-04-21 | test: increase quality and coverage of backend tests |
| Mehmet Ali Özdemir (`Cydonia01`) | [#372](https://github.com/bounswe/bounswe2026group5/pull/372) · 2026-04-19 | refactor: full backend/web/mobile refactor |
| Mehmet Ali Özdemir (`Cydonia01`) | [#310](https://github.com/bounswe/bounswe2026group5/pull/310) · 2026-04-07 | infrastructure: deployed application to the live server |
| Mehmet Ali Özdemir (`Cydonia01`) | [#210](https://github.com/bounswe/bounswe2026group5/pull/210) · 2026-03-29 | feat: session token strategy for web dashboard |
| Mehmet Ali Özdemir (`Cydonia01`) | [#207](https://github.com/bounswe/bounswe2026group5/pull/207) · 2026-03-29 | feat: mentorship availability slots API endpoints |
| Mehmet Ali Özdemir (`Cydonia01`) | [#135](https://github.com/bounswe/bounswe2026group5/pull/135) · 2026-03-23 | refactor: restructure backend folder |
| Mehmet Ali Özdemir (`Cydonia01`) | [#133](https://github.com/bounswe/bounswe2026group5/pull/133) · 2026-03-23 | database: tables for mentorship request workflow |
| Mehmet Ali Özdemir (`Cydonia01`) | [#128](https://github.com/bounswe/bounswe2026group5/pull/128) · 2026-03-23 | database: tables for user profile |
| Mehmet Ali Özdemir (`Cydonia01`) | [#100](https://github.com/bounswe/bounswe2026group5/pull/100) · 2026-03-22 | feat: implement user authentication API endpoints |
| Mehmet Ali Özdemir (`Cydonia01`) | [#69](https://github.com/bounswe/bounswe2026group5/pull/69) · 2026-03-10 | feat: initialize repo according to tech stack |
| Enes Öztürk (`EnesOzturk11`) | [#604](https://github.com/bounswe/bounswe2026group5/pull/604) · 2026-05-12 | test: increase web unit test coverage |
| Enes Öztürk (`EnesOzturk11`) | [#603](https://github.com/bounswe/bounswe2026group5/pull/603) · 2026-05-11 | test: unit tests to increase mobile test coverage |
| Enes Öztürk (`EnesOzturk11`) | [#572](https://github.com/bounswe/bounswe2026group5/pull/572) · 2026-05-11 | feat(web): workshop & group session support to frontend |
| Enes Öztürk (`EnesOzturk11`) | [#565](https://github.com/bounswe/bounswe2026group5/pull/565) · 2026-05-10 | feat(mobile): forgot password |
| Enes Öztürk (`EnesOzturk11`) | [#544](https://github.com/bounswe/bounswe2026group5/pull/544) · 2026-05-09 | feat: web email verification UI and API integration |
| Enes Öztürk (`EnesOzturk11`) | [#528](https://github.com/bounswe/bounswe2026group5/pull/528) · 2026-05-06 | feat(web): forgot password and reset password pages |
| Enes Öztürk (`EnesOzturk11`) | [#424](https://github.com/bounswe/bounswe2026group5/pull/424) · 2026-04-22 | feat: session reschedule and cancel to web dashboard |
| Enes Öztürk (`EnesOzturk11`) | [#413](https://github.com/bounswe/bounswe2026group5/pull/413) · 2026-04-22 | test(mobile): expand test coverage across screens and components |
| Enes Öztürk (`EnesOzturk11`) | [#410](https://github.com/bounswe/bounswe2026group5/pull/410) · 2026-04-21 | feat(mobile): in-app messaging screens and navigation |
| Enes Öztürk (`EnesOzturk11`) | [#290](https://github.com/bounswe/bounswe2026group5/pull/290) · 2026-04-06 | feat(mobile): Connections page UI + mentorship backend wiring |
| Enes Öztürk (`EnesOzturk11`) | [#265](https://github.com/bounswe/bounswe2026group5/pull/265) · 2026-04-03 | feat(mobile): design register screen for mobile |
| Enes Öztürk (`EnesOzturk11`) | [#243](https://github.com/bounswe/bounswe2026group5/pull/243) · 2026-04-03 | feat: Connections page with skill filtering, pagination, unit tests |
| Enes Öztürk (`EnesOzturk11`) | [#211](https://github.com/bounswe/bounswe2026group5/pull/211) · 2026-03-30 | feat(mobile): login screen with demo bypass |
| Enes Öztürk (`EnesOzturk11`) | [#198](https://github.com/bounswe/bounswe2026group5/pull/198) · 2026-03-28 | feat: web discover page (search, skill filters, profile cards) |
| Enes Öztürk (`EnesOzturk11`) | [#143](https://github.com/bounswe/bounswe2026group5/pull/143) · 2026-03-25 | feat: register screen |

#### 4.1.2 Summary - Merged-PR Volume per Member (full project)

> _Includes every merged PR (incl. chores/syncs) to reflect overall activity. The curated table above lists only **major** efforts._

| Member | Merged PRs |
|---|---:|
| Barkın Akkol (`BrKn001`) | 23 |
| Mehmet Algul (`mehmet416`) | 2 |
| Göksel Deniz Çelik (`goksel27`) | 19 |
| Ebubekir Erden (`EbubekirErden`) | 44 |
| Turgut Gürel (`Turgut07`) | 6 |
| İnan Kazancı (`I-Kazanci`) | 27 |
| Mehmet Ali Özdemir (`Cydonia01`) | 110 |
| Enes Öztürk (`EnesOzturk11`) | 20 |

#### 4.1.3 Notes & Methodology

- **Source of truth:** GitHub merged-PR history for `bounswe/bounswe2026group5` as of 2026-05-15. Each row links to the merged PR; reviewers can verify scope, diff, and linked issues directly.
- **"Major" criterion:** a PR was retained if it satisfied at least one of — (a) `priority: high` / `very high` label, (b) `effort: high` / `very high` label, (c) cross-cutting scope (≥2 of frontend/backend/mobile/database/infrastructure), (d) foundational/system-level work (initial repo setup, CI pipeline, auth system, deployment, refactors).
- **Excluded from the table:** `chore: sync`/merge-only PRs, reverts, trivial UI copy/typo fixes, and PRs that did not affect the final product (`main`).
- **Bot-authored PRs** (Copilot) are not listed as team-member contributions.

### 4.2 Status of Requirements

#### Completed:
| # | Requirement Description | Status |
|---|---|---|
| 1.1.1 | There shall be 3 types of users: guests, users, and admins. | Completed |
| 1.1.1.1.1 | Guests shall not be able to initiate communication (e.g., messages) with registered users. | Completed |
| 1.1.1.1.2 | Guests shall be able to register as a user account. | Completed |
| 1.1.1.2.1 | Users shall be able to authenticate using an email and password. | Completed |
| 1.1.1.2.2 | A user shall have only one role (Mentor or Mentee) per account. Users wishing to perform both roles must register with separate email addresses. | Completed |
| 1.1.1.2.3 | Users shall be able to have multiple mentorship relationships concurrently. | Completed |
| 1.1.1.3.1 | Admins shall be able to manage user accounts (e.g., suspend/ban). | Completed |
| 1.1.1.3.2 | Admins shall be able to review and process user reports. | Completed |
| 1.1.1.3.3 | Admins shall not be able to read private user-to-user messages by default. | Completed |
| 1.1.2.1 | Users shall be able to sign up by providing an email address and a password. | Completed |
| 1.1.2.2 | Email addresses shall be unique across all accounts. | Completed |
| 1.1.2.3 | User passwords shall meet minimum safety criteria. | Completed |
| 1.1.2.4 | Users shall be able to log in and log out of the system. | Completed |
| 1.1.2.5 | The system shall support user authentication via third-party OAuth providers (e.g., Google,) in addition to email and password. | Completed |
| 1.1.2.6 | The system shall assign each registered user a unique username in addition to a unique email address. | Completed |
| 1.1.2.7 | Users shall be able to change their system-assigned default usernames during onboarding, provided the requested username is unique and satisfies the platform format rules. | Completed |
| 1.1.2.8 | The system shall support password-reset workflows using time-limited reset tokens. | Completed |
| 1.1.2.9 | The system shall support email-verification workflows using time-limited verification tokens. | Completed |
| 1.1.2.10 | The system shall allow users to request a new email-verification message when their email address is not yet verified. | Completed |
| 1.1.2.11 | The system shall prevent banned users from obtaining new authenticated sessions through token refresh. | Completed |
| 1.1.3.1 | Users shall have profile pages. | Completed |
| 1.1.3.2 | Users shall be able to provide profile information including a description/about section. | Completed |
| 1.1.3.3 | The system should support implemented profile privacy controls, including whether a user's full name or initials are displayed publicly and whether the user's precise location is shared. | Completed |
| 1.1.3.4 | Guests shall be able to view only the public parts of user profiles. | Completed |
| 1.1.3.5 | Users shall be able to edit their profile information. | Completed |
| 1.1.3.6 | User profiles should include a picture field. | Completed |
| 1.1.3.7 | The system shall allow users to choose to display only their initials publicly, revealing their full name only to matched users. | Completed |
| 1.1.3.8 | Users shall be able to upload a profile picture file. | Completed |
| 1.1.3.9 | Users should be able to upload profile audio and profile video introduction files. | Completed |
| 1.1.3.10 | Users should be able to provide external professional-link fields such as a LinkedIn URL. | Completed |
| 1.1.3.11 | The system shall support username-based public profile URLs. | Completed |
| 1.1.3.12 | The system should allow users to choose whether their precise location is shared or privacy-masked in discovery results. | Completed |
| 1.1.4.1 | The system shall support many-to-many mentorship relationships (a user may have multiple mentors or multiple mentees according to their app usage mode). | Completed |
| 1.1.4.3 | The system shall support mentorship topics/skills as metadata for matching and discovery. | Completed |
| 1.1.4.4 | The system shall allow mentees to send mentorship requests to mentors. | Completed |
| 1.1.4.5 | The system shall allow mentors to accept or reject received mentorship requests. | Completed |
| 1.1.4.7 | The system shall allow mentees to include a text-based introductory note (cover letter) when submitting a mentorship request, but shall accept submissions where this field is left empty (an empty string). | Completed |
| 1.1.4.8 | The system shall restrict mentees to having only one active or pending mentorship request per mentor at any given time to prevent spam. | Completed |
| 1.1.5.1 | Users shall be able to exchange messages with other users. | Completed |
| 1.1.5.2 | Messages shall be private between the communicating users. | Completed |
| 1.1.5.3 | The system shall provide a mechanism for users to report problematic communication. | Completed |
| 1.1.5.4 | The system shall allow users to share files (e.g., PDFs, images, text, and audio) within the messaging interface and display these files directly within the message history. | Completed |
| 1.1.5.5 | The system should support Markdown formatting for user messages and simple note-taking areas. | Completed |
| 1.1.5.6 | The system should support message read-receipt states such as sent, delivered, and read. | Completed |
| 1.1.6.1 | The system shall allow mentees to provide feedback to mentors after an interaction. | Completed |
| 1.1.6.2 | Feedback shall be associated with the relevant mentorship relationship. | Completed |
| 1.1.6.3 | The system shall update and display a mentor's average public rating only after receiving a defined threshold of new feedback entries (e.g., every 5 reviews) to preserve user anonymity. | Completed |
| 1.1.6.4 | Feedback shall be anonymized. | Completed |
| 1.1.7.1 | The system shall provide a notification mechanism to inform users about relevant events. | Completed |
| 1.1.7.2 | Notifications shall be delivered only to users directly affected by the triggering event. | Completed |
| 1.1.7.3 | Following events shall create a notification for the Mentor: Receiving a new mentorship request, a Mentee booking a meeting, a Mentee canceling a meeting, a Mentee rescheduling a meeting, a match with a Mentee being deactivated, receiving new feedback, workshop cancellation, workshop rescheduling, and relevant community-tag events. | Completed |
| 1.1.7.4 | Following events shall create a notification for the Mentee: Rejection of a mentorship request, acceptance of a mentorship request, a Mentor cancelling a meeting, a match with a Mentor being deactivated, and relevant workshop or community-tag events directly affecting the Mentee. | Completed |
| 1.1.7.5 | Following events shall create a notification for all affected users: New message received and other directly relevant personal account events. | Completed |
| 1.1.7.6 | Following events shall create a notification for Admins: New report received. | Completed |
| 1.1.7.7 | Users shall be able to mark individual notifications as read. | Completed |
| 1.1.7.8 | Users should be able to mark all notifications as read in bulk. | Completed |
| 1.1.7.9 | The system should support push-notification token registration for supported client platforms. | Completed |
| 1.1.8.1 | Mentors shall be able to create and manage availability schedules. | Completed |
| 1.1.8.2 | Users shall be able to view their upcoming mentorship sessions in the form of a calendar. | Completed |
| 1.1.8.3 | Mentees shall be able to reschedule their upcoming mentorship sessions from the calendar. | Completed |
| 1.1.8.4 | Authorized mentorship participants shall be able to cancel their upcoming mentorship sessions from the calendar. | Completed |
| 1.1.8.7 | The system shall support scheduling for one-time meetings. | Completed |
| 1.1.8.8 | The system shall represent mentorship meetings as explicit session records with statuses including scheduled, rescheduled, canceled, and completed. | Completed |
| 1.1.8.9 | The system shall record which participant canceled a session and preserve cancellation metadata. | Completed |
| 1.1.9.1 | The system should allow mentors to create and schedule community-scoped collective training sessions (workshops). | Completed |
| 1.1.9.2 | The system should allow mentors to define maximum participant thresholds for workshops. | Completed |
| 1.1.9.3 | The system should allow mentees to join and leave workshops individually. | Completed |
| 1.1.9.4 | Workshop authors shall be able to edit and cancel their workshops. | Completed |
| 1.1.9.5 | Mentors should be able to see their hosted workshops on their profiles. | Completed |
| 1.1.10.1 | The system shall allow authenticated users to retrieve their current account context (e.g., id, email, role/mode flags). | Completed |
| 1.1.11.1 | The system shall prevent users from sending mentorship requests to themselves. | Completed |
| 1.1.11.2 | The system shall support a clear request lifecycle with status transitions (at minimum: pending, accepted, rejected). | Completed |
| 1.1.11.3 | When a mentor accepts a mentorship request tied to a specific slot, the system shall mark that slot as booked. | Completed |
| 1.1.11.4 | When a mentorship request is accepted, the system shall create a corresponding match record linking mentor and mentee. | Completed |
| 1.1.11.5 | When a mentorship request is rejected, the system shall not create a match. | Completed |
| 1.1.11.6 | The system shall allow mentors or mentees to deactivate an existing mentorship match. | Completed |
| 1.1.12.1 | The system shall reject availability slots where end time is earlier than or equal to start time. | Completed |
| 1.1.12.2 | The system shall prevent overlapping availability slots for the same mentor. | Completed |
| 1.1.12.3 | The system shall not allow booking of an already booked slot. | Completed |
| 1.1.12.4 | The system shall allow cancellation of booked slots only by authorized users (e.g., booked mentee and/or slot owner). | Completed |
| 1.1.12.5 | The system shall preserve booking metadata (e.g., who booked and when booked) for booked slots. | Completed |
| 1.1.13.1 | The system shall provide clear success and failure notifications (e.g., Toast messages or alerts) for all key actions, such as sending mentorship requests, profile updates, or form errors. | Completed |
| 1.1.13.2 | The system shall enforce stricter validation on username fields to prevent invalid characters and conflicting usernames. | Completed |
| 1.1.14.1 | The system shall provide a shared mentorship journey interface for matches to visualize their mentorship history. | Completed |
| 1.1.14.2 | The mentorship journey interface should display session lifecycle events, major milestones, and selected human-dimension encounters contributed by match participants. | Completed |
| 1.1.14.3 | The system shall provide a shared mentorship journey feed for each active or historical match. | Completed |
| 1.1.14.4 | Match participants shall be able to create, edit, and delete manual entries in the shared journey feed. | Completed |
| 1.1.14.5 | Manual entries should support visibility control for whether they are also shown on the author's profile. | Completed |
| 1.1.15.1 | The system shall issue warnings to Mentors if they exceed a reasonable number of active mentorships, though no hard limit will be enforced. | Completed |
| 1.1.15.2 | The system shall rely on a natural balancing mechanism where Mentor ratings and feedback reflect their capacity to handle multiple mentees. | Completed |
| 1.2.1.1 | The system shall allow searching mentors by skill/topic. | Completed |
| 1.2.1.2 | The system shall allow viewing mentor profiles as search results. | Completed |
| 1.2.1.3 | The system shall allow guests to search and view mentors without authentication. | Completed |
| 1.2.1.4 | The system shall allow filtering the mentors by criteria. | Completed |
| 1.2.1.6 | The system should allow users to filter mentors by geographical distance or radius. | Completed |
| 1.2.1.7 | The system shall feature dynamic UI lists to improve discovery, such as "Recently Added Mentors" and "Popular Mentors". | Completed |
| 1.2.1.9 | The system shall support the creation of "virtual communities" to bridge geographical gaps between users with similar interests. | Completed |
| 1.2.1.10 | The system should expose mentor overload indicators when a mentor reaches a configurable active-match threshold. | Completed |
| 1.2.2.1 | The system shall provide admins with a report review interface. | Completed |
| 1.2.2.2 | The system shall not provide admins direct access to read user messages unless required by a report workflow. | Completed |
| 1.2.3.1 | The system should include community-based discussion features. | Completed |
| 1.2.3.2 | Community discussion areas should support reading content by guests and posting by users. | Completed |
| 1.2.3.3 | The system should provide public interest-based communities organized by community tags. | Completed |
| 1.2.3.4 | Authenticated users shall be able to create, join, and leave community tags. | Completed |
| 1.2.3.5 | Guests shall be able to browse public community information and public community content. | Completed |
| 1.2.3.6 | Authenticated users shall be able to publish community posts. | Completed |
| 1.2.3.7 | Authenticated users shall be able to publish profile posts visible on their profile pages. | Completed |
| 1.2.3.8 | Community and profile posts shall support optional media attachments. | Completed |
| 1.2.3.9 | Community posts should support tagging eligible users by username. | Completed |
| 1.2.3.10 | Authors shall be able to choose whether certain community content is also shown on their public profile. | Completed |
| 1.2.4.1 | The system shall provide a web application interface. | Completed |
| 1.2.4.2 | The system shall provide a mobile application interface. | Completed |
| 1.2.6.1 | The system shall issue both access and refresh tokens upon successful authentication. | Completed |
| 1.2.6.2 | The system shall allow users to refresh expired access tokens using a valid refresh token. | Completed |
| 1.2.6.3 | The system shall allow admins to view a manageable list of user accounts for moderation workflows. | Completed |
| 1.2.6.4 | The system shall support account-level moderation actions such as banning/suspending users. | Completed |
| 1.2.6.5 | The system shall prevent banned/suspended users from continuing normal platform interactions according to policy. | Completed |
| 1.2.7.1 | The system shall provide OpenAPI-compatible API documentation for backend endpoints. | Completed |
| 1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. | Completed |
| 2.1.1 | The system shall not include monetization features. | Completed |
| 2.1.2 | The system shall not include skill verification mechanisms (e.g., certification checks). | Completed |
| 2.1.3 | All third-party libraries used in the project should be open-source. | Completed |
| 2.2.1 | Private messages shall not be publicly visible. | Completed |
| 2.2.3 | The system shall allow users to control implemented profile privacy settings, including name-display privacy and precise-location sharing. | Completed |
| 2.3.1 | User passwords shall be stored as hashed in the database. | Completed |
| 2.3.2 | The system shall ensure that one email corresponds to one account. | Completed |
| 2.4.1 | The system should comply with the WCAG 2.1 AA accessibility standards. | Completed |
| 2.5.1 | Critical lifecycle operations (e.g., request acceptance and slot booking) shall be executed atomically to avoid inconsistent states. | Completed |
| 2.5.2 | Core entities (e.g., mentorship requests, matches, slots, reports) shall include auditable timestamps. | Completed |
| 2.5.3 | The system shall enforce data integrity constraints to prevent duplicate or conflicting lifecycle records. | Completed |

#### In Progress
| # | Requirement Description | Status |
|---|---|---|
| | None | |

#### Not Started
| # | Requirement Description | Status |
|---|---|---|
| | None | |

#### Taken Out of Scope
| # | Requirement Description | Status |
|---|---|---|
| 1.1.4.2 | The system shall allow mutual mentorship between two users (a user may mentor another user in one skill while being mentored by the same user in another skill). | Taken Out of Scope |
| 1.1.4.6 | The system shall allow mentors to create specific mentorship "packages" or listings, detailing distinct academic/skill levels and custom cover photos. | Taken Out of Scope |
| 1.1.8.5 | Users should be able to open the mentor's profile page from the classes shown on the calendar. | Taken Out of Scope |
| 1.1.8.6 | The system should integrate with external calendar services (e.g., Google Calendar) to sync availability and appointments. | Taken Out of Scope |
| 1.1.10.2 | The system shall allow users to set their active usage mode preference (mentor, mentee, or both) for UI personalization. | Taken Out of Scope |
| 1.2.1.5 | The system should allow users to view mentor listings on an interactive map interface. | Taken Out of Scope |
| 1.2.1.8 | The system shall treat "Groups" or "Campuses" as public tags to facilitate discovery and real-world encounters (e.g., workshops) rather than strictly isolated silos. | Taken Out of Scope |
| 1.2.5.1 | The system should utilize a mapping API (e.g., Google Maps API, OpenStreetMap, or Mapbox) to render location-based mentor discovery. | Taken Out of Scope |
| 2.2.2 | The system shall allow users to control the visibility of optional profile fields. | Taken Out of Scope |

### 4.3 API Endpoints
#### 1. API Documentation

- Live API documentation: [https://neighborship.app/api/docs/](https://neighborship.app/api/docs/)
- Generated OpenAPI schema: [https://neighborship.app/api/schema/](https://neighborship.app/api/schema/)
- Detailed API documentation generated using OpenAPI schema: [API Documentation](https://github.com/bounswe/bounswe2026group5/wiki/API-Documentation)

The final release publishes its API surface under the following namespaces:

- `/api/auth/`
- `/api/profiles/`
- `/api/mentorship/`
- `/api/messages/`
- `/api/notifications/`

This is consistent with the current backend route configuration on the `dev` branch, and the live documentation already exposes the final published endpoint surface clearly enough for report purposes. Deprecated milestone endpoints are not part of the published final route list anymore.

#### 2. Sample Usage Scenarios

Note: the JSON responses below were captured from real calls against the existing seeded Docker backend on the `main` branch. The seeded usernames and seeded story objects are deterministic, while generated UUIDs depend on the current seeded database instance. In practice, these UUIDs can be rediscovered reproducibly from the same seed data through list endpoints such as `GET /api/mentorship/matches/me/`, `GET /api/mentorship/meeting-sessions/me/`, and `GET /api/profiles/me/tags/`.

##### Scenario 1. Community Member Publishes a Community Post With Tags

- Endpoint: `POST /api/profiles/tags/{tag_id}/posts/`
- Scenario description: A community member shares an achievement post inside a community, tags an eligible mentorship connection, and chooses to also show the post on their public profile.
- Related requirements: `1.2.3.1`, `1.2.3.4`, `1.2.3.6`, `1.2.3.8`, `1.2.3.9`, `1.2.3.10`

**Request:**
```bash
curl -X POST "https://neighborship.app/api/profiles/tags/7ed42c71-c960-48e8-b64d-79dc35c40760/posts/" \
  -H "Authorization: Bearer <MENTOR_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "achievement",
    "content": "We finished the API/report review checklist and shared the clearer demo flow with the community.",
    "media_url": "https://cdn.example.com/media/api-report-checklist.png",
    "show_on_profile": true,
    "tagged_users": ["mehmet-ali-ozdemir"]
  }'
```
**Response:**
```json
{
  "id": "5461548a-e1e2-435c-b9aa-d0341ba141c7",
  "source_id": "cop:1aaaf4f7-d204-417e-9176-fe936f1838da",
  "category": "CoP",
  "event_type": "achievement",
  "content": "We finished the API/report review checklist and shared the clearer demo flow with the community.",
  "media_url": "https://cdn.example.com/media/api-report-checklist.png",
  "timestamp": "2026-05-14T10:28:12.865056+03:00",
  "created_at": "2026-05-14T10:28:12.865056+03:00",
  "last_edited": null,
  "show_on_profile": true,
  "community_id": "7ed42c71-c960-48e8-b64d-79dc35c40760",
  "community_slug": "student-product-builders",
  "author": {
    "id": "3d616a08-40fb-4c2f-895e-0b155ac80b88",
    "username": "deniz-arman",
    "display_name": "Deniz Arman",
    "picture_url": "https://randomuser.me/api/portraits/men/24.jpg",
    "title": "Senior Product Engineer",
    "show_initials_only": false
  },
  "tagged_users": [
    {
      "user_id": "0e6c4dc4-a6e6-4567-9908-7efb88413d65",
      "username": "mehmet-ali-ozdemir"
    }
  ]
}
```

##### Scenario 2. Mentor Creates a Community-Scoped Workshop

- Endpoint: `POST /api/profiles/tags/{tag_id}/workshops/`
- Scenario description: A mentor who is already a member of a community creates a workshop, the platform validates time and conflict rules, and the author is automatically enrolled as the first participant.
- Related requirements: `1.1.9.1`, `1.1.9.2`, `1.1.9.4`, `1.2.3.4`

**Request:**
```bash
curl -X POST "https://neighborship.app/api/profiles/tags/7ed42c71-c960-48e8-b64d-79dc35c40760/workshops/" \
  -H "Authorization: Bearer <MENTOR_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Final Release API Review Clinic",
    "description": "A guided session on validating SRS alignment, API scenarios, and submission-ready evidence.",
    "scheduled_at": "2026-06-05T16:00:00Z",
    "end_at": "2026-06-05T17:30:00Z",
    "max_participants": 12
  }'
```
**Response:**

```json
{
  "id": "249e82ef-ef6c-436d-ad0f-1860215a4137",
  "community_id": "7ed42c71-c960-48e8-b64d-79dc35c40760",
  "community_name": "Student Product Builders",
  "author": {
    "id": "3d616a08-40fb-4c2f-895e-0b155ac80b88",
    "username": "deniz-arman",
    "display_name": "Deniz Arman",
    "picture_url": "https://randomuser.me/api/portraits/men/24.jpg",
    "title": "Senior Product Engineer"
  },
  "title": "Final Release API Review Clinic",
  "description": "A guided session on validating SRS alignment, API scenarios, and submission-ready evidence.",
  "scheduled_at": "2026-06-05T19:00:00+03:00",
  "end_at": "2026-06-05T20:30:00+03:00",
  "max_participants": 12,
  "participant_count": 1,
  "is_full": false,
  "participants": [
    {
      "id": "561653de-d2ba-474a-8696-940c24006b5a",
      "participant": {
        "id": "3d616a08-40fb-4c2f-895e-0b155ac80b88",
        "username": "deniz-arman",
        "display_name": "Deniz Arman",
        "picture_url": "https://randomuser.me/api/portraits/men/24.jpg",
        "title": "Senior Product Engineer"
      },
      "joined_at": "2026-05-14T10:28:12.954226+03:00",
      "show_on_profile": false
    }
  ],
  "status": "SCHEDULED",
  "current_user_enrolled": true,
  "created_at": "2026-05-14T10:28:12.944179+03:00",
  "updated_at": "2026-05-14T10:28:12.944181+03:00"
}
```

##### Scenario 3. Match Participant Logs a Shared Journey Milestone

- Endpoint: `POST /api/mentorship/matches/{match_id}/journey/events/`
- Scenario description: A match participant records a manual progress update in the shared mentorship journey and optionally exposes that milestone on their own profile.
- Related requirements: `1.1.14.1`, `1.1.14.2`, `1.1.14.3`, `1.1.14.4`, `1.1.14.5`

**Request:**
```bash
curl -X POST "https://neighborship.app/api/mentorship/matches/5aa3cb5e-29f2-4893-a575-0c7f0a356024/journey/events/" \
  -H "Authorization: Bearer <MENTOR_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "progress",
    "content": "Reviewed the landing flow again and agreed on a smaller first release scope for the student project.",
    "media_url": "https://cdn.example.com/media/final-scope-note.png",
    "show_on_profile": true
  }'
```
**Response:**

```json
{
  "id": "a2ed3792-c9bb-45f4-9fd9-a876ece5e9ab",
  "source_id": "mcte:62fd3b6e-79f2-4105-a303-cc0959adda60",
  "event_type": "progress",
  "content": "Reviewed the landing flow again and agreed on a smaller first release scope for the student project.",
  "media_url": "https://cdn.example.com/media/final-scope-note.png",
  "timestamp": "2026-05-14T10:28:12.779205+03:00",
  "created_at": "2026-05-14T10:28:12.779205+03:00",
  "last_edited": null,
  "show_on_profile": true,
  "actor_role": "mentor",
  "author": {
    "id": "3d616a08-40fb-4c2f-895e-0b155ac80b88",
    "username": "deniz-arman",
    "display_name": "Deniz Arman",
    "picture_url": "https://randomuser.me/api/portraits/men/24.jpg",
    "title": "Senior Product Engineer"
  }
}
```

##### Scenario 4. Mentee Updates Workshop Attendance Visibility on Their Profile

- Endpoint: `PATCH /api/profiles/me/workshops/attendance/{workshop_id}/`
- Scenario description: A mentee updates one of their joined workshop attendance records so that the workshop is shown on their public profile.
- Related requirements: `1.1.9.5`, `1.2.3.10`

**Request:**
```bash
curl -X PATCH "https://neighborship.app/api/profiles/me/workshops/attendance/c59ddfae-42b4-4d9c-b7da-77433ed2d271/" \
  -H "Authorization: Bearer <MENTEE_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "show_on_profile": true
  }'
```
**Response:**
```json
{
  "id": "d35950ef-798f-4a2e-b1ce-3616dfd5eb26",
  "workshop_id": "c59ddfae-42b4-4d9c-b7da-77433ed2d271",
  "workshop_title": "MVP Feedback Hour",
  "workshop_description": "A group discussion on shrinking student product ideas into a believable first release.",
  "workshop_status": "SCHEDULED",
  "workshop_scheduled_at": "2026-05-18T18:30:00+03:00",
  "workshop_end_at": "2026-05-18T20:00:00+03:00",
  "community_id": "7ed42c71-c960-48e8-b64d-79dc35c40760",
  "community_name": "Student Product Builders",
  "author": {
    "id": "4e1ad1d9-fa0b-4626-9278-fdde3bb7581c",
    "username": "goksel-deniz-celik",
    "display_name": "Göksel Deniz Çelik",
    "picture_url": "https://randomuser.me/api/portraits/men/55.jpg",
    "title": "Full-Stack Project Mentor"
  },
  "joined_at": "2026-05-13T23:08:40.826763+03:00",
  "show_on_profile": true,
  "attendance_status": "attending"
}
```


### 4.4 User Interface / User Experience
This section documents the new and significantly modified user interfaces developed in this milestone. For each interface, repository code links are provided together with a screenshot. The selected interfaces prioritize screens that changed the product experience most visibly and materially in this milestone.

#### 1. Community Interfaces

The community interfaces are one of the clearest additions of this milestone. They extend the platform from one-to-one mentorship into shared public interaction spaces by introducing community browsing, community detail pages, community posts, and community-scoped workshops.

##### 1.1 Web Community Interfaces

**Repository code links**

- Communities list route: [web/src/routes/_public/communities.index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/communities.index.tsx)
- Community detail route: [web/src/routes/_public/communities.$communitySlug.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/communities.$communitySlug.tsx)
- Community card: [web/src/components/features/communities/CommunityCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/communities/CommunityCard.tsx)
- Workshop creation dialog: [web/src/components/community/CreateWorkshopDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/CreateWorkshopDialog.tsx)
- Workshop card: [web/src/components/community/WorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopCard.tsx)
- Workshop detail modal: [web/src/components/community/WorkshopDetailModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopDetailModal.tsx)

**User experience contribution**

These interfaces improve usability by making public communities discoverable, surfacing shared discussion and workshop activity in one place, and allowing users to move from passive browsing to active participation without leaving the community context.

**Screenshot**

<img alt="web-community" src="https://github.com/user-attachments/assets/c5f4847d-bc80-4f5c-bccf-6cc2e45c25ed" />

##### 1.2 Mobile Community Interfaces

**Repository code links**

- Community tab route: [mobile/app/(tabs)/community.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community.tsx)
- Community detail route: [mobile/app/(tabs)/community/[tagId]/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/index.tsx)
- Community members route: [mobile/app/(tabs)/community/[tagId]/members.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/members.tsx)
- Workshop detail route: [mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx)
- Community post composer: [mobile/components/community/CommunityPostComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/CommunityPostComposer.tsx)
- Workshop editor sheet: [mobile/components/community/WorkshopEditorSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/WorkshopEditorSheet.tsx)

**User experience contribution**

The mobile interfaces bring community participation to smaller screens without reducing core capabilities. They support browsing, workshop participation, and contribution flows in a touch-first layout that is easier to use on the move.

**Screenshot**

<img width="350" height="800" alt="mobile-community" src="https://github.com/user-attachments/assets/88a384da-99e5-4aa1-a7e3-59ad445cc2f3" />

---

#### 2. Match Journey Interfaces

The shared mentorship journey interface is a major milestone addition. It visualizes mentorship history through participant-contributed milestones and makes the relationship history more transparent and meaningful for both sides of a match.

##### 2.1 Web Journey Interfaces

**Repository code links**

- Match conversation / connection route: [web/src/routes/_authorized/connections.$matchId.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/connections.$matchId.tsx)
- Timeline queries: [web/src/lib/queries/TimelineQueries.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/TimelineQueries.ts)

**User experience contribution**

On web, the journey-related flow strengthens continuity between active communication and mentorship history, helping participants understand progress and previous milestones while interacting with the same relationship.

**Screenshot**

<img alt="web-journey" src="https://github.com/user-attachments/assets/5d6978e0-055a-48a2-828b-9def8da1351f" />

##### 2.2 Mobile Journey Interfaces

**Repository code links**

- Journey route: [mobile/app/(tabs)/connections/timeline/[matchId].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/connections/timeline/[matchId].tsx)
- Timeline event list: [mobile/components/timeline/TimelineEventList.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventList.tsx)
- Timeline event card: [mobile/components/timeline/TimelineEventCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventCard.tsx)
- Timeline event composer: [mobile/components/timeline/TimelineEventComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventComposer.tsx)
- Timeline event edit sheet: [mobile/components/timeline/TimelineEventEditSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventEditSheet.tsx)

**User experience contribution**

The mobile journey interface turns mentorship progress into a scrollable, interpretable narrative. This improves clarity for users by making achievements, progress notes, and social milestones easier to review and update from a single screen.

**Screenshot**

<img width="350" height="800" alt="mobile-journey" src="https://github.com/user-attachments/assets/d7ae29cf-af3b-44a9-b9ca-1d37eb416eb8" />

---

#### 3. Profile Interfaces

The profile interfaces received major expansion in this milestone. Beyond existing profile presentation, they now expose richer self-expression and interaction surfaces such as LinkedIn links, audio and video introduction fields, posts, reviews, workshops, and broader profile-content organization.

##### 3.1 Web Profile Interfaces

**Repository code links**

- Profile route: [web/src/routes/profiles.$username.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/profiles.$username.tsx)
- Main profile view: [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- Edit profile modal: [web/src/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/EditProfileModal.tsx)
- Availability calendar: [web/src/components/profile/AvailabilityCalendar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/AvailabilityCalendar.tsx)
- Profile posts section: [web/src/components/profile/ProfilePostsSection.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePostsSection.tsx)

**User experience contribution**

These changes make profiles more useful for both discovery and decision-making. Users can communicate credibility and personality more effectively through richer media, while visitors can evaluate mentorship fit through reviews, posts, workshops, and availability in one place.

**Screenshots**

<img alt="web-profile-1" src="https://github.com/user-attachments/assets/f8754507-b75c-42b1-a1ec-77855373146a" />
<img alt="web-profile-2" src="https://github.com/user-attachments/assets/b0af58e5-79c0-4e4a-9136-89ef5a17ced7" />

##### 3.2 Mobile Profile Interfaces

**Repository code links**

- Profile route: [mobile/app/(tabs)/profile/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/profile/index.tsx)
- Public user profile route: [mobile/app/(tabs)/user/[username]/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/user/[username]/index.tsx)
- Profile header: [mobile/components/profile/ProfileHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileHeader.tsx)
- Edit profile modal: [mobile/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/EditProfileModal.tsx)
- Profile posts preview: [mobile/components/profile/ProfilePostsPreview.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfilePostsPreview.tsx)
- Profile reviews: [mobile/components/profile/ProfileReviews.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileReviews.tsx)
- Profile workshop card: [mobile/components/profile/ProfileWorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileWorkshopCard.tsx)

**User experience contribution**

The mobile profile redesign improves readability, content grouping, and mobile interaction quality. It provides a more complete user identity and allows users to engage with profile content without navigating across fragmented screens.

**Screenshot**

<img width="350" height="800" alt="mobile-profile" src="https://github.com/user-attachments/assets/ea04984b-64bb-45fa-a627-8eb8c00af8fd" />

---

#### 4. Discovery Interfaces

The discovery interfaces were significantly improved in this milestone. They support a more effective mentor-finding experience through filtering, richer profile preview cards, and more informative search interactions.

##### 4.1 Web Discovery Interfaces

**Repository code links**

- Discover route: [web/src/routes/_public/discover.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/discover.tsx)
- Search bar: [web/src/components/features/discover/DiscoverSearchBar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/discover/DiscoverSearchBar.tsx)
- Filter panel: [web/src/components/features/discover/DiscoverFilterPanel.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/discover/DiscoverFilterPanel.tsx)
- Profile card: [web/src/components/features/discover/ProfileCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/discover/ProfileCard.tsx)

**User experience contribution**

These updates reduce friction in mentor discovery by making search and filtering more legible and actionable. They help users narrow results faster and compare mentors with less navigation overhead.

**Screenshot**

<img alt="image" src="https://github.com/user-attachments/assets/80a1ca8f-75ad-4444-9221-0a365d247329" />

##### 4.2 Mobile Discovery Interfaces

**Repository code links**

- Discover route: [mobile/app/(tabs)/discover.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/discover.tsx)
- Discover search bar: [mobile/components/discover/DiscoverSearchBar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/discover/DiscoverSearchBar.tsx)
- Discover filter modal: [mobile/components/discover/DiscoverFilterModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/discover/DiscoverFilterModal.tsx)
- Mentor card: [mobile/components/discover/MentorCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/discover/MentorCard.tsx)

**User experience contribution**

The mobile discovery flow improves compact filtering and touch interaction patterns, making it easier to search and compare mentors on smaller screens.

**Screenshot**

<img width="350" height="800" alt="mobile-discovery" src="https://github.com/user-attachments/assets/0a669a34-1e2f-409a-90f5-5a60e0b90681" />

---

#### 5. Notification Interfaces

Notification interfaces were introduced or significantly expanded in this milestone. They improve user awareness of relevant events such as messages, workshops, and mentorship-related changes without requiring users to revisit every feature area manually.

##### 5.1 Web Notification Interfaces

**Repository code links**

- Authorized header notification integration: [web/src/components/layout/AuthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/AuthorizedHeader.tsx)
- Notification item: [web/src/components/notifications/NotificationItem.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/notifications/NotificationItem.tsx)

**User experience contribution**

The web notification design improves awareness and responsiveness by surfacing unread status and contextual event summaries directly in the main authenticated interface.

**Screenshot**
<img alt="web-notification" src="https://github.com/user-attachments/assets/b6f52192-a040-41bb-904d-a00165ff533f" />


##### 5.2 Mobile Notification Interfaces

**Repository code links**

- Notifications route: [mobile/app/notifications.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/notifications.tsx)
- Notification bell: [mobile/components/notifications/NotificationBell.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/notifications/NotificationBell.tsx)
- Notification list item: [mobile/components/notifications/NotificationListItem.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/notifications/NotificationListItem.tsx)

**User experience contribution**

The mobile notification design creates a clearer event hub for users and shortens the path from awareness to action, especially for new messages and workshop-related updates.

**Screenshot**

<img width="350" height="800" alt="mobile-notif" src="https://github.com/user-attachments/assets/9d1050bd-4ea8-4e86-8c95-211f33bb650f" />

---

#### 6. Messaging Interfaces

Messaging interfaces should also be considered a significant part of this milestone. They support private communication between mentorship participants and were extended with richer interaction patterns such as conversation-focused layouts, reporting actions, and notification-aware message access.

##### 6.1 Web Messaging Interfaces

**Repository code links**

- Messages route: [web/src/routes/_authorized/messages.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/messages.tsx)
- Match conversation route: [web/src/routes/_authorized/connections.$matchId.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/connections.$matchId.tsx)
- Report message dialog: [web/src/components/ReportMessageDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportMessageDialog.tsx)
- Report user dialog: [web/src/components/ReportUserDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportUserDialog.tsx)
- Media attachment component: [web/src/components/MediaAttachment.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/MediaAttachment.tsx)

**User experience contribution**

These interfaces improve the usability of direct mentorship communication by keeping conversation access, attachment rendering, and moderation/reporting actions close to the message flow itself. This reduces friction for ordinary communication while also making safety-related actions more accessible.

**Screenshot**

<img alt="web-messaging" src="https://github.com/user-attachments/assets/5eab709a-4d80-4b60-9ee7-7a203e07fd29" />

##### 6.2 Mobile Messaging Interfaces

**Repository code links**

- Messages list route: [mobile/app/messages/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/messages/index.tsx)
- Conversation route: [mobile/app/messages/[conversation_id].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/messages/[conversation_id].tsx)
- Message card: [mobile/components/connections/MessageCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/connections/MessageCard.tsx)
- Report sheet: [mobile/components/report/ReportSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/report/ReportSheet.tsx)

**User experience contribution**

The mobile messaging flow improves message readability, conversation continuity, and moderation accessibility in a compact interface. This is especially important because private communication is one of the most frequently revisited actions in the platform.

**Screenshot**

<img width="350" height="800" alt="mobile-messaging" src="https://github.com/user-attachments/assets/bdf6b235-ae49-4d52-a393-c002a651ee7f" />

---

#### 7. Smaller but Significant User Interface Improvements

In addition to major page-level changes, several smaller interface designs in this milestone produced meaningful improvements in ease of use, task clarity, and perceived cohesion.

##### 7.1 Workshop Design Improvements

Workshop cards, workshop detail views, and workshop editing surfaces improved the visibility of time, capacity, participation status, and organizer information.

**Repository code links**

- Web workshop card: [web/src/components/community/WorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopCard.tsx)
- Web workshop detail modal: [web/src/components/community/WorkshopDetailModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopDetailModal.tsx)
- Mobile workshop detail page: [mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx)
- Mobile workshop card: [mobile/components/community/WorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/WorkshopCard.tsx)

##### 7.2 Post Composition and Post Presentation Improvements

Post creation and presentation designs improved content contribution workflows and helped user-generated content feel more native to the platform instead of secondary to mentorship matching.

**Repository code links**

- Mobile community post composer: [mobile/components/community/CommunityPostComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/CommunityPostComposer.tsx)
- Mobile profile post composer: [mobile/components/profile/ProfilePostComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfilePostComposer.tsx)
- Mobile profile post card: [mobile/components/profile/ProfilePostCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfilePostCard.tsx)
- Web profile posts section: [web/src/components/profile/ProfilePostsSection.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePostsSection.tsx)

##### 7.3 Rich Profile Media and External Identity Improvements

The addition of LinkedIn, audio, and video profile interactions improved profile expressiveness and helped users communicate trust, personality, and communication style more effectively.

**Repository code links**

- Web profile edit media fields: [web/src/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/EditProfileModal.tsx)
- Web profile display fields: [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- Mobile profile edit modal: [mobile/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/EditProfileModal.tsx)

##### 7.4 Review and Feedback Interaction Improvements

Review and feedback interfaces improved the visibility of reputation-related information and made post-session evaluation workflows more direct. These changes support better trust formation between users and make the feedback loop feel like a built-in part of the mentorship lifecycle rather than an afterthought.

**Repository code links**

- Web rating modal: [web/src/components/RatingModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/RatingModal.tsx)
- Web profile reviews presentation: [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- Mobile feedback bottom sheet: [mobile/components/connections/FeedbackBottomSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/connections/FeedbackBottomSheet.tsx)
- Mobile profile reviews: [mobile/components/profile/ProfileReviews.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileReviews.tsx)

##### 7.5 Reporting Modal and Safety Interaction Improvements

Reporting dialogs and sheets improved moderation accessibility by allowing users to take action directly from relevant interaction surfaces. This reduces friction when reporting problematic behavior or communication and improves the perceived safety of the platform.

**Repository code links**

- Web report message dialog: [web/src/components/ReportMessageDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportMessageDialog.tsx)
- Web report user dialog: [web/src/components/ReportUserDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportUserDialog.tsx)
- Mobile report sheet: [mobile/components/report/ReportSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/report/ReportSheet.tsx)

##### 7.6 Admin and Moderation Interface Improvements

Admin-facing interfaces are also part of the user interface scope of the system, since administrators are one of the defined user types in the SRS. The moderation interface improvements in this milestone make user-account management and report handling more structured, reducing the effort required to review platform health and take account-level moderation actions.

**Repository code links**

- Admin moderation route: [web/src/routes/_authorized/admin-moderation.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/admin-moderation.tsx)
- Admin queries: [web/src/lib/queries/AdminQueries.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/AdminQueries.ts)

##### 7.7 Guest-Facing About Page and User Agreement Improvements

Guest-facing informational interfaces also contribute to the overall user experience, especially for unauthenticated users evaluating the platform before registration. The about page and legal/user-agreement surfaces improve transparency, clarify platform expectations, and support guest-view usability by making important product and policy information accessible without requiring an account.

**Repository code links**

- About route: [web/src/routes/_unauthorized/about.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/about.tsx)
- Unauthorized route wrapper: [web/src/routes/_unauthorized/route.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/route.tsx)
- Legal modal: [web/src/components/common/LegalModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/common/LegalModal.tsx)
- Unauthorized header: [web/src/components/layout/UnauthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedHeader.tsx)
- Unauthorized footer: [web/src/components/layout/UnauthorizedFooter.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedFooter.tsx)


### 4.5 Utilized Standards

The final milestone release of the Neighborship project was evaluated against the team’s documented standards using the following two sources:

- The project wiki standards pages:
  - [Project Standards & Workflow](https://github.com/bounswe/bounswe2026group5/wiki/Project-Standards-&-Workflow)
  - [Use of Standards](https://github.com/bounswe/bounswe2026group5/wiki/Use-of-Standards)
- Repository evidence from the final codebase, configuration files, automated tests, and pull requests.

The document distinguishes between standards that were planned in the wiki and standards that are demonstrably implemented in the final release. This prevents overstating compliance.

#### 1. Summary

The following standards are implemented and evidenced in the final milestone release:

| Standard | Status in Final Release | Main Evidence |
| --- | --- | --- |
| HTML5 semantic structure | Implemented | semantic landmark usage in web routes and layouts |
| WAI-ARIA 1.2 | Implemented | `aria-label`, `aria-hidden`, `aria-modal`, `role="dialog"`, `role="status"` across web UI |
| WCAG 2.1 AA-oriented accessibility practices | Implemented | accessibility linting, runtime axe checks, Playwright + axe audit suite, generated HTML accessibility reports, contrast/accessibility PRs |
| OpenAPI 3.0-compatible API documentation | Implemented | `drf-spectacular`, `/api/schema/`, `/api/docs/`, wiki sync workflow |
| OAuth 2.0 and JWT-based authentication | Implemented | Google OAuth integration, JWT auth classes, token refresh/blacklist flow |
| ISO 8601 date-time exchange and timezone handling | Implemented | UTC-aware backend handling, localized serializers, `toISOString()` usage in clients |
| PEP 8 Python code style | Implemented | `flake8`, `black`, `isort`, backend editor/workflow configuration |
| ECMAScript/TypeScript linting conventions | Implemented | ESLint configuration, `jsx-a11y`, TypeScript-oriented frontend rules |
| SonarQube / SonarLint code-quality workflow | Used during development | SonarLint IDE recommendations and PRs explicitly resolving SonarQube findings |

The following standards appear in the wiki but are not listed as implemented in the final release because repository evidence is not sufficient:

- JSON-LD / Schema.org structured data
- Ruff as an actively configured backend linter

#### 2. Deep Dive: Web and W3C-Oriented Standards

##### 2.1 HTML5 Semantic Structure

**Standard followed:** HTML5 semantic structure and landmark-oriented page composition.

**Development artifacts:**

- [PR #198: Discover page with search, filters, and profile navigation](https://github.com/bounswe/bounswe2026group5/pull/198)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)
- [PR #572: workshop and group session support on web](https://github.com/bounswe/bounswe2026group5/pull/572)

**Code coverage:**

- [web/src/routes/_public/route.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/route.tsx)
- [web/src/routes/_authorized/route.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/route.tsx)
- [web/src/routes/_unauthorized/about.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/about.tsx)
- [web/src/components/layout/AuthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/AuthorizedHeader.tsx)
- [web/src/components/layout/UnauthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedHeader.tsx)
- [web/src/components/layout/UnauthorizedFooter.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedFooter.tsx)
- [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)

**Reasoning:**

The web frontend does not rely solely on generic `<div>` containers. Instead, it uses meaningful structural landmarks such as `<main>`, `<nav>`, and `<section>` in route shells, headers, footers, profile views, and public pages. This improves document structure for screen readers, browser accessibility tools, and automated auditing tools. The final implementation therefore aligns with the semantic HTML expectations described in the project wiki and in W3C-oriented frontend practice.

##### 2.2 WAI-ARIA 1.2

**Standard followed:** WAI-ARIA 1.2 for accessible rich interactive components in a single-page application.

**Development artifacts:**

- [PR #553: implement accessibility report generation](https://github.com/bounswe/bounswe2026group5/pull/553)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)

**Code coverage:**

- [web/src/routes/_public/communities.$communitySlug.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/communities.$communitySlug.tsx)
- [web/src/routes/_authorized/messages.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/messages.tsx)
- [web/src/routes/_authorized/connections.$matchId.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/connections.$matchId.tsx)
- [web/src/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/EditProfileModal.tsx)
- [web/src/components/profile/AvailabilityCalendar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/AvailabilityCalendar.tsx)
- [mobile/app/login.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/login.tsx)
- [mobile/components/ui/ToastProvider.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/ui/ToastProvider.tsx)
- [mobile/components/profile/RegistrationProfileSetupSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/RegistrationProfileSetupSheet.tsx)

**Reasoning:**

The project uses ARIA and native accessibility semantics in places where plain markup alone is not enough. On the web side, the codebase includes `aria-label`, `aria-hidden`, `aria-invalid`, `aria-expanded`, `aria-busy`, `aria-modal`, and labeled loading regions such as `role="status"`. Dialog-like interaction surfaces are exposed with explicit modal semantics and accessible close controls. On the mobile side, React Native components use `accessibilityRole`, `accessibilityLabel`, `accessibilityState`, and `accessibilityLiveRegion` to support VoiceOver and TalkBack. This is a clear application of the accessibility communication model expected by WAI-ARIA-style interfaces.

##### 2.3 WCAG 2.1 Level AA

**Standard followed:** WCAG 2.1 Level AA-oriented accessibility practices.

**Development artifacts:**

- [PR #553: implement accessibility report generation](https://github.com/bounswe/bounswe2026group5/pull/553)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)
- [PR #211: mobile login with WCAG AA-compliant contrast note](https://github.com/bounswe/bounswe2026group5/pull/211)

**Code coverage:**

- [web/.eslintrc.cjs](https://github.com/bounswe/bounswe2026group5/blob/main/web/.eslintrc.cjs)
- [web/package.json](https://github.com/bounswe/bounswe2026group5/blob/main/web/package.json)
- [web/e2e/accessibility.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/accessibility.spec.ts)
- [web/src/main.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/main.tsx)
- [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- [web/src/routes/_authorized/messages.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/messages.tsx)

**Reasoning:**

The project does not merely mention accessibility as a design goal; it includes dedicated enforcement and auditing mechanisms. The web frontend extends ESLint with `plugin:jsx-a11y/recommended`, includes `@axe-core/react` for development-time checks, and defines a Playwright accessibility suite that audits major routes with `@axe-core/playwright`. That suite also uses `axe-html-reporter` to generate per-route HTML accessibility reports under `web/accessibility-reports/html/`, which turns accessibility checks into reviewable artifacts rather than only console output. In addition, PR #567 documents explicit contrast and screen-reader improvements, including color contrast corrections, button labeling, icon hiding, and form feedback changes. This does not justify claiming formal external certification, but it is strong evidence that WCAG 2.1 AA requirements were actively implemented and verified in the final release.

**Audit findings and mitigation:**

Accessibility violations have been minimized as much as possible across the platform. While the automated suite is used for continuous verification, any minor violations identified in the final release candidate are a result of small feature additions and UI polish applied after the last comprehensive accessibility audit (which previously yielded zero issues). The team remains committed to resolving these minor regressions to maintain the high standard established during primary development.

**Full Accessibility Audit Artifacts:**

For a detailed review of the audit findings, the full report suite (including individual route evaluations) is available as a consolidated archive:

- **Download Full Accessibility Audit Reports (ZIP):** [accessibility_reports.zip](https://github.com/user-attachments/files/27818236/accesbility-reports.zip)

##### 2.4 OpenAPI 3.0-Compatible API Documentation

**Standard followed:** OpenAPI 3.0-compatible backend documentation.

**Development artifacts:**

- [PR #100: authentication API endpoints with `/api/docs`](https://github.com/bounswe/bounswe2026group5/pull/100)
- [PR #197: workflow generating API documentation](https://github.com/bounswe/bounswe2026group5/pull/197)
- [PR #392: auto generation of API documentation in wiki](https://github.com/bounswe/bounswe2026group5/pull/392)
- [PR #511: workshops API with OpenAPI validation notes](https://github.com/bounswe/bounswe2026group5/pull/511)

**Code coverage:**

- [backend/requirements.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements.txt)
- [backend/core/urls.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/urls.py)
- [backend/core/settings.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/settings.py)
- [backend/accounts/schema.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/schema.py)
- [.github/workflows/api-docs-wiki.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/api-docs-wiki.yml)

**Reasoning:**

The backend includes `drf-spectacular`, exposes `/api/schema/` and `/api/docs/`, and customizes schema generation through `SPECTACULAR_SETTINGS` and authentication schema extensions. The repository also contains an automated workflow that regenerates and synchronizes API documentation to the wiki. This directly satisfies the project requirement for OpenAPI-compatible documentation and demonstrates that API standardization was part of the implemented delivery, not just a written intention.

#### 3. Complementary Standards and Engineering Quality Controls

##### 3.1 OAuth 2.0 and JWT Authentication

**Standard followed:** OAuth 2.0 for third-party sign-in and JWT for stateless authenticated API access.

**Development artifacts:**

- [PR #100: JWT-based authentication endpoints](https://github.com/bounswe/bounswe2026group5/pull/100)
- [PR #461: full-stack Google OAuth integration](https://github.com/bounswe/bounswe2026group5/pull/461)

**Code coverage:**

- [backend/requirements.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements.txt)
- [backend/accounts/authentication.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/authentication.py)
- [backend/accounts/schema.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/accounts/schema.py)
- [backend/core/settings.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/settings.py)
- [web/src/routes/__root.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/__root.tsx)
- [web/src/hooks/useGoogleLoginSafe.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/hooks/useGoogleLoginSafe.ts)
- [mobile/app/login.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/login.tsx)

**Reasoning:**

Although OAuth 2.0 and JWT are not W3C standards, they are explicitly listed in the team standards and are clearly implemented in the final product. The backend uses `djangorestframework-simplejwt` for access and refresh tokens, rotation, and blacklisting. The web and mobile clients integrate Google login and exchange Google credentials for local JWTs through the backend. This combination provides a standards-based authentication architecture appropriate for a multi-client system.

##### 3.2 ISO 8601 Date-Time Exchange and Timezone Handling

**Standard followed:** ISO 8601 date-time exchange with explicit timezone handling.

**Development artifacts:**

- [PR #409: fixed timezone issues by adding middleware](https://github.com/bounswe/bounswe2026group5/pull/409)
- [PR #462: timeline events with ISO 8601 UTC timestamps](https://github.com/bounswe/bounswe2026group5/pull/462)
- [PR #283: dashboard and schedule API integration with timezone-safe handling](https://github.com/bounswe/bounswe2026group5/pull/283)

**Code coverage:**

- [backend/core/settings.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/settings.py)
- [backend/core/middleware.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/middleware.py)
- [backend/core/utils/timezone.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/utils/timezone.py)
- [backend/mentorship/views.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/mentorship/views.py)
- [web/src/components/community/CreateWorkshopDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/CreateWorkshopDialog.tsx)
- [mobile/components/community/WorkshopEditorSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/WorkshopEditorSheet.tsx)

**Reasoning:**

Mentorship scheduling, workshops, and timeline events are all time-sensitive workflows, so consistent temporal representation is critical. The backend is configured with `USE_TZ = True`, activates the configured timezone per request, and centralizes localization helpers. Multiple endpoints and timeline responses are explicitly documented in ISO 8601 UTC form. On the client side, timestamps are generated and transmitted via `toISOString()`. This is a direct and necessary use of ISO 8601 for interoperability and reliable scheduling behavior.

##### 3.3 PEP 8 Python Code Style

**Standard followed:** PEP 8 Python style guidance, enforced through linting and formatting tools.

**Development artifacts:**

- [PR #93: made Flake8 and Black consistent](https://github.com/bounswe/bounswe2026group5/pull/93)
- [PR #605: resolve remaining Pylance and SonarQube issues](https://github.com/bounswe/bounswe2026group5/pull/605)

**Code coverage:**

- [backend/.flake8](https://github.com/bounswe/bounswe2026group5/blob/main/backend/.flake8)
- [backend/pyproject.toml](https://github.com/bounswe/bounswe2026group5/blob/main/backend/pyproject.toml)
- [backend/requirements-dev.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements-dev.txt)
- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)

**Reasoning:**

The backend uses `flake8`, `black`, and `isort` as the concrete enforcement tools for Python coding standards. The project editor configuration points Flake8 to the backend config and Black to the agreed line length. PR #605 also explicitly notes PEP 8 compliance work in backend tests and refactors. The wiki mentions Ruff as part of the intended toolset, but the repository evidence for the final release shows Flake8, Black, and isort as the active implementation path. Therefore, the correct claim is PEP 8 compliance through these tools, not through Ruff specifically.

##### 3.4 ECMAScript / TypeScript Linting Conventions

**Standard followed:** ECMAScript and TypeScript frontend coding conventions with lint-based enforcement.

**Development artifacts:**

- [PR #394: increased branch coverage and resolved SonarQube/Pylance issues](https://github.com/bounswe/bounswe2026group5/pull/394)
- [PR #567: web UI enhancement and accessibility pass](https://github.com/bounswe/bounswe2026group5/pull/567)

**Code coverage:**

- [web/.eslintrc.cjs](https://github.com/bounswe/bounswe2026group5/blob/main/web/.eslintrc.cjs)
- [mobile/eslint.config.js](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/eslint.config.js)
- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)

**Reasoning:**

The web frontend extends recommended ESLint rules for TypeScript, React hooks, and JSX accessibility, while the mobile project uses Expo's ESLint configuration. Editor settings also enable automated ESLint fixes and import organization. This shows that JavaScript/TypeScript style and consistency were operationalized through tooling rather than left informal. Even though ECMAScript is not a W3C standard, it is part of the project's declared engineering standard set and is visibly applied in the repository.

##### 3.5 SonarQube / SonarLint Code Quality Standards

**Standard followed:** SonarQube-informed static analysis and SonarLint-assisted local code review.

**Development artifacts:**

- [PR #394: resolved SonarQube and Pylance issues](https://github.com/bounswe/bounswe2026group5/pull/394)
- [PR #403: serializer refactors resolving SonarQube issues](https://github.com/bounswe/bounswe2026group5/pull/403)
- [PR #605: resolve remaining Pylance and SonarQube issues](https://github.com/bounswe/bounswe2026group5/pull/605)

**Code coverage:**

- [.vscode/extensions.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/extensions.json)
- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)
- [.github/copilot-instructions.md](https://github.com/bounswe/bounswe2026group5/blob/main/.github/copilot-instructions.md)

**Reasoning:**

The repository does not contain a dedicated committed Sonar scanner configuration such as `sonar-project.properties`, so no repository-level SonarQube CI pipeline is claimed here. However, the development workflow clearly used SonarQube/SonarLint as a code-quality reference. The recommended VS Code extensions include SonarLint, the workspace settings define SonarLint behavior for test files, and multiple PRs explicitly state that SonarQube findings were addressed. SonarQube is therefore represented as an actively used quality-control standard during development, but not as a standalone committed CI standard.

#### 4. Standards Mentioned in the Wiki but Not Claimed as Implemented

##### 4.1 JSON-LD / Schema.org Structured Data

The wiki's “Use of Standards” page includes JSON-LD and Schema.org as a planned SEO-oriented standard. However, no repository evidence was found in the final release for injected `<script type="application/ld+json">` blocks, structured data generation, or page-head management for public semantic markup. For that reason, JSON-LD is intentionally excluded from the implemented standards summary.

##### 4.2 Ruff as an Active Backend Linter

The wiki's “Project Standards & Workflow” page mentions Ruff in the backend linting/tooling discussion. In the final repository, the active backend linting and formatting configuration is expressed through Flake8, Black, and isort instead. No committed Ruff configuration or workflow evidence was found, so Ruff is not listed as an implemented standard in this report.

#### 5. Commands and Pipelines Supporting Standards Compliance

The repository includes both direct standards-verification mechanisms and broader automation that supports standards-sensitive functionality through regression protection.

### 5.1 Accessibility Commands and Pipeline

**Available command:**

- `cd web && npm run test:access`

**Repository evidence:**

- [web/package.json](https://github.com/bounswe/bounswe2026group5/blob/main/web/package.json)
- [web/e2e/accessibility.spec.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/e2e/accessibility.spec.ts)
- [web/playwright.config.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/playwright.config.ts)

**What it does:**

This command runs the dedicated Playwright accessibility project, scans major routes with axe, and writes HTML reports through `axe-html-reporter`. It is the clearest direct standards-verification command in the repository because it directly produces reviewable accessibility artifacts.

##### 5.2 API Documentation Generation Pipeline

**Available pipeline:**

- GitHub Actions workflow: `api-docs-wiki.yml`

**Repository evidence:**

- [.github/workflows/api-docs-wiki.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/api-docs-wiki.yml)
- [backend/core/urls.py](https://github.com/bounswe/bounswe2026group5/blob/main/backend/core/urls.py)

**What it does:**

This workflow regenerates OpenAPI-based backend documentation when API view or URL files change, then syncs the generated output into the project wiki. It is a direct automation layer for the OpenAPI documentation standard.

##### 5.3 Frontend and Mobile Test Pipelines Supporting Quality and Accessibility

**Available pipelines:**

- GitHub Actions workflow: `frontend-tests.yml`
- GitHub Actions workflow: `mobile-tests.yml`
- GitHub Actions workflow: `playwright.yml`

**Repository evidence:**

- [.github/workflows/frontend-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/frontend-tests.yml)
- [.github/workflows/mobile-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/mobile-tests.yml)
- [.github/workflows/playwright.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/playwright.yml)

**What they do:**

These workflows are not standards-specific by themselves. They are included because they provide automated regression protection for frontend and mobile implementations where accessibility semantics, form behavior, and other standards-sensitive UI interactions are implemented. In addition to functional testing, both the frontend and mobile pipelines are configured to report statement and branch coverage directly within the GitHub Actions job summary, providing immediate visibility into test depth during the integration process.

##### 5.4 Backend Quality and Coverage Pipeline

**Available pipeline:**

- GitHub Actions workflow: `backend-tests.yml`

**Repository evidence:**

- [.github/workflows/backend-tests.yml](https://github.com/bounswe/bounswe2026group5/blob/main/.github/workflows/backend-tests.yml)
- [backend/requirements-dev.txt](https://github.com/bounswe/bounswe2026group5/blob/main/backend/requirements-dev.txt)

**What it does:**

This workflow runs backend tests with coverage in CI and reports the results (including percentage-based statement coverage) in the GitHub Actions job summary. It supports quality assurance for standards-sensitive backend concerns such as authorization, API behavior, time handling, and data integrity. However, it is not a direct standards-enforcement pipeline in the same sense as the accessibility command or API documentation workflow.

##### 5.5 Local IDE Enforcement for Formatting and Static Analysis

**Available local tooling:**

- VS Code auto-format and code actions on save
- Flake8 configuration in workspace settings
- SonarLint extension recommendation

**Repository evidence:**

- [.vscode/settings.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/settings.json)
- [.vscode/extensions.json](https://github.com/bounswe/bounswe2026group5/blob/main/.vscode/extensions.json)

**What it does:**

The repository includes editor-level automation for formatting, ESLint fixes, import organization, Python formatting, Flake8 configuration, and SonarLint recommendation. This is meaningful evidence that standards were supported continuously during development, even where a dedicated CI lint workflow is not committed in the repository.

##### 5.6 Scope of Automation in the Final Release

The final release includes direct automation for two standards-heavy areas: accessibility verification and API documentation generation. Accessibility verification is supported by a dedicated command and HTML report generation flow, while API documentation is supported by a GitHub Actions workflow that regenerates and synchronizes OpenAPI-based documentation.

In addition, the repository includes broader quality-assurance automation through frontend, mobile, backend, and Playwright-based test workflows. These workflows primarily serve regression protection, but they also support standards compliance by continuously exercising interfaces and backend behaviors where accessibility, API consistency, time handling, and authorization rules are implemented.

Formatting, linting, and static-analysis support are also present at the editor level through committed workspace settings and extension recommendations. This includes automated formatting, ESLint-assisted fixes, Flake8 configuration, and SonarLint guidance during development.

In the final release, Flake8 and SonarLint support are visible primarily through committed development tooling and repository configuration, while JSON-LD does not appear as an implemented automation or content-generation layer in the delivered codebase.

#### 6. Conclusion

The strongest W3C-oriented standards implemented in the final release are semantic HTML structure, WAI-ARIA usage, and WCAG 2.1 AA-oriented accessibility practices, all of which are supported by concrete code and PR evidence. In addition, the project applies complementary engineering standards that materially affect interoperability and maintainability, especially OpenAPI 3.0, OAuth 2.0, JWT, ISO 8601, PEP 8, ESLint-based frontend linting, and SonarQube/SonarLint-guided quality cleanup.

Overall, the final release demonstrates a standards-aware implementation strategy grounded in repository evidence. Implemented standards are supported with concrete code, configuration, tests, and pull requests, while planned but unimplemented standards are intentionally excluded from the implementation claims.


### 4.6 Testing & Quality Assurance

This section reports on the validation of the final release, focusing on the verification of new milestone features including Workshops, Community Tags, and the Mentorship Journey.

#### 1. Test Execution Summary (Verbose Reports)

The following reports provide a detailed, line-by-line summary of the test execution across all three layers of the software. These reports demonstrate that all features, including regressions from previous milestones, are passing in the final release candidate.

*   **Backend API**: [backend_report.html](https://github.com/user-attachments/files/27809123/backend_report.html) | [backend_report.xml](https://github.com/user-attachments/files/27809125/backend_report.xml)
*   **Web Application**: [web_report.zip](https://github.com/user-attachments/files/27809240/web_report.zip) | [web_report.xml](https://github.com/user-attachments/files/27809257/web_report.xml)
*   **Mobile Application**: [mobile_report.html](https://github.com/user-attachments/files/27809146/test-report.html) | [mobile_report.xml](https://github.com/user-attachments/files/27809151/junit.xml)
*   **End-to-end Tests**: [e2e-report.html](https://github.com/user-attachments/files/27809262/index.html)

#### 2. New Test Evidence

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

#### 3. Impact Analysis

##### 3.1 Coverage Breakdown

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

##### 3.2 Bug Detection and Quality Control

The rigorous testing suite identified and resolved several critical issues before the final release:

1.  **Workshop Capacity Overrun**: Catching race conditions in concurrent workshop joins by verifying database-level constraints and atomic operations.
2.  **Tag Search Logic**: Resolving `FieldError` issues in complex many-to-many queries for mentor filtering.
3.  **Real-time Notification Payload**: Identifying missing `actor` data in participants' notifications, ensuring the UI correctly displays participant names.
4.  **Timezone Consistency**: Automated tests flagged discrepancies in event rendering for users in different timezones, leading to a centralized ISO 8601 handling strategy.

##### 3.3 Release Readiness

The passing test suite confirms that the Neighborship platform is stable for an **Official Release**:

*   **Platform Parity**: Identical business logic (mentorship flows, messaging, notifications) has been verified across both Web and Mobile platforms with consistent results.
*   **Regression Protection**: Features from Milestones 1 and 2 remain fully functional, with no regressions detected during the integration of new Workshop and Community features.
*   **Scale and Concurrency**: Integration tests demonstrate that the backend handles concurrent requests and real-time Firebase syncing without data loss or state corruption.
*   **Production Reliability**: By testing against containerized environments mirroring production (Google Cloud storage, Google OAuth), we have verified that the system is ready for live traffic.

---

## Appendix: Viewing Web & Coverage Reports

#### 1. Interactive Viewing with `npx serve`
If you have the report files locally (unzipped), run the following command to start a local server:

```bash
# To view Web Test Results
npx serve path/to/web_report_folder

# To view Coverage Reports
npx serve path/to/coverage_folder
```

##### 2. Browser Security Limitations
> [!CAUTION]
> **Do not open `index.html` files directly from the filesystem.**
> Opening these files directly (via `file://` protocol) will likely result in a **white screen** or **unloaded styles**. This is due to modern browser security policies (CORS) that prevent unserved HTML files from loading local JavaScript and CSS assets. Always use a local server like `npx serve` or the Live Server extension in VS Code.

##### 3. Compressed Reports
For portability, all interactive reports have been provided as ZIP files in the links above. To view these:
1. Download and extract the `.zip` file.
2. Use the `npx serve` method described above on the extracted folder.
3. Alternatively, you can open the `index.html` file directly in a browser, though some interactive sorting or filtering features may be limited by browser security policies.


### 4.7 Demo Reflections & Notes
#### Notes Taken During the Demo
[Link to wiki page containing notes]
#### Reflections
[Project Review - Demo Reflections](https://github.com/bounswe/bounswe2026group5/wiki/Project-Review)

## 5. Individual Contributions
[Paste when everyone has written them]

## 6. Final Software Release & Setup
- Release Tag: `final-milestone`
- Live Deployment: [neighborship.app](https://neighborship.app)
- README Instructions: [README.md](https://github.com/bounswe/bounswe2026group5/blob/main/README.md)
- Docker Setup: [docker-compose.yml](https://github.com/bounswe/bounswe2026group5/blob/main/docker-compose.yml)
- Mobile APK: [Neighborship.apk](https://github.com/bounswe/bounswe2026group5/releases/download/final-milestone/Neighborship.apk)