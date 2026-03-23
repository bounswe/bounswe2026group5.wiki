# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| March 19, 2026 | Google Meet | 20.30 - 21.00 | Mehmet Emin Algül |

---

## 👥 Participants
| Name                     | Status |
|--------------------------|:------:|
| Barkın Akkol             | ✅     |
| Mehmet Emin Algül        | ️✅     |
| Göksel Deniz Çelik       | ❌     |
| Ebubekir Sıddık Erden    | ️✅     |
| Turgut Gürel             | ️✅     |
| İnan Kazancı             | ️❌     |
| Mehmet Ali Özdemir       | ✅     |
| Enes Öztürk              | ️✅     |

---

## 📋 Agenda

1. Decide on note taker
2. Discussion on MVP Milestone & Roadmap
3. New Issue Assignments (Frontend, Backend, DevOps)
4. Dockerization of the current system

---

## 💬 Discussion Summary

### MVP Milestone & Roadmap
- Key points discussed:
  - Defined the general roadmap and estimated deadlines for the MVP.
  - Evaluation of the "Ready" column in the Issues page.
- Decisions made:
  - Urgent tasks are moved to "In Progress," while non-urgent tasks are shifted to the Backlog.

### DevOps & Infrastructure
- Key points discussed:
  - Currently, only the database runs on Docker; Frontend and Backend are executed manually.
- Decisions made:
  - Containerization: The entire system (Frontend & Backend) will be containerized using Docker and managed via Docker Compose.

### Backend Updates
- Key points discussed:
  - API endpoints for Login, Register, and Logout are completed but pending review.
  - Discussion on Role-Based Access Control and database schema.
- Decisions made:
  - Implementation of Role-Based Access Control and user profile models assigned to the backend team.

### Frontend Task Division
- Key points discussed:
  - Core UI flows: Login page, Register flow, Profile page, and Dashboard.
- Decisions made:
  - Tasks distributed among frontend members to start implementation immediately.

---

## ✅ Action Items

| Task | Responsible | Due Date | Status |
|------|-------------|:----------:|:--------:|
| Setup Docker Compose and Dockerfiles for Containerized Build | Turgut Gürel | ASAP | Done |
| Implement Register Flow | Enes Öztürk | ASAP | In progress |
| Implement Login Page for the App | İnan Kazancı | ASAP | In progress |
| Implement Dashboard Page | Ebubekir Erden | ASAP | In progress |
| Implement Profile Page | Mehmet Emin Algül | ASAP | In progress |
| Implement Role-Based Access Control | Barkın Akkol | ASAP | In progress |
| Implement Database Schema and Models for User Profile | Mehmet Ali Özdemir | ASAP | In progress |

---

## 🧠 Decisions Made

- Non-urgent tasks will be kept in the Backlog to maintain focus on the MVP.
- All new features must go through a peer review process on GitHub.

---

## 🔜 Next Meeting
March 25, 2026
