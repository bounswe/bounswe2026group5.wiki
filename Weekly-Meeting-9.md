# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| April 15, 2026 | CMPE Lounge | 19.00-19.30 | Enes Öztürk |

---

## 👥 Participants
| Name                     | Status |
|--------------------------|:------:|
| Barkın Akkol             | ✅      |
| Mehmet Emin Algül        | ️❌      |
| Göksel Deniz Çelik       | ❌      |
| Ebubekir Sıddık Erden    | ️✅      |
| Turgut Gürel             | ️❌      |
| İnan Kazancı             | ️✅      |
| Mehmet Ali Özdemir       |  ✅ |
| Enes Öztürk              | ️✅      |

---

## 📋 Agenda

1. Customer Meeting Decisions  

---

## 💬 Discussion Summary

### Core Functionality and User Experience
* **Platform Feedback**: The team identified a lack of success and failure messages for user actions, such as sending requests or form submissions. It was decided that clear feedback is essential for a smooth user journey.
* **Privacy and Profiles**: The discussion touched upon username management. Currently, profiles use email-derived strings in the URL; the team decided to allow manual username changes during the onboarding process to enhance privacy.
* **Technical Security**: A review of security measures confirmed that Django handles SQL injection natively, allowing the team to focus on feature development rather than extra security layers for those specific risks.

### Community and Mentorship Logic
* **Role Management**: After discussing the complexity of a dual-role system (one account being both mentor and mentee), the team decided to keep roles separate for the MVP to ensure backend stability and a cleaner UI.
* **Community Model**: The platform will prioritize an open community structure with location-based filtering (approx. 15km) to foster real-world interactions and shared events within campuses or neighborhoods.
* **Interaction Tracking**: The "Time Tunnel" feature was discussed as a chronological log to track both achievements and the "human" aspect of mentorship, such as informal social meetups.

---

## ✅ Action Items

| Task | Responsible | Due Date | Status |
|------|-------------|:----------:|:--------:|
| Implement UI notifications for success and failure states | Frontend Team | TBA | Pending |
| Develop the manual username update feature | Backend Team | TBA | Pending |
| Refine the "Time Tunnel" UI for tracking progress and events | UI/UX Team | TBA | Pending |
| Finalize the manual search and skill-based filter system | Backend Team | TBA | Pending |

---

## 🧠 Decisions Made

* **Role Separation**: A single account will support one primary role (Mentor or Mentee) to reduce architectural complexity; dual roles will require separate registrations for now.
* **Discovery Strategy**: Manual search and robust filtering based on skills and proximity will be the primary discovery methods, as automated recommendations are not a strict requirement for the current phase.
* **MVP Scope**: Low-priority features like automated password resets and email confirmations are deferred to prioritize core mentorship workflows.
* **Capacity Control**: Instead of hard system limits on the number of mentees, the platform will rely on feedback and rating systems to maintain quality and prevent mentor overload.

---

## 📎 Additional Notes

* The "Time Tunnel" should aim to visualize the mentorship as a "life journey," recording both technical milestones and social connections.
* Ensuring accountability for session cancellations will be managed via the planned point and rating system.

## 🔗 Links, Documents, References

* [Customer Meeting 2](https://github.com/bounswe/bounswe2026group5/wiki/Customer-Meeting-2)