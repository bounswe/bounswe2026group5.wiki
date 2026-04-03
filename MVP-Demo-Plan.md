## 1. Demo Structure and User Scenarios
**Core Focus:** Demonstrating the end-to-end flow of a mentorship connection, from discovery to session scheduling, across both mobile and web platforms.

**User Scenarios:**
*   **Scenario 1: Mentee Discovery & Booking (Mobile):** A mentee uses the mobile app to browse available mentors, reviews a specific mentor’s expertise and offerings, and submits a session request for an available time slot. After the meeting, the mentee updates his profile information.
*   **Scenario 2: Mentor Review & Approval (Web):** A mentor logs into the web dashboard, receives the incoming session request in real-time, reviews the details, and accepts it.
*   **Scenario 3: Mutual Confirmation & Scheduling (Web & Mobile):** Both users verify that the session state has updated. The mentee sees the request move from "Pending" to "Upcoming," and both users view the synced session on their respective Schedule/Calendar pages.

---

## 2. Script (7-Minute Flow)

**0:00 - 1:00 (Narrator): Introduction & Setup**
*   **Action:** Screen displays two mirrored feeds side-by-side: the Mobile App and the Web Dashboard. Both users are *already authenticated* to skip login screens.
*   **Dialogue:** "Welcome to our MVP demo. Today we will show you how our platform seamlessly connects mentees and mentors. But first, I want to talk about what our platform is, and what problems it aims to solve. Campus-Neighborhood Mentorship Network is a community-driven mentorship platform designed to connect expert mentors with interested mentees. The system enables users to discover nearby mentors based on interests, career paths, and personal goals, supporting the relationship through structured tools for scheduling, goal-setting, and communication. In our demo, we will witness a student connect with a language teacher for language acquisition.”

**1:00 - 3:00 (Narrator, Mobile Presenter): Discover & Request (Mobile)**
*   **Action:** Navigate to the 'Discover' tab. Scroll through mentor cards. Click on the target Mentor's card to open their profile. Scroll through their Expertise, Available Slots, and Offerings. Click a specific offering and submit a request.
*   **Dialogue:** "Our Mentee is looking for a suitable teacher in order to learn German. He has the app open on his mobile phone. He searches mentors based on his interest and is presented with mentor options. He clicks on one, and sends a mentorship request."

**3:00 - 4:00 (Narrator, Mobile Presenter & Web Presenter): Pending State & Mentor Approval**
*   **Action (Mobile Presenter):** Navigate to the Mobile Dashboard. Point out the new request sitting in the "Pending" section.
*   **Action (Web Presenter):** On the Web interface, navigate to the Dashboard. Highlight the new incoming request showing "Accept" and "Decline" options. Click "Accept".
*   **Dialogue:** "While our mentee candidate's request is pending, our mentor opens up the system webpage. He navigates to pending requests, and accepts our mentee's request."

**4:00 - 5:30 (Narrator, Web Presenter & Mobile Presenter): Dashboard Verification**
*   **Action (Web Presenter):** Show the Web Dashboard updating to move the session into "Upcoming Sessions."
*   **Action (Mobile Presenter):** Pull to refresh (or let auto-update) the Mobile Dashboard to show the request moving from "Pending" to "Upcoming Sessions."
*   **Dialogue:** "Once accepted, the platform synchronizes immediately. Both the mentor's web dashboard and the mentee's mobile app now display this meeting as an 'Upcoming Session'."

**5:30 - 6:00 (Narrator, Web Presenter & Mobile Presenter): Theatrical Meeting**
*   **Action:** Mobile Presenter and Web Presenter step toward each other on stage to shake hands, simulating the actual mentoring session taking place.
*   **Dialogue:** "And just like that, the meeting is complete. Perform handshake.

**6:00 - 7:00 (Narrator, Mobile Presenter): Theatrical Meeting**
*   **Action:** Mobile Presenter updates profile to say "Learning German"
*   **Dialogue:** After the meeting, our mentee updates his profile information to reflect his current learning level. The scenario for this demo is now complete. We will now take questions.

---

## 3. Demo-data Strategy

*   **User Roles:**
    *   **Mentor User:** Pre-authenticated on the Web interface. Profile is fully fleshed out with a bio, "Software Engineering" tags, specific offerings (e.g., "Code Review", "Career Advice"), and pre-set available calendar slots.
    *   **Mentee User:** Pre-authenticated on the Mobile App.
*   **Pre-populated State:**
    *   The Web Mentor's dashboard will be completely clear of any other pending requests so the new incoming demo request is highly visible and uncluttered.
    *   The Discover page on mobile will have a few "dummy" mentor cards seeded, but the target Mentor will be placed near the top for easy discovery without excessive scrolling.

---

## 4. Role Assignments

*   **Göksel Deniz Çelik: Web Presenter / Mentor Driver:** Controls the web dashboard, manages the approval flow, and presents the mentor's perspective.
*   **Turgut Gürel: Mobile Presenter / Mentee Driver:** Controls the mobile app screen mirror, navigates the discovery flow, and presents the mentee's perspective.
*   **Barkın Akkol: Narrator:** Introduces the flow, and handles the transition dialogue between the two drivers.
*   **Ebubekir Sıddık Erden: Timekeeper:** Tracks the flow, manages the 8-minute clock, and notifies the two drivers and the narrator of the timing.
*   **Mehmet Emin Algül / İnan Kazancı / Enes Öztürk: Note Taker / Observer:** Watches the audience/evaluators, and takes notes on their reactions or questions.
*   **Mehmet Ali Özdemir: Technical Support:** Manages the backup plan if technical glitches occur.

---

## 5. Backup Plan (Failure Cases)
*   **Internet/Connectivity Issues:** If live mirroring of the mobile app fails, Technical Support will have a pre-recorded video of the mobile flow queued up on their local machine to play while narrating.
*   **API/Database Latency:** If the request doesn't immediately show up on the web dashboard after the mobile user sends it, Mobile Presenter is prepared to manually hit "Refresh" while Narrator seamlessly fills the dead air by reiterating the value proposition of the matching algorithm, based on the expected delay.
