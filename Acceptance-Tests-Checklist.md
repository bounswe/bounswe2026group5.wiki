## 1) Acceptance Test — Authentication & Onboarding

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Authentication & Onboarding |
| **Name** | New User Registers, Completes Profile Onboarding, and Accesses the Platform |
| **Id** | AT-001 |
| **Description** | Validates that a brand-new guest can create an account with a unique email and strong password, is guided through a step-by-step onboarding wizard to set up their profile (name, role, bio, skills, username), and is then granted access to the main dashboard. Additionally, validates that a returning user can log in, log out, and that the system enforces role immutability and rejects banned users. This test ensures the platform delivers a seamless first-time experience while enforcing all registration, security, and onboarding requirements defined in the SRS. |
| **Prerequisite** | 1. The system is running (web frontend + backend API + database). <br> 2. No existing account uses the test email (e.g., `alice.newuser.[TIMESTAMP]@university.edu`). <br> 3. At least one skill (e.g., "React") exists in the skill catalog. <br> 4. An admin account is available for the ban-verification sub-scenario. |

---

### Part A — Registration (Guest → Authenticated User)

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As a Guest, open the application root URL (`/`). | The system displays the landing page. The top navigation bar shows an **"UnauthorizedHeader"** with links to 'Sign in' and 'Get started'. The guest is **not** redirected to `/dashboard` (Req: 1.1.1.1.1, 1.1.1.1.2). | :white_check_mark: | |
| 2 | Click the **'Get started'** link or navigate directly to `/register`. | The system displays the registration form with the heading "Create your account" containing fields: **Email**, **Password**, **Confirm password**, a **Terms of Service** checkbox, and a **'Create Account'** button (Req: 1.1.2.1). | :white_check_mark: | |
| 3 | Leave all fields empty and click the **'Create Account'** button. | The system does **not** submit the form. Inline validation errors appear below the Email ("Please enter a valid email address"), Password ("must be at least 8 characters"), and Confirm password ("Please confirm your password") fields, plus a terms error. No network request is made (Req: 1.1.13.1). | :white_check_mark: | |
| 4 | Enter `alice.newuser@university.edu` in the **Email** field, type `short` in the **Password** field, type `short` in the **Confirm password** field, check the **Terms** checkbox, and click **'Create Account'**. | The system rejects the submission and displays a validation error indicating the password must be at least 8 characters. The form is not submitted to the backend (Req: 1.1.2.3). | :white_check_mark: | |
| 5 | Clear the Password and Confirm password fields. Enter `SecurePass123!` in the **Password** field and `DifferentPass456!` in the **Confirm password** field, and click **'Create Account'**. | The system displays an inline validation error: "Passwords do not match" below the Confirm password field. The form does **not** submit (Req: 1.1.2.3). | :white_check_mark: | |
| 6 | Correct the **Confirm password** field to `SecurePass123!` so both password fields match, and click **'Create Account'**. | The system submits the registration request. Upon success, the user is redirected to the `/gettingToKnowYou` onboarding page (Req: 1.1.2.1, 1.1.3.1, 2.3.1). | :white_check_mark: | Password is stored as a hash, not plaintext (Req: 2.3.1). |
| 7 | Open a second browser tab and attempt to register again with the **same** email `alice.newuser@university.edu`. | The system rejects the registration with a validation error: "A user with this email already exists." The second registration is **not** created (Req: 1.1.2.2, 2.3.2). | :white_check_mark: | |

---

### Part B — Onboarding Wizard (Profile Setup)

> [!IMPORTANT]
> The user should be at the `/gettingToKnowYou` route after a successful registration from Part A.

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 8 | Verify the onboarding page has loaded at `/gettingToKnowYou`. | The system displays a wizard-style interface with a **progress bar** at the top. The first question shown is: **"What's your first name?"** with the clarification text "This will appear on your profile." (Req: 1.1.3.1, 1.1.3.2). | :white_check_mark: | |
| 9 | Leave the first name field empty and click **'Continue →'**. | The system displays an inline error: "First name must be at least 2 characters." The wizard does **not** advance to the next step (Req: 1.1.13.1, 1.1.13.2). | :white_check_mark: | |
| 10 | Type `Alice` in the first name field and click **'Continue →'**. | The wizard advances. The progress bar updates. The second question is shown: **"What's your last name?"** (Req: 1.1.3.2). | :white_check_mark: | |
| 11 | Type `Newuser` in the last name field and click **'Continue →'**. | The wizard advances to the third question: **"How will you use Campus Tutor?"** Two large option buttons are shown: **'mentee'** and **'mentor'** (Req: 1.1.1.2.2). | :white_check_mark: | |
| 12 | Click **'Continue →'** without selecting either option. | The system displays an inline error: "Please select an option." The wizard does not advance (Req: 1.1.13.1). | :white_check_mark: | |
| 13 | Click the **'mentee'** button to select the Mentee role. | The 'mentee' button is selected. The 'mentor' button remains unselected (Req: 1.1.1.2.2). | :white_check_mark: | |
| 14 | Click **'Continue →'**. | The wizard advances to the fourth question: **"Tell us a bit about yourself."** A textarea is shown with placeholder text "Write a short bio..." (Req: 1.1.3.2). | :white_check_mark: | |
| 15 | Type `Short` (fewer than 10 characters) and click **'Continue →'**. | The system displays an inline error: "Bio must be at least 10 characters." The wizard does not advance (Req: 1.1.13.1). | :white_check_mark: | |
| 16 | Clear the bio field and type `I am a computer science student looking for mentorship in Python and algorithms.` Click **'Continue →'**. | The wizard advances to the skills selection question: **"What topics do you want to learn?"** (Req: 1.1.4.3). | :white_check_mark: | |
| 17 | Click **'Continue →'** without selecting any skill. | The system displays an inline error: "Please select at least one topic." The wizard does not advance. | :white_check_mark: | |
| 18 | Select the skill **'React'** from the skill picker (and optionally additional skills), then click **'Continue →'**. | The wizard advances to the final question: **"Choose a username."** (Req: 1.1.3.1). | :white_check_mark: | |
| 19 | Clear the username field and type `a` (fewer than 3 characters), then click **'Continue →'** (now labeled **'Finish'**). | The system displays an inline error: "Username must be at least 3 characters." The wizard does not submit (Req: 1.1.13.2). | :white_check_mark: | |
| 20 | Clear the username field and type `alice@invalid!` (contains special characters), then click **'Finish'**. | The system displays an inline error: "Username can only contain letters, numbers, underscores, and hyphens." The wizard does not submit (Req: 1.1.13.2). | :white_check_mark: | |
| 21 | Clear the username field and type `alice_newuser`, then click **'Finish'**. | The onboarding is submitted successfully and the user is redirected to `/dashboard` (Req: 1.1.1.2.2, 1.1.3.1, 1.1.3.2, 1.1.3.5). | :white_check_mark: | |
| 22 | Verify the `/dashboard` page has loaded. | The system displays the main authorized layout with the **AuthorizedHeader** navigation bar. The user's avatar/initials and the dashboard content are visible. The user has completed onboarding successfully (Req: 1.1.10.1, 1.2.4.1). | :white_check_mark: | |

