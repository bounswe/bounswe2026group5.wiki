## Requirements Review

### Requirements Table

| # | Requirement | Status |
|---|-------------|--------|
| 1.1.1.1 | There shall be 3 types of users: guests, users, and admins. | Implemented |
| 1.1.1.1.1 | Guests shall not be able to initiate communication (e.g., messages) with registered users. | Will Be Implemented |
| 1.1.1.1.2 | Guests shall be able to register as a user account. |Implemented |
| 1.1.1.2.1 | Users shall be able to authenticate using an email and password. |Implemented |
| 1.1.1.2.2 | A user shall have only one role (Mentor or Mentee) per account. Users wishing to perform both roles must register with separate email addresses. |Implemented |
| 1.1.1.2.3 | Users shall be able to have multiple mentorship relationships concurrently. |Implemented |
| 1.1.1.3.1 | Admins shall be able to manage user accounts (e.g., suspend/ban). | Will Be Implemented |
| 1.1.1.3.2 | Admins shall be able to review and process user reports. | Will Be Implemented |
| 1.1.1.3.3 | Admins shall not be able to read private user-to-user messages by default. | Will Be Implemented |
| 1.1.2.1 | Users shall be able to sign up by providing an email address and a password. |Implemented |
| 1.1.2.2 | Email addresses shall be unique across all accounts. |Implemented |
| 1.1.2.3 | User passwords shall meet minimum safety criteria. |Implemented |
| 1.1.2.4 | Users shall be able to log in and log out of the system. | Implemented|
| 1.1.2.5 | The system shall support user authentication via third-party OAuth providers (e.g., Google, Apple, Facebook) in addition to email and password. | Will Be Implemented|
| 1.1.3.1 | Users shall have profile pages. |Implemented |
| 1.1.3.2 | Users shall be able to provide profile information including a description/about section. | Implemented|
| 1.1.3.3 | The system shall support profile fields with visibility settings (public vs. hidden/optional). | Will Be Implemented |
| 1.1.3.4 | Guests shall be able to view only the public parts of user profiles. | Implemented|
| 1.1.3.5 | Users shall be able to edit their profile information. | Implemented|
| 1.1.3.6 | User profiles should include a picture field. |Implemented |
| 1.1.3.7 | The system shall allow users to choose to display only their initials publicly, revealing their full name only to matched users. |Implemented |
| 1.1.4.1 | The system shall support many-to-many mentorship relationships (a user may have multiple mentors ~~and~~ or multiple mentees). | Implemented|
| 1.1.4.2 | The system shall allow mutual mentorship between two users (a user may mentor another user in one skill while being mentored by the same user in another skill). | Won't Be Implemented |
| 1.1.4.3 | The system shall support mentorship topics/skills as metadata for matching and discovery. | Implemented|
| 1.1.4.4 | The system shall allow users to send mentorship requests to mentors. |Implemented |
| 1.1.4.5 | The system shall allow mentors to accept or reject received mentorship requests. | Implemented|
| 1.1.4.6 | The system shall allow mentors to create specific mentorship "packages" or listings, detailing distinct academic/skill levels and custom cover photos. | Won't Be Implemented |
| 1.1.4.7 | The system shall allow mentees to include a text-based introductory note (cover letter) when submitting a mentorship request, but shall accept submissions where this field is left empty (an empty string). |Implemented |
| 1.1.4.8 | The system shall restrict mentees to having only one active or pending mentorship request per mentor at any given time to prevent spam. |Implemented |
| 1.1.5.1 | Users shall be able to exchange messages with other users. | Implemented |
| 1.1.5.2 | Messages shall be private between the communicating users. | Implemented |
| 1.1.5.3 | The system shall provide a mechanism for users to report problematic communication. | Will Be Implemented|
| 1.1.5.4 | The system shall allow users to share files (e.g., PDFs, images, text, and audio) within the messaging interface and display these files directly within the message history. | Will Be Implemented|
| 1.1.5.5 | The system shall support Markdown formatting for user messages and simple note-taking areas. |Will Be Implemented |
| 1.1.6.1 | The system shall allow mentors and mentees to provide feedback to each other after an interaction. |Implemented |
| 1.1.6.2 | Feedback shall be associated with the relevant mentorship relationship. |Implemented|
| 1.1.6.3 | The system shall update and display a mentor's average public rating only after receiving a defined threshold of new feedback entries (e.g., every 5 reviews) to preserve user anonymity. |Implemented |
| 1.1.6.4 | Feedback shall be anonymized. |Implemented |
| 1.1.7.1 | The system shall provide a notification mechanism to inform users about relevant events. |Implemented |
| 1.1.7.2 | Notifications shall be delivered only to users directly affected by the triggering event. | Implemented|
| 1.1.7.3 | Following events shall create a notification for the Mentor: Receiving a new mentorship request, a Mentee booking a meeting, a Mentee canceling a meeting, a Mentee rescheduling a meeting, a match with a Mentee being deactivated, a new batch of feedback becoming available. | Implemented |
| 1.1.7.4 | Following events shall create a notification for the Mentee: Rejection of a mentorship request, acception of a mentorship request, A Mentor cancelling a meeting, a match with a Mentor being deactivated. | Implemented |
| 1.1.7.5 | Following events shall create a notification for all users: New message received. | Will Be Implemented |
| 1.1.7.6 | Following events shall create a notification for Admins: New report received. | Will Be Implemented |
| 1.1.8.1 | ~~Users~~ Mentors shall be able to create and manage availability schedules. | Implemented|
| 1.1.8.2 | Users shall be able to view their upcoming mentorship sessions in the form of a calendar. | Implemented|
| 1.1.8.3 | ~~Users~~ Mentees shall be able to reschedule their upcoming mentorship sessions from the calendar. |Implemented |
| 1.1.8.4 | Users shall be able to cancel their upcoming mentorship sessions from the calendar. | Implemented|
| 1.1.8.5 | Users should be able to open the mentor's profile page from the classes shown on the calendar. |Won't Be Implemented |
| 1.1.8.6 | The system should integrate with external calendar services (e.g., Google Calendar) to sync availability and appointments. |Won't Be Implemented |
| 1.1.8.7 | The system shall support scheduling for both one-time meetings and recurring mentorship sessions. | Might Be Implemented|
| 1.1.9.1 | The system should allow mentors to create and schedule collective training sessions (workshops). | Will Be Implemented |
| 1.1.9.2 | The system should allow mentors to define minimum and maximum participant thresholds for workshops. | Will Be Implemented|
| 1.1.9.3 | The system should allow mentees to request group attendance (e.g., bringing friends) for a session, subject to mentor approval. | Will Be Implemented|
| 1.1.10.1 | The system shall allow authenticated users to retrieve their current account context (e.g., id, email, role/mode flags). | Implemented|
| 1.1.10.2 | The system shall allow users to set their active usage mode preference (mentor, mentee, or both) for UI personalization. | Won't Be Implemented|
| 1.1.11.1 | The system shall prevent users from sending mentorship requests to themselves. | Implemented |
| 1.1.11.2 | The system shall support a clear request lifecycle with status transitions (at minimum: pending, accepted, rejected). |Implemented |
| 1.1.11.3 | When a mentor accepts a mentorship request tied to a specific slot, the system shall mark that slot as booked. | Implemented|
| 1.1.11.4 | When a mentorship request is accepted, the system shall create a corresponding match record linking mentor and mentee. | Implemented|
| 1.1.11.5 | When a mentorship request is rejected, the system shall not create a match. | Implemented|
| 1.1.12.1 | The system shall reject availability slots where end time is earlier than or equal to start time. |Implemented |
| 1.1.12.2 | The system shall prevent overlapping availability slots for the same mentor. |Implemented |
| 1.1.12.3 | The system shall not allow booking of an already booked slot. | Implemented|
| 1.1.12.4 | The system shall allow cancellation of booked slots only by authorized users (e.g., booked mentee and/or slot owner). | Implemented|
| 1.1.12.5 | The system shall preserve booking metadata (e.g., who booked and when booked) for booked slots. | Implemented|
| 1.1.13.1 | The system shall provide clear success and failure notifications (e.g., Toast messages or alerts) for all key actions, such as sending mentorship requests, profile updates, or form errors. |Implemented |
| 1.1.13.2 | The system shall enforce stricter validation on all forms to prevent the use of special characters in name fields and numeric-only names. | Will Be Implemented|
| 1.1.14.1 | The system shall provide a "Time Tunnel" interface for matches to visualize their mentorship history. | Will Be Implemented |
| 1.1.14.2 | The Time Tunnel shall display specific data points including session dates, major milestones (e.g., "Learned Python basics," "Hired at Tech Corp"), and human-dimension encounters (e.g., "Met for coffee"). | Will Be Implemented|
| 1.1.15.1 | The system shall issue notifications or warnings to Mentees if they exceed a reasonable number of active mentorships, though no hard limit will be enforced. | Will Be Implemented|
| 1.1.15.2 | The system shall rely on a natural balancing mechanism where Mentor ratings and feedback reflect their capacity to handle multiple mentees. | Implemented|
| 1.2.1.1 | The system shall allow searching mentors by skill/topic. |Implemented |
| 1.2.1.2 | The system shall allow viewing mentor profiles as search results. | Implemented|
| 1.2.1.3 | The system shall allow guests to search and view mentors without authentication. | Will Be Implemented |
| 1.2.1.4 | The system shall allow filtering the mentors by criteria. | Implemented|
| 1.2.1.5 | The system should allow users to view mentor listings on an interactive map interface. | Might Be Implemented|
| 1.2.1.6 | The system should allow users to filter mentors by geographical distance or radius. | Will Be Implemented|
| 1.2.1.7 | The system shall feature dynamic UI lists to improve discovery, such as "Recently Added Listings" and "Popular Mentors". |Implemented |
| 1.2.1.8 | The system shall treat "Groups" or "Campuses" as public tags to facilitate discovery and real-world encounters (e.g., workshops) rather than strictly isolated silos. |Will Be Implemented |
| 1.2.1.9 | The system shall support the creation of "virtual communities" to bridge geographical gaps between users with similar interests. | Will Be Implemented|
| 1.2.2.1 | The system shall provide admins with a report review interface. |Will Be Implemented |
| 1.2.2.2 | The system shall not provide admins direct access to read user messages unless required by a report workflow. |Will Be Implemented |
| 1.2.3.1 | The system shall include a forum feature. | Will Be Implemented|
| 1.2.3.2 | The forum shall support reading content by guests and posting by users. | Will Be Implemented|
| 1.2.4.1 | The system shall provide a web application interface. |Implemented |
| 1.2.4.2 | The system shall provide a mobile application interface. | Implemented|
| 1.2.5.1 | The system should utilize a mapping API (e.g., Google Maps API, OpenStreetMap, or Mapbox) to render location-based mentor discovery. | Might Be Implemented |
| 1.2.6.1 | The system shall issue both access and refresh tokens upon successful authentication. |Implemented |
| 1.2.6.2 | The system shall allow users to refresh expired access tokens using a valid refresh token. | Implemented|
| 1.2.6.3 | The system shall allow admins to view a manageable list of user accounts for moderation workflows. | Will Be Implemented |
| 1.2.6.4 | The system shall support account-level moderation actions such as banning/suspending users. |Will Be Implemented |
| 1.2.6.5 | The system shall prevent banned/suspended users from continuing normal platform interactions according to policy. | Will Be Implemented|
| 1.2.7.1 | The system shall provide OpenAPI-compatible API documentation for backend endpoints. | Implemented|
| 1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. |Implemented |
| 2.1.1 | The system shall not include monetization features. |Implemented |
| 2.1.2 | The system shall not include skill verification mechanisms (e.g., certification checks). |Implemented |
| 2.1.3 | All third-party libraries used in the project shall be open-source. |Implemented |
| 2.2.1 | Private messages shall not be publicly visible. | Implemented|
| 2.2.2 | The system shall allow users to control the visibility of optional profile fields. | Won't Be Implemented|
| 2.2.3 | The system shall allow users to control the visibility of their profile page | Implemented|
| 2.3.1 | User passwords shall be stored as hashed in the database. | Implemented|
| 2.3.2 | The system shall ensure that one email corresponds to one account. |Implemented |
| 2.4.1 | The system shall comply with the WCAG 2.1 AA accessibility standards. |Implemented |
| 2.5.1 | Critical lifecycle operations (e.g., request acceptance and slot booking) shall be executed atomically to avoid inconsistent states. | Implemented|
| 2.5.2 | Core entities (e.g., mentorship requests, matches, slots, reports) shall include auditable timestamps. |Implemented |
| 2.5.3 | The system shall enforce data integrity constraints to prevent duplicate or conflicting lifecycle records. |Implemented |

