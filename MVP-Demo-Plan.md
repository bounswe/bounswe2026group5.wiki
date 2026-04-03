## 1. Demo Structure and User Scenarios
**Core Focus:** Demonstrating the end-to-end flow of a mentorship connection, from discovery to session scheduling, across both mobile and web platforms.

**User Scenarios:**
*   **Scenario 1: Mentee Discovery & Booking (Mobile):** A mentee uses the mobile app to browse available mentors, reviews a specific mentor’s expertise and offerings, and submits a session request for an available time slot.
*   **Scenario 2: Mentor Review & Approval (Web):** A mentor logs into the web dashboard, receives the incoming session request in real-time, reviews the details, and accepts it.
*   **Scenario 3: Mutual Confirmation & Scheduling (Web & Mobile):** Both users verify that the session state has updated. The mentee sees the request move from "Pending" to "Upcoming," and both users view the synced session on their respective Schedule/Calendar pages.

---

## 2. Script (8-Minute Flow)

**0:00 - 1:00 ([Narrator]): Introduction & Setup**
*   **Action:** Screen displays two mirrored feeds side-by-side: the Mobile App and the Web Dashboard. Both users are *already authenticated* to skip login screens.
*   **Dialogue:** "Welcome to our MVP demo. Today we will show you how our platform seamlessly connects mentees and mentors. On the left screen, we have our Mentee on the mobile app. On the right, our Mentor on the web platform."

**1:00 - 3:00 ([Mobile Presenter]): Discover & Request (Mobile)**
*   **Action:** Navigate to the 'Discover' tab. Scroll through mentor cards. Click on the target Mentor's card to open their profile. Scroll through their Expertise, Available Slots, and Offerings. Click a specific offering and submit a request.
*   **Dialogue:** "As a Mentee, I'm looking for guidance in React Native. I open the Discover page and find the perfect mentor. I check their profile, see they offer 'Architecture Reviews', and book an available slot for tomorrow."

**3:00 - 4:00 ([Mobile Presenter] & [Web Presenter]): Pending State & Mentor Approval**
*   **Action ([Mobile Presenter]):** Navigate to the Mobile Dashboard. Point out the new request sitting in the "Pending" section.
*   **Action ([Web Presenter]):** On the Web interface, navigate to the Dashboard. Highlight the new incoming request showing "Accept" and "Decline" options. Click "Accept".
*   **Dialogue:**
    *   *[Mobile Presenter]:* "On my mobile dashboard, I can see my request is currently Pending."
    *   *[Web Presenter]:* "Meanwhile, on the web, I instantly receive this request. I review the details, see it fits my schedule, and hit Accept."

**4:00 - 5:30 ([Web Presenter] & [Mobile Presenter]): Dashboard Verification**
*   **Action ([Web Presenter]):** Show the Web Dashboard updating to move the session into "Upcoming Sessions."
*   **Action ([Mobile Presenter]):** Pull to refresh (or let auto-update) the Mobile Dashboard to show the request moving from "Pending" to "Upcoming Sessions."
*   **Dialogue:** "Once accepted, the platform synchronizes immediately. Both the mentor's web dashboard and the mentee's mobile app now display this meeting under 'Upcoming Sessions'."

**5:30 - 7:00 ([Web Presenter] & [Mobile Presenter]): Schedule & Calendar Sync**
*   **Action ([Web Presenter]):** Click over to the Web Schedule page. Show the session marked on the calendar view.
*   **Action ([Mobile Presenter]):** Navigate to the Mobile Schedule tab. Show the same session marked on the mobile calendar.
*   **Dialogue:** "To ensure no one misses the meeting, we can check our Schedule pages. As you can see, the session is perfectly synced and marked on both the web and mobile calendars."

**7:00 - 8:00 ([All]): Theatrical Conclusion & Q&A**
*   **Action:** [Mobile Presenter] and [Web Presenter] step toward each other on stage to shake hands, simulating the actual mentoring session taking place.
*   **Dialogue:** "And just like that, the connection is made. [Perform handshake]. Thank you, we will now take any questions."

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

*   **[Name 1]: Web Presenter / Mentor Driver:** Controls the web dashboard, manages the approval flow, and presents the mentor's perspective.
*   **[Name 2]: Mobile Presenter / Mentee Driver:** Controls the mobile app screen mirror, navigates the discovery flow, and presents the mentee's perspective.
*   **[Name 3]: Narrator / Timekeeper:** Introduces the flow, manages the 8-minute clock, and handles the transition dialogue between the two drivers.
*   **[Name 4]: Note Taker / Observer:** Watches the audience/evaluators, takes notes on their reactions or questions, and manages the backup plan if technical glitches occur.

---

## 5. Backup Plan (Failure Cases)
*   **Internet/Connectivity Issues:** If live mirroring of the mobile app fails, [Name 2] will have a pre-recorded video of the mobile flow queued up on their local machine to play while narrating.
*   **API/Database Latency:** If the request doesn't immediately show up on the web dashboard after the mobile user sends it, [Name 1] is prepared to manually hit "Refresh" while [Name 3] seamlessly fills the dead air by reiterating the value proposition of the matching algorithm.
