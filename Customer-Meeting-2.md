# 📝 Meeting Notes: Phase 2 Synchronization

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
| ------- | ------------ | ------- | -------------- |
| April 15, 2026 | AVŞ Seminar Room | 18:00 - 18:40 | Mehmet Ali Özdemir |

## 📋 Agenda

- Review architectural trade-offs to ensure timely project delivery.
- Define boundaries for isolated communities (Groups/Campuses).
- Clarify concurrency limits for mentor/mentee matches.
- Flesh out UI/UX expectations for the new "Time Tunnel" feature.
- Discuss automated recommendation algorithms.

## 💬 Elicitation Questions

**1. Communities and Isolation (Campuses/Neighborhoods)**

- **Context:** We need to decide if the platform is a single global pool or fragmented.
- **Question:** Do we want to introduce "isolated communities" (like specific university campuses) where users can only interact with others in that exact group, or should groups function more like public tags where cross-pollination is still possible?

**2. The Dual-Role User Dilemma (Mentor & Mentee)**

- **Context:** Allowing one account to seamlessly flip between mentor and mentee creates massive complexity in data privacy, UI routing, and access control.
- **Question:** To guarantee a cleaner, more secure user experience, would it be acceptable to require users to create separate accounts (e.g., using different emails) if they wish to act as both a Mentor and a Mentee?

**3. Necessity of Password Resets & Email Confirmations**

- **Context:** Setting up automated SMTP servers and expiring token flows for email confirmations and password resets consumes significant development time. We are currently evaluating whether these are essential for the platform's core workflow at this stage.
- **Question:** Are automated email confirmations and a "forgot password" flow a strict requirement for the platform right now, or can we omit them entirely to focus our development time on the core mentorship and scheduling features?

**4. Concurrent Mentorship Limits**

- **Context:** We previously agreed on a many-to-many relationship structure, but we need to establish system limits to prevent abuse or UI clutter.
- **Question (Mentees):** Is there a hard limit on how many active mentors a mentee can study under at the exact same time?
- **Question (Mentors):** Should we impose a maximum capacity on how many mentees a mentor can handle simultaneously to ensure quality?

**5. Match Tracking "Time Tunnel" (Situation Tracking)**

- **Context:** This is a new feature request requiring a clean, perfectionist UI approach to visualize history.
- **Question:** For the "Time Tunnel," what specific data points are vital for the user to see? Are we visualizing a chronological timeline of past session dates, specific feedback scores, or major milestones achieved during the mentorship?

**6. Algorithmic Recommendations Requirement**

- **Context:** We are finalizing the primary methods users will use to discover mentors on the platform. The system currently supports manual search and filtering based on user-defined criteria.
- **Question:** Is an automated, algorithm-based recommendation system a strict requirement for this project, or is a robust manual search and filter system sufficient for the platform's needs?

## 💬 Discussion Summary
(to be filled)