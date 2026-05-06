# 📝 Meeting Notes
## 📗 General
| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| May 6 2025 | Online (Google Meet) | 19.00 - 19.30 | Enes Öztürk |
---
## 👥 Participants
| Name                     | Status |
|--------------------------|:------:|
| Barkın Akkol             | ✅     |
| Mehmet Emin Algül        | ✅     |
| Göksel Deniz Çelik       | ✅     |
| Ebubekir Sıddık Erden    | ✅     |
| Turgut Gürel             | ✅     |
| İnan Kazancı             | ✅     |
| Mehmet Ali Özdemir       | ✅     |
| Enes Öztürk              | ✅     |
---
## 📋 Agenda
1. Product scope decisions (mentor/mentee rating, markdown support)
2. Notification system & real-time infrastructure updates
3. Messaging / chat side & remaining UI issues
4. Testing, reporting & documentation plan
5. Timeline and closing work items
---
## 💬 Discussion Summary
 
### Mentor / Mentee Rating & Voting
- Key points discussed:
  - Whether mentees rating mentors adds meaningful value to the app was revisited.
  - General consensus was that rating would not be the primary decision signal for users — they would rely on other indicators.
- Decisions made:
  - The mentee rating/voting feature is **deferred or out of scope** for the current cycle.
### Messaging Features (Markdown Support)
- Key points discussed:
  - Basic markdown support (bold, italic) for the messaging screen was considered.
  - Everyone agreed it is not critical and can be skipped for now.
- Decisions made:
  - Markdown support is **optional and non-blocking** — not prioritized in the current sprint.
### UI / Navigation Tasks
- Key points discussed:
  - Some elements on the pre-login screen need adjustment (icon/name area, visibility, discoverability).
  - Navigation to the **Discovery page** is a small but necessary task.
  - Media/video/audio upload is planned but deferred to a later phase.
  - Mentor self-introduction, link embedding, and monthly payment text are low priority — moved to the end of the backlog.
### Notification System & Real-Time Infrastructure
- Key points discussed:
  - Mehmet has implemented a **notification system** using a server + worker architecture.
  - In-app and out-of-app real-time notifications are now functional; the page auto-refreshes on changes.
  - Mobile-specific behaviors were addressed:
    - Banner notifications when the app is open in a background tab.
    - Collapsing consecutive messages into a single notification.
    - Preventing notification pile-up.
  - Mehmet ran multiple iterations and reached a cleaner flow; asked the team to test it.
- Risks / blockers:
  - None currently — system is working; awaiting team-wide testing confirmation.
### Messaging / Chat
- Key points discussed:
  - A separate service is required for messaging, but it is considered less complex than the notification system.
  - Mehmet plans to use a Firebase-like ready-made solution for the messaging layer.
  - Messaging will be addressed today if time permits, otherwise within the next few days.
  - Visual issues noted: **borders not prominent enough**, making it hard to distinguish areas (accessibility/visual separation concern).
- Risks / blockers:
  - Visual accessibility issues in the messaging UI need to be resolved.
### Tests & Quality
- Key points discussed:
  - 3 previously open tests remain incomplete.
  - New tests are needed for the **community** and **journey** modules.
  - General system-level tests, reporting, and documentation are planned for a later stage.
- Decisions made:
  - Tests are **not urgent** — target completion within 2–3 days.
### Issue Cleanup & Ownership
- Key points discussed:
  - Several tasks are ready to be **closed or reassigned**.
  - Some items assigned to Ebubekir will be closed.
  - Göksel's open questions regarding **group selection and workshop** were confirmed as still necessary and in scope.
  - Some older issues need to be closed, merged, or updated to reflect current state.
---
## ✅ Action Items
| Task | Responsible | Due Date | Status |
|------|-------------|:----------:|:--------:|
| Test the notification system across devices | All team members | In 2–3 days | Pending |
| Implement messaging service | Mehmet | In 2–3 days | In Progress |
| Fix messaging UI border/visibility issues | Mehmet | In 2–3 days | Pending |
| Write tests for community & journey modules | TBD | In 2–3 days | Pending |
| Fix pre-login screen elements (icon, visibility) | TBD | By May 9 | Pending |
| Add navigation link to Discovery page | TBD | By May 9 | Pending |
| Close/reassign tasks previously assigned to Ebubekir | Team | By May 9 | Pending |
| Update or close outdated issues | Team | By May 9 | Pending |
| Open and save specific page (Enes's task) | Enes | By May 9 | Pending |
| Timeline/portal layout & brand assets cleanup | İnan | By Friday morning | In Progress |
| System-level tests, reporting & documentation | All | By May 12 | Pending |
 
---
## 🧠 Decisions Made
- Mentee rating/voting feature is **deferred or removed from scope**.
- Basic markdown support in messaging is **non-critical and not prioritized**.
- Media upload, mentor self-introduction, link embedding, and payment text are **deferred to later phases**.
- Tests for community and journey modules to be completed within **2–3 days**.
- Target: all remaining small tasks closed by **May 9**; full wrap-up by **May 12**.
---
## 🔜 Next Meeting
- TBA
## 📎 Additional Notes
- The team aims to close most remaining tasks by **May 9**, leaving system tests and documentation for the **May 9–12** window.

