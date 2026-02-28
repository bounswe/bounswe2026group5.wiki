# Glossary

- **Mentorship**: A relationship where one user (mentor) provides guidance/experience to another user (mentee) within a defined skill/topic area.
- **Mentor**: A registered user who offers mentorship in one or more skills/topics.
- **Mentee**: A registered user who requests mentorship in one or more skills/topics.
- **Skill/Topic**: A category used to describe mentorship areas (e.g., coding, archery, interview prep). Skills are not verified by the system.
- **Match**: A connection between a mentor and mentee established through the platform.
- **Feedback**: A mutual evaluation provided by mentor and mentee after a mentorship interaction.
- **Report**: A user-submitted complaint about inappropriate or problematic communication or behavior.
- **Guest**: A non-logged-in user who can browse/search mentors but cannot communicate.
- **User**: A registered, authenticated account that can use mentorship and messaging features.
- **Admin**: A privileged account that can manage users and handle reports, but cannot read private messages by default.
- **Notification**: A system message delivered to users (e.g., email/in-app) about relevant events.

---

# Requirements

## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 User Types

- 1.1.1.1 There shall be 3 types of users: guests, users, and admins.

##### 1.1.1.1 Guests

- 1.1.1.1.1 Guests shall not be able to initiate communication (e.g., messages) with registered users.
- 1.1.1.1.2 Guests shall be able to register as a user account.

##### 1.1.1.2 Users

- 1.1.1.2.1 Users shall be able to authenticate using an email and password.
- 1.1.1.2.2 Users shall be able to act as a mentor, a mentee, or both simultaneously.
- 1.1.1.2.3 Users shall be able to have multiple mentorship relationships concurrently.

##### 1.1.1.3 Admins

- 1.1.1.3.1 Admins shall be able to manage user accounts (e.g., suspend/ban).
- 1.1.1.3.2 Admins shall be able to review and process user reports.
- 1.1.1.3.3 Admins shall not be able to read private user-to-user messages by default.

---

#### 1.1.2 Sign Up & Login

- 1.1.2.1 Users shall be able to sign up by providing an email address and a password.
- 1.1.2.2 Email addresses shall be unique across all accounts.
- 1.1.2.3 User passwords shall meet minimum safety criteria.
- 1.1.2.4 Users shall be able to log in and log out of the system.
- **[NEW]** 1.1.2.5 The system shall support user authentication via third-party OAuth providers (e.g., Google, Apple, Facebook) in addition to email and password.

---

#### 1.1.3 Profiles & Visibility

- 1.1.3.1 Users shall have profile pages.
- 1.1.3.2 Users shall be able to provide profile information including a description/about section.
- 1.1.3.3 The system shall support profile fields with visibility settings (public vs. hidden/optional).
- 1.1.3.4 Guests shall be able to view only the public parts of user profiles.
- 1.1.3.5 Users shall be able to edit their profile information.
- 1.1.3.6 User profiles should include a picture field.
- **[NEW]** 1.1.3.7 The system shall allow users to choose to display only their initials publicly, revealing their full name only to matched users.

---

#### 1.1.4 Mentorship Roles and Relationships

- 1.1.4.1 The system shall support many-to-many mentorship relationships (a user may have multiple mentors and multiple mentees).
- 1.1.4.2 The system shall allow mutual mentorship between two users (a user may mentor another user in one skill while being mentored by the same user in another skill).
- 1.1.4.3 The system shall support mentorship topics/skills as metadata for matching and discovery.
- 1.1.4.4 The system shall allow users to send mentorship requests to mentors.
- 1.1.4.5 The system shall allow mentors to accept or reject received mentorship requests.
- **[NEW]** 1.1.4.6 The system shall allow mentors to create specific mentorship "packages" or listings, detailing distinct academic/skill levels and custom cover photos.
- **[NEW]** 1.1.4.7 The system shall allow mentors to specify equipment requirements and note who is responsible for providing them for practical lessons.
- **[NEW]** 1.1.4.8 The system shall require mentees to include a text-based introductory note (cover letter) when submitting a mentorship request.
- **[NEW]** 1.1.4.9 The system shall restrict mentees to having only one active or pending mentorship request per mentor at any given time to prevent spam.

---

#### 1.1.5 Messaging