- **Prioritization by sprint:** Unimplemented requirements are categorized and assigned to upcoming sprints based on stakeholder priority and dependency order
- **"Will Be Implemented" items** (e.g., OAuth login, admin moderation, file sharing, forum, notifications) are scheduled in the next development cycles with defined acceptance criteria already established
- **"Might Be Implemented" items** (e.g., map-based mentor discovery, recurring sessions) will be evaluated based on remaining time and team capacity before the final release
- **"Won't Be Implemented" items** (e.g., mutual mentorship, Google Calendar sync, monetization) have been formally documented and communicated to stakeholders as out of scope for the current release
- **Regression safety:** As new requirements are implemented, the existing Playwright test suite will be extended to ensure previously passing functionality is not broken
- **Stakeholder transparency:** Implementation status is tracked and reported to stakeholders after each sprint, ensuring no surprises at final delivery

## Acceptance Testing Strategy

### How will you structure your acceptance tests?

**Acceptance Test Details:**
* **Feature/Epic:** [Epic Name]
* **Name:** [Test Case Name focusing on User Goal]
* **Id:** [e.g., AT-001]
* **Description:** [A business-oriented explanation of the user value being verified]
* **Prerequisite:** [The required system/user state, e.g., "A registered user with a 'Mentee' role is logged in, and there is at least one active Mentor offering 'Python' skills."]

