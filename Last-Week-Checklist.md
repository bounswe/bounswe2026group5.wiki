## General Information

| Date | Location | Release Target |
| :--- | :--- | :--- |
| May 5, 2026 | WhatsApp | **May 12, 2026** |

**Upcoming Deadlines:**
*   **May 12:** Final Implementation Release. No code changes after this date.
*   **May 13 - 16:** Final Report Writing.

---

## Decisions Made (Feature Updates)

To streamline the final release, we have made the following executive decisions regarding pending requirements:

*   **❌ Canceled Features:**
    *   **1.1.3.3 Profile Visibility (Full Hide):** Canceled. A completely hidden profile defeats the purpose of the platform. (Will keep initials visibility if functional).
    *   **1.1.4.6 Mentorship Packages & Listings:** Canceled. Replaced by Group Sessions, Workshops, and Community posts.
    *   **1.1.5.1 Direct Message Exchange:** Canceled. Too complex (Facebook-like) and unnecessary. Users will communicate via Community posts.
    *   **1.2.3 Global Forum:** Canceled. Merged into Communities to avoid redundant complexity.
*   **✅ Features to Keep / Implement:**
    *   **1.1.5.4 Audio/Media Sharing:** Retained. Backend infra (Google Cloud Storage) is ready, accepting MP4, audio, and text. Mentors can use LinkedIn links, videos, or audio to introduce themselves.
    *   **1.1.8.7 Recurring Sessions:** Retained. Will be implemented with an "End Date" logic to populate the calendar (requires backend consensus).
    *   **Overload Warnings:** Retained as a soft UI warning for mentors exceeding 5 mentees.

---

## Final Week Action Items (Checklist)

### Bug Fixes & Refinements
- [ ] **1.1.3.3 / 1.1.3.7 Initials Visibility:** Clean up mismatched backend booleans and ensure Web UI handles initial visibility correctly.
- [ ] **1.1.8.3 Mentee Cancel Button (Web):** Fix the UI bug preventing mentees from canceling sessions on the web.
- [ ] **1.1.13.2 Global Form Validations:** Enforce strict validations (e.g., no numbers in names) and display permanent password rules (Django settings) beneath forms.
- [ ] **Guest Role Access:** Restrict tokenless users to Guest access. Setup the About page, tab titles, and favicons.

### Feature Implementations
- [ ] **Media Uploads (Web UI):** Connect frontend to the existing Google Cloud Storage endpoints for profile pictures, mentor intro videos/audio, and community posts.
- [x] **1.1.6.1 Mutual Feedback / Rating:** Clarify backend endpoint and implement Mentee-to-Mentor rating if required.
- [x] **Admin Interface:** Merge pending PRs for backend and web (Mobile will only use reporting).
- [x] **Overload Warnings:** Merge pending PR for the soft UI warning on mobile.
- [x] **Push Notifications:** Implement push notification feature.
- [x] **Reset Password:** Review and finalize the password reset flow.
- [ ] **Mentor Introduction**: Add options for mentor introduction (linkedin connection, text, audio and video).

### 🧪 Testing, Quality & Documentation
- [x] **Review & Merge Open PRs:** Clear the backlog of pull requests by the end of the day.
- [x] **Playwright E2E Tests (Pending 3):** Claim ownership of remaining Wiki test issues by 9 PM.
- [ ] **Playwright E2E Tests (New):** Design and implement tests for Community, Journey, and remaining features.
- [ ] **Accessibility Reports:** Run Axe DevTools or WAVE Evaluation Tool on all pages and document the reports.
- [ ] **Utilized Standards:** Review the 5-6 standards identified in the lab and map them to our final implementation for the report.

---

## 💬 Discussion Points for Next Sync
1.  **Mentee-to-Mentor Ratings:** Do we actually need/want mentees to rate mentors? The endpoint might be missing.
2.  **Community Visibility:** Finalize the rules for Public vs. Private communities and how posts display on user profiles.

---