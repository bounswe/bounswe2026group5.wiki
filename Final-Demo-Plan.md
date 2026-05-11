Yes, review is better after messaging.

That order is more meaningful because the story becomes:
- mentorship progress is tracked,
- communication happens,
- knowledge is shared with the wider community,
- workshops scale that learning,
- then feedback closes the loop.

If feedback comes before messaging, it can feel slightly premature, like rating the relationship before showing the actual interaction layer. So I’d make advanced messaging part of the main flow, not optional.

Here’s the revised version in the same template format.

## Final Demo Plan

**Live URL:** https://neighborship.app

**Demo Length:** 8 minutes

**Devices:** Web (laptop) + Mobile (phone)

**Start State:** Both presenters are already authenticated. Web is on the mentor dashboard, mobile is on the mentee home screen.

---

## 1. Demo Structure and User Scenarios

**Single Linear Scenario: Mentorship -> Journey -> Messaging -> Community -> Workshops -> Feedback**

This demo should feel like one continuous learning story across both devices.

**Core flow:**
- Start from a real, ongoing mentorship match with a pre-seeded Journey timeline.
- Add a new Journey milestone on web and confirm it on mobile.
- Briefly confirm the upcoming session in Schedule on mobile.
- Show advanced messaging as part of the main mentorship loop:
  - seeded conversation history,
  - sending a new message,
  - sending an attachment,
  - opening that attachment on web.
- Move into Community and show that private mentorship outcomes can become shared learning.
- Show the seeded community, seeded members, and seeded posts.
- Publish a new community post from mobile and confirm it on web.
- Create a new workshop from web inside the same community.
- Show the workshop on mobile as proof that communities support structured group learning.
- Close the loop with feedback submission on mobile.

**Optional follow-up after the main 8-minute flow:**
- Reporting and Admin Moderation as an extra governance/safety segment if time remains.

---

## 2. Script (8-Minute Narrative)

### 0:00 - 0:40 — Opening (Narrator)

- **Devices:** Web (Mentor) + Mobile (Mentee)
- **Dialogue (Narrator):**
  "Welcome to our final demo of the Campus Neighborhood Mentorship Network. We are live at https://neighborship.app. Today we will show the product after matching: shared journeys, messaging, communities, posts, workshops, schedule visibility, feedback, and optionally moderation. All data you see is synthetic and seeded so the demo stays realistic, consistent, and fast."

### 0:40 - 1:35 — Web Mentor: Shared Journey / Timeline (Web Presenter)

- **User:** Web Presenter presents Mentor **Can Ozkan**.
- **Action:** Open `Connections` -> open the active match -> `View Journey`.
- **Action:** Briefly point at the seeded Journey timeline.
  - Mention that it already contains earlier relationship history such as accepted mentorship and scheduled sessions.
- **Action:** Add a new manual milestone.
  - **Milestone text:** "Reviewed React Native architecture and set next study goals."
- **Dialogue (Web Presenter):**
  "We begin from an active mentorship connection. This shared journey combines system events like accepted requests and scheduled sessions with manual learning milestones. I am now adding a new milestone from the mentor side."

### 1:35 - 2:00 — Mobile Mentee: Journey Confirmation (Mobile Presenter)

- **User:** Mobile Presenter presents Mentee **Mert Aydin**.
- **Action:** Open `Connections` -> open the same `Journey` -> refresh if needed.
- **Show:** The newly added milestone is visible.
- **Dialogue (Mobile Presenter):**
  "On mobile, the mentee sees the same shared timeline. After refreshing, the new milestone appears here as part of the same mentorship record."

### 2:00 - 2:20 — Mobile Mentee: Schedule Visibility (Mobile Presenter)

- **Action:** Open `Schedule`.
- **Show:** The seeded upcoming session with the mentor.
- **Dialogue (Mobile Presenter):**
  "The upcoming session is also visible in Schedule, so the relationship is not only documented historically. It also supports the next concrete step in the mentoring process."

### 2:20 - 3:05 — Mobile Mentee: Messaging + Attachment (Mobile Presenter)

- **Action:** Open `Messages`.
- **Show:** Existing seeded conversation history.
  - Seeded message 1: "Thanks for last session. I applied the checklist."
  - Seeded message 2: "Great. Next time we will review hooks patterns."
- **Action:** Send a new message with attachment.
  - **Message:** "I uploaded the React Hooks Cheatsheet for tomorrow’s session. Please skim the useEffect section."
  - **Attachment:** React Hooks Cheatsheet.pdf
- **Dialogue (Mobile Presenter):**
  "The mentee can continue the relationship directly inside the platform by sharing follow-up material, not just short text messages."

### 3:05 - 3:35 — Web Mentor: Messaging Inbox + Attachment Open (Web Presenter)

- **Action:** Open `Messages` on web.
- **Show:** The unread conversation and the new incoming message.
- **Action:** Open the attachment from the thread.
- **Dialogue (Web Presenter):**
  "On web, the mentor immediately receives the update and can open the attachment in the same workflow. This keeps mentorship preparation inside the platform instead of spreading it across external tools."

### 3:35 - 4:10 — Web Mentor: Community Entry Point (Web Presenter)

- **Action:** Open `Communities`.
- **Show:** The seeded target community.
  - **Community:** React Builders
  - **Description:** "Sharing learning resources and mentorship highlights."
  - **Members:** seeded membership count
- **Action:** Open the community detail page.
- **Show:** Member area and seeded feed/workshop sections.
- **Dialogue (Web Presenter):**
  "The next step is moving from one-to-one mentorship into community learning. Communities let mentorship outcomes become visible, reusable, and valuable to a wider group."

