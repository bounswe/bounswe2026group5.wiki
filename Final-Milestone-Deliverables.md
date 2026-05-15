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

### 3.1. Project Status Summary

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

### 3.2. Deliverable Status
   | Deliverable | Status |
   | --- | --- |
   | Meeting Notes | |
| Finalized Project Documentation: Final SRS  | |
| Finalized Project Documentation: Final Design | |
| Project Review | |
| Progress Based On Teamwork | |
| Individual Contributions | |
| Final Release | |

### 3.3. Final Release Notes.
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

### 3.4. Process Improvements
   | Improvement Area | MVP / early pain point | Change made in Milestone 2 + Final Milestone | Impact |
   | --- | --- | --- | --- |
   | Architecture boundaries | Cross-module coupling and evolving contracts slowed integration | Full-stack domain architecture refactor and clearer module boundaries | Reduced long-term maintenance friction and improved feature delivery consistency |
   | CI coverage parity | Earlier focus was backend/web pipelines; mobile parity was weaker | Mobile tests integrated into GitHub Actions with cross-codebase CI gates | Higher merge confidence and fewer regression risks across all clients |
   | Testing depth | MVP noted frontend/mobile coverage gaps and stabilization needs | Significant expansion of unit/integration/E2E coverage and acceptance test set | Better release readiness and stronger verification of complex user journeys |
   | API-contract iteration overhead | Frequent backend payload revisions triggered downstream rework | More coordinated backend-frontend collaboration and iterative contract hardening | Fewer blocking mismatches in later stages, faster integration cycles |
   | Quality controls | Static-analysis and lint debt accumulated during rapid iteration | Final-phase cleanup of SonarQube and Pylance issues, plus bug-fix sweeps | Improved code quality baseline and release stability |
   | Documentation continuity | Needed ongoing synchronization under fast delivery pressure | Continued wiki-centric documentation and final deliverables consolidation | Better traceability, handover quality, and milestone auditability |

### 3.5. Final Milestone Demo Reflections

| Reflection Topic            | Observation                                                                                                   | Lesson learned                                                                                                 |
| --------------------------- | ------------ | ----------------------- |
| Feature showcase| Mentorship tracking through journey/timeline posts was not showcased clearly. | The demo should have had a portion dedicated to showcasing how a mentor can track their mentee's progress with other mentors by checking posts showcased on their profile.|
|TODO |TODO  | TODO|

### 3.6. What Could Have Been Done Differently
   | What could have been done earlier | Why it matters |
   | --- | --- |
   | Freeze core API and database contracts earlier (with versioned payload specs) | Would have reduced repeated frontend/backend rework caused by evolving response shapes and missing fields |
   | Validate account-role model (single dual-role vs alternative) through an early architecture spike | Would have avoided late-stage complexity from dual-role behavior propagating into API/UI logic |
   | Define PR review service-level targets from day one | Would have minimized 2-3 day review bottlenecks that blocked dependent work |
   | Start mobile CI parity and acceptance-test expansion in the first half of the timeline | Would have surfaced cross-platform regressions earlier and reduced end-loaded stabilization pressure |
   | Introduce stricter integration checkpoints (weekly contract demos across backend/web/mobile) | Would have shortened feedback loops and prevented some late feature-alignment corrections |
   | Reserve explicit contingency windows for academic calendar disruptions | Would have improved predictability during periods of reduced availability |

Overall, the project still converged successfully, but earlier contract discipline, review throughput governance, and integration/testing parity would likely have lowered rework and further improved delivery efficiency.