**Test Steps:**
Generate a markdown table with the following columns: `#`, `Instruction`, `Expectation`, `Result`, and `Note`. 

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | [e.g., As a Mentee, navigate to the mentor discovery page and filter by the 'Python' skill.] | [e.g., The system lists active Python mentors. The user can view their public profile cards.] | | |
| 2 | [e.g., Click 'Request Mentorship' on a mentor's profile, leave the cover letter empty, and submit.] | [e.g., The system successfully submits the request, shows a success notification, and limits the mentee to one active request per mentor (Req: 1.1.4.7 & 1.1.4.8).] | | |


### What is your acceptance testing strategy?

We will implement a Behavior-Driven Testing (BDD) approach with the following characteristics:

- **Core Principles:**

	- **Stakeholder-centric:** Writing tests from customer and user perspectives
	- **Real-world scenarios:** Simulating genuine user workflows and edge cases
	- **Automated verification:** All tests run automatically on every deployment
	- **Test-first mentality:** Acceptance criteria defined before feature development starts

- **Test Execution Cycle:**

	- **Sprint Planning:** Acceptance criteria defined collaboratively with stakeholders
	- **Feature Development:** Implementation guided by acceptance criteria
	- **Acceptance Testing:** Automated test suite executes against the feature
	- **Reporting:** Test results documented with pass/fail status and notes

- **Testing Methodologies:**

	- **Functional Testing:** Verify that features work as specified
	- **Regression Testing:** Ensure new changes don't break existing functionality
	- **User Journey Testing:** Test complete workflows from user perspective
	- **Edge Case Testing:** Test boundary conditions and error scenarios
	- **Performance Testing:** Verify response times and system performance (<2s for searches)

- **Testing Tools:**

	- **Playright:** Primary end-to-end and acceptance testing framework

		- Cross-browser testing (Chromium, Firefox, WebKit)
		- Headless & headed execution modes
		- Built-in test runner (@playwright/test) with parallel execution support
		- Screenshot & video capture on test failure for debugging
		- Network interception for mocking API responses
		- Accessibility testing via axe-core integration

	- **Comparing Playwright Against Selenium:**

    	- **Waiting mechanism:** Auto-wait built-in vs manual `WebDriverWait` in Selenium
    	- **Speed:** Faster execution via CDP protocol vs Selenium's slower WebDriver protocol
    	- **Test runner:** Built-in `@playwright/test` vs requires separate JUnit/pytest/TestNG setup
    	- **Network mocking:** Native support vs requires BrowserMob Proxy in Selenium
    	- **Browser drivers:** No separate drivers needed vs chromedriver/geckodriver per browser
    	- **Failure debugging:** Auto screenshot, video & trace viewer vs manual implementation in Selenium
    	- **TypeScript support:** First-class support vs limited in Selenium
    	- **Flakiness:** Low (smart waiting) vs high (timing sensitive) in Selenium
    	- **Cross-browser API:** Single unified API vs inconsistent across browsers in Selenium


### What acceptance criteria will you use to validate that you are building "the right thing" from a stakeholder/user perspective?

- **Stakeholder-defined criteria:** Acceptance criteria are defined collaboratively with stakeholders during sprint planning meetings, ensuring alignment with business goals before development begins

- **Requirement traceability:** Each acceptance criterion is directly mapped to a functional requirement gathered from stakeholder meetings, ensuring no requirement is left unverified

- **User story validation:** Criteria are written in user story format ("As a [user], I want [feature], so that [benefit]") reflecting real stakeholder needs discussed in meetings

- **Iterative refinement:** Acceptance criteria are reviewed and updated after each stakeholder meeting to incorporate feedback and changing requirements


## Data Strategy

Our project will use **fully synthetic data** for testing. We avoid using real user data due to privacy and ethical concerns, as mentor–mentee platforms may include sensitive personal information such as profiles, schedules, and interactions. 

We do not consider this a limitation, since from a system perspective, test data primarily acts as structured input to exercise functionality. Whether a mentor has 1 skill or 50, or whether a mentee searches for a specific topic, does not affect system correctness. However, to ensure meaningful testing, our synthetic data will still reflect realistic usage patterns.

---

### Data Population & Accumulation

We will generate synthetic data for:
- mentors and mentees,
- skills and expertise areas,
- biographies and interests,
- availability slots,
- bookings (various states),
- reviews and ratings.

---

### Methodologies

We will use the following methodologies:

- **Scenario-Based Generation:**  
  Data is created around realistic user flows (searching mentors, booking sessions, reviewing mentors).

- **Relational Consistency Modeling:**  
  All data respects relationships (e.g., bookings reference valid users and availability).

- **Domain-Constrained Randomization:**  
  Random data is limited to realistic domains (e.g., predefined skills in database, working hours, rating distributions).

- **Edge Case Injection:**  
  Includes cases such as empty profiles, no availability, fully booked mentors, and extreme ratings.

- **Lifecycle-Based Modeling:**  
  Data represents different stages (new users, active bookings, completed sessions).

- **Reproducible Generation:**  
  Seeded scripts ensure datasets can be recreated for consistent testing.

---

### Validation Strategy

We will validate the test data in two ways: technical correctness and realistic structure.

For technical correctness, we will check that:

- required fields are filled,
- user roles are valid,
- mentor and mentee profiles are correctly linked to users,
- availability slots have valid start and end times,
- bookings reference valid users and slots,
- unavailable or already-booked slots cannot be booked again,
- ratings stay within the allowed range.

For realism, we will check that:

- mentor skills match their biographies,
- mentee interests are plausible,
- availability slots resemble real work hours,
- ratings and reviews are not all perfect,
- the dataset includes both new and experienced mentors,
- the dataset includes incomplete, hidden, or low-activity profiles for edge-case testing.

---

### Summary

We use **fully synthetic but realistic data** to avoid ethical concerns while still enabling effective testing. By combining structured generation, realistic constraints, and validation, the dataset supports both functional correctness and realistic usage scenarios.

## Example Acceptance Tests

## 1) Acceptance Test — Authentication & Onboarding

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Authentication & Onboarding |
| **Name** | New User Registers, Completes Profile Onboarding, and Accesses the Platform |
| **Id** | AT-001 |
| **Description** | Validates that a brand-new guest can create an account with a unique email and strong password, is guided through a step-by-step onboarding wizard to set up their profile (name, role, bio, skills, username), and is then granted access to the main dashboard. Additionally, validates that a returning user can log in, log out, and that the system enforces role immutability and rejects banned users. This test ensures the platform delivers a seamless first-time experience while enforcing all registration, security, and onboarding requirements defined in the SRS. |
| **Prerequisite** | 1. The system is running (web frontend + backend API + database). <br> 2. No existing account uses the email `alice.newuser@university.edu`. <br> 3. At least one skill (e.g., "Python") exists in the skill catalog. <br> 4. An admin account is available for the ban-verification sub-scenario. |

---

### Part A — Registration (Guest → Authenticated User)

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As a Guest, open the application root URL (`/`). | The system displays the landing page. The top navigation bar shows an **"UnauthorizedHeader"** with links to 'Login' and 'Register'. The guest is **not** redirected to `/dashboard` (Req: 1.1.1.1.1, 1.1.1.1.2). | | |
| 2 | Click the **'Register'** link or navigate directly to `/register`. | The system displays the registration form with the heading "Create your account" containing fields: **Email**, **Password**, **Confirm password**, a **Terms of Service** checkbox, and a **'Create Account'** button (Req: 1.1.2.1). | | |
| 3 | Leave all fields empty and click the **'Create Account'** button. | The system does **not** submit the form. Inline validation errors appear below the Email ("Email is required"), Password ("Password is required"), and Confirm password ("Please confirm your password") fields, plus a terms error. No network request is made (Req: 1.1.13.1). | | |
| 4 | Enter `alice.newuser@university.edu` in the **Email** field, type `short` in the **Password** field, type `short` in the **Confirm password** field, check the **Terms** checkbox, and click **'Create Account'**. | The system rejects the submission and displays a validation error indicating the password must be at least 8 characters. The form is not submitted to the backend (Req: 1.1.2.3). | | |
| 5 | Clear the Password and Confirm password fields. Enter `SecurePass123!` in the **Password** field and `DifferentPass456!` in the **Confirm password** field, and click **'Create Account'**. | The system displays an inline validation error: "Passwords do not match" below the Confirm password field. The form does **not** submit (Req: 1.1.2.3). | | |
| 6 | Correct the **Confirm password** field to `SecurePass123!` so both password fields match, and click **'Create Account'**. | The system submits the registration request. The button text changes to "Creating account..." while the request is in flight. Upon success, the system: <br> 1. Returns an `access_token` and `refresh_token` in the response (Req: 1.2.6.1). <br> 2. Sets HttpOnly auth cookies for the tokens. <br> 3. Auto-generates a `username` from the email prefix (e.g., `alice_newuser`). <br> 4. Creates a Profile record with a `display_name` derived from the email (e.g., "Alice Newuser"). <br> 5. Redirects the user to the `/gettingToKnowYou` onboarding page (Req: 1.1.2.1, 1.1.3.1, 2.3.1). | | Password is stored as a hash, not plaintext (Req: 2.3.1). |
| 7 | Open a second browser tab and attempt to register again with the **same** email `alice.newuser@university.edu`. | The system rejects the registration with a validation error: "A user with this email already exists." The second registration is **not** created (Req: 1.1.2.2, 2.3.2). | | |

---

### Part B — Onboarding Wizard (Profile Setup)

> [!IMPORTANT]
> The user should be at the `/gettingToKnowYou` route after a successful registration from Part A.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 8 | Verify the onboarding page has loaded at `/gettingToKnowYou`. | The system displays a wizard-style interface with a **progress bar** at the top. The first question shown is: **"What's your first name?"** with the clarification text "This will appear on your profile." A **'Continue →'** button and a **'← Back'** button are visible (Req: 1.1.3.1, 1.1.3.2). | | |
| 9 | Leave the first name field empty and click **'Continue →'**. | The system displays an inline error: "First name must be at least 2 characters." The wizard does **not** advance to the next step (Req: 1.1.13.1, 1.1.13.2). | | |
| 10 | Type `Alice` in the first name field and click **'Continue →'**. | The wizard advances. The progress bar updates. The second question is shown: **"What's your last name?"** (Req: 1.1.3.2). | | |
| 11 | Type `Newuser` in the last name field and click **'Continue →'**. | The wizard advances to the third question: **"How will you use Campus Tutor?"** Two large option buttons are shown: **'mentee'** and **'mentor'** (Req: 1.1.1.2.2). | | |
| 12 | Click **'Continue →'** without selecting either option. | The system displays an inline error: "Please select an option." The wizard does not advance (Req: 1.1.13.1). | | |
| 13 | Click the **'mentee'** button to select the Mentee role. | The 'mentee' button becomes visually highlighted (primary color, filled background). The 'mentor' button remains unselected (Req: 1.1.1.2.2). | | |
| 14 | Click **'Continue →'**. | The wizard advances to the fourth question: **"Tell us a bit about yourself."** A textarea is shown with placeholder text "Write a short bio..." (Req: 1.1.3.2). | | |
| 15 | Type `Short` (fewer than 10 characters) and click **'Continue →'**. | The system displays an inline error: "Bio must be at least 10 characters." The wizard does not advance (Req: 1.1.13.1). | | |
| 16 | Clear the bio field and type `I am a computer science student looking for mentorship in Python and algorithms.` Click **'Continue →'**. | The wizard advances to the skills question: **"What topics do you want to learn?"** A **SkillPicker** component is displayed showing available skills from the catalog. Because the user selected 'mentee', the question is specifically about learning topics (Req: 1.1.4.3). | | |
| 17 | Click **'Continue →'** without selecting any skill. | The system displays an inline error: "Please select at least one topic." The wizard does not advance. | | |
| 18 | Select the skill **'Python'** from the skill picker (and optionally additional skills), then click **'Continue →'**. | The wizard advances to the final question: **"Choose a username."** An input field is pre-populated with the email prefix (e.g., `alice_newuser`). Below it, a preview shows: `https://neighborship.app/profiles/alice_newuser` (Req: 1.1.3.1). | | |
| 19 | Clear the username field and type `a` (fewer than 3 characters), then click **'Continue →'** (now labeled **'Finish'**). | The system displays an inline error: "Username must be at least 3 characters." The wizard does not submit (Req: 1.1.13.2). | | |
| 20 | Clear the username field and type `alice@invalid!` (contains special characters), then click **'Finish'**. | The system displays an inline error: "Username can only contain letters, numbers, underscores, and hyphens." The wizard does not submit (Req: 1.1.13.2). | | |
| 21 | Clear the username field and type `alice_newuser`, then click **'Finish'**. | The system sequentially: <br> 1. Calls `PATCH /api/auth/me/role/` to set `app_usage_mode` to `MENTEE` (Req: 1.1.1.2.2). <br> 2. Calls `PATCH /api/profiles/me/` to update `display_name` to "Alice Newuser", `bio`, and `skills` (Req: 1.1.3.2, 1.1.3.5). <br> 3. Calls `PATCH /api/profiles/me/username/` to set the username (Req: 1.1.3.1). <br> 4. Redirects the user to `/dashboard`. <br> The button shows "Saving..." during submission (Req: 1.1.13.1). | | |
| 22 | Verify the `/dashboard` page has loaded. | The system displays the main authorized layout with the **AuthorizedHeader** navigation bar. The user's avatar/initials and the dashboard content are visible. The user has completed onboarding successfully (Req: 1.1.10.1, 1.2.4.1). | | |

---

### Part C — Login & Session Management (Returning User)

> [!IMPORTANT]
> Prerequisite: The user `alice.newuser@university.edu` exists with password `SecurePass123!`, role `MENTEE`, and has completed onboarding.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 23 | Log out from the current session by triggering the logout action. | The system: <br> 1. Blacklists the current refresh token on the backend (HTTP 205). <br> 2. Clears auth cookies from the browser. <br> 3. Removes the stored user from local storage. <br> 4. Redirects the user to `/login` (Req: 1.1.2.4). | | |
| 24 | While logged out, attempt to navigate directly to `/dashboard` by typing the URL in the address bar. | The system **redirects** the user to `/login` because no stored user/token is present. The dashboard content is not accessible to unauthenticated users (Req: 1.2.7.2). | | |
| 25 | On the `/login` page, verify the form structure. | The system displays a card with the title "Login to your account", an **Email** input, a **Password** input, a **'Sign in'** button, a 'Continue with Google' OAuth button, and a "No account yet? Sign up free" link (Req: 1.1.2.4, 1.1.2.5). | | |
| 26 | Enter `wrong@university.edu` in the **Email** field and `SecurePass123!` in the **Password** field, then click **'Sign in'**. | The system displays an error message: "Invalid email or password." The user is **not** authenticated (Req: 1.1.2.4, 1.1.13.1). | | |
| 27 | Correct the email to `alice.newuser@university.edu` but enter the wrong password `WrongPassword!`, then click **'Sign in'**. | The system displays an error message: "Invalid email or password." The user is **not** authenticated. The system does not reveal whether the email or password was incorrect (Req: 1.1.2.4). | | |
| 28 | Enter the correct password `SecurePass123!` and click **'Sign in'**. | The system: <br> 1. Returns `access_token` and `refresh_token` (Req: 1.2.6.1). <br> 2. Sets HttpOnly auth cookies. <br> 3. The button shows "Signing in..." during the request. <br> 4. Redirects the user directly to `/dashboard` (since `app_usage_mode` is already set, the onboarding page is skipped) (Req: 1.1.2.4, 1.1.10.1). | | |
| 29 | On the dashboard, verify the account context by calling `GET /api/auth/me/`. | The response includes: `id`, `email` (`alice.newuser@university.edu`), `username` (`alice_newuser`), `role` (`USER`), `app_usage_mode` (`MENTEE`), `is_active` (`true`), and `created_at` timestamp (Req: 1.1.10.1, 2.5.2). | | |

---

### Part D — Role Immutability

> [!IMPORTANT]
> The user `alice.newuser@university.edu` is logged in with `app_usage_mode = MENTEE`.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 30 | As Alice (a Mentee), attempt to change role to Mentor by sending `PATCH /api/auth/me/role/` with `{"app_usage_mode": "MENTOR"}`. | The system rejects the request with a **400 Bad Request** and error message: "Account role is immutable. Create a separate account to use the other role." The `app_usage_mode` remains `MENTEE` (Req: 1.1.1.2.2). | | This enforces the one-role-per-account policy. |
| 31 | Send the same `PATCH` request but with `{"app_usage_mode": "MENTEE"}` (the current role). | The system accepts the request with **200 OK** and returns the user object unchanged. Setting the same role is idempotent (Req: 1.1.1.2.2). | | |

---

### Part E — Banned User Rejection

> [!IMPORTANT]
> Prerequisite: An admin bans the account `alice.newuser@university.edu` via `PUT /api/auth/admin/users/` or the admin panel.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 32 | As an Admin, ban Alice's account by setting `is_banned = true`. | The admin action succeeds. Alice's `is_banned` field is now `true` in the database (Req: 1.1.1.3.1, 1.2.6.4). | | |
| 33 | As Alice (using her existing tokens), attempt to call `GET /api/auth/me/`. | The system returns **403 Forbidden** because the `IsNotBanned` permission check blocks the request (Req: 1.2.6.5). | | |
| 34 | As Alice, attempt to refresh the access token by calling `POST /api/auth/token/refresh/` with a valid refresh token. | The system returns **403 Forbidden** with message: "This account has been banned." The `BannedAwareTokenRefreshSerializer` blocks token refresh for banned users (Req: 1.2.6.2, 1.2.6.5). | | |
| 35 | Clear Alice's local tokens/cookies and attempt a fresh login at `/login` with the correct email and password. | The system rejects the login with the error: "This account is banned." No tokens are issued. The user cannot access any authenticated route (Req: 1.2.6.5). | | |

---

### Traceability Matrix

| Requirement ID | Requirement Summary | Covered in Step(s) |
|---|---|---|
| 1.1.1.1 | Three user types (guests, users, admins) | 1, 32 |
| 1.1.1.1.1 | Guests cannot initiate communication | 1 |
| 1.1.1.1.2 | Guests can register | 2, 6 |
| 1.1.1.2.1 | Users authenticate with email and password | 28 |
| 1.1.1.2.2 | One role per account (Mentor or Mentee) | 13, 21, 30, 31 |
| 1.1.1.3.1 | Admins manage user accounts | 32 |
| 1.1.2.1 | Sign up with email and password | 2, 6 |
| 1.1.2.2 | Email uniqueness | 7 |
| 1.1.2.3 | Password minimum safety criteria | 4, 5 |
| 1.1.2.4 | Login and logout | 23, 25, 28 |
| 1.1.2.5 | Third-party OAuth support | 25 |
| 1.1.3.1 | Users have profile pages | 6, 18, 22 |
| 1.1.3.2 | Profile description/about section | 8, 10, 11, 14, 16, 21 |
| 1.1.3.5 | Users can edit profile information | 21 |
| 1.1.4.3 | Skills/topics as metadata | 16, 18 |
| 1.1.10.1 | Retrieve current account context | 22, 29 |
| 1.1.13.1 | Clear success/failure notifications | 3, 9, 12, 15, 21, 26 |
| 1.1.13.2 | Stricter form validation | 9, 19, 20 |
| 1.2.4.1 | Web application interface | 22 |
| 1.2.6.1 | Access and refresh tokens upon auth | 6, 28 |
| 1.2.6.2 | Refresh expired tokens | 34 |
| 1.2.6.4 | Account-level moderation (ban/suspend) | 32 |
| 1.2.6.5 | Banned users blocked from interactions | 33, 34, 35 |
| 1.2.7.2 | Authorization on protected endpoints | 24, 33 |
| 2.3.1 | Passwords stored as hashes | 6 |
| 2.3.2 | One email per account | 7 |
| 2.5.2 | Auditable timestamps on entities | 29 |



## 2) Acceptance Test — Notifications: Checking and marking real-time alerts.

**Acceptance Test Details:**
* **Feature/Epic:** Notifications: Checking and marking real-time alerts
* **Name:** Mentor reviews a new mentorship request alert and clears it after checking
* **Id:** AT-002
* **Description:** This test verifies that a mentor can notice a newly arrived alert for an important mentorship event, review it quickly, continue to the related workflow, and keep a readable history after the alert is checked. This confirms the notification flow supports timely mentor response and reduces the risk of missed requests.
* **Prerequisite:** A registered user with a `Mentor` role is logged in on the mobile app, has no unread notifications, has at least one older read notification in history, and a `Mentee` account is ready to submit a new mentorship request to that mentor.

**Test Steps:**

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As a Mentor, remain signed in on any app page while the Mentee submits a new mentorship request to you from another account. | The system should show a notification bell badge with `1` unread alert shortly after the request is submitted, without requiring the mentor to sign in again or restart the app (Req: real-time alert delivery for a new mentorship request). |  |  |
| 2 | As a Mentor, tap the notification bell. | The system should open the `/notifications` screen and show the mentor's notifications only. The new mentorship request alert should appear before older read items because unread alerts are prioritized (Req: authenticated notification access, unread-first ordering, recent notification history). |  |  |
| 3 | As a Mentor, review the first notification item in the list. | The system should show a clear request-related title and message, display the item as unread, and provide an obvious next action such as `View details` so the mentor understands what happened and what to do next (Req: meaningful and actionable notification content). |  |  |
| 4 | As a Mentor, tap the new mentorship request notification. | The system should open the `Connections` area so the mentor can review the incoming request, and it should mark the notification as read as part of checking it (Req: checking a notification marks it as read and opens the related workflow). |  |  |
| 5 | As a Mentor, return to the `/notifications` screen. | The system should keep the same notification in recent history, but it should now appear as read and no longer count toward unread alerts (Req: read-state persistence and read history retention). |  |  |
| 6 | As a Mentor, wait for the normal refresh cycle or revisit the notifications screen after navigating away and back. | The system should keep the notification in the read state and should not show it as unread again unless a new event occurs (Req: stable persistence of notification status across refreshes). |  |  |

## 3) Acceptance Test — Meeting Session Management: Viewing, rescheduling, and canceling sessions.

**Acceptance Test Details:**
* **Feature/Epic:** Meeting Session Management
* **Name:** Participants Keep a Shared, Accurate Schedule When a Session Is Viewed, Rescheduled, and Canceled
* **Id:** AT-003
* **Description:** This test verifies that mentor and mentee can rely on the platform as the source of truth for upcoming mentorship sessions when plans change. It confirms that users can view their sessions from the calendar, reschedule to a valid mentor availability slot, receive relevant notifications, and cancel the session without leaving stale bookings behind.
* **Prerequisite:** The test prepares a Mentor, a Mentee, and an unrelated Mentee through API setup. It also creates mentor availability slots, sends mentorship requests, and accepts the required requests through API calls before the browser flow starts. The main test session is scheduled for **June 3, 2026, 14:00-15:00**. The mentor also has an available future slot on **June 5, 2026, 10:00-11:00**, and another already-booked slot that must not be selectable during rescheduling.


**Test Steps:**

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As a Mentee, click the `Schedule` navigation item and open the calendar view. | The system should show the mentee’s upcoming mentorship session with the mentor name, session date, start time, end time, and current scheduled status. The system should show only sessions involving this mentee. (Req: 1.1.8.2, 1.2.7.2) | | |
| 2 | As a Mentee, click the mentor profile link from the schedule row for the June 3, 2026, 14:00-15:00 session. | The system should open the mentor’s profile page so the mentee can review mentor context before changing the session. (Req: 1.1.8.5, 1.1.3.1) | | |
| 3 | As a Mentee, navigate to the Dashboard, open the session card for the mentor, and click `Manage Session`, then click `Reschedule`. | The system should open the session management dialog and show valid future availability slots for the same mentor, including June 5, 2026, 10:00-11:00. Already-booked or unavailable slots should not be selectable. (Req: 1.1.8.3, 1.1.12.3) | | |
| 4 | As a Mentee, select June 5, 2026, 10:00-11:00 and confirm the reschedule. | The system should successfully reschedule the session, show a clear success notification, update the mentee calendar to the new date and time, free the old slot, book the new slot, and keep the already-booked slot unavailable. (Req: 1.1.8.3, 1.1.11.3, 1.1.12.5, 1.1.13.1) | | |
| 5 | As a Mentee, return to the Schedule page and inspect the updated calendar. | The system should show the session on June 5, 2026, 10:00-11:00. Filtering/selecting the June 5 calendar date should still show the same updated session. (Req: 1.1.8.2, 1.1.8.3) | | |
| 6 | As a Mentor, open notifications after the mentee reschedules the session. | The system should notify the mentor that the affected session was rescheduled, and the notification should be delivered only to users directly involved in the session. (Req: 1.1.7.1, 1.1.7.2) | | |
| 7 | As a Mentor, click the `Schedule` navigation item and open the calendar view. | The system should show the same session at June 5, 2026, 10:00-11:00 in the mentor’s calendar, matching the mentee’s updated session details. (Req: 1.1.8.2, 1.1.8.3) | | |
| 8 | As a Mentor, navigate to the Dashboard, open the session card for the mentee, click `Manage Session`, and then click `Cancel Session`. | The system should cancel the upcoming mentorship session from the dashboard session management dialog and show a clear success notification. (Req: 1.1.8.4, 1.1.13.1) | | |
| 9 | Verify the canceled session state. | The system should mark the session as canceled, release the booked slot, and prevent further reschedule or cancel actions on that canceled session. (Req: 1.1.8.4, 1.1.12.4, 1.1.13.1) | | |
| 10 | As a Mentee, refresh the calendar and open notifications. | The system should no longer show the session in the mentee’s upcoming schedule. The test verifies through the API that the session exists under canceled sessions with status `CANCELED`, and confirms that unrelated users do not receive a notification for this session. (Req: 1.1.7.1, 1.1.7.2, 1.1.8.2, 1.1.8.4) | | |

## 4) Availability & Booking

**Feature/Epic:** Availability & Booking: Slot management and booking workflows, including conflict resolution

**Name:** Mentor Publishes Availability and Mentee Books Through Request Acceptance

**Id:** AT-004

**Description:** This test validates the end-to-end availability and booking workflow from both sides of the platform. It confirms that a mentor can publish availability from the profile calendar, that a mentee can discover the mentor and send a mentorship request for an available slot, and that accepting the request creates the expected match, booked slot, and upcoming session. It also verifies important business rules such as overlap prevention, past-date rejection, duplicate pending request prevention, and allowing another mentee to request a different available slot.

**Prerequisite:**
- The test prepares a Mentor user and two Mentee users through API setup.
- The Mentor profile is visible and has the skills: "Machine Learning", "Python/Django", and "Testing".
- The primary Mentee has the skill "Machine Learning".
- No availability slots exist yet for the Mentor at the beginning of the test.
- No prior mentorship requests or sessions exist between the prepared users.
- The test uses May 10, 2026 as the future availability date and April 10, 2026 as a past date for validation.

**Test Steps:**

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As the Mentor, log in and open the Mentor’s own profile page. | The availability calendar should show the owner empty-state text: `Click any empty slot to mark yourself as available.` No `Available` slots should be shown. The API should also return an empty availability slot list. | | Validates that a newly prepared mentor starts with a clean availability state. |
| 2 | As the Mentor, click the calendar cell for May 10, 2026, 14:00-15:00. | The system should create the slot, show a `Slot added` success message, and display one `Available` slot on the calendar. The API should confirm that the slot exists with status `AVAILABLE`. | | Slot creation is performed by clicking an empty calendar cell because the web UI does not have a separate `Add Slot` form. |
| 3 | Attempt to create an overlapping slot for May 10, 2026, 14:30-15:30 through the availability API. | The API should reject the overlapping slot with a validation error. The Mentor’s availability list should remain unchanged with only one slot. | | Overlap validation is verified through API because the web calendar does not support arbitrary start/end time entry. |
| 4 | As the Mentor, click the adjacent calendar cell for May 10, 2026, 15:00-16:00. | The second slot should be created successfully. The calendar should now show two consecutive non-overlapping `Available` slots, and the API should confirm that both slots have status `AVAILABLE`. | | Confirms consecutive slots with exact boundary times are accepted. |
| 5 | Attempt to create a past slot for April 10, 2026, 10:00-11:00 through the availability API. | The API should reject the past-date slot with a validation error. No April 10 slot should be created. | | Past-date validation is verified through API because the web calendar does not expose past-date slot creation in this flow. |
| 6 | Switch to the Mentee session. Open the Discover page, filter by the `Machine Learning` skill, and search for the Mentor’s display name. | The Discover page should show the prepared Mentor in the results. The Mentee should be able to open the Mentor profile using the `View Profile` button. | | Validates mentor discovery by skill filtering and search. |
| 7 | Click the `View Profile` button on the Mentor’s profile card. | The Mentor profile detail page should load and show the availability calendar text `Green slots are available to book.` The page should show two bookable slots with enabled `Book` actions. | | Validates that available Mentor slots are surfaced to the Mentee. |
| 8 | Verify that the rejected past-date slot is not available for booking. | The past-date slot should not appear as a bookable slot because the API rejected its creation earlier. Only the two valid future slots should be bookable. | | Validates that past slots cannot enter the booking flow. |
| 9 | Click the `Book` button on the first available slot. | A `Send Mentorship Request` modal should appear with an optional `Cover Letter` field and a `Send Request` button. | | Validates that the booking request flow starts from an available slot. |
| 10 | Leave the Cover Letter field empty and click `Send Request`. | The system should accept the request, show a `Request sent!` success message, and create a pending mentorship request for the first slot. The API should confirm status `PENDING`, the selected slot id, and an empty cover letter. | | Validates that the cover letter is optional. |
| 11 | Attempt to send another pending request to the same Mentor for the second slot. | The API should reject the duplicate request. When the Mentee returns to the Mentor profile, no additional `Book` buttons should be available and the profile should show the slot/request state as `Requested`. | | Validates one active pending request per mentee per mentor. |
| 12 | As the Mentee, open the Dashboard and inspect the sent requests section. | The Dashboard should show the pending request in the `Sent Requests` section with the Mentor’s display name and status `PENDING`. | | Confirms the Mentee can track the pending request after submission. |
| 13 | Switch to the Mentor session, open the Dashboard, and inspect incoming requests. | The Dashboard should show an incoming request from the Mentee with an `Accept` action. | | Validates that mentors can see and act on incoming mentorship requests. |
| 14 | As the Mentor, click `Accept` on the incoming request. | The system should show `Request accepted`, and the API should confirm that the request status changed to `ACCEPTED`. | | Validates mentor acceptance of the booking request. |
| 15 | Verify the accepted request effects. | The API should confirm that an active match exists, the first slot status is `BOOKED`, and an upcoming session exists for the Mentee with this Mentor. | | Validates that accepting a request creates the match, books the slot, and creates the session. |
| 16 | Switch back to the Mentee session and open the Dashboard. | The Dashboard should show an upcoming session with the Mentor. | | Confirms the accepted booking is visible to the Mentee as an upcoming session. |
| 17 | As another Mentee, send a request for the second available slot. | The API should accept the request with status code `201`, proving that a different Mentee can request a different available slot from the same Mentor after the first slot is booked. | | Validates that booking one slot does not block unrelated mentees from requesting other available slots. |

## 5) Messaging
**Feature/Epic:** Messaging: In-app conversation management and moderation (reporting)

**Name:** Matched Mentor and Mentee Exchange Messages in a Private Conversation and Mentee Successfully Reports an Abusive Message

**Id:** AT-005

**Description:** This test validates that the in-app messaging system serves its core business purpose: enabling trusted, private communication exclusively between users who have an active mentorship relationship, while providing a safe reporting mechanism to protect users from harassment or abuse. It confirms that unmatched users cannot initiate conversations, message history is persisted and accessible, and that a reported message is flagged for moderation — upholding the platform's commitment to a safe mentoring environment.

**Prerequisite:**
- A confirmed mentorship match exists between Mentor user "dr_ayse" (role: MENTOR) and Mentee user "cem_mentee" (role: MENTEE) — their mentorship request has been ACCEPTED and a session is in CONFIRMED state
- A third user "unrelated_user" (role: MENTEE) exists but has NO mentorship relationship with "dr_ayse"
- All three users are registered and active
- No prior messages exist between any of these users

**Test Steps:**

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As "cem_mentee", navigate to the "Messages" or "Inbox" page by clicking the messages icon in the main navigation bar. | The Messages page loads and displays a conversation list panel on the left and an empty chat panel on the right. A conversation thread with "dr_ayse" is visible in the list (automatically created upon match confirmation). An empty state message such as "No messages yet. Say hello!" is shown in the chat panel. | | Validates that matched users have a pre-created conversation thread; no manual initiation needed |
| 2 | Click on the conversation thread with "dr_ayse". | The chat panel opens for the "dr_ayse" conversation. The mentor's name, avatar, and title are shown in the chat header. A message input text box and a "Send" button are visible at the bottom. The conversation body is empty. | | Confirms conversation detail view loads correctly for matched users |
| 3 | Type the message "Hello dr_ayse! Looking forward to our session on May 10." in the message input box. Click the "Send" button. | The system sends the message and it immediately appears in the chat panel as a sent message (right-aligned, with a timestamp). The message input box clears. No page reload occurs. The conversation list on the left updates to show this message as the latest preview. | | Validates core message sending functionality and real-time UI update |
| 4 | Switch to the Mentor session ("dr_ayse"). Navigate to the "Messages" page. | The Messages page loads. The conversation list shows "cem_mentee"'s thread at the top with an unread indicator (bold text or badge). The preview text matches the last message: "Hello dr_ayse! Looking forward to our session on May 10." | | Validates that sent messages are delivered and unread state is surfaced to the recipient |
| 5 | As "dr_ayse", click on the conversation with "cem_mentee". | The chat panel opens showing cem_mentee's message: "Hello dr_ayse! Looking forward to our session on May 10." The unread indicator is cleared. The message is displayed with the correct sender name, avatar, and timestamp. | | Confirms message delivery and read-state management |
| 6 | As "dr_ayse", type "Thank you Cem! I have prepared some Python exercises for you." in the input box and click "Send". | The reply appears immediately in dr_ayse's chat panel as a sent message. The conversation thread is updated. | | Validates mentor can reply within the same conversation thread |
| 7 | Switch back to the "cem_mentee" session. Without refreshing, observe whether the mentor's reply appears. | The mentor's reply "Thank you Cem! I have prepared some Python exercises for you." appears in the chat panel, either in real-time via WebSocket or within the polling interval. The conversation remains in the correct chronological order. | | Validates message delivery to the mentee side; confirms conversation ordering |
| 8 | As "cem_mentee", refresh the browser page (F5) and navigate back to the "dr_ayse" conversation. | The full conversation history is persisted and displayed correctly: cem_mentee's first message followed by dr_ayse's reply, both with accurate timestamps. No messages are lost after page refresh. | | Validates Req: message history persistence; users can access past messages at any time |
| 9 | Switch to the "unrelated_user" session. Navigate to the "Messages" page. | The Messages page loads with an empty conversation list or a list that does NOT include a thread with "dr_ayse". No "New Message" or "Start Conversation" button for arbitrary users is present, or if a user search exists, initiating a conversation with "dr_ayse" is blocked. | | Validates Req: messaging is restricted to matched users only; unmatched users cannot initiate conversations |
| 10 | As "unrelated_user", attempt to directly access the conversation URL for dr_ayse (e.g., `/messages/dr_ayse`) if the URL pattern is guessable. | The system returns a 403 Forbidden response or redirects to the Messages page with an error: "You do not have an active mentorship relationship with this user." No message content from the dr_ayse/cem_mentee conversation is exposed. | | Validates access control enforcement at the route/API level; prevents unauthorized message access |
| 11 | Switch back to "cem_mentee". In the conversation with "dr_ayse", hover over or long-press dr_ayse's message "Thank you Cem!..." to reveal message action options. | A context menu or action toolbar appears with at least the following option: "Report Message" (and optionally "Copy"). The actions are accessible without leaving the conversation view. | | Validates that the reporting affordance is present on received messages per moderation requirements |
| 12 | Click the "Report Message" option on dr_ayse's message. | A moderation report modal/dialog appears with a dropdown or list of report reasons, such as: "Harassment", "Inappropriate content", "Spam", "Other". A free-text "Additional details" field is also visible. A "Submit Report" button and a "Cancel" button are present. | | Validates the reporting workflow initiation and available moderation categories |
| 13 | Select "Inappropriate content" as the report reason. Leave the "Additional details" field empty. Click "Submit Report". | The report is successfully submitted. The modal closes and a confirmation notification displays: "Your report has been submitted. Our moderation team will review it." The conversation and the reported message remain visible and usable — the mentee is not blocked from the conversation during review. | | Validates Req: report can be filed without a mandatory description; user experience is not disrupted post-report |
| 14 | As "cem_mentee", attempt to report the same message a second time. | The "Report Message" option is either disabled on the already-reported message, or clicking it shows: "You have already reported this message." A duplicate report is NOT created. | | Validates idempotency of the report action; prevents spam-reporting |
| 15 | As "cem_mentee", send five more messages in rapid succession to dr_ayse. | All five messages are sent and appear in the conversation in the correct order, without duplication or missing messages. The system handles rapid input gracefully with no errors or dropped messages. | | Validates message ordering and system stability under quick sequential sends |

## 6) Mentorship Requests & Matching

**Feature/Epic:** Mentorship Requests & Matching: Sending, accepting, declining requests, and managing active matches

**Name:** Mentee Sends a Mentorship Request with a Cover Letter, Mentor Accepts It to Form an Active Match, and System Enforces Request Lifecycle Rules

**Id:** AT-006

**Description:** This test validates the mentorship request lifecycle from both the mentee's and mentor's perspectives. It confirms that a mentee can discover a mentor through skill filtering, send a request with a cover letter, track the pending request, and that the mentor can accept the request to create an active match. It also validates duplicate pending request prevention, booked-slot protection, request decline behavior, participant connection visibility, and notification behavior.

**Prerequisite:**
- The test prepares one Mentor user and two Mentee users through API setup.
- The Mentor profile is visible and has the skills: "React", "Python/Django", and "System Design".
- The accepted Mentee has the skills: "React" and "Testing".
- The other Mentee has the skill: "React".
- The Mentor has two available future slots on the same date: 14:00-15:00 and 15:00-16:00.
- No prior mentorship requests or matches exist between the prepared users.

**Test Steps:**

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As the primary Mentee, open the Discover page, filter by the `React` skill, and search for the Mentor’s display name. | The system should display the Mentor’s profile card with the `React` skill and a `View Profile` button. | | Validates mentor discovery through skill filtering and search. |
| 2 | Click the `View Profile` button on the Mentor’s profile card. | The Mentor profile page should load and show the availability calendar text `Green slots are available to book.` | | Validates that the Mentee can open the Mentor profile from discovery. |
| 3 | Click the first available slot’s `Book` button. | A `Send Mentorship Request` modal should appear. | | Validates that request submission starts from an available Mentor slot. |
| 4 | Fill the `Cover Letter` field and click `Send Request`. | The system should show `Request sent!`. The API should confirm that a mentorship request exists with status `PENDING`, the submitted cover letter, and the first slot id. | | Validates successful request submission with a cover letter. |
| 5 | Navigate to the Dashboard and inspect the `Sent Requests` section. | The Dashboard should show the pending request to the Mentor, including the cover letter and status `PENDING`. | | Confirms the Mentee can track the pending request after submission. |
| 6 | Attempt to send a second pending request from the same Mentee to the same Mentor for the second slot through the API. | The API should reject the duplicate request with the message `You already have a pending request with this mentor.` | | Validates the one-pending-request-per-mentor rule. |
| 7 | Switch to the Mentor session and open the Dashboard. | The Dashboard should show the incoming request from the Mentee, including the cover letter, with an `Accept` action. | | Validates that the Mentor receives enough request context to respond. |
| 8 | As the Mentor, click `Accept` on the primary Mentee’s pending request. | The system should show `Request accepted`. The API should confirm that the request status changed to `ACCEPTED`. | | Validates the request acceptance flow. |
| 9 | Verify the accepted request effects. | The API should confirm that an active match exists between the Mentor and primary Mentee, and that the accepted slot status changed to `BOOKED`. | | Validates that acceptance creates a formal active match and locks the selected slot. |
| 10 | Switch back to the primary Mentee session and open the Dashboard. | The Dashboard should show a `Request Accepted` notification containing the Mentor’s display name. | | Validates acceptance notification behavior. |
| 11 | As the primary Mentee, navigate to the Connections page. | The Connections page should show the Mentor under the Mentee’s connections. | | Validates that the accepted match appears for the Mentee. |
| 12 | As the Mentor, navigate to the Connections page. | The Connections page should show the primary Mentee under the Mentor’s mentees. | | Validates that the accepted match appears for the Mentor. |
| 13 | Switch to the other Mentee session and open the Mentor profile. | The API should confirm that the first slot is `BOOKED`, so the other Mentee cannot book the already accepted slot. | | Validates that accepted slots are no longer available to other mentees. |
| 14 | As the other Mentee, send a mentorship request with a cover letter for the second available slot. | The system should accept the request. The API should confirm that the request status is `PENDING` and that it uses the second slot id. | | Validates that another Mentee can still request a different available slot from the same Mentor. |
| 15 | Switch back to the Mentor session and decline the other Mentee’s pending request. | The system should show `Request declined`. The API should confirm that the request status changed to `REJECTED`, no match was created for the other Mentee, and the second slot remains `AVAILABLE`. | | Validates the decline path and confirms declining does not book the slot or create a match. |
| 16 | As the declined Mentee, open the Dashboard and Connections page. | The Dashboard should show a `Request Rejected` notification containing the Mentor’s display name, and the Connections page should not show the Mentor. | | Validates rejection notification behavior and absence of a connection after decline. |
| 17 | Attempt to respond again to the already accepted primary request through the API. | The API should reject the repeated response with the message `Only pending requests can be accepted or rejected.` | | Validates request response idempotency and prevents double-processing. |


## 7) Mentor Discovery

**Acceptance Test Details:**
* **Feature/Epic:** Mentor Discovery
* **Name:** As a Mentee, Find the Right Mentor by Skill, Popularity, Recency, Profile Drill-Down, and Case-Insensitive Search
* **Id:** AT-007
* **Description:** This acceptance test verifies that a mentee can efficiently discover relevant mentors based on learning goals, trust signals, and freshness of mentor supply. It confirms that the mentee can browse the default mentor list, filter mentors by skill, combine multiple skill filters, clear filters, inspect popularity and recency sections, open a mentor profile, return to discovery, and search naturally regardless of input casing.
* **Prerequisite:** The test prepares six active and visible Mentor profiles and one Mentee profile through API setup. The prepared mentors include mentors with the skill `Python/Django`, mentors with other skills such as `React`, `TypeScript`, `Machine Learning`, and `System Design`, and enough data to verify popular and recently added mentor sections. The Mentee is logged in before opening the Discover page.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As a Mentee, open the Discover page. | The system should open the mentor discovery view, show the heading `Discover the Curated Network`, show the `All Mentors` section, and display mentor profile cards that can be browsed without errors. | | Validates that the default discovery page loads. |
| 2 | Verify the default discovery list before applying any filters. | The system should show prepared visible Mentor profiles in the default list. | | Validates default mentor browsing. |
| 3 | Open the skill filter and select `Python/Django`. | The system should show `1 selected skill`, keep mentors with `Python/Django` visible, and hide mentors that do not match the selected skill. The API should confirm that filtered results contain mentors with `Python/Django`. | | Validates skill-based filtering. |
| 4 | Add `Machine Learning` as a second selected skill while keeping `Python/Django` selected. | The system should show `2 selected skills` and keep the active filter context visible. The API should confirm that returned mentors match at least one of the selected skills. | | Validates additive multi-skill filtering. |
| 5 | Clear all selected skill filters. | The system should remove the active filters and return to the broader mentor list without requiring page reload or re-login. | | Validates filter reset. |
| 6 | Inspect the `Popular Mentors` section. | The system should show the `Popular Mentors` section. The API should return popular mentors ordered by rating first and total mentee count as the tie-breaker. | | Validates popularity ordering through the section’s data source. |
| 7 | Compare the popular mentors returned by the API. | Each mentor should have a popularity score ordering consistent with the API rule: higher rating appears first, and if ratings are equal, higher total mentee count appears first. | | Validates popularity ordering consistency. |
| 8 | Inspect the `Recently Joined` section. | The system should show the `Recently Joined` section. The API should return at least one recently added mentor. | | Validates recently joined mentor availability. |
| 9 | Open the top mentor from the recently joined API result and then return to discovery. | The system should open that mentor’s public profile page, showing the mentor name and profile route. Returning back should restore the Discover page and show the `Recently Joined` section again. | | Validates profile drill-down and return-to-discovery behavior. |
| 10 | Search by skill keyword using different casing, such as `pYtHoN`. | The system should return relevant mentors regardless of input case. Results should match by skill, mentor name, or bio text containing the searched keyword case-insensitively, and unrelated mentors should be hidden. | | Validates case-insensitive search behavior. |


## 8) Acceptance Test — Feedback & Reviews

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Feedback & Reviews: Post-session feedback and public profile rating aggregation |
| **Name** | Mentees and Mentors Provide Mutual Feedback After Mentorship Session, and Public Ratings Aggregate Transparently |
| **Id** | AT-008 |
| **Description** | Validates that after a mentorship session concludes, both mentor and mentee can provide confidential feedback and ratings to each other. The feedback is recorded with immutable timestamps and associated with the mentorship relationship. Critically, public ratings only update and become visible after a defined feedback threshold (e.g., 5 reviews) is reached, preserving mentor anonymity early in their journey. This test ensures the platform builds trust through transparent rating aggregation while preventing undue influence from single low/high reviews. |
| **Prerequisite** | 1. The system is running (web frontend + backend API + database). <br> 2. Two accounts exist: one Mentor (`john.mentor@university.edu`) with role `MENTOR` and one Mentee (`alice.mentee@university.edu`) with role `MENTEE`. <br> 3. Both accounts have completed onboarding and have profile information (bio, skills). <br> 4. An active mentorship relationship (Match) exists between John (Mentor) and Alice (Mentee) in the skill "Python" with status `ACCEPTED`. <br> 5. The mentorship session has been scheduled and marked as completed (past end time). <br> 6. John the Mentor currently has 0 to 4 feedback entries (below the threshold of 5). <br> 7. Alice can identify John's profile and the completed session in her dashboard. |

---

### Part A — Mentee Provides Feedback on Mentor

> [!IMPORTANT]
> Prerequisite: Alice (Mentee) is logged in. A completed mentorship session with John (Mentor) is visible on Alice's calendar or in her active matches list.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As Alice (Mentee), navigate to the completed mentorship session in the calendar or matches dashboard. | The system displays the session details: date, time, skill ("Python"), John's name/avatar, and a **'Leave Feedback'** button (or similar call-to-action). The session is marked as `COMPLETED` or past due. No feedback form is visible yet (Req: 1.1.6.1). | | |
| 2 | Click the **'Leave Feedback'** button. | The system opens a feedback form/modal with the following fields: <br> 1. **Rating** — a 5-star selector (1–5 stars, currently unselected). <br> 2. **Comment** — a textarea with placeholder text "Share your experience with this mentor..." (optional field). <br> 3. **Submit Feedback** button and a **Cancel** button. <br> Form title reads: "Feedback for [John]" (Req: 1.1.6.1, 1.1.6.2). | | |
| 3 | Leave all fields empty and click **'Submit Feedback'**. | The system displays an inline validation error: "Please select a rating." The form does **not** submit. The textarea may remain empty (Req: 1.1.13.1, 1.1.13.2). | | |
| 4 | Select **4 stars** as the rating but leave the comment field empty, then click **'Submit Feedback'**. | The system accepts the submission (comment is optional). A success notification appears: "Feedback submitted successfully!" The form closes. The user is returned to the session view or dashboard (Req: 1.1.6.1, 1.1.6.2, 1.1.13.1). | | Feedback with comment is optional per UX design. |
| 5 | Verify the feedback submission by calling `GET /api/mentorship/matches/{match_id}/feedback/me/` (from Alice's perspective). | The API returns Alice's feedback object: <br> `{ "id": <id>, "match": <match_id>, "from_user": <alice_id>, "to_user": <john_id>, "rating": 4, "comment": "", "created_at": "<ISO-8601-timestamp>", "updated_at": "<ISO-8601-timestamp>" }` <br> The `created_at` and `updated_at` fields are properly formatted ISO 8601 dates (Req: 1.1.6.2, 2.5.2). | | Timestamps are immutable and auditable. |

---

### Part B — Mentor Provides Feedback on Mentee

> [!IMPORTANT]
> Prerequisite: John (Mentor) is logged in. The completed session with Alice is visible on John's calendar or matches list. Alice has already submitted feedback (Part A is complete).

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 6 | As John (Mentor), navigate to the completed session in the calendar or matches dashboard. | The system displays the session details: date, time, skill, Alice's name/avatar, and a **'Leave Feedback'** button. No feedback form is visible yet. The system may optionally show a notification (e.g., "Alice has left feedback for you") but does not reveal the rating or comment (Req: 1.1.6.1, 1.1.6.2). | | |
| 7 | Click the **'Leave Feedback'** button. | The system opens a feedback form identical in structure to Part A, Step 2. Title reads: "Feedback for [Alice]" (Req: 1.1.6.1). | | |
| 8 | Select **5 stars** and enter the comment: `"Alice was very engaged and asked excellent questions. Great mentee!"` Then click **'Submit Feedback'**. | The system accepts the submission. A success notification appears: "Feedback submitted successfully!" The form closes. John is returned to the session view or dashboard (Req: 1.1.6.1, 1.1.6.2, 1.1.13.1). | | |
| 9 | Verify the feedback submission by calling `GET /api/mentorship/matches/{match_id}/feedback/me/` (from John's perspective). | The API returns John's feedback object: <br> `{ "id": <id>, "match": <match_id>, "from_user": <john_id>, "to_user": <alice_id>, "rating": 5, "comment": "Alice was very engaged...", "created_at": "<ISO-8601-timestamp>", "updated_at": "<ISO-8601-timestamp>" }` <br> Timestamps are present and immutable (Req: 1.1.6.2, 2.5.2). | | |

---

### Part C — Feedback Association & Relationship Integrity

> [!IMPORTANT]
> Both Alice and John have submitted feedback (Parts A & B complete). Verify that feedback is correctly associated with the mentorship relationship.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 10 | As John (Mentor), call `GET /api/mentorship/matches/{match_id}/feedback/` to retrieve all feedback on the match. | The system returns an array with two feedback objects: <br> 1. Alice's feedback (from_user: alice_id, to_user: john_id, rating: 4, comment: "") <br> 2. John's feedback (from_user: john_id, to_user: alice_id, rating: 5, comment: "Alice was very...") <br> Both are correctly associated with the match. Neither John nor Alice can see the other's feedback yet (if privacy is enforced) OR both can see each other's feedback (if bilateral feedback is visible in the relationship). System design determines this. | | System design will specify bilateral visibility rules. |
| 11 | As Alice, call `GET /api/profiles/{john_id}/` to fetch John's public profile. | John's public profile is returned. The profile includes a field `average_rating` or `public_rating`. Since John has only 1-2 feedback entries (below the threshold of 5), the public rating field is **null, hidden, or explicitly shows "Not enough ratings yet."** (Req: 1.1.6.3). | | Public rating is hidden until threshold is reached. |
| 12 | Verify that the feedback record cannot be modified. As John, attempt to call `PATCH /api/mentorship/feedback/{feedback_id}/` with updated comment `"Actually, I meant the opposite..."` | The system returns **405 Method Not Allowed** or **400 Bad Request** with error message: "Feedback cannot be edited after submission." The feedback remains unchanged (Req: 2.5.2 — immutable audit trail). | | Feedback immutability ensures data integrity. |

---

### Part D — Rating Threshold & Public Rating Aggregation

> [!IMPORTANT]
> Prerequisite: John (Mentor) currently has between 1 and 4 feedback entries from different mentees. Alice's feedback is one of them. We will now add feedback from 4 more mentees to reach the threshold of 5.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 13 | Simulate or create 4 additional completed mentorship sessions between John and 4 different mentees (Bob, Carol, David, Eve). Each mentee submits feedback as follows: <br> - Bob: 5 stars, "Excellent mentor!" <br> - Carol: 4 stars, "Very helpful." <br> - David: 5 stars, "Highly recommend." <br> - Eve: 4 stars, "Good, but could be clearer." | The system accepts all 4 feedback submissions. Each mentee receives a success notification. The feedback records are created with timestamps. John now has a total of 5 feedback entries (Alice 4-star + Bob 5-star + Carol 4-star + David 5-star + Eve 4-star). | | Threshold-crossing moment is about to occur. |
| 14 | Before the 5th feedback is counted, as Alice, call `GET /api/profiles/{john_id}/` to fetch John's public profile. | John's public profile returns `average_rating: null` or displays "Not enough ratings yet" (Req: 1.1.6.3). The profile is otherwise complete (bio, skills, etc.). | | Threshold not yet triggered. |
| 15 | The system processes the 5th feedback submission and triggers an aggregation job (or real-time update). Call `GET /api/profiles/{john_id}/` again to fetch the updated profile. | John's public profile now includes `average_rating: 4.4` (calculated as (4 + 5 + 4 + 5 + 4) / 5 = 4.4 stars). The rating is visible on John's profile card in the Mentor Discovery search results and on John's full profile page (Req: 1.1.6.3). | | Aggregation occurs atomically once threshold is reached. |
| 16 | As a Guest (unauthenticated user), navigate to John's public profile page or perform a mentor discovery search. | The system displays John's profile with the public `average_rating: 4.4` prominently visible (e.g., "⭐ 4.4 (5 reviews)"). The rating is not hidden from guests (Req: 1.1.6.3, 1.2.1.2, 1.2.1.3). | | Public ratings boost discoverability. |
| 17 | As John (Mentor), call `GET /api/mentorship/feedback/me/received/` to view all feedback received. | The system returns an array of all 5 feedback objects with details: each from_user, rating, comment, and created_at timestamp. John can see a detailed review history (Req: 1.1.6.2, 2.5.2). | | Mentors have full access to their feedback data. |

---

### Part E — Feedback Visibility & Privacy

> [!IMPORTANT]
> The threshold has been crossed and John's public rating is now visible. Verify privacy constraints.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 18 | As Alice, navigate to John's profile page (as a logged-in mentee). | The system displays John's profile with the public `average_rating: 4.4` visible. Alice can also see an indicator or link stating "You've rated this mentor" or "Your feedback is pending review" (optional UX). Alice cannot see the detailed feedback from other mentees (Bob, Carol, David, Eve) or their ratings—only the aggregate public rating (Req: 1.1.6.3, 2.2.1). | | Individual feedback remains private. |
| 19 | As Alice, call `GET /api/mentorship/feedback/{alice_feedback_id}/` using her own feedback ID. | The system returns Alice's feedback object (her 4-star rating and comment). Alice can retrieve her own feedback. (Req: 1.1.6.2). | | Users can view their own feedback. |
| 20 | As Alice, attempt to call `GET /api/mentorship/feedback/{bob_feedback_id}/` (Bob's feedback ID) without authorization. | The system returns **403 Forbidden** with error message: "You do not have permission to view this feedback." Alice's request is blocked. Only the mentor (John) and the mentee (Bob) can view that specific feedback (Req: 1.1.6.2, 2.2.1, 1.2.7.2). | | Feedback access is strictly controlled. |
| 21 | As an Admin, attempt to call `GET /api/mentorship/feedback/{bob_feedback_id}/`. | The system returns **403 Forbidden**. Admins **cannot** read private feedback by default unless specifically authorized via a report workflow (Req: 1.1.3.3, 1.2.2.2). | | Admin access is restricted per privacy policy. |

---

### Part F — Edge Cases & Error Handling

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 22 | As Alice, attempt to submit feedback on a mentorship session that has **not** yet occurred (future session). | The system rejects the request with **400 Bad Request** and error message: "Feedback can only be provided after the session has ended." Alice cannot leave feedback on future or ongoing sessions (Req: 1.1.6.1). | | Prevents premature feedback. |
| 23 | As Alice, attempt to submit feedback on the same completed session **twice**. After the first feedback in Part A, attempt to submit a second feedback. | The system returns **400 Bad Request** or **409 Conflict** with error message: "You have already provided feedback on this session. Feedback cannot be modified or duplicated." Only one feedback per user per session is allowed (Req: 2.5.3). | | Prevents duplicate feedback. |
| 24 | As Alice, attempt to provide feedback on a session with a mentor she has **not** been matched with. | The system returns **403 Forbidden** with error message: "You do not have permission to provide feedback on this session." Only the mentor and mentee involved in the session can provide feedback (Req: 1.1.6.2). | | Authorization prevents cross-relationship feedback. |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.1.6.1 | The system shall allow mentors and mentees to provide feedback to each other after an interaction. | A1-A4, B6-B8, F22 | Full |
| 1.1.6.2 | Feedback shall be associated with the relevant mentorship relationship. | A5, B9, C10, E17, E19, F24 | Full |
| 1.1.6.3 | The system shall update and display a mentor's average public rating only after receiving a defined threshold of new feedback entries (e.g., every 5 reviews) to preserve user anonymity. | D14, D15, D16, D17 | Full |
| 1.1.13.1 | The system shall provide clear success and failure notifications for all key actions, such as form errors. | A4, B8, D13 | Full |
| 1.1.13.2 | The system shall enforce stricter validation on all forms to prevent the use of special characters in name fields. | A3 (validation) | Partial |
| 1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. | E20-E21, F24 | Full |
| 2.2.1 | Private messages shall not be publicly visible. | E18, E20 | Full |
| 2.5.2 | Core entities shall include auditable timestamps. | A5, B9, C10, D17 | Full |
| 2.5.3 | The system shall enforce data integrity constraints to prevent duplicate or conflicting lifecycle records. | F23 | Full |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:

1. **Builds Mutual Trust** — Mentors and mentees can transparently exchange feedback and ratings after each session.
2. **Protects Early Mentors** — Public ratings only become visible after a threshold (e.g., 5 reviews), preventing low ratings from discouraging new mentors early on.
3. **Ensures Privacy** — Individual feedback remains confidential between the mentor and mentee; guests and other users see only the aggregate public rating.
4. **Supports Data Integrity** — Feedback is immutable, timestamped, and strictly associated with the mentorship relationship.
5. **Prevents Abuse** — Validation prevents duplicate feedback, premature feedback, and unauthorized feedback access.



## Individual Contributions
### İnan Kazancı
- Wrote Acceptance test 2 and decided on data strategy with Ebubekir.

### Ebubekir Sıddık Erden
- Wrote Acceptance test 3 and decided on data strategy with İnan

### Turgut Gürel
- Wrote Acceptance test 4 and decided on acceptance test strategy with Enes.

### Enes Öztürk
- Wrote Acceptance test 5 and decided on acceptance test strategy with Turgut.

### Göksel Deniz Çelik
- Wrote Acceptance test 6 and review requirements with Barkın.

### Mehmet Ali Özdemir
- Wrote Acceptance test 1 and review other tasks.

### Barkın Akkol
- Wrote Acceptance test 7 and review requirements with Göksel.

### Mehmet Emin Algül
- Wrote Acceptance test 8.