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
- [Final Design](https://github.com/bounswe/bounswe2026group5/wiki/Class-Diagram)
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
   | --- | --- |
   | Meeting Notes | |
| Finalized Project Documentation: Final SRS  | |
| Finalized Project Documentation: Final Design | |
| Project Review | |
| Progress Based On Teamwork | |
| Individual Contributions | |
| Final Release | |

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

| Reflection Topic            | Observation                                                                                                   | Lesson learned                                                                                                 |
| --------------------------- | ------------ | ----------------------- |
| Feature showcase| Mentorship tracking through journey/timeline posts was not showcased clearly. | The demo should have had a portion dedicated to showcasing how a mentor can track their mentee's progress with other mentors by checking posts showcased on their profile.|
|TODO |TODO  | TODO|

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


### 4.3 API Endpoints