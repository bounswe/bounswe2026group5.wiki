# Stakeholder Meeting

## General

|     Date     |  Location   |     Time      | Note Taker  |
| :----------: | :---------: | :-----------: | :---------: |
| Sep 24, 2026 | CmpE Lounge | 20:15 - 20:40 | Enes Öztürk |

_Note: ElevenLabs' AI Speech to Text tool is utilized._

---

## Participants

- **Customer:** [Ümit Can Evleksiz](https://github.com/umitcan07)
- **Inquirers:** Mehmet Ali Özdemir & Enes Öztürk

---

## Meeting Notes

**Project Overview and Core Concept**

- **Goal:** The platform is envisioned as a mentorship hub to connect mentors and mentees, with a strong recommendation to facilitate matches based on close physical proximity or neighborhood.

**User Experience and Interface (Guest & Member)**

- **Onboarding:** The homepage could greet users with an interest-selection screen (similar to Pinterest), potentially utilizing a tree-like category structure (e.g., Music, Art, Exams).
- **Search & Filtering:** Consider allowing users to search by name, role, or expertise. Mentors might be able to tag their services as "packages," making them searchable via an engine like Elasticsearch.
- **Map View:** A map view is proposed where listings appear as pins. This would allow mentees to search within a specific radius (e.g., 10 km) to find accessible mentors.
- **Discovery:** The interface could feature dynamic sidebars highlighting "Recently Added Listings" and "Popular Mentors" to improve discoverability.

**Matching and Communication Process**

- **Matching:** It is recommended that matching be manual, where mentees submit requests and mentors approve them.
- **Screening:** To ensure compatibility, mentees could be prompted to include a "cover letter" or introductory note with their request.
- **Communication Tools:** After a match, the platform should ideally offer one-on-one messaging and a "Unified Hub" for sharing text files, PDFs, images, and audio.

**Scheduling and Calendar Integration**

- **Appointments:** Integrating a third-party tool like Google Calendar is suggested for managing availability slots and booking.
- **Cancellations:** Both parties should ideally have the ability to cancel a session, provided they supply a reason.
- **Notifications:** Alongside calendar reminders, the system could utilize email notifications for request updates, with push notifications considered if a mobile app is developed.

**Group Trainings and Workshops**

- **Format:** The platform might support collective training sessions or "Workshops" where mentors can set minimum and maximum participant thresholds.
- **Group Requests:** Mentees could potentially request slots for themselves and a group of friends, subject to the mentor's approval.

**Mentor Profile Details & Lesson Structure**

- **Academic Levels:** Mentors should be encouraged to specify the academic or experience level of their lessons (e.g., primary school vs. high school math).
- **Recurrence:** Consider supporting both one-time meetings and recurring lesson schedules.
- **Visuals:** Allowing custom cover photos for specific mentorship listings or workshops is suggested to create an engaging, marketplace-style experience.
- **Equipment:** For practical lessons, the listing details should clearly state who is responsible for providing the necessary equipment (e.g., instruments).

**Privacy, Security, and Feedback**

- **Anonymity:** Users could be given the option to display only their initials publicly, revealing full names only after a successful match.
- **Feedback:** An anonymous rating system is recommended. To protect user identity, the system might only update a mentor's visible average score after receiving a batch of new ratings (e.g., every 5 reviews).
- **Anti-Spam:** To prevent abuse, mentees could be restricted to one active request per mentor at a time. Mentors should also have the ability to report disruptive users.

**Technical Considerations**

- **Mapping:** Alternative APIs like OpenStreetMap or Mapbox are recommended for evaluation alongside Google Maps API.
- **Authentication:** OAuth (Google, Apple, etc.) is highly preferred over traditional password management.
- **Notes:** Simple note-taking areas with Markdown support are suggested over complex custom editors.

---
