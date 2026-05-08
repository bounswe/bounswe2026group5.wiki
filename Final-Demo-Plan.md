# Final Demo Plan

**Live URL:** https://neighborship.app

**Demo Length:** 8 minutes

**Devices:** Web (laptop) + Mobile (phone)

**Start State:** Both presenters are already authenticated. Web is on the mentor dashboard, mobile is on the mentee home screen.

---

## 1. Demo Structure and User Scenarios

**Single Linear Scenario: Mentorship -> Community -> Feedback**

- Start from a real, ongoing mentorship match with a pre-seeded Journey timeline.
- Add a new Journey milestone on web and confirm it appears on mobile.
- Verify the upcoming session in the schedule (no cancel/reschedule).
- Send a message with an attachment from mobile; open it on web.
- Move into Community: show a seeded community, seeded posts, then publish a new post.
- Close the loop with feedback submission.
- Show planned Group Workshops using mock data (placeholder).
- Optional: Admin moderation if time allows.

---

## 2. Script (8-Minute Narrative)

### 0:00 - 0:40 — Opening (Barkın, Narrator)

- **Devices:** Web (Mentor) + Mobile (Mentee)
- **Dialogue (Barkın):**
  "Welcome to our final demo of the Campus Neighborhood Mentorship Network. We are live at https://neighborship.app. Today we will show the post-MVP experience: shared journeys, community posts, messaging with attachments, schedule visibility, feedback, and moderation. All data you see is synthetic and seeded to keep the demo realistic and fast."

### 0:40 - 1:45 — Web Mentor: Journey / Time Tunnel (Göksel)

- **User:** Göksel presents Mentor **Can Ozkan**.
- **Action:** Open Connections -> open the match Journey.
- **Action:** Add a new manual milestone.
  - **Milestone text:** "Reviewed React Native architecture and set next study goals."
- **Dialogue (Göksel):**
  "I add a new milestone to the shared timeline. It is immediately visible to the mentee."

### 1:45 - 2:20 — Mobile Mentee: Journey Update (Turgut)

- **User:** Turgut presents Mentee **Mert Aydin**.
- **Action:** Open Connections -> Journey -> refresh.
- **Dialogue (Turgut):**
  "I can see the mentor’s new milestone instantly. This timeline is shared and live."

### 2:20 - 2:50 — Mobile Mentee: Schedule Check (Turgut)

- **Action:** Open Schedule.
- **Show (seeded upcoming session):**
  - May 14, 2026, 18:30–19:30 with Can Ozkan (Upcoming)
- **Dialogue (Turgut):**
  "Our next session is already visible in the schedule. We are not changing it today; this is a quick confirmation of the current plan."

### 2:50 - 3:40 — Mobile Mentee: Messaging + Attachment (Turgut)

- **Action:** Open Messages -> conversation already contains seeded mock history.
  - Seeded message 1: "Thanks for last session. I applied the checklist."
  - Seeded message 2: "Great. Next time we will review hooks patterns."
- **Action:** Send a new message with attachment.
  - **Message:** "I uploaded the React Hooks Cheatsheet for tomorrow’s session. Please skim the useEffect section."
  - **Attachment:** React Hooks Cheatsheet.pdf
- **Dialogue (Turgut):**
  "Instead of email, I can share materials directly in the chat."

### 3:40 - 4:20 — Web Mentor: Messaging Inbox (Göksel)

- **Action:** Open Messages -> unread badge -> open conversation.
- **Show:** New message and attachment from Mert Aydin.
- **Action:** Open the PDF from the message.
- **Dialogue (Göksel):**
  "The attachment renders correctly on web, so mentors can review materials immediately."

### 4:20 - 5:10 — Web Mentor: Community (Göksel)

- **Action:** Open Communities list.
- **Show (seeded mock community):**
  - **React Builders** — 128 members
  - Description: "Sharing learning resources and mentorship highlights."
