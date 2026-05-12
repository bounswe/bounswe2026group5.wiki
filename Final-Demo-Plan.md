# Final Demo Plan

**Live URL:** https://neighborship.app

**Demo Length:** 8 minutes

**Devices:** Web (laptop) + Mobile (phone)

**Start State:** Both presenters are already authenticated. Web is on the mentor dashboard, mobile is on the mentee home screen.

---

## 1. Demo Structure and User Scenarios

**Single Linear Scenario: From Community Discovery to Collaborative Growth**

This demo showcases a dynamic mentorship ecosystem. We move beyond simple matching to show how learning flows from broad communities into targeted individual interactions, and finally back into collective group workshops.

**Theme:**  
"Scaling Impact and Tracking Growth." We show how a mentor uses community tools to address common student needs efficiently, and how a mentee manages their learning journey across multiple mentors and activities.

**Core flow:**
1.  **Community Impact (Web):** Mentor identifies a common need and scales their help through a community workshop.
2.  **Connected Learning (Mobile):** Mentee receives real-time support via push notifications and resource sharing.
3.  **Building Trust (Mobile):** Mentee contributes back to the ecosystem through feedback and rating.
4.  **Celebrating Progress (Mobile):** Mentee documents their personal growth journey.
5.  **Collective Success (Mobile/Web):** The individual journey leads back to community participation.

---

## 2. Script (8-Minute Narrative)

### 0:00 - 0:40 — Opening (Narrator: Barkın Akkol)

- **Devices:** Web (Mentor) + Mobile (Mentee) visible side-by-side.
- **Dialogue (Narrator):**
  "Welcome to the final demo of the Campus Neighborhood Mentorship Network. Mentorship is often thought of as a closed door between two people. But in a vibrant campus, knowledge should be accessible, social, and trackable. Today, we’ll show you a realistic story of how our platform transforms private interactions into community-driven growth."

### 0:40 - 2:00 — Web Mentor: The Power of Community (Web Presenter: Göksel Deniz Çelik)

- **User:** Web Presenter presents Mentor **Göksel**.
- **Action:** Open `Communities` -> Open `Student Product Builders`.
- **Action:** Scroll slowly through the feed, pausing to look at a post.
- **Action:** Click `Create Workshop`.
- **Action:** Fill in Workshop details (Title: `Web Project Planning Clinic`).
- **Dialogue (Web Presenter):**
  "As a mentor, my time is limited. I’ve noticed a lot of students in the 'Student Product Builders' community asking the same questions about project structure. Instead of answering them one by one, I want to scale my impact. I'll check the community feed... yeah, the engagement here is great. 
  
  Right here, I’m going to create a 'Web Project Planning Clinic.' By moving from one-on-one sessions to a group workshop, I can help 12 students at once. This is why communities are the heart of our platform—they turn individual expertise into a shared campus resource."

### 2:00 - 3:00 — Mobile Mentee: Staying Connected (Mobile Presenter: Mehmet Ali Özdemir)

- **User:** Mobile Presenter presents Mentee **Mehmet Ali**.
- **Action:** Start on the mobile home screen. Wait for the **Push Notification**.
- **Show:** Notification: `New message from Mentor Deniz Arman: "I've sent you the resources..."`
- **Action:** Tap the notification.
- **Action:** Inside the chat, tap and 'view' the PDF attachment.
- **Dialogue (Mobile Presenter):**
  "I'm actually between classes right now, but my project is always on my mind. (Notification pops up) Oh, look! A push notification from Deniz, my other mentor. He's helping me with my backend setup. 
  
  I love that I don't have to keep checking the app; it finds me when it matters. He’s sent over a project checklist PDF. Having these resources right here in the conversation—not buried in an email thread—keeps me organized and moving forward even when I'm on the go."

### 3:00 - 3:45 — Mobile Mentee: Closing the Loop (Mobile Presenter)

- **Action:** Navigate to `Connections` -> Select **Deniz Arman**.
- **Action:** Click `Give Feedback`.
- **Action:** Submit a 5-star rating and comment: `Incredible support with the project structure!`
- **Dialogue (Mobile Presenter):**
  "Deniz has been a lifesaver this week. I really want to make sure his impact is recognized. I’m going to give him a 5-star rating right now. Why? Because in this network, feedback is what builds trust. It helps other students find the right mentors and keeps our community quality high. It’s my way of giving back to the ecosystem."

### 3:45 - 5:00 — Mobile Mentee: My Personal Journey (Mobile Presenter)

- **Action:** Navigate to `My Journey`.
- **Action:** Briefly scroll past existing events.
- **Action:** Click `Add Event`.
- **Action:** Enter text: `Successfully restructured the landing page and finalized the MVP task list.`
- **Dialogue (Mobile Presenter):**
  "Sometimes it’s hard to see how much you’ve learned. That’s why I use the 'Journey' feature. It’s my personal record of growth. I just finished a major task—restructuring my landing page—so I’m adding it to my timeline. Looking back at these milestones gives me the confidence to keep pushing. It’s not just a log; it’s a motivation engine."

### 5:00 - 6:45 — Mobile Mentee: Group Growth (Mobile Presenter)

