# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| April 22, 2026 | Google Meet | 19.00 - 19.35 | Mehmet Ali Özdemir |

---

## 👥 Participants
| Name                     | Status |
|--------------------------|:------:|
| Barkın Akkol             | ❌     |
| Mehmet Emin Algül        | ️❌     |
| Göksel Deniz Çelik       | ❌     |
| Ebubekir Sıddık Erden    | ️❌     |
| Turgut Gürel             | ️✅     |
| İnan Kazancı             | ️✅     |
| Mehmet Ali Özdemir       | ✅     |
| Enes Öztürk              | ️✅     |

---

## 📋 Agenda

1. Finalize Milestone 2 and review open issues.
2. Discuss Stakeholder Meeting 2 notes and feature feasibility.
3. API structure, backend integrations, and session tracking.
4. Planning for the final milestone.

---

## 💬 Discussion Summary

### Milestone 2 Review & CI/CD
- Key points discussed:
  - Reviewed pending tasks for Milestone 2 closure; aiming to close all open issues by tonight.
  - CI/CD pipeline issue: APK and Backend tests are triggering on the dev branch instead of just main.

- Decisions made:
  - Will investigate the pipeline triggers later, but failing tests on dev won't block current progress since no major changes were made to those areas.

### Stakeholder Requirements & Feature Feasibility
- Key points discussed:
  - Stakeholders requested heavy AI integration and personality inventories for users.
  - Adding a KVKK (data protection) consent form is required but should be a quick implementation.

- Risks / blockers:
  - Strict 3-week deadline limits the ability to implement complex features.

- Decisions made:
  - Rejected: AI integration and personality inventories will be skipped due to lack of time and resources.
  - Prioritized: Core mechanics like the Google Login integration, Forum, and Tracking will take precedence.

### API & Frontend Integration (Session Tracking & Ratings)

- Key points discussed:
  - İnan raised questions about routing the Rating API and how to navigate from a session to a match_id to submit feedback.
- Discussed the /api/mentorship/matches/{match_id}/feedback/ endpoint structure.
- The backend's ability to automatically mark past sessions as completed is currently unreliable.

- Decisions made:
  - Instead of relying on backend status flags for past sessions, the frontend (İnan) will manually filter past sessions by comparing the current date/time with the scheduled time.

---

## ✅ Action Items


| Task | Responsible | Due Date | Status |
| -- | -- | -- | -- |
| Close all remaining open issues for Milestone 2 | Entire Team | April 22, 2026 | Pending |
| Investigate CI/CD triggering on the dev branch | Turgut / Mehmet Ali | ASAP | Pending |
| Implement date-based manual filtering for past sessions on frontend | İnan | Next Sprint | Pending |

---

## 🧠 Decisions Made

- Exclude AI integration and personality inventory features to focus on MVP stability within the remaining 3 weeks.
- Temporarily bypass backend status bugs for completed sessions by implementing a simple date comparison filter on the frontend.

---

## 🔜 Next Meeting

April 29, 2026

## 📎 Additional Notes

- < Any extra comments >

## 🔗 Links, Documents, References

- <Links, documents, references>