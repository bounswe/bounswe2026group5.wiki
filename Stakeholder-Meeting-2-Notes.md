# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| April 22, 2026 | Microsoft Teams | 14.00-14.55 | Mehmet Ali Özdemir |

---

## 👥 Participants

| Name                     | Status |
|--------------------------|:------:|
| Barkın Akkol             | ✅     |
| Mehmet Emin Algül        | ✅     |
| Göksel Deniz Çelik       | ✅     |
| Ebubekir Sıddık Erden    | ❌     |
| Turgut Gürel             | ✅     |
| İnan Kazancı             | ✅     |
| Enes Öztürk              | ✅     |
| Mehmet Ali Özdemir       | ✅     |

---

## 📋 Agenda

1. Review overlapping concepts with the experts' "Mentruva" project (connecting retired/EYT professionals with youth).
2. Evaluate the friction points in user onboarding, specifically the "Cover Letter" application process.
3. Discuss technical and UX approaches to the "Time Tunnel" milestone tracking.
4. Assess community-based mentor discovery vs. global search.
5. Address data privacy (KVKK) and safety for physical meetups.
6. Explore advanced mentorship frameworks (T-Shape, M-Shape, Situational Leadership).

## 💬 Discussion Summary & Decisions

### Onboarding Barrier & The "Cover Letter"
- **The Problem:** Relying strictly on written "cover letters" for initial contact can be tedious. Users (especially older mentors) often dislike reading or writing long paragraphs, which could lead to high drop-off rates.

- **Expert Insight:** Since mentors on this platform are essentially volunteers offering their time for free, imposing strict, high-effort entry requirements could deter them.

- **Decision/Recommendation:** Provide multiple, low-friction options for self-introduction. Instead of forcing text, allow users to present themselves via:

  - A short 2-minute introduction video.
  - An audio recording.
  - Linking an external professional profile (e.g., LinkedIn).
  - A quick gamified personality/color test to assess teaching and learning styles.

### Matching Mechanism & AI Integration

- **Current State:** Manual search and filtering based on user preferences.

- **Expert Insight:** Relying solely on user self-reporting (which often mimics exaggerated LinkedIn success stories) is not always an accurate measure of a good mentor-mentee fit.

- **Recommendation:** Consider introducing an AI layer in the future to recommend matches based on analyzed personality traits, learning styles, and communication habits (derived from the onboarding games/videos) to pair people scientifically, much like complementary zodiac signs.

### Community-Based Discovery Focus
- **Project Shift:** The team noted that as the project reaches its final milestones, the focus is shifting heavily toward localized "neighborhood/campus" communities.

- **Mechanism:** Rather than purely searching "I want to learn Python," mentees will see a community feed showing which local mentors are actively teaching nearby, naturally incentivizing users to reach out to active, visible members in their vicinity.

### "Time Tunnel" & Real-World Tracking
- **The Concept:** A timeline interface tracking the mentorship journey (e.g., "Met for coffee," "Learned React").

- **Expert Insight:** Users often forget to manually log real-world meetups, or malicious users might fake them.

- **Recommendation:** Implement a geolocation-based verification system. If the app is open during a scheduled calendar session and detects that both the mentor and mentee share the same physical location, the system should automatically "tick" the meetup as completed and add it to the Time Tunnel without requiring manual user input.

### Feedback Mechanisms
- **Current State:** Mentors and mentees can leave mutual reviews and star ratings.

- **Recommendation:** Further down the line, an AI agent could silently evaluate online sessions (e.g., tracking the frequency of questions asked, engagement levels) to provide objective, scientific feedback to both parties on how productive the session was, supplementing the subjective human reviews.

### Security & Data Privacy (KVKK)
- **The Problem:** Displaying full names, photos, and locations to unverified strangers on a web application is highly risky.

- **Expert Insight:** Bad actors could use the platform to stalk or harass users.

- **Decision:**

  - Implement strict, legally compliant KVKK (Data Privacy) consent forms during onboarding.
  - Strongly encourage or enforce the use of nicknames rather than real full names on public-facing profiles.
  - Reveal sensitive data only after a match is mutually accepted.

### Advanced Mentorship Frameworks
- **Takeaway:** To improve how mentors define themselves and how the system categorizes them, the team should research established career and learning models:

  - **I-Shape, T-Shape, and M-Shape (Swiss Army Knife):** Frameworks to identify if a mentor is deeply specialized in one single thing (I), specialized in one thing but capable in many (T), or a multi-disciplinary expert (M).

  - **Situational Leadership:** Understanding that different mentees require entirely different styles of guidance based on their current stage of learning.