---

### Part C — Login & Session Management (Returning User)

> [!IMPORTANT]
> Prerequisite: The user `alice.newuser.[ID]@university.edu` exists with password `SecurePass123!`, role `MENTEE`, and has completed onboarding.

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 23 | Log out from the current session by triggering the logout action. | The system logs the user out and redirects them to the `/login` page (Req: 1.1.2.4). | :white_check_mark: | |
| 24 | While logged out, attempt to navigate directly to `/dashboard` by typing the URL in the address bar. | The system **redirects** the user to `/login` because no stored user/token is present. The dashboard content is not accessible to unauthenticated users (Req: 1.2.7.2). | :white_check_mark: | |
| 25 | On the `/login` page, verify the form structure. | The system displays the login card with the title "Welcome back" and "Login to your account" (Req: 1.1.2.4, 1.1.2.5). | :white_check_mark: | |
| 26 | Enter `wrong@university.edu` in the **Email** field and `SecurePass123!` in the **Password** field, then click **'Sign in'**. | The system displays an error message: "Incorrect email or password. Please try again." The user is **not** authenticated (Req: 1.1.2.4, 1.1.13.1). | :white_check_mark: | |
| 27 | Correct the email to `alice.newuser.[ID]@university.edu` but enter the wrong password `WrongPassword!`, then click **'Sign in'**. | The system displays an error message: "Incorrect email or password. Please try again." The user is **not** authenticated. The system does not reveal whether the email or password was incorrect (Req: 1.1.2.4). | :white_check_mark: | |
| 28 | Enter the correct password `SecurePass123!` and click **'Sign in'**. | The system authenticates the user and redirects them directly to the `/dashboard` (Req: 1.1.2.4, 1.1.10.1). | :white_check_mark: | |
| 29 | On the dashboard, verify the account context by calling `GET /api/auth/me/`. | The response includes the correct `email`, `username`, and `app_usage_mode` (`MENTEE`) (Req: 1.1.10.1, 2.5.2). | :white_check_mark: | |

---

### Part D — Role Immutability

> [!IMPORTANT]
> The user `alice.newuser.[ID]@university.edu` is logged in with `app_usage_mode = MENTEE`.

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 30 | As Alice (a Mentee), attempt to change role to Mentor by sending `PATCH /api/auth/me/role/` with `{"app_usage_mode": "MENTOR"}`. | The system rejects the request with a **400 Bad Request**. The `app_usage_mode` remains `MENTEE` (Req: 1.1.1.2.2). | :white_check_mark: | This enforces the one-role-per-account policy. |
| 31 | Send the same `PATCH` request but with `{"app_usage_mode": "MENTEE"}` (the current role). | The system accepts the request with **200 OK** and returns the user object unchanged. Setting the same role is idempotent (Req: 1.1.1.2.2). | :white_check_mark: | |

---

### Part E — Admin Management & User Moderation

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 32 | (Setup) Report a user so the admin moderation queue is populated. Then log in as Admin (`admin@test.com`) and navigate to `/admin-moderation`. | The system displays the Moderation Panel with "User Management" and "Reports" tabs. Alice's account is listed in the user table. (Req: 1.1.1.1, 1.1.1.3.1) | :white_check_mark: | |
| 33 | On the "User Management" tab, search for Alice's username, click the **'Ban'** button, and confirm in the dialog. | 1. Alice's status changes to **'Banned'**. <br> 2. A success toast "alice_newuser_[ID] has been banned" is shown (Req: 1.2.6.4, 1.1.13.1). | :white_check_mark: | |
| 34 | As Alice (using her existing tokens or attempting fresh login), try to access the system. | The system returns **403 Forbidden** or rejects the login with "This account is banned." No tokens are issued (Req: 1.2.6.5). | :white_check_mark: | Consolidation of token refresh and fresh login checks. |
| 35 | Log back in as Admin, navigate to "Reports" tab, click **'Review'** on a report, add a note and click **'Resolve'**. | 1. The report status changes to **'Resolved'**. <br> 2. A success toast "Report resolved" is shown (Req: 1.1.1.3.1). | :white_check_mark: | |

---

### Traceability Matrix

| Requirement ID | Requirement Summary | Covered in Step(s) |
|---|---|---|
| 1.1.1.1 | Three user types (guests, users, admins) | 1, 32 |
| 1.1.1.1.1 | Guests cannot initiate communication | 1 |
| 1.1.1.1.2 | Guests can register | 2, 6 |
| 1.1.1.2.1 | Users authenticate with email and password | 28 |
| 1.1.1.2.2 | One role per account (Mentor or Mentee) | 13, 21, 30, 31 |
| 1.1.1.3.1 | Admins manage user accounts | 32, 35 |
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
| 1.1.13.1 | Clear success/failure notifications | 3, 9, 12, 15, 21, 26, 33, 35 |
| 1.1.13.2 | Stricter form validation | 9, 19, 20 |
| 1.2.4.1 | Web application interface | 22 |
| 1.2.6.1 | Access and refresh tokens upon auth | 6, 28 |
| 1.2.6.2 | Refresh expired tokens | 34 |
| 1.2.6.4 | Account-level moderation (ban/suspend) | 32, 33 |
| 1.2.6.5 | Banned users blocked from interactions | 34 |
| 1.2.7.2 | Authorization on protected endpoints | 24, 34 |
| 2.3.1 | Passwords stored as hashes | 6 |
| 2.3.2 | One email per account | 7 |
| 2.5.2 | Auditable timestamps on entities | 29 |

---

### Summary of User Value Delivered

This test ensures the platform delivers a seamless first-time experience while enforcing all registration, security, and onboarding requirements defined in the SRS.