- **Action:** Open the community details and show member list.
- **Dialogue (Göksel):**
  "Communities expand mentorship beyond one-to-one. This community is seeded with realistic members so we can demonstrate the scale."

### 5:10 - 6:00 — Mobile Mentee: Community Feed + New Post (Turgut)

- **Action:** Open Community -> React Builders -> feed.
- **Show (seeded posts):**
  - "Weekly challenge: build a custom hook for API fetching."
  - "Sharing a quick diagram for state isolation."
- **Action:** Create a new post.
  - **Post text:** "Session notes: useEffect dependency arrays, custom hooks patterns, and state isolation tips."
- **Dialogue (Turgut):**
  "Now I share what I learned with the broader community. The post appears immediately in the feed."

### 6:00 - 6:40 — Mobile Mentee: Feedback (Turgut)

- **Action:** Open Connections -> submit feedback for Can Ozkan.
  - **Rating:** 5
  - **Comment:** "Clear explanations and actionable guidance."
- **Dialogue (Turgut):**
  "Feedback closes the mentorship loop. The mentor profile already has a mock rating of 4.8 from 22 reviews, and new feedback contributes after the rating threshold."

### 6:40 - 7:10 — Planned Group Workshops (Barkın)

- **Action:** Show mock workshop card/slide (not implemented yet).
- **Mock data:**
  - **Workshop:** React Hooks Workshop
  - **Community:** React Builders
  - **Date/Time:** May 20, 2026, 19:00–20:30
  - **Capacity:** 12 seats
  - **Materials:** hooks-cheatsheet.pdf
- **Dialogue (Barkın):**
  "This is our next milestone. Group Workshops will let one mentor teach multiple mentees inside communities. Today we show this as mock data so the flow is clear."

### 7:10 - 7:35 — Optional: Reporting + Admin Moderation (Barkın)

- **Action:** Report a message or user from the conversation, then open Admin Moderation on web.
- **Show:** Report list with the new report, mark it as In Review or Resolved.
- **Admin credentials:** {{ADMIN_EMAIL}} / {{ADMIN_PASSWORD}}
- **Dialogue (Barkın):**
  "If time allows, we show moderation to keep the platform safe."

### 7:35 - 8:00 — Closing (Barkın)

- **Dialogue (Barkın):**
  "We demonstrated a realistic post-MVP loop: journeys, community posts, messaging with attachments, schedule visibility, and feedback. These features move the product from matching into long-term learning and community growth."

---

## 3. Demo-Data Strategy (Synthetic, Realistic)

Our demo uses seeded synthetic data designed to look realistic while protecting privacy.

**What is mocked for this demo:**

- Journey history (request accepted, session scheduled/completed)
- Mentor ratings and review counts
- Community membership counts and posts
- Message history and attachments
- Workshop listings (planned feature)

**Why this works:**

- Scenario-based generation ensures flows feel authentic.
- Relational consistency keeps matches, sessions, posts, and messages connected.
- Domain-constrained randomization makes skills, bios, and titles realistic.
- Seeded generation makes the demo repeatable.

---

## 4. Role Assignments

- **Göksel Deniz Celik:** Web Presenter / Mentor
- **Turgut Gurel:** Mobile Presenter / Mentee
- **Barkın Akkol:** Narrator
- **Mehmet Emin Algul:** Timekeeper
- **Mehmet Ali Ozdemir / Enes Ozturk:** Note Taker
- **Inan Kazanci:** Technical Support (web mirroring, backup video)
- **Ebubekir Siddik Erden:** Technical Support (mobile mirroring, backup video)

---

## 5. Backup Plan (Failure Cases)

- **Mobile mirroring fails:** play a pre-recorded mobile flow video while narrating.
- **API latency:** refresh manually; narrator fills the gap with story context.
- **Attachment upload fails:** use a pre-seeded attachment already in the thread.
- **Admin moderation unstable:** skip the optional segment and proceed to closing.
