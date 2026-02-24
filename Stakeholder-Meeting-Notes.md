# Meeting Notes

## General

| Date | Location | Time | Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| Sep 24, 2026 | CmpE Lounge | 20:15 - 20:40 | Enes Öztürk |

_Note: ElevenLabs' AI Speech to Text tool is utilized._

---

## Participants

- **Customer:** [Ümit Can Evleksiz](https://github.com/umitcan07)
- **Inquirers:** Mehmet Ali Özdemir & Enes Öztürk

---

## Project Overview and Core Concept

**Question: What is the primary goal of the project?**

**Answer:** The project is a mentorship platform that enables mentors and mentees (students/clients) to find each other, specifically bringing together individuals in the same neighborhood or in close proximity.

**Question: Will there be a pricing model on the platform?**

**Answer:** No, the mentorship services offered through the platform are planned to be free of charge.

---

## User Experience and Interface (Guest & Member)

**Question: What will a guest user encounter on the homepage?**

**Answer:** Users will be greeted by a screen asking for their interests (similar to Twitter or Pinterest). Categories (Music, Art, YKS/TYT exams, etc.) will be presented step-by-step in a **tree-like structure**.

**Question: How will the search and filtering features work?**

**Answer:** Users can search by name, person, or area of expertise. Mentors can tag the services they offer as "**packages**" on their profiles (e.g., both Music and YKS training), and searches will be conducted through these tags using **Elasticsearch**.

**Question: What function will the map view have?**

**Answer:** Users will be able to see listings as **pins/flags** on a map. Mentees can search based on their location (e.g., within a 10 km radius) and choose mentors according to transportation routes.

**Question: How will users see new or popular opportunities on the platform?**

**Answer:** The Sidebar area of the interface will feature dynamic lists such as "Recently Added Listings" and "Popular Mentors."

---

## Matching and Communication Process

**Question: Will the mentor and mentee matching be automated?**

**Answer:** No, the mentee will send a proposal/request, and the mentor must manually accept this request.

**Question: How will safety and suitability be ensured during the matching request?**

**Answer:** Mentees will be asked to write a "**cover letter**" (introductory note). In this note, the mentee will state why they want to take lessons from that mentor, allowing the mentor to check for compatibility.

**Question: Which communication tools will be offered after matching?**

**Answer:**

* One-on-one chat (messaging) capability.
* A "**Unified Hub**" (Centralized Panel) for file sharing. This panel will support text files, PDFs, images, and audio recordings.

---

## Scheduling and Calendar Integration

**Question: How will appointments be managed?**

**Answer:** **Google Calendar** integration will be implemented. The mentor will define their availability slots, the mentee will select a slot, and after the mentor's final approval, the event will be automatically added to the calendar.

**Question: What is the lesson cancellation procedure?**

**Answer:** Both the mentor and the mentee will have the authority to cancel a lesson by providing a reason.

**Question: How will the notification system work?**

**Answer:** The calendar integration will already handle reminders. Additionally, email notifications will be sent when a new request arrives, or when a request is accepted or rejected. If a mobile app is used, **push notification** support will also be provided.

---

## Group Trainings and Workshops

**Question: Are there options other than one-on-one mentorship?**

**Answer:** Yes, collective trainings can be organized in a **Workshop** format. Mentors can set minimum and maximum participant numbers for these events (e.g., "I won't host it if there aren't at least 10 people").

**Question: Can a mentee attend a lesson with their own group of friends?**

**Answer:** When requesting a slot, a mentee can specify an additional request such as "two friends will be coming with me"; this will be subject to the mentor's approval.

---

## Mentor Profile Details

**Question: Will mentors be able to select specific academic levels for their lessons?**

**Answer:** Yes, mentors will be able to make specific level distinctions (e.g., primary school vs. high school math) and select multiple levels in order to differentiate scope of the course.

---

## Lesson Structure

**Question: Will mentorship sessions be limited to one-time meetings?**

**Answer:** No, the system will support a distinction between one-time and recurrent lessons.

**Question: Will there be a cover photo feature for specific mentorship listings?**

**Answer:** Yes, each mentorship listing or workshop will have its own cover photo. This allows mentees to visually distinguish between different offerings—such as a "Career in Engineering" session versus a "Life Skills for Retirees" workshop—even if they are hosted by the same mentor. This feature helps create a more engaging, marketplace-like experience for students browsing for opportunities.

**Question: Who will be responsible for equipment in practical lessons (e.g., Music)?**

**Answer:** Especially for branches like music, whether the instrument (e.g., guitar) is provided by the mentor or the mentee must be clarified in the profile/listing details.

---

## Privacy, Security, and Feedback

**Question: Will user names be clearly visible on the profile page?**

**Answer:** This will be a matter of preference. Users can choose to hide their names and show only initials (e.g., A. B.) or request that their names only be visible after a match is made.

**Question: How will the rating and feedback system be structured?**

**Answer:** Ratings can be given based on criteria such as communication quality and knowledge level after the training. Ratings will remain **anonymous**; to protect anonymity, the average score will only be updated every 5 people.

**Question: How will spam and abuse be prevented?**

**Answer:** A mentee can only send one active request to the same mentor at a time; they cannot send a new one until that meeting is completed. Additionally, mentors can report disruptive users as spam.

---

## Technical Details and References

**Question: Which technologies are planned to be used?**

**Answer:**

* **Maps:** Google Maps API (as it can be expensive), **OpenStreetMap**, or **Mapbox** alternatives are being evaluated.
* **Authentication:** **OAuth** (Login via Google, Facebook, Apple) will be preferred instead of password management.

> **Note:** Simple note-taking areas with **Markdown** support will be used instead of a complex interface for goal tracking and lesson notes.

**Question: Which sites are being used as references for design and experience?**

**Answer:**

* **Workshop experience:** Luma (lu.ma).
* **Scheduling:** Cal.com and Calendly.

---