## 2) Acceptance Test — Notifications

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Notifications: Checking and marking real-time alerts |
| **Name** | Mentor reviews a new mentorship request alert and clears it after checking |
| **Id** | AT-002 |
| **Description** | This test verifies that a mentor can notice a newly arrived alert for an important mentorship event, review it quickly, continue to the related workflow, and keep a readable history after the alert is checked. This confirms the notification flow supports timely mentor response and reduces the risk of missed requests. |
| **Prerequisite** | A registered user with a `Mentor` role is logged in on the mobile app, has no unread notifications, has at least one older read notification in history, and a `Mentee` account is ready to submit a new mentorship request to that mentor. |

---

### Part A — Notifications Flow

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As a Mentor, remain signed in on any app page while the Mentee submits a new mentorship request to you from another account. | The system should show a notification bell badge with `1` unread alert shortly after the request is submitted, without requiring the mentor to sign in again or restart the app (Req: real-time alert delivery for a new mentorship request). |  |  |
| 2 | As a Mentor, tap the notification bell. | The system should open the `/notifications` screen and show the mentor's notifications only. The new mentorship request alert should appear before older read items because unread alerts are prioritized (Req: authenticated notification access, unread-first ordering, recent notification history). |  |  |
| 3 | As a Mentor, review the first notification item in the list. | The system should show a clear request-related title and message, display the item as unread, and provide an obvious next action such as `View details` so the mentor understands what happened and what to do next (Req: meaningful and actionable notification content). |  |  |
| 4 | As a Mentor, tap the new mentorship request notification. | The system should open the `Connections` area so the mentor can review the incoming request, and it should mark the notification as read as part of checking it (Req: checking a notification marks it as read and opens the related workflow). |  |  |
| 5 | As a Mentor, return to the `/notifications` screen. | The system should keep the same notification in recent history, but it should now appear as read and no longer count toward unread alerts (Req: read-state persistence and read history retention). |  |  |
| 6 | As a Mentor, wait for the normal refresh cycle or revisit the notifications screen after navigating away and back. | The system should keep the notification in the read state and should not show it as unread again unless a new event occurs (Req: stable persistence of notification status across refreshes). |  |  |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.1.7.1 | The system shall provide a notification mechanism to inform users about relevant events. | 1, 2, 3, 4, 5, 6 | Full |
| 1.1.7.3 | Following events shall create a notification for the Mentor: Receiving a new mentorship request. | 1 | Full |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:
1. **Ensures Timely Response** — Mentors are promptly notified of new mentorship requests.
2. **Improves Organization** — Notifications are prioritized by unread status and keep a persistent history.
3. **Enhances Engagement** — Mentors can quickly jump to the relevant workflow directly from the notification.

## 3) Acceptance Test — Meeting Session Management

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Meeting Session Management |
| **Name** | Participants Keep a Shared, Accurate Schedule When a Session Is Viewed, Rescheduled, and Canceled |
| **Id** | AT-003 |
| **Description** | This test verifies that mentor and mentee can rely on the platform as the source of truth for upcoming mentorship sessions when plans change. It confirms that users can view their sessions from the calendar, reschedule to a valid mentor availability slot, receive relevant notifications, and cancel the session without leaving stale bookings behind. |
| **Prerequisite** | A registered user with a `Mentee` role and a registered user with a `Mentor` role are logged in on separate devices or browser sessions. They have an accepted mentorship match with one upcoming session on **June 3, 2026, 14:00-15:00**. The mentor also has an available future slot on **June 5, 2026, 10:00-11:00**, and at least one already-booked slot that must not be selectable. |

---

### Part A — Session Management

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As a Mentee, click the `Schedule` navigation item and open the calendar view. | The system should show the mentee’s upcoming mentorship session with the mentor name, session date, start time, end time, and current scheduled status. The system should show only sessions involving this mentee. (Req: 1.1.8.2, 1.2.7.2) | :white_check_mark: | |
| 2 | As a Mentee, click the mentor profile link from the schedule row for the June 3, 2026, 14:00-15:00 session. | The system should open the mentor’s profile page so the mentee can review mentor context before changing the session. (Req: 1.1.8.5, 1.1.3.1) | :white_check_mark: | |
| 3 | As a Mentee, navigate to the Dashboard, open the session card for the mentor, and click `Manage Session`, then click `Reschedule`. | The system should open the session management dialog and show valid future availability slots for the same mentor, including June 5, 2026, 10:00-11:00. Already-booked or unavailable slots should not be selectable. (Req: 1.1.8.3, 1.1.12.3) | :white_check_mark: | |
| 4 | As a Mentee, select June 5, 2026, 10:00-11:00 and confirm the reschedule. | The system should successfully reschedule the session, show a clear success notification, update the mentee calendar to the new date and time, free the old slot, book the new slot, and keep the already-booked slot unavailable. (Req: 1.1.8.3, 1.1.11.3, 1.1.12.5, 1.1.13.1) | :white_check_mark: | |
| 5 | As a Mentee, return to the Schedule page and inspect the updated calendar. | The system should show the session on June 5, 2026, 10:00-11:00. Filtering/selecting the June 5 calendar date should still show the same updated session. (Req: 1.1.8.2, 1.1.8.3) | :white_check_mark: | |
| 6 | As a Mentor, open notifications after the mentee reschedules the session. | The system should notify the mentor that the affected session was rescheduled, and the notification should be delivered only to users directly involved in the session. (Req: 1.1.7.1, 1.1.7.2) | :white_check_mark: | |
| 7 | As a Mentor, click the `Schedule` navigation item and open the calendar view. | The system should show the same session at June 5, 2026, 10:00-11:00 in the mentor’s calendar, matching the mentee’s updated session details. (Req: 1.1.8.2, 1.1.8.3) | :white_check_mark: | |
| 8 | As a Mentor, navigate to the Dashboard, open the session card for the mentee, click `Manage Session`, and then click `Cancel Session`. | The system should cancel the upcoming mentorship session from the dashboard session management dialog and show a clear success notification. (Req: 1.1.8.4, 1.1.13.1) | :white_check_mark: | |
| 9 | Verify the canceled session state. | The system should mark the session as canceled, release the booked slot, and prevent further reschedule or cancel actions on that canceled session. (Req: 1.1.8.4, 1.1.12.4, 1.1.13.1) | :white_check_mark: | |
| 10 | As a Mentee, refresh the calendar and open notifications. | The system should no longer show the session in the mentee’s upcoming schedule. The test verifies through the API that the session exists under canceled sessions with status `CANCELED`, and confirms that unrelated users do not receive a notification for this session. (Req: 1.1.7.1, 1.1.7.2, 1.1.8.2, 1.1.8.4) | :white_check_mark: | |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.1.8.2 | Users shall be able to view their upcoming mentorship sessions in the form of a calendar. | 1, 7, 10 | Full |
| 1.1.8.3 | Mentees shall be able to reschedule their upcoming mentorship sessions from the calendar. | 2, 4, 5, 7 | Full |
| 1.1.8.4 | Users shall be able to cancel their upcoming mentorship sessions from the calendar. | 2, 8, 9, 10 | Full |
| 1.1.3.1 | Users shall have profile pages. | 3 | Partial |
| 1.1.12.3 | The system shall not allow booking of an already booked slot. | 4 | Full |
| 1.1.12.4 | The system shall allow cancellation of booked slots only by authorized users. | 9 | Full |
| 1.1.12.5 | The system shall preserve booking metadata for booked slots. | 5, 9 | Partial |
| 1.1.13.1 | The system shall provide clear success and failure notifications for all key actions. | 5, 8, 9 | Full |
| 1.1.7.1 | The system shall provide a notification mechanism to inform users about relevant events. | 6, 10 | Full |
| 1.1.7.2 | Notifications shall be delivered only to users directly affected by the triggering event. | 6, 10 | Full |
| 1.1.7.3 | Following events shall create a notification for the Mentor: a Mentee rescheduling a meeting. | 6 | Full |
| 1.1.7.4 | Following events shall create a notification for the Mentee: A Mentor cancelling a meeting. | 10 | Full |
| 1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. | 1 | Partial |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:
1. **Maintains Source of Truth** — Both parties see accurate, synchronized schedules.
2. **Handles Changes Gracefully** — Users can reschedule or cancel sessions intuitively from the calendar.
3. **Prevents Conflicts** — Double booking is prevented, and canceled slots are properly released.
4. **Keeps Users Informed** — Real-time notifications ensure no schedule changes are missed.