### 4:10 - 4:55 — Mobile Mentee: Community Feed + New Post (Mobile Presenter)

- **Action:** Open `Community` -> open the same community -> show seeded posts first.
- **Show (seeded posts):**
  - "Weekly challenge: build a custom hook for API fetching."
  - "Sharing a quick diagram for state isolation."
- **Action:** Create a new community post.
  - **Post text:** "Session notes: useEffect dependency arrays, custom hooks patterns, and state isolation tips."
- **Dialogue (Mobile Presenter):**
  "Now the mentee turns what was learned in a private mentorship interaction into a community contribution that others can benefit from."

### 4:55 - 5:20 — Web Mentor: Post Confirmation on Web (Web Presenter)

- **Action:** Refresh or reopen the same community feed on web.
- **Show:** The newly created post appears in the feed.
- **Dialogue (Web Presenter):**
  "That same post now appears on web as well. This is where the product expands beyond a single mentor-mentee pair."

### 5:20 - 6:10 — Web Mentor: Workshop Creation (Web Presenter)

- **Action:** Stay inside the same community.
- **Action:** Open `Create Workshop`.
- **Create workshop with:**
  - **Title:** "React Hooks Workshop"
  - **Description:** "A focused session on useEffect, custom hooks, and state isolation."
  - **Date/Time:** May 20, 2026, 19:00–20:30
  - **Capacity:** 12
- **Action:** Submit workshop.
- **Dialogue (Web Presenter):**
  "Communities are not only for discussions. Mentors can also organize structured group learning here. I am creating a workshop directly from the community page."

### 6:10 - 6:40 — Mobile Mentee: Workshop Visibility (Mobile Presenter)

- **Action:** On mobile, open the same community and show the workshop card.
- **Optional alternate path:** Show the workshop through `Schedule` if it appears there more clearly.
- **Show:**
  - **Workshop:** React Hooks Workshop
  - **Time:** May 20, 2026, 19:00–20:30
  - **Capacity:** 12 seats
- **Dialogue (Mobile Presenter):**
  "From the mentee side, that workshop is now visible as part of the same learning space. This is how the platform grows from one-to-one mentoring into one-to-many learning."

### 6:40 - 7:20 — Mobile Mentee: Feedback (Mobile Presenter)

- **Action:** Return to `Connections`.
- **Action:** Open the mentor connection actions.
- **Action:** Submit feedback for **Can Ozkan**.
  - **Rating:** 5
  - **Comment:** "Clear explanations and actionable guidance."
- **Dialogue (Mobile Presenter):**
  "Feedback closes the loop after the mentorship interaction, the communication, and the follow-up learning activities. It gives the platform a structured way to reflect quality over time."

### 7:20 - 8:00 — Closing (Narrator)

- **Devices:** Web + Mobile visible together
- **Dialogue (Narrator):**
  "We demonstrated the core post-match product loop: a shared mentorship journey, direct messaging with attachments, community participation, community posting, workshop creation, schedule visibility, and feedback. These features move the platform beyond matching and into long-term learning, structured collaboration, and community growth."

---

## 3. Optional Follow-Up If Time Allows (After 8 Minutes)

**Reporting + Admin Moderation**

This should be framed as an extra governance and safety segment, not part of the main product backbone.

### Optional Flow

- **Mobile:** Report a message or report a user from the conversation or profile flow.
- **Web:** Open `Admin Moderation`.
- **Show:** Report list with the new report.
- **Action:** Mark it as `In Review` or `Resolved`.

### Optional Dialogue (Narrator)

"If we have a little extra time, we can also show platform safety. Users can submit reports, and admins can review and resolve them through the moderation panel."

### Admin Credentials

- **Admin email:** `{{ADMIN_EMAIL}}`
- **Admin password:** `{{ADMIN_PASSWORD}}`

---

## 4. Demo-Data Strategy (Synthetic, Realistic)

Our demo uses seeded synthetic data designed to look realistic while protecting privacy.

**What is seeded for this demo:**

- Ongoing mentorship match and shared Journey history
- Prior timeline events such as accepted mentorship and scheduled sessions
- Seeded conversation history for messaging
- Community membership counts and member list
- Community posts and community activity
- Workshop-supporting community structure
- Mentor ratings and review counts

**Why this works:**

- Scenario-based generation makes the product feel lived-in instead of empty.
- Relational consistency keeps matches, messages, posts, workshops, sessions, and feedback connected.
- Deterministic seeded data makes the demo repeatable across rehearsals.
- Synthetic identities protect privacy while still looking realistic.

---

## 5. Role Assignments

- **Narrator:** Barkın Akkol
- **Web Presenter / Mentor:** Göksel Deniz Celik
- **Mobile Presenter / Mentee:** Turgut Gurel
- **Timekeeper:** Mehmet Emin Algul
- **Note Takers:** Mehmet Ali Ozdemir / Enes Ozturk
- **Web Mirroring / Backup Support:** Inan Kazanci
- **Mobile Mirroring / Backup Support:** Ebubekir Siddik Erden

---

## 6. Backup Plan (Failure Cases)

- **Journey refresh is slow:** explicitly refresh on mobile and describe it as shared state synchronization, not instant magic.
- **Message attachment upload is slow or fails:** use a pre-seeded attachment already present in the conversation.
- **Community feed update is delayed:** refresh the community page once and continue narration while the feed reloads.
- **Workshop creation fails live:** switch to a pre-seeded workshop card and present workshops as already available in the community.
- **Mobile mirroring fails:** play the pre-recorded mobile segment while the narrator continues the story.
- **API latency:** refresh manually; narrator fills the gap with product explanation.
- **If time runs short:** shorten the community explanation and workshop narration, but keep messaging in the main flow.
