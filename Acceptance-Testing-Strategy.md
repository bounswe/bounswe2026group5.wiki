## Requirements Review

## Acceptance Testing Strategy

### How will you structure your acceptance tests?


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

## 5) Acceptance Test — Meeting Session Management: Viewing, rescheduling, and canceling sessions.

**Acceptance Test Details:**
* **Feature/Epic:** Meeting Session Management
* **Name:** Participants Keep a Shared, Accurate Schedule When a Session Is Viewed, Rescheduled, and Canceled
* **Id:** AT-001
* **Description:** This test verifies that mentor and mentee can rely on the platform as the source of truth for upcoming mentorship sessions when plans change. It confirms that users can view their sessions from the calendar, reschedule to a valid mentor availability slot, receive relevant notifications, and cancel the session without leaving stale bookings behind.
* **Prerequisite:** A registered user with a `Mentee` role and a registered user with a `Mentor` role are logged in on separate devices or browser sessions. They have an accepted mentorship match with one upcoming session on **June 3, 2026, 14:00-15:00**. The mentor also has an available future slot on **June 5, 2026, 10:00-11:00**, and at least one already-booked slot that must not be selectable.

**Test Steps:**

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | As a Mentee, click the `Schedule` navigation item and open the calendar view. | The system should show the mentee’s upcoming mentorship session with the mentor name, session date, start time, end time, and current scheduled status. The system should show only sessions involving this mentee. (Req: 1.1.8.2, 1.2.7.2) | | |
| 2 | As a Mentee, open the session scheduled for June 3, 2026, 14:00-15:00. | The system should display the session details and provide clear actions to reschedule or cancel the upcoming session from the calendar context. (Req: 1.1.8.3, 1.1.8.4) | | |
| 3 | As a Mentee, click the mentor profile link from the session details or calendar entry. | The system should open the mentor’s profile page so the mentee can review mentor context before changing the session. (Req: 1.1.8.5, 1.1.3.1) | | |
| 4 | As a Mentee, return to the session details and click `Reschedule`. | The system should show valid future availability slots for the same mentor, including June 5, 2026, 10:00-11:00, and should not allow selection of already-booked or unavailable slots. (Req: 1.1.8.3, 1.1.12.3) | | |
| 5 | As a Mentee, select June 5, 2026, 10:00-11:00 and confirm the reschedule. | The system should successfully reschedule the session, show a clear success notification, update the mentee calendar to the new date and time, free the old slot, and book the new slot. (Req: 1.1.8.3, 1.1.11.3, 1.1.12.5, 1.1.13.1) | | |
| 6 | As a Mentor, open notifications after the mentee reschedules the session. | The system should notify the mentor that the affected session was rescheduled, and the notification should be delivered only to users directly involved in the session. (Req: 1.1.7.1, 1.1.7.2) | | |
| 7 | As a Mentor, click the `Schedule` navigation item and open the calendar view. | The system should show the same session at June 5, 2026, 10:00-11:00 in the mentor’s calendar, matching the mentee’s updated session details. (Req: 1.1.8.2, 1.1.8.3) | | |
| 8 | As a Mentor, open the rescheduled session and click `Cancel`. | The system should present a clear confirmation step before canceling the upcoming mentorship session for both participants. (Req: 1.1.8.4, 1.1.13.1) | | |
| 9 | As a Mentor, confirm the cancellation. | The system should cancel the session, show a clear success notification, mark the session as canceled, release the booked slot, and prevent further reschedule or cancel actions on that canceled session. (Req: 1.1.8.4, 1.1.12.4, 1.1.13.1) | | |
| 10 | As a Mentee, refresh the calendar and open notifications. | The system should show the session as canceled rather than active/upcoming, and should notify the mentee that the session was canceled. The notification should not be visible to unrelated users. (Req: 1.1.7.1, 1.1.7.2, 1.1.8.2, 1.1.8.4) | | |


## Individual Contributions
### İnan Kazancı
- Wrote Acceptance test 2 and decided on data strategy with Ebubekir.

### Ebubekir Sıddık Erden
- Wrote Acceptance test 5 and decided on data strategy with İnan