## 4) Acceptance Test — Availability & Booking 

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Availability & Booking: Slot management and booking workflows, including conflict resolution |
| **Name** | Mentor Publishes Weekly Availability and Mentee Successfully Books a Session Within Business Rules |
| **Id** | AT-004 |
| **Description** | This test validates the end-to-end collaborative booking workflow from both sides of the platform. It confirms that a mentor can define and publish their weekly availability, that a mentee can discover and book a specific slot with or without a cover letter, and that both parties receive correct system feedback at each step. The test explicitly validates the business rules preventing expired bookings, duplicate requests, and unauthorized slot access — ensuring the platform delivers its core value of structured, conflict-free mentorship scheduling. |
| **Prerequisite** | 1. A registered Mentor user (role: MENTOR, app_usage_mode: MENTOR, username: "dr_ayse") is logged in, has completed profile setup with at least one skill: "Machine Learning".<br>2. A registered Mentee user (role: MENTEE, app_usage_mode: MENTEE, username: "cem_mentee") is logged in (separate session).<br>3. Current system date is April 30, 2026.<br>4. No availability slots exist yet for "dr_ayse".<br>5. No prior mentorship requests or sessions exist between these two users. |

---

### Part A — Availability Management & Booking Workflow

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As the Mentor, log in and open the Mentor’s own profile page. | The availability calendar should show the owner empty-state text: `Click any empty slot to mark yourself as available.` No `Available` slots should be shown. The API should also return an empty availability slot list. | :white_check_mark: | Validates that a newly prepared mentor starts with a clean availability state. |
| 2 | As the Mentor, click the calendar cell for May 10, 2026, 14:00-15:00. | The system should create the slot, show a `Slot added` success message, and display one `Available` slot on the calendar. The API should confirm that the slot exists with status `AVAILABLE`. | :white_check_mark: | Slot creation is performed by clicking an empty calendar cell because the web UI does not have a separate `Add Slot` form. |
| 3 | Attempt to create an overlapping slot for May 10, 2026, 14:30-15:30 through the availability API. | The API should reject the overlapping slot with a validation error. The Mentor’s availability list should remain unchanged with only one slot. | :white_check_mark: | Overlap validation is verified through API because the web calendar does not support arbitrary start/end time entry. |
| 4 | As the Mentor, click the adjacent calendar cell for May 10, 2026, 15:00-16:00. | The second slot should be created successfully. The calendar should now show two consecutive non-overlapping `Available` slots, and the API should confirm that both slots have status `AVAILABLE`. | :white_check_mark: | Confirms consecutive slots with exact boundary times are accepted. |
| 5 | Attempt to create a past slot for April 10, 2026, 10:00-11:00 through the availability API. | The API should reject the past-date slot with a validation error. No April 10 slot should be created. | :white_check_mark: | Past-date validation is verified through API because the web calendar does not expose past-date slot creation in this flow. |
| 6 | Switch to the Mentee session. Open the Discover page, filter by the `Machine Learning` skill, and search for the Mentor’s display name. | The Discover page should show the prepared Mentor in the results. The Mentee should be able to open the Mentor profile using the `View Profile` button. | :white_check_mark: | Validates mentor discovery by skill filtering and search. |
| 7 | Click the `View Profile` button on the Mentor’s profile card. | The Mentor profile detail page should load and show the availability calendar text `Green slots are available to book.` The page should show two bookable slots with enabled `Book` actions. | :white_check_mark: | Validates that available Mentor slots are surfaced to the Mentee. |
| 8 | Verify that the rejected past-date slot is not available for booking. | The past-date slot should not appear as a bookable slot because the API rejected its creation earlier. Only the two valid future slots should be bookable. | :white_check_mark: | Validates that past slots cannot enter the booking flow. |
| 9 | Click the `Book` button on the first available slot. | A `Send Mentorship Request` modal should appear with an optional `Cover Letter` field and a `Send Request` button. | :white_check_mark: | Validates that the booking request flow starts from an available slot. |
| 10 | Leave the Cover Letter field empty and click `Send Request`. | The system should accept the request, show a `Request sent!` success message, and create a pending mentorship request for the first slot. The API should confirm status `PENDING`, the selected slot id, and an empty cover letter. | :white_check_mark: | Validates that the cover letter is optional. |
| 11 | Attempt to send another pending request to the same Mentor for the second slot. | The API should reject the duplicate request. When the Mentee returns to the Mentor profile, no additional `Book` buttons should be available and the profile should show the slot/request state as `Requested`. | :white_check_mark: | Validates one active pending request per mentee per mentor. |
| 12 | As the Mentee, open the Dashboard and inspect the sent requests section. | The Dashboard should show the pending request in the `Sent Requests` section with the Mentor’s display name and status `PENDING`. | :white_check_mark: | Confirms the Mentee can track the pending request after submission. |
| 13 | Switch to the Mentor session, open the Dashboard, and inspect incoming requests. | The Dashboard should show an incoming request from the Mentee with an `Accept` action. | :white_check_mark: | Validates that mentors can see and act on incoming mentorship requests. |
| 14 | As the Mentor, click `Accept` on the incoming request. | The system should show `Request accepted`, and the API should confirm that the request status changed to `ACCEPTED`. | :white_check_mark: | Validates mentor acceptance of the booking request. |
| 15 | Verify the accepted request effects. | The API should confirm that an active match exists, the first slot status is `BOOKED`, and an upcoming session exists for the Mentee with this Mentor. | :white_check_mark: | Validates that accepting a request creates the match, books the slot, and creates the session. |
| 16 | Switch back to the Mentee session and open the Dashboard. | The Dashboard should show an upcoming session with the Mentor. | :white_check_mark: | Confirms the accepted booking is visible to the Mentee as an upcoming session. |
| 17 | As another Mentee, send a request for the second available slot. | The API should accept the request with status code `201`, proving that a different Mentee can request a different available slot from the same Mentor after the first slot is booked. | :white_check_mark: | Validates that booking one slot does not block unrelated mentees from requesting other available slots. |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.1.8.1 | Mentors shall be able to create and manage availability schedules. | 2, 4 | Full |
| 1.1.4.3 | The system shall support mentorship topics/skills as metadata. | 6 | Partial |
| 1.1.4.4 | The system shall allow mentees to send mentorship requests to mentors. | 9, 10 | Full |
| 1.1.4.5 | The system shall allow mentors to accept or reject received mentorship requests. | 13, 14 | Full |
| 1.1.4.7 | The system shall allow mentees to include a text-based introductory note (cover letter) when submitting a mentorship request... | 9, 10 | Full |
| 1.1.4.8 | The system shall restrict mentees to having only one active or pending mentorship request per mentor at any given time... | 12 | Full |
| 1.1.12.2 | The system shall prevent overlapping availability slots for the same mentor. | 3 | Full |
| 1.1.12.1 | The system shall reject availability slots where end time is earlier than or equal to start time. | 5, 8 | Partial |
| 1.1.11.2 | The system shall support a clear request lifecycle with status transitions. | 11, 14 | Full |
| 1.1.11.3 | When a mentor accepts a mentorship request tied to a specific slot, the system shall mark that slot as booked. | 14 | Full |
| 1.1.11.4 | When a mentorship request is accepted, the system shall create a corresponding match record linking mentor and mentee. | 14 | Full |
| 1.1.13.1 | The system shall provide clear success and failure notifications for all key actions. | 2, 3, 10, 14 | Full |
| 1.2.1.1 | The system shall allow searching mentors by skill/topic. | 6 | Partial |
| 1.2.1.2 | The system shall allow viewing mentor profiles as search results. | 7 | Partial |
| 1.1.7.3 | Following events shall create a notification for the Mentor: Receiving a new mentorship request. | 13 | Full |
| 1.1.7.4 | Following events shall create a notification for the Mentee: ...acception of a mentorship request. | 15 | Full |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:
1. **Empowers Mentors** — Mentors easily control and publish their schedules.
2. **Streamlines Booking** — Mentees can effortlessly discover and book slots.
3. **Prevents Abuse** — Spam is prevented by limiting active requests per mentor.
4. **Ensures Data Integrity** — Overlapping slots and expired bookings are strictly forbidden.

