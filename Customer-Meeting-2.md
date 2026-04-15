# 📝 Meeting Notes: Phase 2 Synchronization

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
| ------- | ------------ | ------- | -------------- |
| April 15, 2026 | AVŞ Seminar Room | 18:00 - 18:40 | Enes Öztürk |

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


## Meeting Overview and General Decisions

### UI/UX and Functional Improvements
* **Success and Failure Messages:** The team identified a lack of feedback messages for actions like sending requests or form errors. It was decided to implement these before the next milestone
* **Input Validation:** A need for stricter input and form validation was noted, specifically regarding special characters and numeric names.
* **Username Management:** Currently, profiles use auto-generated usernames based on emails in the URL. The team decided to allow users to manually change their usernames during the "get to know you" phase.
* **Cancellation and Accountability:** To prevent "troll" accounts from canceling sessions without reason, the team discussed using a feedback/rating system or a point system to maintain quality.

### Technical and Backend Decisions
* **Security:** SQL injection was discussed, but it was noted that the Django framework handles this natively, so no additional implementation is required.
* **Backend Complexity:** The team agreed to simplify the backend and API structure by prioritizing essential features over complex role-switching mechanics for the current phase.

---

## Specific Project Questions

### 1. Communities and Isolation (Campuses/Neighborhoods)
* **Decision:** The platform should focus on **community building** rather than strict isolation. While location-based filtering (e.g., within 10–15km) will be implemented, making communities entirely closed was discouraged. 
* **Implementation:** Groups should function more as a way to facilitate real-world encounters and events, such as community-wide workshops or "virtual communities" to bridge gaps.

### 2. The Dual-Role User Dilemma (Mentor & Mentee)
* **Decision:** For the current milestone, a user will have **one role per account**. 
* **Reasoning:** Implementing a "toggle" or "change role" feature within a single account was found to complicate the database, API, and UI routing significantly.
* **Acceptance:** While the supervisor mentioned it is doable in the future, for now, users requiring both roles will need separate accounts or different emails.

### 3. Necessity of Password Resets & Email Confirmations
* **Decision:** These are **not a high priority** for the "essence" of the project right now. 
* **Strategy:** While users expect these features in a final product, the team was advised to focus on core features first. If development time allows (estimated at about one day), they can be added at the very end of the cycle.

### 4. Concurrent Mentorship Limits
* **Mentees:** There is no strict hard limit on active mentors. However, the system should include **notifications or warnings** if a mentee is becoming overloaded.
* **Mentors:** A **Many-to-Many** structure is confirmed. Instead of hard capacity limits, the team prefers a natural balancing system where mentor ratings and feedback will decrease if they take on too many mentees and fail to provide quality guidance.

### 5. Match Tracking "Time Tunnel" (Situation Tracking)
* **Data Points:** The tunnel should visualize both the **human dimension** and **achievements**. 
* **Vital Information:** It should track specific encounters (e.g., meeting for coffee), session dates, milestones reached, and general progress over time (e.g., from learning basic code to working at a specific company). This serves as a "life journey" log for both parties.

### 6. Algorithmic Recommendations Requirement
* **Decision:** An automated algorithm is **not a strict requirement** at this stage. 
* **Sufficient System:** A robust **manual search and filter system** based on skills, location (15km radius), and community tags is considered sufficient for discovery[. Simple skill-based matching could be added as a minor feature later.