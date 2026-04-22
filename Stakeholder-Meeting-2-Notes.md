# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| 18.02.2026 | Meet | 19.00-19.30 | Enes Öztürk |

---

## 👥 Participants

| Name                     | Status |
|--------------------------|:--------:|
| Barkın Akkol             | ✅     |
| Ebubekir Sıddık Erden    | ✅     |
| Turgut Gürel             | ✅     |
| Enes Öztürk              | ✅     |
| Göksel Deniz Çelik       | ✅     |
| İnan Kazancı             | ✅     |
| Mehmet Ali Özdemir       | ✅     |

---

📋 Agenda

- Evaluate the friction points in the user onboarding and mentor discovery phases.
- Discuss the psychological and practical dynamics of the "Mutual Mentorship" and "Time Tunnel" features.
- Validate the manual matching (cover letter) process vs. user drop-off rates.
- Assess the effectiveness of our planned feedback and privacy mechanisms from an expert standpoint.
- Address the full user journey: from "cold start" to the natural end of a mentorship relationship.

💬 Elicitation Questions for Experts

Part 1: Mentorship Dynamics & Human Interaction (For Mentorship Experts)
1. The "Cover Letter" Barrier vs. Quality

Context: Instead of algorithmic matching, we decided that mentees will apply to mentors by writing a short "cover letter" introducing themselves. However, we did not make this field mandatory (it can be left blank).

Question: As someone with years of mentorship experience, what do you want to see in the initial contact? How should we balance preventing mentee drop-off during the application phase with creating a high-quality matching filter? How should the UI encourage the mentee to write a thoughtful message?

2. Mutual Mentorship Dynamics

Context: On our platform, a user has the flexibility where Person A can teach coding to Person B, while Person B teaches archery to Person A.

Question: In the real world, what are the power dynamics or expectation mismatches that arise in such "skill exchange" or mutual mentorship scenarios? Would it be healthier for the system to treat this relationship as two separate, independent processes or as a single "partnership"?

3. The "Time Tunnel" and Milestone Tracking

Context: We are designing a "Time Tunnel" to visualize the journey between a mentor and mentee (e.g., "had coffee," "learned Python basics," "got a job").

Question: In a mentorship relationship, what are the motivating milestones that are truly worth tracking? How should failures, pauses, or "deviations from the goal" be reflected in this tunnel so that the user doesn't feel punished?

Part 2: User Experience & Behavioral Design (For UX Experts)
4. Map View vs. Cognitive Overload

Context: To discover mentors, we are planning a Pinterest-style interest selection and a location-based (e.g., 10 km radius) Map View.

Question: How does showing a service that requires trust and professionalism, like mentorship, as a "pin" on a map affect user perception (e.g., does it feel too much like Uber or Tinder)? In a platform aiming for a clean, well-structured interface, what would be the most elegant UX solution to combine "Virtual Communities" with physical locations on a map?

5. "Guest" User Teasing (Guest User Limitations)

Context: We decided that unregistered Guest users can search for mentors and view the "public" parts of their profiles, but they cannot initiate communication.

Question: What is the critical "breaking point" that convinces a guest user to register? When showing profiles, what information (e.g., reviews, time tunnel achievements, calendar availability) should be hidden or shown to create a "Fear of Missing Out" (FOMO) and increase the conversion rate?

6. The 5-Review Threshold for Feedback Visibility

Context: To prevent mentors from being dogpiled or losing motivation after their first bad review, we decided that average ratings will only update after 5 reviews have been accumulated.

Question: From a UX perspective, would a mentee who doesn't see the rating change immediately perceive the system as "not transparent" or feel like "my feedback doesn't matter"? What are the best UI patterns to motivate users to give honest feedback while remaining anonymous?

Part 3: Advanced Interaction and System Loop (UX & Mentorship)
7. The "Cold Start" Problem and Trust Building

Context: When the platform first launches or a new mentor joins, their "Time Tunnel" will be empty, and they will have no feedback/reviews.

Question: How should we create an illusion or incentive in the interface to make an empty mentor profile look trustworthy and appealing to a mentee? From a UX perspective, how can we lower the barrier to sending that first message to an expert with zero reviews?

8. The Psychology of Rejection and Preventing Churn

Context: Mentors have the right to reject "cover letter" applications from mentees.

Question: When a mentee is rejected, how should the application communicate this (UX writing and flow) so the user doesn't get frustrated and delete the app (churn)? Instead of bluntly saying "You were rejected," what kind of "soft landing" can be designed to guide them to other mentors?

9. Natural Death: The End of a Mentorship Relationship

Context: Many mentorship relationships eventually go quiet (ghosting) and are left hanging. In our system, we celebrate achievements with the "Time Tunnel," but it is not clear how we handle the end.

Question: How "should" a healthy mentorship relationship end? Is it a good idea for the system to detect when the relationship has run its course and offer both parties an official "Graduation" or "Closure," or should it be allowed to end naturally (silently)?

10. "Ghosting" and Loss of Momentum

Context: We have a messaging module, but people typically lose momentum after the 3rd or 4th meeting/message.

Question: In your experience, when does the energy drop the most during the mentorship process? How can the system provide "elegant nudges" to re-engage users without overwhelming them (e.g., avoiding cheap notifications)?

11. Physical Meetup Safety and Psychological Boundaries

Context: With the "Neighborhood/Campus" concept, we are connecting people within a 15 km radius and potentially encouraging them to get coffee or do workshops (physical meetups).

Question: Without imposing formal and boring Terms of Service, how do we make physical meetup boundaries (e.g., "meet in public places") feel like a natural part of the interface? How can we weave safety into the UI without making the user paranoid?