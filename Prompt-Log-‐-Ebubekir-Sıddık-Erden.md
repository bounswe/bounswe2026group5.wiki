This page documents my AI tool usage and the prompt records that were preserved during the project. Prompt logging was not fully systematic from the beginning of the term; therefore, the log below contains the records that were available and retained from my development process.

The following entries summarize the preserved prompt records grouped by tool.

## Codex

### 1
**Date:** 19.04.2026 

I am a mobile developer, and we are receiving error messages from the backend that are not displayed with a proper UI. I want to improve that. In the onboarding flow (`register.tsx`) we should allow updating the suggested username. Finally, in `SessionDetailsModal.tsx` we currently set the meeting type to "online" for all sessions — check whether the backend supports this field or if we are auto-completing it. If the backend supports it, make it selectable during the booking flow; if not, remove that part.

We are working on a software engineering course project, so I want the work to be professional. Align new code with the project theme and standards. We'll develop in a feature branch (e.g., `feat/*`) and commit meaningfully using prefixes like `feat:`, `fix:`, and `test:`. We will create tests. First, check whether the backend fully supports the required fields and create a plan. We can only change the `mobile` folder right now, so if anything is amiss before we start, say so.

---

### 2
**Date:** 19.04.2026 

In the mobile folder, `index.tsx` (`mobile/app/(tabs)/index.tsx`) contains a bell icon for notifications. I believe the backend now supports notifications, so I want to integrate them into the mobile app. Notifications should include incoming messages, accepted requests, canceled/rescheduled sessions, new requests, etc. We can consider adding the bell icon to other pages besides Profile if that makes sense.

This is a course project, so be professional: align code with theme and standards. We'll work in a branch like `feat/mobile-notifications` and commit with meaningful prefixes (`feat:`, `fix:`, `test:`). Create tests. First, verify whether the backend fully supports notifications and produce a plan.

---

### 3
**Date:** 21.04.2026 

In `register.tsx` (`mobile/app/register.tsx`): can we make the username editable during onboarding and warn the user that this will be their username?

---

### 4
**Date:** 21.04.2026 

Inspect the changes made in this branch and provide a review comment for the PR (no code changes required).

---

### 5
**Date:** 24.04.2026 

In the `mobile` folder, something is wrong with registration, requests, or sessions queries. I cannot connect to the backend and receive errors. Please investigate.

---

### 6
**Date:** 28.04.2026 

The search bar in [discover.tsx](mobile/app/(tabs\)/discover.tsx) showing only the very bottom part of the text in live but in simulator it looks good. Did we add too much padding or search bar too narrow? What is the problem?

---

### 7
**Date:** 28.04.2026 

Merge `dev` into this branch for synchronization, then review new backend changes on `dev` that we can implement in the mobile app. Relevant backend PRs/changes include:
- #439`feat(profiles): Community Tag notifications` 
- #440 `feat(profiles): Community Tag update (PATCH) API`
- #439 `feat(profiles): Popular Community Tags API`
- #438 `feat(profiles): Community Tag members list API` 
- #437 `feat(profiles): Community Tags (Public Groups) API`
- #436 `feat(auth): add email verification token flow and gate mentorship requests`

---

### 8
**Date:** 28.04.2026 