- 1.1.5.1 Users shall be able to exchange messages with other users.
- 1.1.5.2 Messages shall be private between the communicating users.
- 1.1.5.3 The system shall provide a mechanism for users to report problematic communication.
- **[NEW]** 1.1.5.4 The system shall provide a centralized hub within the messaging interface for sharing files (e.g., PDFs, images, text, and audio).
- **[NEW]** 1.1.5.5 The system shall support Markdown formatting for user messages and simple note-taking areas.

---

#### 1.1.6 Feedback

- 1.1.6.1 The system shall allow mentors and mentees to provide feedback to each other after an interaction.
- 1.1.6.2 Feedback shall be associated with the relevant mentorship relationship.
- **[NEW]** 1.1.6.3 The system shall update and display a mentor's average public rating only after receiving a defined threshold of new feedback entries (e.g., every 5 reviews) to preserve user anonymity.

---

#### 1.1.7 Notifications

- 1.1.7.1 The system shall provide a notification mechanism to inform users about relevant events.
- 1.1.7.2 Notifications shall be delivered only to users directly affected by the triggering event.

---

#### 1.1.8 Scheduling

- 1.1.8.1 Users shall be able to create and manage availability schedules.
- 1.1.8.2 Users shall be able to view their upcoming mentorship sessions in the form of a calendar.
- 1.1.8.3 Users shall be able to reschedule their upcoming mentorship sessions from the calendar.
- 1.1.8.4 Users shall be able to cancel their upcoming mentorship sessions from the calendar.
- 1.1.8.5 Users should be able to open the mentor's profile page from the classes shown on the calendar.
- **[NEW]** 1.1.8.6 The system shall integrate with external calendar services (e.g., Google Calendar) to sync availability and appointments.
- **[NEW]** 1.1.8.7 The system shall support scheduling for both one-time meetings and recurring mentorship sessions.

---

#### **[NEW]** 1.1.9 Group Sessions and Workshops

- **[NEW]** 1.1.9.1 The system shall allow mentors to create and schedule collective training sessions (workshops).
- **[NEW]** 1.1.9.2 The system shall allow mentors to define minimum and maximum participant thresholds for workshops.
- **[NEW]** 1.1.9.3 The system shall allow mentees to request group attendance (e.g., bringing friends) for a session, subject to mentor approval.

### 1.2 System Requirements

#### 1.2.1 Mentorship Discovery

- 1.2.1.1 The system shall allow searching mentors by skill/topic.
- 1.2.1.2 The system shall allow viewing mentor profiles as search results.
- 1.2.1.3 The system shall allow guests to search and view mentors without authentication.
- 1.2.1.4 The system shall allow filtering the mentors by criteria
- **[NEW]** 1.2.1.5 The system should allow users to view mentor listings on an interactive map interface.
- **[NEW]** 1.2.1.6 The system should allow users to filter mentors by geographical distance or radius.
- **[NEW]** 1.2.1.7 The system shall feature dynamic UI lists to improve discovery, such as "Recently Added Listings" and "Popular Mentors".

---

#### 1.2.2 Privacy and Reporting

- 1.2.2.1 The system shall provide admins with a report review interface.
- 1.2.2.2 The system shall not provide admins direct access to read user messages unless required by a report workflow.

---

#### 1.2.3 Forum

- 1.2.3.1 The system may include a forum feature as a “nice-to-have” capability.
- 1.2.3.2 If implemented, the forum shall support reading content by guests and posting by users.

---

#### 1.2.4 Platform Support

- 1.2.4.1 The system shall provide a web application interface.
- 1.2.4.2 The system shall provide a mobile application interface.

#### 1.2.5 External Service Integrations

- **[NEW]** 1.2.5.1 The system shall utilize a mapping API (e.g., Google Maps API, OpenStreetMap, or Mapbox) to render location-based mentor discovery.

---

## 2. Non-functional Requirements

### 2.1 Constraints

- 2.1.1 The system shall not include monetization features.
- 2.1.2 The system shall not include skill verification mechanisms (e.g., certification checks).
- 2.1.3 All third-party libraries used in the project shall be open-source.

### 2.2 Privacy

- 2.2.1 Private messages shall not be publicly visible.
- 2.2.2 The system shall allow users to control the visibility of optional profile fields.

### 2.3 Security

- 2.3.1 User passwords shall be stored as hashed in the database.
- 2.3.2 The system shall ensure that one email corresponds to one account.

### 2.4 Accessibility

- 2.4.1 Accessibility compliance is not a priority requirement in the current phase.
