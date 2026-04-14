# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| 18.02.2026 | Meet | 19.00-19.30 | Enes Öztürk |

---

## 👥 Participants

| Name                     | Status |
|--------------------------|:--------:|
| Barkın Akkol             | ✅     |
| Ebubekir Sıddık Erden    | ✅     |
| Turgut Gürel             | ✅     |
| Enes Öztürk              | ✅     |
| Göksel Deniz Çelik       | ✅     |
| İnan Kazancı             | ✅     |
| Mehmet Ali Özdemir       | ✅     |

---

## 📋 Agenda

1. Clarify motivation, user scope, and functional parts of project  
2. Clarify mentor requirements like age, education; and other system requirements 
3. Clarify user profiles, shared files, project parts
4. Decide on notification, feedback, monetization systems
5. Decide on communication mechanisms through the system

---

## 💬 Discussion Summary


### Core Purpose & Philosophy

* **Domain-Agnostic Skill Sharing:** It has been decided that the platform will serve as a bridge between individuals possessing any specific skill set and those eager to learn, regardless of the field or domain.
* **Non-Monetary Reward System:** The system will not facilitate direct financial transactions. Instead, a rewarding mechanism will be implemented where seniority and active participation grant users higher visibility within the community.

### User Roles & Requirements

* **Dual-Role Capability:** A single user account can function as both a **Mentor** and a Mentee. However, these roles will remain functionally distinct to ensure a Mentor does not have unauthorized access to restricted Mentor-only views while acting as a Mentee.
* **Mentor Verification:** Mentors are not limited to academic backgrounds; mastery of a specific craft or trade is equally valued. Verification will be driven by match history and mentee feedback.
* **Age Limits:** A minimum age requirement may be implemented to ensure safety, though no upper age limit will be restricted.
* **Account Policy:** The policy is strictly one email per account to maintain system integrity.

### Features & Communication

* **Messaging Tiers:** The primary communication tool will be 1-on-1 private messaging. A secondary phase will introduce forum-style discussions for broader community engagement.
* **Feedback Loop:** A bidirectional feedback system will be established, specifically allowing Mentors to provide comments and reviews on their Mentees.
* **Lesson Formats:** While 1-on-1 interaction is the priority, the system will eventually support group lessons through shared participation links.
* **Notification System:** A robust notification system will be integrated to keep users updated on messages and matches.
* **File Sharing:** The platform will support profile photos and multimedia (video) content, strictly following W3C web standards for compatibility.

### Authentication & Access Control

* **Public vs. Private Access:** It has been decided that the Mentor Search feature will be accessible to non-registered users. However, any form of contact or deeper interaction requires full authentication.
* **Profile Privacy:** User profiles will consist of two data sets: Public (viewable by others) and Private (sensitive info like emails, which remains hidden).
* **Role-Based Access Control (RBAC):** Different accessibility levels will be assigned to Mentors and Mentees to ensure appropriate platform permissions.

### System Architecture & Standards

* **Cross-Platform Strategy:** The project will be developed as a Web App and a Mobile App (prioritizing Android, with iOS as an optional extension) powered by a unified backend.
* **Open Source Commitment:** The system is intended to be open-source.
* **Technical Standards:** Data structures and multimedia handling will strictly adhere to W3C Web Standards.
* **Accessibility:** Initial stages will focus on standard W3C metadata to support screen readers, ensuring basic accessibility for visually impaired users.
* **Matching Logic:** The system will offer two matching types: a default algorithmic match and a custom match based on user-defined criteria.

### Security & Administration

* **Super Admin Controls:** A Super Admin role will be created to oversee the community. This includes the authority to report users, resolve communication disputes, and terminate accounts if system rules are violated.
* **Super Admin Restrictions:** The Super Admin won't have access to private messages between users unless one of the users report the conversation.