## 5) Acceptance Test — Messaging

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Messaging: In-app conversation management and moderation (reporting) |
| **Name** | Matched Mentor and Mentee Exchange Messages in a Private Conversation and Mentee Successfully Reports an Abusive Message |
| **Id** | AT-005 |
| **Description** | This test validates that the in-app messaging system serves its core business purpose: enabling trusted, private communication exclusively between users who have an active mentorship relationship, while providing a safe reporting mechanism to protect users from harassment or abuse. It confirms that unmatched users cannot initiate conversations, message history is persisted and accessible, and that a reported message is flagged for moderation — upholding the platform's commitment to a safe mentoring environment. |
| **Prerequisite** | 1. A confirmed mentorship match exists between Mentor user "dr_ayse" (role: MENTOR) and Mentee user "cem_mentee" (role: MENTEE) — their mentorship request has been ACCEPTED and a session is in CONFIRMED state.<br>2. A third user "unrelated_user" (role: MENTEE) exists but has NO mentorship relationship with "dr_ayse".<br>3. All three users are registered and active.<br>4. No prior messages exist between any of these users. |

---

### Part A — Secure Communication & Reporting

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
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

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.1.5.1 | Users shall be able to exchange messages with other users. | 3, 6, 7 | Full |
| 1.1.5.2 | Messages shall be private between the communicating users. | 9, 10 | Full |
| 1.1.5.3 | The system shall provide a mechanism for users to report problematic communication. | 11, 12, 13, 14 | Full |
| 1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. | 10 | Full |
| 2.2.1 | Private messages shall not be publicly visible. | 10 | Full |
| 1.1.7.5 | Following events shall create a notification for all users: New message received. | 4, 7 | Partial |
| 1.1.7.6 | Following events shall create a notification for Admins: New report received. | 13 | Partial |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:
1. **Fosters Safe Communication** — Messages are restricted exclusively to established mentorship matches.
2. **Protects Users** — Easy-to-use reporting mechanisms are available to flag abusive content.
3. **Preserves History** — Conversation history is accurately maintained and retrieved.
4. **Ensures Privacy** — Unrelated users cannot snoop on or access private threads.