- **Action:** Navigate to `Communities` -> `Student Product Builders` -> `Workshops`.
- **Show:** The `Web Project Planning Clinic` created by Göksel.
- **Action:** Click `Join Workshop`.
- **Dialogue (Mobile Presenter):**
  "Speaking of pushing forward... I want to see what's happening in the 'Product Builders' community. Wait, Göksel just opened a workshop on project planning! This is perfect. Individual mentoring with Deniz got me through the technical hurdles, but now I need the strategic view. I’m joining this. I learn so much better when I’m surrounded by peers who are facing the same challenges."

### 6:45 - 7:20 — Web Mentor: The Result (Web Presenter)

- **Action:** On Web, refresh the Workshop participants list.
- **Show:** **Mehmet Ali** is now in the list.
- **Dialogue (Web Presenter):**
  "And just like that, the loop is closed. I see Mehmet Ali has joined the clinic. My community initiative found exactly the right student at the right time. This isn't just a list of features; it’s a living network where everyone’s progress contributes to the whole."

### 7:20 - 8:00 — Closing (Narrator)

- **Devices:** Both Web and Mobile visible.
- **Dialogue (Narrator):**
  "You’ve seen how our platform scales mentorship. From Göksel’s community-wide impact to Mehmet Ali’s personal journey of growth and feedback. We’ve built a place where knowledge isn't static—it's mobile, it's social, and it's transformative. Thank you for joining us."

---

## 3. Optional Follow-Up If Time Allows (After 8 Minutes)

**Reporting + Admin Moderation**

This segment highlights platform governance and safety, showcasing how admins handle user reports.

- **Optional Flow:**
  - **Mobile:** Mentee reports a message or user from the conversation or profile.
  - **Web:** Admin opens `Moderation` panel.
  - **Show:** Report list updated with the new report.
  - **Action:** Admin marks the report as `In Review` or `Resolved`.
- **Optional Dialogue (Narrator):**
  "If we have a little extra time, we can also show platform safety. Users can submit reports, and admins can review and resolve them through the moderation panel, ensuring a safe learning environment."

**Admin Credentials:**
- **Admin email:** `{{ADMIN_EMAIL}}`
- **Admin password:** `{{ADMIN_PASSWORD}}`

---

## 4. Demo-Data Strategy (Synthetic, Realistic)

Our demo uses seeded synthetic data designed to look realistic while protecting privacy and ensuring repeatability.

**What is seeded for this demo:**
- Ongoing mentorship match and shared Journey history (Accepted requests, scheduled sessions).
- Seeded conversation history for messaging with pre-sent attachments.
- Community membership counts, member lists, and active feed history.
- Workshop-supporting community structure.
- Mentor ratings and review counts.

**What is prepared manually for the live demo:**
- **Timeline event text:** `Successfully restructured the landing page...`
- **Message text:** `I uploaded the project planning checklist...`
- **Community post text/image:** Pre-selected visual of a kanban board or sitemap.
- **Workshop details:** Title and description for the Planning Clinic.
- **Feedback comment:** `Incredible support with the project structure!`
- **File attachment:** `Project Planning Checklist.pdf`

**Why this works:**
- **Scenario-based:** Makes the product feel lived-in instead of empty.
- **Consistency:** Relational consistency keeps matches, messages, posts, and workshops connected.
- **Repeatability:** Deterministic data ensures smooth rehearsals and live performance.

---

## 5. Role Assignments

- **Narrator:** Barkın Akkol
- **Web Presenter / Mentor:** Göksel Deniz Çelik
- **Mobile Presenter / Mentee:** Mehmet Ali Özdemir
- **Timekeeper:** Mehmet Emin Algül
- **Note Takers:** Enes Öztürk, Turgut Gürel
- **Web Support:** İnan Kazancı
- **Mobile Support:** Ebubekir Sıddık Erden

---

## 6. Demo Input Sheet

These are the prepared live inputs that presenters can paste or trigger during the demo.

- **Timeline Event (Mobile):**  
  `Successfully restructured the landing page and finalized the MVP task list.`
- **Message (Mobile):**  
  `I uploaded the project planning checklist for tomorrow’s session. Please skim the page structure and testing sections.`
- **Community Post (Mobile):**  
  `Today’s mentor session helped me simplify my web project plan. Sharing a snapshot from my updated board in case it helps someone else.`
- **Workshop Title (Web):**  
  `Web Project Planning Clinic`
- **Workshop Description (Web):**  
  `A guided session on structuring student web projects, defining page scope, and turning large goals into testable weekly plans.`
- **Feedback (Mobile):**  
  `Incredible support with the project structure. The resources sent were exactly what I needed!`
- **File Attachment:**  
  `Project Planning Checklist.pdf`
- **Image Suggestions:**  
  - Clean screenshot of a kanban board.
  - Sitemaps or low-fidelity wireframes.
  - Planning checklist with completed items.

---

## 7. Backup Plan (Failure Cases)

- **Journey Refresh Delay:** Explicitly refresh on mobile; narrate it as state synchronization.
- **File Upload Failure:** Use a pre-seeded attachment already present in the conversation.
- **Image Upload Failure:** Publish text-only version and continue the community narrative.
- **Feed Update Latency:** Narrator continues explaining community benefits while the feed reloads.
- **Workshop Creation Failure:** Switch to a pre-seeded "Backup Workshop" card.
- **Mirroring Failure:** Support team triggers pre-recorded mobile segments.
- **API Latency:** Narrator fills gaps with product philosophy (social learning, scale).
- **Time Constraints:** Shorten community/workshop narration; prioritize messaging and social posting.