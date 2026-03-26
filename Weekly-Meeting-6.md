# 📝 Meeting Notes

## 📗 General

|    📆 Date     | 📍 Location |    ⏰ Time    |   📝 Note Taker    |
| :------------: | :---------: | :-----------: | :----------------: |
| March 25, 2026 | Google Meet | 19.00 – 19.45 | Mehmet Ali Özdemir |

---

## 👥 Participants

| Name                  | Status |
| --------------------- | :----: |
| Barkın Akkol          |   ✅   |
| Mehmet Emin Algül     |   ✅   |
| Göksel Deniz Çelik    |   ✅   |
| Ebubekir Sıddık Erden |   ✅   |
| Turgut Gürel          |   ✅   |
| İnan Kazancı          |   ✅   |
| Mehmet Ali Özdemir    |   ✅   |
| Enes Öztürk           |   ✅   |

---

## 📋 Agenda

1. **Frontend:** Discuss the distinctions where register form for mentee and mentor
2. **Planning:** Sprint issue assignment, due dates, and project board hygiene
3. **Milestones:** MVP timeline update

---

## 💬 Discussion Summary

### Frontend onboarding and role flow

- Key points discussed:
  - Team discussed how to handle mentee/mentor distinction with a single account model.
  - Consensus was to show an onboarding/first-time setup page right after registration/login.
  - The onboarding step should collect role intent and profile-related details (skills, usage intent).
  - Users should still be able to switch/access mentor and mentee functionality later from within the app.
- Decisions made:
  - Keep a unified account (same user can be both mentor and mentee).
  - Keep email-based authentication; role/identity details are completed after first login.
  - Build a post-login onboarding/profile completion step for all users.

### Task planning, milestones, and process reminders

- Key points discussed:
  - Team reviewed open issues, current ownership, and estimated completion dates.
  - Mobile implementation was emphasized due to milestone expectations of a working synchronized mobile flow.
  - PR naming and issue metadata quality were discussed for grading visibility.
  - MVP schedule update was noted: date moved to **April 6**.

---

## ✅ Action Items

| Task                                                                         | Responsible           |        Due Date        | Status  |
| ---------------------------------------------------------------------------- | --------------------- | :--------------------: | :-----: |
| Finish profile page implementation and open PR                               | Mehmet Emin Algül     | March 25, 2026 (night) | Pending |
| Implement post-login onboarding/second-step flow                             | İnan Kazancı          |   March 25-26, 2026    | Pending |
| Complete remaining register flow updates and integration                     | Enes Öztürk           |     March 27, 2026     | Pending |
| Continue and finalize mobile dashboard progress                              | Ebubekir Sıddık Erden |     March 26, 2026     | Pending |
| Start assigned frontend tasks and target completion                          | Turgut Gürel          |     March 27, 2026     | Pending |
| Implement API endpoints for user profiles and add username to database table | Mehmet Ali Özdemir    |     March 26, 2026     | Pending |
| Implement Mentorship Request & Match Workflow API endpoints                  | Göksel Deniz Çelik    |     March 26, 2026     | Pending |

---

## 🧠 Decisions Made

- Role/profile details will be collected in an onboarding step after login.
- Email remains the primary authentication identifier.
- Mobile progress is prioritized to satisfy milestone expectations.
- PR titles/issue fields should be descriptive and kept up to date for evaluation.
- MVP target date update acknowledged as April 6, 2026.

---

## 🔜 Next Meeting

- TBD (next weekly sync, to be confirmed in group channel)

## 📎 Additional Notes

- Team was reminded that issue ownership, issue quality, and regular updates affect individual evaluation.
- For milestone demo/presentation, a scenario-based walkthrough (short role-play format) is planned.
- Rehearsal before presentation day is recommended to avoid technical/demo issues.

## 🔗 Links, Documents, References