## 6) Acceptance Test — Mentorship Requests & Matching

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Mentorship Requests & Matching: Sending, accepting, declining requests, and managing active matches |
| **Name** | Mentee Sends a Mentorship Request with a Cover Letter, Mentor Accepts It to Form an Active Match, and System Enforces One-Request-Per-Mentor Rule |
| **Id** | AT-006 |
| **Description** | This test validates the full lifecycle of a mentorship request from both the mentee's and mentor's perspectives. It confirms that a mentee can express genuine intent by writing a cover letter, that the mentor receives the request with all necessary context to make an informed decision, and that upon acceptance a formal active match is established between the two users. It also validates the platform's integrity rules — specifically that a mentee cannot flood a single mentor with multiple requests — ensuring the system builds trustworthy, intentional mentorship relationships rather than transactional spam. |
| **Prerequisite** | 1. Mentor user "sara_mentor" (role: MENTOR, app_usage_mode: MENTOR) is registered, active, and has completed profile setup with skill "Web Development" and at least one AVAILABLE slot on May 12, 2026, 10:00–11:00.<br>2. Mentee user "leo_mentee" (role: MENTEE, app_usage_mode: MENTEE) is registered and active.<br>3. A second Mentee user "other_mentee" (role: MENTEE) is registered and active.<br>4. No prior mentorship requests or matches exist between any of these users. |

---

### Part A — Request Workflow and Match Formation

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As the primary Mentee, open the Discover page, filter by the `React` skill, and search for the Mentor’s display name. | The system should display the Mentor’s profile card with the `React` skill and a `View Profile` button. | :white_check_mark: | Validates mentor discovery through skill filtering and search. |
| 2 | Click the `View Profile` button on the Mentor’s profile card. | The Mentor profile page should load and show the availability calendar text `Green slots are available to book.` | :white_check_mark: | Validates that the Mentee can open the Mentor profile from discovery. |
| 3 | Click the first available slot’s `Book` button. | A `Send Mentorship Request` modal should appear. | :white_check_mark: | Validates that request submission starts from an available Mentor slot. |
| 4 | Fill the `Cover Letter` field and click `Send Request`. | The system should show `Request sent!`. The API should confirm that a mentorship request exists with status `PENDING`, the submitted cover letter, and the first slot id. | :white_check_mark: | Validates successful request submission with a cover letter. |
| 5 | Navigate to the Dashboard and inspect the `Sent Requests` section. | The Dashboard should show the pending request to the Mentor, including the cover letter and status `PENDING`. | :white_check_mark: | Confirms the Mentee can track the pending request after submission. |
| 6 | Attempt to send a second pending request from the same Mentee to the same Mentor for the second slot through the API. | The API should reject the duplicate request with the message `You already have a pending request with this mentor.` | :white_check_mark: | Validates the one-pending-request-per-mentor rule. |
| 7 | Switch to the Mentor session and open the Dashboard. | The Dashboard should show the incoming request from the Mentee, including the cover letter, with an `Accept` action. | :white_check_mark: | Validates that the Mentor receives enough request context to respond. |
| 8 | As the Mentor, click `Accept` on the primary Mentee’s pending request. | The system should show `Request accepted`. The API should confirm that the request status changed to `ACCEPTED`. | :white_check_mark: | Validates the request acceptance flow. |
| 9 | Verify the accepted request effects. | The API should confirm that an active match exists between the Mentor and primary Mentee, and that the accepted slot status changed to `BOOKED`. | :white_check_mark: | Validates that acceptance creates a formal active match and locks the selected slot. |
| 10 | Switch back to the primary Mentee session and open the Dashboard. | The Dashboard should show a `Request Accepted` notification containing the Mentor’s display name. | :white_check_mark: | Validates acceptance notification behavior. |
| 11 | As the primary Mentee, navigate to the Connections page. | The Connections page should show the Mentor under the Mentee’s connections. | :white_check_mark: | Validates that the accepted match appears for the Mentee. |
| 12 | As the Mentor, navigate to the Connections page. | The Connections page should show the primary Mentee under the Mentor’s mentees. | :white_check_mark: | Validates that the accepted match appears for the Mentor. |
| 13 | Switch to the other Mentee session and open the Mentor profile. | The API should confirm that the first slot is `BOOKED`, so the other Mentee cannot book the already accepted slot. | :white_check_mark: | Validates that accepted slots are no longer available to other mentees. |
| 14 | As the other Mentee, send a mentorship request with a cover letter for the second available slot. | The system should accept the request. The API should confirm that the request status is `PENDING` and that it uses the second slot id. | :white_check_mark: | Validates that another Mentee can still request a different available slot from the same Mentor. |
| 15 | Switch back to the Mentor session and decline the other Mentee’s pending request. | The system should show `Request declined`. The API should confirm that the request status changed to `REJECTED`, no match was created for the other Mentee, and the second slot remains `AVAILABLE`. | :white_check_mark: | Validates the decline path and confirms declining does not book the slot or create a match. |
| 16 | As the declined Mentee, open the Dashboard and Connections page. | The Dashboard should show a `Request Rejected` notification containing the Mentor’s display name, and the Connections page should not show the Mentor. | :white_check_mark: | Validates rejection notification behavior and absence of a connection after decline. |
| 17 | Attempt to respond again to the already accepted primary request through the API. | The API should reject the repeated response with the message `Only pending requests can be accepted or rejected.` | :white_check_mark: | Validates request response idempotency and prevents double-processing. |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.2.1.1 | The system shall allow searching mentors by skill/topic. | 1 | Partial |
| 1.2.1.2 | The system shall allow viewing mentor profiles as search results. | 2 | Partial |
| 1.1.4.7 | The system shall allow mentees to include a text-based introductory note (cover letter) when submitting a mentorship request. | 3, 4 | Full |
| 1.1.4.8 | The system shall restrict mentees to having only one active or pending mentorship request per mentor at any given time to prevent spam. | 6 | Full |
| 1.1.11.2 | The system shall support a clear request lifecycle with status transitions. | 5, 7, 9, 12 | Full |
| 1.1.4.5 | The system shall allow mentors to accept or reject received mentorship requests. | 9 | Full |
| 1.1.11.3 | When a mentor accepts a mentorship request tied to a specific slot, the system shall mark that slot as booked. | 9, 13 | Full |
| 1.1.11.4 | When a mentorship request is accepted, the system shall create a corresponding match record linking mentor and mentee. | 10 | Full |
| 1.1.7.3 | Following events shall create a notification for the Mentor: Receiving a new mentorship request. | 7 | Full |
| 1.1.7.4 | Following events shall create a notification for the Mentee: ...acception of a mentorship request. | 11 | Full |
| 2.5.3 | The system shall enforce data integrity constraints to prevent duplicate or conflicting lifecycle records. | 15 | Full |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:
1. **Facilitates Meaningful Connections** — Mentees can express intent via cover letters.
2. **Empowers Mentors** — Mentors have full context to decide on requests.
3. **Prevents Spam** — Built-in limits protect mentors from request floods.
4. **Ensures Integrity** — Accepted requests safely convert into booked slots and formal matches.

