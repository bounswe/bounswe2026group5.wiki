## 1. Testing Strategy
Our testing strategy ensures both technical robustness and adherence to our W3C/WCAG 2.1 AA accessibility standards across our monorepo architecture:
*   **Unit Testing:**
    *   **Frontend:** Utilizing **Vitest** to test isolated React components, custom hooks, and state management to ensure UI elements behave as expected.
    *   **Backend:** Using Django’s built-in testing framework to validate Python business logic, model constraints (e.g., dual user role validations), and database interactions.
*   **API & Integration Testing:** Testing our Django REST Framework endpoints to ensure proper data serialization, authentication, and error handling when the frontend communicates with the backend.
*   **End-to-End (E2E) Testing:** Simulating real user scenarios across the entire application stack—from the React frontend through to the Django backend and database. This ensures critical user journeys, such as a Mentee successfully discovering a Mentor and completing the mentorship request workflow, function seamlessly in a production-like environment.
*   **Mock Data:** Generating seed data (mock Mentor and Mentee profiles, sample mentorship packages) to consistently test the search functionality and request workflows without relying on a production database.
*   **Automated Quality Assurance:** Utilizing our CI/CD pipeline (GitHub Actions) on every pull request to catch bugs and vulnerabilities before they merge.
*   **Manual Quality Assurance:** Requiring at least one other developer to review the proposed code changes on every pull request to catch bugs and vulnerabilities before they merge.

## 2. Test Plan Coverage & User Acceptance Criteria (UAC)
To determine if our MVP is acceptable from a user perspective, our coverage focuses strictly on validating our core value proposition: connecting 'mentees' with 'mentors' for academic and professional guidance.

**Criteria for MVP Acceptability:**
The MVP is considered successful if we validate that a Mentor can offer help, and a Mentee can successfully discover, request, and establish that connection.

**Key Scenarios & Use Cases to Validate:**
*   **Scenario A: User Registration & Authentication**
    *   *UAC:* A new user can register with email and password, receive JWT tokens, and access authenticated endpoints.
    *   *UAC:* A registered user can log in, log out (blacklisting refresh tokens), and refresh expired access tokens.
*   **Scenario B: Profile Setup & Expertise Configuration**
    *   *UAC:* A registered user can create a profile with display name, bio, title, and location, and select a mentorship mode (Mentor, Mentee, or Both).
    *   *UAC:* A registered user can edit their profile information (bio, title, location) and select their mentorship role (Mentor, Mentee, or Both), and these updates are correctly reflected in their public profile.
    *   *UAC:* A user can associate expertise fields with their profile, including a proficiency level.

*   **Scenario C: Mentor Availability**
    *   *UAC:* A Mentor can create availability slots with start and end times.
    *   *UAC:* The system prevents overlapping availability slots for the same Mentor.
*   **Scenario D: Mentorship Request & Matching**
    *   *UAC:* A Mentee can send a mentorship request (with an optional cover letter) to a Mentor.
    *   *UAC:* The system prevents duplicate pending requests for the same mentor-mentee pair.
    *   *UAC:* A Mentor can accept or reject a request, which automatically creates a Match record upon acceptance and sets the response timestamp.