I suggest the following feature flow:
- Remove the Schedule tab from the bottom bar and hide the page under the "View All" button in `index.tsx` (`mobile/app/(tabs)/index.tsx`) under "Your Sessions". Instead, add a Communities tab to show communities and related posts (backend for posts not yet implemented; we'll add the UI structure first).
- Community discovery: hide the "Popular" and "Recently added" buttons under a new "Sort by" control next to the filter button. Make the Discover page consist of two tabs: one for Mentors and one for Communities. Also allow filtering mentors by community tags if possible.
- Add tags to user profiles.
- For email verification, show warnings in the Dashboard or Profile indicating that full features require verifying the email. Use existing warning templates for consistency.

How does this plan sound? Am I missing anything? We'll work in a dedicated branch and commit professionally with `feat:`, `fix:`, etc.

---

### 9
**Date:** 30.04.2026 

For our `bounswe2026group5` repo on GitHub we need a data-filling policy. Please explain:
- How you will populate and validate the data needed to support meaningful testing.
- What your strategy is to accumulate test data.
- Whether you will generate synthetic data or use existing datasets.
- Which methodologies you will use.
- How you will validate that the test data reflects realistic usage scenarios.

---

### 10
**Date:** 30.04.2026 

Act as a Product Owner and Senior QA. You have access to our repository and understand our platform's features. Follow the System Requirements Specification (SRS) strictly.

Design a concrete Acceptance Test for a core user flow. Unlike a technical E2E test, this Acceptance Test must validate that we are "building the right thing" from the user's/stakeholder's perspective. Focus on business value, user goals, and explicitly satisfy the related system requirements.

Context:
- Target Epic/Scenario: Meeting Session Management — viewing, rescheduling, and canceling sessions.

Please format the output exactly according to the schema below. The "Instruction" and "Expectation" fields must be written from the user's perspective (e.g., "As a Mentee...", "The system should...").

Acceptance Test Details:
- **Feature/Epic:** [Epic Name]
- **Name:** [Test Case Name focusing on User Goal]
- **Id:** [e.g., AT-001]
- **Description:** [A business-oriented explanation of the user value being verified]
- **Prerequisite:** [Required system/user state, e.g., "A registered user with a 'Mentee' role is logged in, and there is at least one active Mentor offering 'Python' skills."]

Test Steps:
Generate a markdown table with the following columns: `#`, `Instruction`, `Expectation`, `Result`, and `Note`.

| # | Instruction | Expectation | Result | Note |
|---|---|---|---|---|
| 1 | [e.g., As a Mentee, navigate to the mentor discovery page and filter by the 'Python' skill.] | [e.g., The system lists active Python mentors. The user can view their public profile cards.] | | |
| 2 | [e.g., Click 'Request Mentorship' on a mentor's profile, leave the cover letter empty, and submit.] | [e.g., The system successfully submits the request, shows a success notification, and limits the mentee to one active request per mentor (Req: 1.1.4.7 & 1.1.4.8).] | | |

Guidelines for generation:
1. Break down actions into single, logical steps.
2. Connect expectations back to our specific requirements where possible (e.g., mention that an empty cover letter is allowed).
3. Be precise: write "Click the 'Login' button" instead of just "Click login"; write "Verify that the '/feed' URL is loaded and the user avatar is visible" instead of "Check if it works." 

---

### 11
**Date:** 29.04.2026 

| Requirement                                                     | Supported now? | Notes                                                                               |
| --------------------------------------------------------------- | -------------: | ----------------------------------------------------------------------------------- |
| `is_email_verified` in mobile user type                         |            Yes | Added in `mobile/lib/auth/types.ts` and `mobile/lib/queries/authQueries.ts`         |
| Dashboard warning for unverified users                          |            Yes | `DashboardScreen` shows “Verify your email” warning                                 |
| Resend verification email button                                |            Yes | Uses `POST /api/auth/resend-verification/` via `useResendEmailVerificationMutation` |
| Test for warning + resend                                       |            Yes | Added in `dashboard.test.tsx`                                                       |
| Verification page/screen                                        |             No | No `/verify-email` or equivalent screen                                             |
| Route/deep link that reads token                                |             No | No token extraction from URL                                                        |
| API call to `GET /api/auth/verify-email/?token=...`             |             No | Only resend is implemented                                                          |
| Success/failure verification states                             |             No | No screen exists yet                                                                |
| Refresh user after successful verification                      |             No | Impossible currently because verification screen is missing                        |
| Redirect after successful registration to verify-pending screen |     Not really | There is a dashboard warning, but no dedicated pending screen                       |
| Special handling for mentorship request `403`                   |    Not clearly | I don’t see a verification-specific mentorship request error flow                   |

For email verification on mobile only: are we implementing these items? Does the backend support them? How does the backend currently verify (does it only send email)? I don't think we need a separate tab because the user will go to their email to verify. Do we need an email template? How do we detect that the user is verified?

---

### 12
**Date:** 01.05.2026 

Can you review PRs #445 and #444? I think they add an activity tracker. I'm not sure whether showing raw activity on profiles is appropriate because mentorship is many-to-many. Should we group events or present them as aggregated stats? Alternatively, add a "View Details" action in `ConnectionActionsSheet.tsx` (`mobile/components/connections/ConnectionActionsSheet.tsx`) to show details (e.g., a graph or timeline). Explore options and propose an approach.

---

### 13
**Date:** 01.05.2026 

We are planning posts that share progress with connections or post in communities, and these will appear on profile and community pages. Where does the timeline/milestone concept fit into this plan? Help clarify how to use Journey and milestones reasonably for this project and correct any missing or incorrect parts now.

---

### 14
**Date:** 01.05.2026 

The team has discussed this issue and the decision is to use the same structure for timeline events (journey logs and milestones) and posts with different fields filled.

Separate the posts/events into the following categories:

Automatically-Generated Timeline Events:
These are kept per match, and only the mentor-mentee are able to view them in the context of their mentorship relationship.
Manually-Created Timeline Events:
Created by the mentor or mentee in the context of their mentorship relationship. Ask the authoring user to display the event in their profile page during timeline event creation.
Profile Posts:
Created by a user in the context of their own page. Shown only on their own profile. (Note: the previous and the next category of posts are also able to be shown on a user's profile, hence a profile might include more than just profile posts)
Community Posts:
Created by a user in the context of a community. Ask the authoring user to display the event on their profile during post creation. Allow the user to display the event on their own profile.
Existing issues will be amended to reflect the new rules and their implementation details.

i think we come to a conclusion like this in latests issue

---

### 15
**Date:** 02.05.2026 

Can you make success cards integrate with the toast notification system?

---

### 16
**Date:** 02.05.2026  

**Product Model**
Use the unified `TimelineEvent` backend model from PR #459/#462, but keep UI concepts separate:

- `AGTE`: automatically generated timeline events. Private, match-scoped. Only shown in a mentorship Journey/Time Tunnel.
- `MCTE`: manually created timeline events. Private by default, match-scoped. Created by mentor/mentee inside Journey. Can optionally be shown on the author’s profile via `show_on_profile`.
- `PrP`: profile posts. Created directly on a user profile. Public/profile-facing.
- `CoP`: community posts. Created in a community. Shown on community page, optionally on author profile.

Important UI distinction:
`TimelineEvent` is the storage shape. “Journey” and “Posts” are different user-facing surfaces.

**Main Rule**
Connections show private journeys. Profiles and communities show posts.

Do not show raw private timeline/journey on profile pages. A profile may show shared MCTE, but as a post card labeled something like “Journey milestone,” not as the full match timeline.

**Branch Scope**
Mobile only. Treat PR #459 and #462 as backend source of truth. Do not edit backend.

**Pages To Implement**

**1. Connections**
Files likely involved:
- `mobile/app/(tabs)/connections.tsx`
- `mobile/components/connections/ConnectionActionsSheet.tsx`
- tests under `mobile/__tests__/app/connections.test.tsx`
- tests under `mobile/__tests__/components/connections/ConnectionActionsSheet.test.tsx`

Add a `View Journey` / `View Details` action in `ConnectionActionsSheet`.

Behavior:
- If selected connection has one `matchId`, navigate directly to Journey screen.
- If it has multiple `matchIds`, do not silently use `matchIds[0]`. Show a match picker or pass the ids to a detail selector.

Connections Journey should show:
- `AGTE`
- `MCTE`

Connections Journey should not show:
- `PrP`
- `CoP`

**2. Private Journey Screen**
Suggested route:
```ts
/(tabs)/connections/timeline/[matchId]
```

Suggested new files:
- `mobile/app/(tabs)/connections/timeline/[matchId].tsx`
- `mobile/components/timeline/TimelineEventList.tsx`
- `mobile/components/timeline/TimelineEventCard.tsx`
- `mobile/components/timeline/TimelineEventComposer.tsx`
- `mobile/components/timeline/TimelineEventEditSheet.tsx`

Render:
- `AGTE` as non-editable system events.
- `MCTE` as authored milestones/progress/social moments.
- Trust backend `is_editable`, but defensively compare `author.id` to current user if available.
- Show `show_on_profile` badge for MCTE.

MCTE composer:
- event type: `achievement`, `social`, `progress`
- content
- timestamp, default to now if no date picker exists yet
- toggle: `Show on my profile`

API expected from #462:
```ts
GET    /api/mentorship/matches/{matchId}/journey/
POST   /api/mentorship/matches/{matchId}/journey/events/
PATCH  /api/mentorship/matches/{matchId}/journey/events/{eventId}/
DELETE /api/mentorship/matches/{matchId}/journey/events/{eventId}/
```

**3. Query Hooks**
File:
- `mobile/lib/queries/mentorship.ts`

Add types:
```ts
type TimelineCategory = "AGTE" | "MCTE" | "PrP" | "CoP";
type MCTEEventType = "achievement" | "social" | "progress";
```

Add hooks:
- `useMatchJourneyQuery(matchId?: string)`
- `useCreateTimelineEventMutation(currentUsername?: string)`
- `useUpdateTimelineEventMutation(currentUsername?: string)`
- `useDeleteTimelineEventMutation(currentUsername?: string)`

Invalidate:
- `["mentorship", "matches", matchId, "journey"]`
- optionally `["profiles"]` when `show_on_profile` changes.

**4. Profile Posts Preview**
Files likely:
- `mobile/app/(tabs)/profile.tsx`
- `mobile/app/(tabs)/user/[username].tsx`
- new `mobile/components/profile/ProfilePostsPreview.tsx`

Add a horizontal `Posts` section, but only if a backend endpoint exists. If not, leave a clean integration placeholder/TODO.

Profile posts preview should eventually include:
- `PrP`
- `MCTE` where `author` is profile owner and `show_on_profile=true`
- `CoP` where `author` is profile owner and `show_on_profile=true`

Exclude:
- `AGTE`
- private MCTE
- other participant’s private journey entries

Add `View All Posts` button to route to a posts page.

Suggested route:
```ts
/(tabs)/user/[username]/posts
```

**5. User Posts Page**
Future/optional if endpoint exists.

Show all profile-visible posts:
- direct profile posts
- shared journey milestones
- community posts shared to profile

Possible tabs later:
- All
- Profile
- Journey
- Community

Do not show full Time Tunnel here.

**6. Community Posts**
Existing community detail has placeholder copy for posts.

Files:
- `mobile/app/(tabs)/community/[tagId]/index.tsx`

Eventually replace placeholder with `CoP` feed when backend endpoint exists.

Community page should show:
- `CoP` for that community

Exclude:
- `AGTE`
- private `MCTE`
- profile-only `PrP`

**Backend/API Missing Notes**
Document these in the mobile PR description:

- Need final confirmation of #462 merged response shape.
- Need profile posts endpoint, probably:
```http
GET /api/profiles/{username}/posts/
```
Returns `PrP`, shared `MCTE`, shared `CoP`; never returns `AGTE`.

- Need community posts endpoint, probably:
```http
GET /api/profiles/tags/{tag_id}/posts/
```
Returns `CoP`.

- Need create profile post endpoint for `PrP`.
- Need create community post endpoint for `CoP`.
- Need backend to ensure shared `MCTE` does not leak private match data such as match id, partner identity, or AGTE payloads.
- Need past connections/history endpoint if users should revisit Journey after a connection is deactivated, because current matches endpoint may only return active matches.

**Suggested Mobile Commits**
1. Add journey/event query hooks and types.
2. Add `View Journey` action from connection sheet.
3. Add Journey screen rendering `AGTE + MCTE`.
4. Add MCTE create/edit/delete UI.
5. Handle multiple match IDs between same users.
6. Add profile posts preview placeholder compatible with future `PrP/MCTE/CoP`.
7. Add community posts placeholder compatibility if useful.

**Tests**
Run mobile tests after each meaningful chunk:
```bash
cd mobile
npm test -- --runInBand
```

Core tests to update/add:
- `ConnectionActionsSheet` renders and calls `View Journey`.
- Connections screen navigates to Journey for one match.
- Multiple match IDs do not silently open first match.
- Journey screen renders AGTE and MCTE.
- MCTE create/edit/delete calls the expected mutations.
- Profile posts preview excludes AGTE by design.

Add this section to the handoff plan.

**Mentee Stats For Mentor Selection**

Goal:
Give mentors a quick, fair signal about a mentee without exposing private journey history.

Important rule:
Do **not** show raw journey logs or private milestones as mentor-selection data. Use aggregate, neutral or positive stats only.

Where to show:
- Mentee profile page
- Maybe connection/request detail sheet when mentor reviews an incoming request
- Future mentor-facing mentee discovery/request context, if added

Good stats:
- completed mentorship sessions
- active mentorship count
- completed mentorship count
- shared progress posts count
- shared journey milestones count, only where `show_on_profile=true`
- communities joined
- profile completeness
- response/activity freshness if available, e.g. “Active recently”

Be careful with:
- cancellations
- reschedules
- no-shows
- ended mentorships

These can be unfair or too sensitive. If used, keep them private to the user or aggregate into soft positive labels only after thresholds, such as:
- `Consistent participant`
- `Active learner`
- `Frequently shares progress`

Avoid:
- “Canceled 4 sessions”
- “Rescheduled 7 times”
- “Mentorship ended by mentor”
- raw attendance/journey history

Implementation approach for mobile:
- Do not calculate sensitive stats from private Journey UI.
- If backend later exposes public mentee stats, render them in a compact stats row/card.
- If no endpoint exists yet, add a placeholder TODO, not fake local calculations.

Possible UI locations:
- `mobile/app/(tabs)/user/[username].tsx`
- profile header or a new `MenteeStatsPreview`
- request detail sheet:
  - `mobile/components/connections/RequestDetailSheet.tsx`

Suggested component:
```ts
mobile/components/profile/MenteeStatsPreview.tsx
```

Expected future backend endpoint:
```http
GET /api/profiles/{username}/stats/
```

Possible response:
```ts
{
  completed_sessions_count: number;
  active_mentorships_count: number;
  completed_mentorships_count: number;
  shared_posts_count: number;
  shared_milestones_count: number;
  communities_count: number;
  last_active_at?: string;
}
```

Privacy rule for backend:
- Stats must be derived from public/shareable data or safe aggregates.
- Never expose match-level event details.
- Never expose `AGTE` directly.
- Count `MCTE` only when `show_on_profile=true` for public stats.
- Hide or threshold sensitive negative stats.

Add to suggested commits:

**Commit 8: Mentee Stats Preview Placeholder**
Files:
- `mobile/app/(tabs)/user/[username].tsx`
- `mobile/components/profile/MenteeStatsPreview.tsx`
- maybe `mobile/components/connections/RequestDetailSheet.tsx`

Tasks:
- Add UI slot for public mentee stats.
- Keep it hidden until backend data exists.
- Document expected endpoint and privacy constraints in TODO/PR notes.
- Use stats to support mentor decision-making without leaking private Time Tunnel data.

in its own branch give me a commit plan short. there may be more missing endpoints but we will do the ui support at leas. There are new pr coming too at 463 we will do sync with dev lter

---

### 17
**Date:** 02.05.2026 

i want you to look at pr 465 and 462 then start doing this commit plan professionally (feat: , fix: , test: like commit names, tests control, self scoped, modulat, etc.):


**1. `feat: add timeline event components`**
Right now the Journey screen contains the event card rendering inline inside `[matchId].tsx`. This works, but it is not a good long-term shape.

This commit would extract:

- `mobile/components/timeline/TimelineEventList.tsx`
- `mobile/components/timeline/TimelineEventCard.tsx`

What it does:
- Moves AGTE/MCTE display logic out of the route file.
- Keeps Journey screen focused on route params, query state, and layout.
- Keeps event formatting reusable when MCTE lands.
- Preserves the current behavior:
  - show `AGTE`
  - show future `MCTE`
  - exclude `PrP`
  - exclude `CoP`
  - hide raw IDs
  - human-readable labels/times

Tests:
- component test for `TimelineEventCard`
- maybe screen test remains lighter

**2. `feat: add manual journey milestone UI`**
This is the MCTE UI.

Files likely:
- `mobile/components/timeline/TimelineEventComposer.tsx`
- `mobile/components/timeline/TimelineEventEditSheet.tsx`
- update `mobile/app/(tabs)/connections/timeline/[matchId].tsx`

What it adds:
- A composer on Journey screen for manual milestones.
- Event type selector:
  - `achievement`
  - `social`
  - `progress`
- Content input.
- Timestamp defaults to now.
- Toggle: `Show on my profile`.
- Edit/delete controls only when:
  - backend says `is_editable`
  - and defensively, event author matches current user if author exists.

Important caveat:
MCTE backend is not merged locally. So this UI must fail gracefully if endpoints 404/500. We should avoid making the screen feel broken just because MCTE endpoints are not available yet.

Possible approach:
- Show composer optimistically only if we decide the backend is expected soon, or
- hide composer behind a small disabled placeholder until MCTE backend lands.

This one is the riskiest remaining commit.

**3. `feat: add profile posts preview placeholder`**
This creates the Posts section on profiles, but without fake data.

Files likely:
- `mobile/components/profile/ProfilePostsPreview.tsx`
- `mobile/app/(tabs)/profile.tsx`
- `mobile/app/(tabs)/user/[username].tsx`

What it should do now:
- Add a clean integration point for future profile-visible posts.
- Keep hidden or empty until endpoint exists.
- Include TODO/contract comment for:

```http
GET /api/profiles/{username}/posts/
```

Future content rules:
- Include:
  - `PrP`
  - shared `MCTE` where `author` is profile owner and `show_on_profile=true`
  - shared `CoP` where `author` is profile owner and `show_on_profile=true`
- Exclude:
  - `AGTE`
  - private MCTE
  - other participant’s journey entries
  - full private Time Tunnel/Journey

UI:
- Horizontal `Posts` section.
- `View All Posts` button prepared for future route.
- Should not show raw Journey timeline.

**4. `feat: add community posts placeholder compatibility`**
Community detail already has placeholder copy. This commit would make sure the placeholder clearly aligns with future `CoP` behavior.

File:
- `mobile/app/(tabs)/community/[tagId]/index.tsx`

What it does:
- Keep posts area for future community posts.
- Maybe rename/copy-adjust current placeholder.
- Ensure no Journey/private events are implied here.

Future endpoint:

```http
GET /api/profiles/tags/{tag_id}/posts/
```

Rules:
- Show only `CoP` for that community.
- Exclude:
  - `AGTE`
  - private `MCTE`
  - profile-only `PrP`

This is small.

**5. `feat: add mentee stats preview placeholder`**
This adds a safe mentor-decision stats area without exposing private Journey history.

Files likely:
- `mobile/components/profile/MenteeStatsPreview.tsx`
- `mobile/app/(tabs)/user/[username].tsx`
- maybe later `mobile/components/connections/RequestDetailSheet.tsx`

What it does now:
- Add a hidden/empty component slot.
- Add TODO for future endpoint:

```http
GET /api/profiles/{username}/stats/
```

Future stats:
- completed sessions count
- active mentorships count
- completed mentorships count
- shared posts count
- shared milestones count
- communities count
- last active date if available

Privacy rules:
- Never show raw Journey logs.
- Never show `AGTE`.
- Count MCTE only if `show_on_profile=true`.
- Avoid negative/sensitive stats like cancellations/no-shows/reschedules.

This should support mentor selection without leaking private data.

**6. `test: cover final privacy boundaries`**
Some tests already exist, especially Journey excluding `PrP/CoP`.

This final test commit would make the boundary explicit across the new placeholders/components.

Coverage:
- Journey renders `AGTE` and future `MCTE`.
- Journey excludes `PrP` and `CoP`.
- Profile posts preview does not show `AGTE`.
- Profile posts preview does not show private MCTE.
- Mentee stats preview does not show raw journey/event details.

This commit is important because the whole product rule is:

**Connections show private journeys. Profiles and communities show posts.**


I want profile posts to be shown as a horizontal component and see all vertically by navigating from a view all button but back button should put us back to last profile page. SO check all and say what you will do so that i can check before start

---

### 18
**Date:** 05.05.2026 

why are we not using post endpoint used in [profile](mobile/app/(tabs\)/profile) in [community.tsx](mobile/app/(tabs\)/community.tsx) ? Also can you make posts in profile vertical with view all at bottom again and dont you think we should add posts a avatar? A more user focused design?

---

### 19
**Date:** 05.05.2026 

can you check pr 493 and 494 and identify which e2e tests we can do right now next in their own branch from this link in wki https://github.com/bounswe/bounswe2026group5/wiki/Lab-9-Report

---

### 20
**Date:** 05.05.2026 

can we branch from this (a stacked branch) to do test/at-007-mentor-discovery with scenario written in the wiki

---

### 21
**Date:** 05.05.2026 

can we do next at-006: Implement Acceptance Test for Mentorship Requests & Matching (AT-006)
Description
Detailed Information:
Implement the Playwright acceptance test for sending, accepting, declining requests, and managing active matches.

Motivation
Reasoning and Purpose:
To validate the complete lifecycle of a mentorship request and ensure the platform's integrity rules (like the one-request-per-mentor limit) are strictly enforced to prevent spam.

Scope
Boundaries and Extent:

Write Playwright E2E tests covering request and matching flows for AT-006.
Validate mentorship discovery, cover letter submission, one-active-request enforcement, request acceptance, and match creation.

---

### 22
**Date:** 06.05.2026 

now in this branch i want you to give posts file load support [ProfilePostCard.tsx](mobile/components/profile/ProfilePostCard.tsx) [TimelineEventComposer.tsx](mobile/components/timeline/TimelineEventComposer.tsx) [ProfilePostComposer.tsx](mobile/components/profile/ProfilePostComposer.tsx) and for avatar edits as well [ProfileHeader.tsx](mobile/components/profile/ProfileHeader.tsx) and [EditProfileModal.tsx](mobile/components/profile/EditProfileModal.tsx) which should synchronize with [PendingRequestCard.tsx](mobile/components/connections/PendingRequestCard.tsx) [MenteeCard.tsx](mobile/components/connections/MenteeCard.tsx) [MentorCard.tsx](mobile/components/connections/MentorCard.tsx) or in discovery. check if community has name change or phoro upload capacity we have this:
PATCH /api/profiles/tags/{tag_id}/ but check

other helpful materials:
Description
Implements a cloud-based file and image upload system across the platform with Google Cloud Storage (GCS) integration. This PR adds:

Infrastructure:

GCS storage backend via django-storages[google] with automatic fallback to local filesystem for tests/CI
Shared file validation utilities (core/utils/validators.py) for content-type and size checking
Pillow-based image resizing utility (core/utils/image.py) with auto-resize, format conversion, and EXIF stripping
Multipart form parser support in DRF settings
Dev-mode media file serving via core/urls.py
Profile Picture Upload (POST/DELETE /api/profiles/me/picture/):

New picture ImageField on the Profile model (alongside existing picture_url URLField)
ProfilePictureUploadSerializer with validation (JPEG/PNG/GIF/WebP, max 5 MB) and auto-resize to 512px
ProfilePictureUploadAPIView supporting upload (POST) and removal (DELETE)
Unified resolve_picture_url() helper that prioritizes uploaded pictures over OAuth avatars
Updated all profile serializers across profiles/, accounts/, and mentorship/ apps
Post Media Upload (POST /api/profiles/me/uploads/):

PostMediaUploadSerializer with validation (images + PDF, max 10 MB) and auto-resize to 1920px for images
PostMediaUploadAPIView returning a public GCS URL for use in post media_url fields
Messaging Attachments:

Added MultiPartParser support to ConversationDetailAPIView so file attachments can be sent via multipart form data
Updated Swagger schema for the send-message endpoint to render a file picker

this upload should fill media_url parts i guess but of course media link is hidden from user and photos are all optional. I want you to split this job into meaningful commits that names starting with feat:, fix: , test: , etc. and ensure meaningful and passing test coverage. So give me a plan of what you will do

---

### 23
**Date:** 06.05.2026 

for mobile i want to include user/message/post reporting? IS that possible. I dont want a admin moderation interface but reporting is important.
Requirements:

Implement Report model with status, reason, and resolution notes.
Implement AdminReportListAPIView and AdminReportUpdateAPIView.
Implement AdminUserUpdateAPIView for toggling is_banned status.
Implement ReportCreateAPIView with support for both user ID and username lookups.
Ensure all admin endpoints are protected by IsAdmin permission.
Update LoginSerializer and TokenRefreshView to check for is_banned status.
Automatically seed an admin profile via data migrations.

can you check

---

### 24
**Date:** 06.05.2026 

ok commit this in one or two commit with meaningful names like feat: ... , test: ...   then check this issue : 

Primary Objective 
Implement user reporting and ban enforcement in the mobile application.  
Motivation 

Reasoning and Purpose: To ensure mobile users have the same reporting capabilities as web users and to maintain security by enforcing admin-initiated bans across all platforms.  

Scope Boundaries and Extent:  "Report User" action on mobile profile screens. Report submission form/bottom-sheet. Global interceptor for ban-related HTTP 403 errors.

Feature Details Requirements:  Add a "Report" button/icon to the mobile profile screen. Implement a form for selecting reasons and providing descriptions. Connect the form to the POST /api/auth/reports/ endpoint. Implement logic to handle 403 Forbidden responses caused by a ban. On ban detection: clear local tokens, show a "Your account is banned" alert, and redirect to the login screen. 

i think we can do ban interceptor as well

---

### 25
**Date:** 06.05.2026 

can you check in this file [messages](mobile/app/messages) and its backend tables support file loading? Attachments? Here is a related pr:

Implements a cloud-based file and image upload system across the platform with Google Cloud Storage (GCS) integration. This PR adds:

Infrastructure:

GCS storage backend via django-storages[google] with automatic fallback to local filesystem for tests/CI
Shared file validation utilities (core/utils/validators.py) for content-type and size checking
Pillow-based image resizing utility (core/utils/image.py) with auto-resize, format conversion, and EXIF stripping
Multipart form parser support in DRF settings
Dev-mode media file serving via core/urls.py
Profile Picture Upload (POST/DELETE /api/profiles/me/picture/):

New picture ImageField on the Profile model (alongside existing picture_url URLField)
ProfilePictureUploadSerializer with validation (JPEG/PNG/GIF/WebP, max 5 MB) and auto-resize to 512px
ProfilePictureUploadAPIView supporting upload (POST) and removal (DELETE)
Unified resolve_picture_url() helper that prioritizes uploaded pictures over OAuth avatars
Updated all profile serializers across profiles/, accounts/, and mentorship/ apps
Post Media Upload (POST /api/profiles/me/uploads/):

PostMediaUploadSerializer with validation (images + PDF, max 10 MB) and auto-resize to 1920px for images
PostMediaUploadAPIView returning a public GCS URL for use in post media_url fields
Messaging Attachments:

Added MultiPartParser support to ConversationDetailAPIView so file attachments can be sent via multipart form data
Updated Swagger schema for the send-message endpoint to render a file picker

we have uploads from here but does the tables support it?

---

### 26
**Date:** 07.05.2026 

https://github.com/bounswe/bounswe2026group5/pull/483
https://github.com/bounswe/bounswe2026group5/issues/237
check this pr and issue. THe issue may be old. create me a commit plan for implementing this feature on mobile folder [discover.tsx](mobile/app/(tabs\)/discover.tsx) [settings.tsx](mobile/app/settings.tsx)

---

### 27
**Date:** 07.05.2026 

ok add basic things ilke link, bold, italic, line passing through, and attachments can be get big and center lke focused view when i touch (images i mean). Same focused image view cna be happen for [ProfilePostCard.tsx](mobile/components/profile/ProfilePostCard.tsx) as well

---

### 28
**Date:** 07.05.2026 

can you add to [TimelineEventComposer.tsx](mobile/components/timeline/TimelineEventComposer.tsx) [CommunityPostComposer.tsx](mobile/components/community/CommunityPostComposer.tsx) user tagging support? and of course in [ProfilePostCard.tsx](mobile/components/profile/ProfilePostCard.tsx) . 

This PR implements CoP tagging with username-based input.

Added configurable global max count limit in settings.py.

POST /api/profiles/tags/{tag_id}/posts/
tagged_users is optional.
tagged_users is a list of usernames.
requester must be community member.
cannot tag self.
usernames must be in active mentorship connections or community members.
must not exceed COP_MAX_TAGS.
PATCH /api/profiles/tags/{tag_id}/posts/{event_id}/
tagged_users, when provided, replaces current tag list
omission of tagged_users means keep current tags unchanged
newly added usernames must be currently taggable
previously tagged but now untaggable users may remain if still included
removing a previously tagged untaggable user prevents re-adding unless taggable again
GET /api/profiles/tags/{tag_id}/posts/
Returns CoP feed items including tagged_users entries with user_id and username.
GET /api/profiles/{username}/posts/

For CoP entries shown on profile, returns community_id, community_name, and tagged_users.
New endpoint:

GET /api/profiles/tags/{tag_id}/taggable-users/
Purpose:
fetch all users the requester can tag in that community
intended for autocomplete/suggestions before create/edit
Access:
authenticated user
requester must be a member of that community
Response shape:
count
results array of username and display_name
Logic:
union of active mentorship connections (bidirectional) and community members
requester excluded
Input contract is username-first for tagging.
Output contract still includes both user_id and username for tagged users.
Username snapshots are preserved in payload to survive user deletion/name changes gracefully (currently unneeded).

---

### 29
**Date:** 09.05.2026 

[community](mobile/app/(tabs\)/community) post feed as well as [ProfilePostCard.tsx](mobile/components/profile/ProfilePostCard.tsx) does not update avatar when i edit profile photo [ProfileHeader.tsx](mobile/components/profile/ProfileHeader.tsx)

---

### 30
**Date:** 10.05.2026 

https://github.com/bounswe/bounswe2026group5/pull/557 https://github.com/bounswe/bounswe2026group5/pull/562
https://github.com/bounswe/bounswe2026group5/issues/554

we are going to bring workshop feature to mobile. We will add [CommunityPostComposer.tsx](mobile/components/community/CommunityPostComposer.tsx) a workshop creation option. we will list workshops horizontally in the [community](mobile/app/(tabs\)/community) page, not in common feed, individual community pages, we will need a workshop detail branch, if user has active workshops they will also be shown in [schedule.tsx](mobile/app/(tabs\)/schedule.tsx) and [index.tsx](mobile/app/(tabs\)/index.tsx) upcoming sessions, like a [SessionCard.tsx](mobile/components/dashboard/SessionCard.tsx) . i dont know how to fit in profile part, should workshops shown in profile too? Again horizontally scrollable if so. does it a overkill? Create a commit plan

---

### 31
**Date:** 10.05.2026 

we will do my workshops i guess as pr 562 stated in description. Only mentors will have it and i guess mentees can apply from their profile too if active, if we can show inactive ones too dim them? we dont need separate your workshops component in dashboard or schedule just put them next to sessions with a workshop tag on upper right or something, we dont want ui clutter. and do tests in their designated commits not separate

---

### 32
**Date:** 11.05.2026 

https://github.com/bounswe/bounswe2026group5/wiki/Acceptance-Tests-Checklist

we are going to implement the e2e tests here from at-009 to at-013 with full accordance to the wiki page. for web only, so if not compatible with web say so. And we will do pom structure as well. For now first lets pass to new branch like test/new-e2e-tests and lets start with at-009. give me a short issue description:
""Description

**Detailed Information:**
(Provide detailed information about this task.)

Motivation

**Reasoning and Purpose:**
(Explain the reasoning and purpose behind this task.)

Scope

**Boundaries and Extent:**
(Define the boundaries and extent of this task.)

Acceptance Criteria

- [ ] Reviewed by team
- [ ] Solution implemented
- [ ] Tested and verified

Notes

(Any additional information or considerations.)""


then check if possible, and if so start doing at-009 only then stop for confirmation and do not break previous e2e test while doing these

---

### 33
**Date:** 12.05.2026

We need to create new mock data for our final milestone demo presentation. We already have mock data script for mvp milestone demo presentation. However, it is not useful anymore since we added new features and new fields to the database. Our priority is to get rid of old mock data.
The newly generated data should have the features below:
- The realisticity of the data is our top priority.
- The data should be detailed as much as possible.
- We need to generate synthetic data for:
  - mentors and mentees,
  - skills,
  - biographies and interests,
  - availability slots,
  - meeting requests,
  - matches,
  - messages, 
  - notifications,
  - review and ratings,
  - reports,
  - communities,
  - journey logs and posts
  - workshops and posts
  - and others, if needed
- The data should be created around realistic scenario, which will be provided at the end of this prompt.
- The data integrity in database should be respected.
- The data should be generated as much as possible using random sampling, but the generation should be realistic and consistent with the scenario.
- Edge cases (such as empty profiles, no availability slots, etc.) should be included, but they should not be too extreme or unrealistic.
- Data from different stages (ended matches, ongoing matches, active bookings, completed sessions).
- Seeded scrpits ensure dataaset can be recreated for consistent testing.
- 50 mentor, 120 mentee, 12 community, enough workshop in comunities and posts too. 

Below is our final milestone demo scenario:
Final Demo Plan
Live URL: https://neighborship.app

Demo Length: 8 minutes

Devices: Web (laptop) + Mobile (phone)

Start State: Both presenters are already authenticated. Web is on the mentor dashboard, mobile is on the mentee home screen.

1. Demo Structure and User Scenarios
Single Linear Scenario: Mentorship -> Journey -> Messaging -> Community -> Workshops -> Feedback

This demo should feel like one continuous mentorship story centered on a realistic mentor-mentee interaction around a student web project.

Theme:
A mentor is helping a student improve a web project: clarifying project structure, sharing a planning document, continuing the conversation through messaging, posting progress to a community with a photo, and turning that interaction into a workshop opportunity.

Core flow:

Start from a real, ongoing mentorship match with a pre-seeded Journey timeline.
Add a new Journey timeline event on web and confirm it on mobile.
Briefly confirm the upcoming session in Schedule on mobile.
Show advanced messaging as part of the main mentorship loop:
seeded conversation history,
sending a new message,
sending a file attachment,
opening that attachment on web.
Move into Community and show that mentorship can grow into more social learning.
Show the seeded community, seeded members, and seeded posts.
Publish a new community post from mobile with both text and an image.
Confirm that post on web.
Create a new workshop from web inside the same community.
Show the workshop on mobile as proof that communities support structured group learning.
Close the loop with feedback submission on mobile.
Optional follow-up after the main 8-minute flow:

Reporting and Admin Moderation as an extra governance and safety segment if time remains.
2. Script (8-Minute Narrative)
0:00 - 0:40 — Opening (Narrator)
Devices: Web (Mentor) + Mobile (Mentee)
Dialogue (Narrator): "Welcome to our final demo of the Campus Neighborhood Mentorship Network. We are live at https://neighborship.app. Today we will show what happens after matching: shared journeys, direct messaging with files, community interaction, workshops, schedule visibility, feedback, and optionally moderation. All data you see is synthetic and seeded so the demo stays realistic, consistent, and fast."
0:40 - 1:35 — Web Mentor: Shared Journey / Timeline (Web Presenter)
User: Web Presenter presents Mentor Deniz Arman.
Action: Open Connections -> open the active match -> View Journey.
Action: Briefly point at the seeded Journey timeline.
Mention that it already contains earlier relationship history such as accepted mentorship and scheduled sessions.
Action: Add a new manual timeline event.
Timeline event text: Reviewed the project structure together and agreed on a clearer page breakdown, task order, and next-week goals.
Dialogue (Web Presenter): "We begin from an active mentorship connection. This shared journey combines system events, like accepted requests and scheduled sessions, with manual timeline events that capture what actually happened between mentor and mentee. I am now adding a new timeline event after our latest project review."
1:35 - 2:00 — Mobile Mentee: Journey Confirmation (Mobile Presenter)
User: Mobile Presenter presents Mentee Ece Yilmaz.
Action: Open Connections -> open the same Journey -> refresh if needed.
Show: The newly added timeline event is visible.
Dialogue (Mobile Presenter): "On mobile, the mentee sees the same shared journey. After refreshing, the new timeline event appears here as part of the same mentorship record."
2:00 - 2:20 — Mobile Mentee: Schedule Visibility (Mobile Presenter)
Action: Open Schedule.
Show: The seeded upcoming session with the mentor.
Dialogue (Mobile Presenter): "The upcoming session is also visible in Schedule, so the relationship is not only documented historically. It also supports the next concrete step in the mentoring process."
2:20 - 3:05 — Mobile Mentee: Messaging + File Attachment (Mobile Presenter)
Action: Open Messages.
Show: Existing seeded conversation history.
Seeded message 1: I reorganized the landing page tasks after our last session.
Seeded message 2: Great. Next time we can review page flow and deployment priorities.
Action: Send a new message with attachment.
Message: I uploaded the project planning checklist for tomorrow’s session. Please skim the page structure and testing sections.
Attachment: Project Planning Checklist.pdf
Dialogue (Mobile Presenter): "The mentee can continue the relationship directly inside the platform by sharing working material, not just short text messages."
3:05 - 3:35 — Web Mentor: Messaging Inbox + Attachment Open (Web Presenter)
Action: Open Messages on web.
Show: The unread conversation and the new incoming message.
Action: Open the attachment from the thread.
Dialogue (Web Presenter): "On web, the mentor immediately receives the update and can open the file in the same workflow. This keeps project preparation inside the platform instead of spreading it across external tools."
3:35 - 4:10 — Web Mentor: Community Entry Point (Web Presenter)
Action: Open Communities.
Show: The seeded target community.
Community: Student Product Builders
Description: Sharing project feedback, planning habits, and product development lessons.
Members: seeded membership count
Action: Open the community detail page.
Show: Member area and seeded feed/workshop sections.
Dialogue (Web Presenter): "The next step is moving from one-to-one mentorship into community learning. Communities let mentorship outcomes become visible, reusable, and social."
4:10 - 5:00 — Mobile Mentee: Community Feed + New Social Post with Image (Mobile Presenter)
Action: Open Community -> open the same community -> show seeded posts first.
Show (seeded posts):
Weekly prompt: map your user flow before building new pages.
Sharing a lightweight checklist for planning MVP scope.
Action: Create a new community post with text and an image.
Post text: Today’s mentor session helped me simplify my web project plan. We reduced the number of pages, clarified the landing flow, and turned a vague idea into a weekly action plan. Sharing a snapshot from my updated board in case it helps someone else.
Image suggestion: a clean screenshot or exported image of a kanban board, simple sitemap, low-fidelity wireframe, or project checklist for the web project
Dialogue (Mobile Presenter): "Now the mentee turns a private mentorship moment into a social community post. It is not only a technical update, it is also a shareable learning moment for other students."
5:00 - 5:25 — Web Mentor: Post Confirmation on Web (Web Presenter)
Action: Refresh or reopen the same community feed on web.
Show: The newly created post with image appears in the feed.
Dialogue (Web Presenter): "That same post now appears on web as well. This is where the product expands beyond a single mentor-mentee pair and becomes a space for peer learning."
5:25 - 6:15 — Web Mentor: Workshop Creation (Web Presenter)
Action: Stay inside the same community.
Action: Open Create Workshop.
Create workshop with:
Title: Web Project Planning Clinic
Description: A guided session on structuring student web projects, defining page scope, and turning large goals into testable weekly plans.
Date/Time: May 20, 2026, 19:00–20:30
Capacity: 12
Action: Submit workshop.
Dialogue (Web Presenter): "Communities are not only for discussion posts. Mentors can also organize structured group learning here. I am creating a workshop directly from the same community where this mentorship interaction was shared."
6:15 - 6:45 — Mobile Mentee: Workshop Visibility (Mobile Presenter)
Action: On mobile, open the same community and show the workshop card.
Optional alternate path: Show the workshop through Schedule if it appears there more clearly.
Show:
Workshop: Web Project Planning Clinic
Time: May 20, 2026, 19:00–20:30
Capacity: 12 seats
Dialogue (Mobile Presenter): "From the mentee side, that workshop is now visible as part of the same learning space. This is how the platform grows from one-to-one mentoring into one-to-many learning."
6:45 - 7:20 — Mobile Mentee: Feedback (Mobile Presenter)
Action: Return to Connections.
Action: Open the mentor connection actions.
Action: Submit feedback for Deniz Arman.
Rating: 5
Comment: Clear feedback and practical next steps for my project.
Dialogue (Mobile Presenter): "Feedback closes the loop after the mentorship interaction, the communication, and the follow-up learning activities. It gives the platform a structured way to reflect quality over time."
7:20 - 8:00 — Closing (Narrator)
Devices: Web + Mobile visible together
Dialogue (Narrator): "We demonstrated the core post-match product loop: a shared mentorship journey, direct messaging with file attachments, community participation, social posting with media, workshop creation, schedule visibility, and feedback. These features move the platform beyond matching and into long-term learning, structured collaboration, and community growth."
3. Optional Follow-Up If Time Allows (After 8 Minutes)
Reporting + Admin Moderation

This should be framed as an extra governance and safety segment, not part of the main product backbone.

Optional Flow
Mobile: Report a message or report a user from the conversation or profile flow.
Web: Open Admin Moderation.
Show: Report list with the new report.
Action: Mark it as In Review or Resolved.
Optional Dialogue (Narrator)
"If we have a little extra time, we can also show platform safety. Users can submit reports, and admins can review and resolve them through the moderation panel."

Admin Credentials
Admin email: {{ADMIN_EMAIL}}
Admin password: {{ADMIN_PASSWORD}}
4. Demo-Data Strategy (Synthetic, Realistic)
Our demo uses seeded synthetic data designed to look realistic while protecting privacy.

What is seeded for this demo:

Ongoing mentorship match and shared Journey history
Prior timeline events such as accepted mentorship and scheduled sessions
Seeded conversation history for messaging
Community membership counts and member list
Community posts and community activity
Workshop-supporting community structure
Mentor ratings and review counts
What is prepared manually for the live demo:

Timeline event text
Message text
Community post text
Community post image
Workshop title and description
Feedback comment
Uploadable file attachment
Backup file attachment if needed
Why this works:

Scenario-based generation makes the product feel lived-in instead of empty.
Relational consistency keeps matches, messages, posts, workshops, sessions, and feedback connected.
Deterministic seeded data makes the demo repeatable across rehearsals.
Synthetic identities protect privacy while still looking realistic.

for users in scenario write constants to the top of script for notification text as well. And include notification from deniz arman to script:
"Show: Notification: New message from Mentor Deniz Arman: "I've sent you the resources...""

Make all accounts email verified
https://i.pravatar.cc/512?u=<username> -> you can get profile pictures from there, for post images too find a similar free stock site focusing on human interacitons, not all posts need photo of course. But our comunity in scenario cna have more images. (randomize a bit). Try to select locations of members in a community close. But user locations be random places from Türkiye.

---

## ChatGPT


### 1
**Date:** 05.05.2026

can you review https://github.com/bounswe/bounswe2026group5/pull/494 and check if there is anything blocking acceptance

---

### 2
**Date:** 06.05.2026

https://github.com/bounswe/bounswe2026group5/pull/521

can you review mobile side of things and give me a summary and find if there is important bugs

---

### 3
**Date:** 06.05.2026

https://github.com/bounswe/bounswe2026group5/pull/521

can you help me add a review to this pr?



## ChatGPT

### 1
**Date:**05.05.2026

can you review https://github.com/bounswe/bounswe2026group5/pull/494 and check if there is anything blocking acceptance

---

### 2
**Date:** 06.05.2026

https://github.com/bounswe/bounswe2026group5/pull/521

can you review mobile side of things and give me a summary and find if there is important bugs

---

### 3
**Date:** 06.05.2026

https://github.com/bounswe/bounswe2026group5/pull/521

can you help me add a review to this pr?

---

## Gemini


### 1
**Date:** Not available

Are we going to open the pull request from the new branch directly to `dev`? If that would make the PR include all previous branch changes, should we use a stacked PR strategy before starting the next feature?

---

### 2
**Date:** Not available

When giving implementation steps, please include `FUTURE` comments in the code and suitable commit messages for each change.

---

### 3
**Date:** Not available

Should we implement the other dashboard modal as well? Should it be a separate branch, or can we keep it in the same PR if the scope is still small?

---

### 4
**Date:** Not available

Do we really need a feature folder such as `components/dashboard`, or can we place the modal directly under `components`? Would a flat structure become confusing later as the project grows?

---

### 5
**Date:** Not available

I get a TypeScript error in `ExpertiseEditModal.tsx` when adding a new skill. How should we fix the missing field without breaking the mock data model?

```text
Property 'description' is missing in type '{ id: string; name: string; category: string; }' but required in type 'MockDiscoverSkill'.
```

---

### 6
**Date:** Not available

The dashboard tests fail because the mocked `lucide-react` module does not export an icon used by the new modal. Are we overlooking a code issue, or should the test mock be updated?

```text
[vitest] No "X" export is defined on the "lucide-react" mock.
```

---

### 7
**Date:** Not available

In the availability modal, should we prevent invalid dates and times, such as past dates or impossible values like `99:99`? Would an end-time field be better than a duration field, and should saving a slot visibly affect the dashboard?

---

### 8
**Date:** Not available

The login header has a sign-in button, but it does not route into the dashboard yet. Should we add a temporary demo bypass there, and is this related to the session token strategy issue or a separate UI/testing concern?

---

### 9
**Date:** Not available

When navigating to the dashboard from the login page, I get a TanStack Router type error because the dashboard route requires a search parameter. How should we fix this while keeping the demo login temporary?

```text
Property 'search' is missing in type '{ to: "/dashboard"; }'.
```

---

### 10
**Date:** Not available

Can you write a PR description for the dashboard modals branch? Please do not overstate what we implemented, and include necessary warnings about demo-only or temporary behavior.

---

### 11
**Date:** Not available

Can you help resolve this merge conflict in the Vite/Vitest config without losing the test settings or the development server configuration?

---

### 12
**Date:** Not available

There is an issue for a schedule page, but did we already implement the upcoming schedules section? What is still missing compared with that issue, and can we continue the schedule page while preserving the existing dashboard structure and avoiding conflicts with stacked branches?

---

### 13
**Date:** Not available

The schedule page should have separate mentor and mentee views similar to the dashboard, and we may not need a role section there. Can we adjust the layout and margins accordingly?

---

### 14
**Date:** Not available

The schedule page throws a React rendering error. What does this likely mean, and how should we debug it?

```text
Cannot read properties of null (reading 'useMemo')
```

---

### 15
**Date:** Not available

The current calendar does not do much. Can we make it closer to Google Calendar, with a larger calendar, day marks, selected-day session lists, and visual indicators for canceled, upcoming, and completed sessions?

---

### 16
**Date:** Not available

Can we indicate today's date in the calendar? Also, when I toggle mentor/mentee mode, why am I being redirected back to the dashboard?

---

### 17
**Date:** Not available

We should add tests for the schedule page. Which route and component behavior should be covered without making the tests too brittle?

---

### 18
**Date:** Not available

The tests fail with a TanStack Router search reducer type error. How should we type or simplify the navigation update?

```text
Type '(prev: any) => any' is not assignable to type 'ParamsReducerFn'.
```

---

### 19
**Date:** Not available

How can I check whether Swagger or an API schema exists in our project? I found references in the tech stack instructions, but I am not sure where the actual documentation is served.

---

### 20
**Date:** Not available

When trying to run the backend with Docker Compose on macOS, Docker cannot connect to the daemon. How should I debug this?

```text
failed to connect to the docker API at unix:///Users/.../.docker/run/docker.sock
```

---

### 21
**Date:** Not available

Docker Compose fails because the `mentorship_db` container name is already in use. Should I remove the old container, rename it, or reuse it?

```text
Conflict. The container name "/mentorship_db" is already in use.
```

---

### 22
**Date:** Not available

For the MVP, we also need a mobile app. Should I prioritize schedule modals on web, which may require more stacked branches, or switch to the mobile side now?

---

### 23
**Date:** Not available

There are two `_layout.tsx` files, one under `app/` and one under `app/(tabs)/`. How do we know which one should be changed for tabs versus global layout?

---

### 24
**Date:** Not available

Before adding mobile components, should we create a shared folder for common concepts between web and mobile, or would React Native and web components be too different to share directly? Can we reuse the components we wrote for the web dashboard, or should the mobile app have its own platform-specific structure?

---

### 24
**Date:** Not available

Before committing the mobile dashboard, I think there is a misunderstanding: a user can be both mentor and mentee, and mentors do not request mentees. How should the cards and pending/accepted states reflect that?

---

### 25
**Date:** Not available

The mobile app crashes because `month` is not defined in `SessionCard.tsx`. What should the date model look like for the card?

```text
ReferenceError: Property 'month' doesn't exist
```

---

### 26
**Date:** Not available

Let's move to the mobile booking flow: the user sees mentors from discovery, opens a profile, checks available slots and skills, then sends a mentorship request. Should the user choose among the mentor's existing availability slots, with an `offer another time` option for flexibility? How should the booking and reschedule modals connect these pieces?