## 7) Acceptance Test — Mentor Discovery

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Mentor Discovery |
| **Name** | As a Mentee, Find the Right Mentor by Skill, Popularity, and Recency |
| **Id** | AT-007 |
| **Description** | This acceptance test verifies that a mentee can efficiently discover relevant mentors based on learning goals, trust signals, and freshness of mentor supply. It confirms business value by ensuring the mentee can move from broad browsing to confident mentor shortlisting using skill filters, popularity ranking, and recently added criteria. |
| **Prerequisite** | A registered user with a Mentee role is logged in. There are at least 6 active and visible Mentor profiles in the system, including: (1) mentors with the skill "Python", (2) mentors with different average ratings and mentee counts, and (3) mentors created at different dates/times (at least one newly added mentor in the last 7 days). |

---

### Part A — Discovery and Search

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As a Mentee, open the Discover page. | The system should open the mentor discovery view, show the heading `Discover the Curated Network`, show the `All Mentors` section, and display mentor profile cards that can be browsed without errors. | :white_check_mark: | Validates that the default discovery page loads. |
| 2 | Verify the default discovery list before applying any filters. | The system should show prepared visible Mentor profiles in the default list. | :white_check_mark: | Validates default mentor browsing. |
| 3 | Open the skill filter and select `Python/Django`. | The system should show `1 selected skill`, keep mentors with `Python/Django` visible, and hide mentors that do not match the selected skill. The API should confirm that filtered results contain mentors with `Python/Django`. | :white_check_mark: | Validates skill-based filtering. |
| 4 | Add `Machine Learning` as a second selected skill while keeping `Python/Django` selected. | The system should show `2 selected skills` and keep the active filter context visible. The API should confirm that returned mentors match at least one of the selected skills. | :white_check_mark: | Validates additive multi-skill filtering. |
| 5 | Clear all selected skill filters. | The system should remove the active filters and return to the broader mentor list without requiring page reload or re-login. | :white_check_mark: | Validates filter reset. |
| 6 | Inspect the `Popular Mentors` section. | The system should show the `Popular Mentors` section. The API should return popular mentors ordered by rating first and total mentee count as the tie-breaker. | :white_check_mark: | Validates popularity ordering through the section’s data source. |
| 7 | Compare the popular mentors returned by the API. | Each mentor should have a popularity score ordering consistent with the API rule: higher rating appears first, and if ratings are equal, higher total mentee count appears first. | :white_check_mark: | Validates popularity ordering consistency. |
| 8 | Inspect the `Recently Joined` section. | The system should show the `Recently Joined` section. The API should return at least one recently added mentor. | :white_check_mark: | Validates recently joined mentor availability. |
| 9 | Open the top mentor from the recently joined API result and then return to discovery. | The system should open that mentor’s public profile page, showing the mentor name and profile route. Returning back should restore the Discover page and show the `Recently Joined` section again. | :white_check_mark: | Validates profile drill-down and return-to-discovery behavior. |
| 10 | Search by skill keyword using different casing, such as `pYtHoN`. | The system should return relevant mentors regardless of input case. Results should match by skill, mentor name, or bio text containing the searched keyword case-insensitively, and unrelated mentors should be hidden. | :white_check_mark: | Validates case-insensitive search behavior. |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.2.1.1 | The system shall allow searching mentors by skill/topic. | 3, 4, 10 | Full |
| 1.2.1.2 | The system shall allow viewing mentor profiles as search results. | 9 | Full |
| 1.2.1.4 | The system shall allow filtering the mentors by criteria. | 3, 4, 5 | Full |
| 1.2.1.7 | The system shall feature dynamic UI lists to improve discovery, such as "Recently Added Listings" and "Popular Mentors". | 6, 7, 8 | Full |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:
1. **Accelerates Matching** — Mentees can rapidly find mentors that match their specific learning goals.
2. **Builds Trust** — Popularity indicators guide mentees to highly-rated mentors.
3. **Highlights New Supply** — Fresh mentors are easily discoverable.
4. **Provides Flexibility** — Advanced filtering handles multi-criteria and case-insensitive searches seamlessly.

## 8) Acceptance Test — Feedback & Reviews

---

### Acceptance Test Details

| Field | Value |
|---|---|
| **Feature / Epic** | Feedback & Reviews: Mentee mentor rating and public review aggregation |
| **Name** | Mentee Rates an Accepted Mentor, Feedback Is Stored Once per Match, and Public Mentor Ratings Update at Review Threshold |
| **Id** | AT-008 |
| **Description** | This test validates the full web-supported feedback flow for mentor reviews. A mentee with an accepted mentorship match can rate the mentor from the dashboard, submit optional review text, and see the rating task disappear after submission. The feedback is associated with the correct mentorship match, duplicate submissions are rejected, unrelated users cannot access or submit match feedback, the mentor receives a feedback notification, and the mentor's public average rating and public reviews update only when the configured review threshold is reached. |
| **Prerequisite** | 1. The system is running (web frontend + backend API + database). <br> 2. A Mentor account (`rating_mentor_[ID]`) exists with role `MENTOR`, completed onboarding, visible profile, and mentor skills. <br> 3. A Mentee account (`rating_mentee_[ID]`) exists with role `MENTEE`, completed onboarding, and an accepted active match with the Mentor. <br> 4. The accepted match has a meeting session record visible to the Mentee dashboard. <br> 5. The Mentor starts below the configured public rating update threshold. <br> 6. A third unrelated Mentee account (`rating_unrelated_[ID]`) exists and has no match with the Mentor. |

---

### Part A — Mentee Submits Mentor Rating from Dashboard

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 1 | As the Mentee, log in and open the Dashboard. | The Dashboard loads successfully and displays the `Rate Your Mentors` section. The accepted Mentor is listed with a `Rate` button. | | Validates that accepted mentorship relationships can become rateable from the Mentee dashboard. |
| 2 | Click the `Rate` button for the Mentor. | The system opens a modal titled `Rate your session with [Mentor Name]`. The modal contains a 1-5 star selector, an optional review textarea with placeholder `Share your experience with this mentor...`, a `Cancel` button, and a `Submit Rating` button. | | Validates the rating form structure. |
| 3 | Do not select any star rating. Inspect the `Submit Rating` button. | The `Submit Rating` button is disabled while no rating is selected. No feedback request is submitted. | | Validates client-side required rating behavior. |
| 4 | Select `4 stars`. | The selected stars are highlighted, and the helper text shows the selected rating label, such as `Very good`. The `Submit Rating` button becomes enabled. | | Validates star selection feedback. |
| 5 | Enter `Clear explanations and useful examples.` in the review textarea and click `Submit Rating`. | The system submits the feedback, shows the success notification `Rating submitted!`, closes the modal, and returns the Mentee to the Dashboard. | | Validates successful rating submission with optional review text. |
| 6 | Inspect the `Rate Your Mentors` section again. | The same Mentor is no longer listed as pending rating for this Mentee. | | Validates that already-rated matches are removed from the pending rating list. |
| 7 | Fetch `GET /api/mentorship/matches/{match_id}/feedback/` as the Mentee. | The response contains exactly one feedback entry submitted by the Mentee for this match, with `rating: 4`, `text: "Clear explanations and useful examples."`, the correct `match` id, and a valid `created_at` timestamp. | | Validates feedback persistence and relationship association. |

---

### Part B — Duplicate Submission and Access Control Edge Cases

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 8 | As the same Mentee, attempt to submit feedback again for the same match through `POST /api/mentorship/matches/{match_id}/feedback/`. | The API rejects the request with `400 Bad Request` and the message `You have already submitted feedback for this match.` | | Validates one feedback entry per participant per match. |
| 9 | As the unrelated Mentee, call `GET /api/mentorship/matches/{match_id}/feedback/`. | The API rejects the request with `403 Forbidden`. The unrelated user cannot view match feedback. | | Validates feedback privacy and match ownership checks. |
| 10 | As the unrelated Mentee, call `POST /api/mentorship/matches/{match_id}/feedback/` with a valid rating and text. | The API rejects the request with `403 Forbidden`. No feedback record is created. | | Validates that users cannot rate mentors through matches they do not participate in. |
| 11 | As the original Mentee, submit feedback with `rating: 0` through the API for a separate accepted match. | The API rejects the request with `400 Bad Request` because rating must be between 1 and 5. | | Validates lower-bound rating validation. |
| 12 | As the original Mentee, submit feedback with `rating: 6` through the API for a separate accepted match. | The API rejects the request with `400 Bad Request` because rating must be between 1 and 5. | | Validates upper-bound rating validation. |

---

### Part C — Mentor Notification

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 13 | After the Mentee submits feedback, fetch `GET /api/notifications/` as the Mentor. | The Mentor has a `new_feedback_available` notification with title `New Feedback Available` and message `You received new feedback.` | | Validates that mentor feedback submission creates a notification for the Mentor. |
| 14 | As the Mentor, open the Dashboard. | The Dashboard loads normally and the new feedback notification is visible in the notification area if unread notifications are shown there. | | Validates user-facing notification visibility where supported by the web dashboard. |

---

### Part D — Public Rating Threshold and Public Reviews

| # | Instruction | Expectation | Result | Note |
|---|---|---|:---:|---|
| 15 | Before the public rating threshold is reached, fetch `GET /api/profiles/{mentor_username}/rating/`. | The response includes the Mentor username, current public `average_rating`, and `review_count`. The public average rating has not updated from the incomplete feedback batch. | | Validates batch-based public rating behavior before threshold. |
| 16 | Before the public rating threshold is reached, fetch `GET /api/profiles/{mentor_username}/reviews/`. | The response does not expose review text from the incomplete feedback batch. | | Validates that public reviews are also threshold-gated. |
| 17 | Create additional accepted matches between the same Mentor and different Mentees until the number of Mentee-submitted feedback entries reaches the configured threshold. Submit ratings and review text for each match. | Each feedback submission succeeds once, belongs to a different Mentee match, and includes a valid timestamp. | | Test data setup for crossing the public rating threshold. |
| 18 | After the threshold feedback is submitted, fetch `GET /api/profiles/{mentor_username}/rating/` again. | The response shows the updated public `average_rating` and `review_count` for the Mentor. | | Validates threshold-triggered public rating aggregation. |
| 19 | Fetch `GET /api/profiles/{mentor_username}/reviews/` again. | The response includes threshold-visible public review entries with `rating`, `text`, and `created_at`. The reviews are public-facing and do not expose reviewer identity. | | Validates anonymous public review visibility after threshold. |
| 20 | Open the Mentor's profile page in the web app. | The profile `Snapshot` section shows the updated `Average Rating`, and the `Reviews` section shows the threshold-visible review text. | | Validates public rating and review display in web UI. |
| 21 | Submit one additional Mentee feedback after the completed threshold batch and fetch public reviews again. | The new extra review is not publicly visible until another full threshold batch is completed. | | Validates that partial batches after the threshold remain hidden. |

---

### Traceability Matrix

| Requirement ID | Requirement Description | Test Step(s) | Coverage |
|---|---|---|---|
| 1.1.6.1 | The system shall allow users to provide feedback after an interaction. | 1, 2, 3, 4, 5, 6 | Full |
| 1.1.6.2 | Feedback shall be associated with the relevant mentorship relationship. | 7, 8, 9, 10 | Full |
| 1.1.6.3 | The system shall update and display a mentor's public average rating only after receiving a defined threshold of feedback entries. | 15, 16, 17, 18, 19, 20, 21 | Full |
| 1.1.7.2 | The system shall notify users about relevant events. | 13, 14 | Partial |
| 1.1.13.1 | The system shall provide clear success and failure notifications for key actions. | 5, 8, 11, 12 | Full |
| 1.2.7.2 | The system shall enforce authorization and ownership checks on protected API endpoints. | 9, 10 | Full |
| 2.5.2 | Core entities shall include auditable timestamps. | 7, 17, 19 | Full |
| 2.5.3 | The system shall enforce data integrity constraints to prevent duplicate lifecycle records. | 6, 8 | Full |

---

### Summary of User Value Delivered

This acceptance test validates that the platform:

1. **Captures Mentor Quality Signals** — Mentees can submit structured ratings and optional review text for accepted mentors.
2. **Protects Feedback Integrity** — A mentee cannot submit duplicate feedback for the same mentorship match.
3. **Enforces Privacy and Ownership** — Unrelated users cannot view or submit match feedback.
4. **Notifies Mentors** — Mentors are informed when new feedback is submitted.
5. **Supports Trustworthy Discovery** — Public mentor ratings and reviews update only after threshold-sized batches, preventing individual early reviews from immediately shaping public perception.
