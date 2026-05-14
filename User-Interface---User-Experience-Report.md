This section documents the new and significantly modified user interfaces developed in this milestone. For each interface, repository code links are provided together with a screenshot. The selected interfaces prioritize screens that changed the product experience most visibly and materially in this milestone.

## 1. Community Interfaces

The community interfaces are one of the clearest additions of this milestone. They extend the platform from one-to-one mentorship into shared public interaction spaces by introducing community browsing, community detail pages, community posts, and community-scoped workshops.

### 1.1 Web Community Interfaces

**Repository code links**

- Communities list route: [web/src/routes/_public/communities.index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/communities.index.tsx)
- Community detail route: [web/src/routes/_public/communities.$communitySlug.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/communities.$communitySlug.tsx)
- Community card: [web/src/components/features/communities/CommunityCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/communities/CommunityCard.tsx)
- Workshop creation dialog: [web/src/components/community/CreateWorkshopDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/CreateWorkshopDialog.tsx)
- Workshop card: [web/src/components/community/WorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopCard.tsx)
- Workshop detail modal: [web/src/components/community/WorkshopDetailModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopDetailModal.tsx)

**User experience contribution**

These interfaces improve usability by making public communities discoverable, surfacing shared discussion and workshop activity in one place, and allowing users to move from passive browsing to active participation without leaving the community context.

**Screenshot**

<img width="2000" height="800" alt="web-community" src="https://github.com/user-attachments/assets/c5f4847d-bc80-4f5c-bccf-6cc2e45c25ed" />

### 1.2 Mobile Community Interfaces

**Repository code links**

- Community tab route: [mobile/app/(tabs)/community.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community.tsx)
- Community detail route: [mobile/app/(tabs)/community/[tagId]/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/index.tsx)
- Community members route: [mobile/app/(tabs)/community/[tagId]/members.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/members.tsx)
- Workshop detail route: [mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx)
- Community post composer: [mobile/components/community/CommunityPostComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/CommunityPostComposer.tsx)
- Workshop editor sheet: [mobile/components/community/WorkshopEditorSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/WorkshopEditorSheet.tsx)

**User experience contribution**

The mobile interfaces bring community participation to smaller screens without reducing core capabilities. They support browsing, workshop participation, and contribution flows in a touch-first layout that is easier to use on the move.

**Screenshot**

<img width="350" height="800" alt="mobile-community" src="https://github.com/user-attachments/assets/88a384da-99e5-4aa1-a7e3-59ad445cc2f3" />

---

## 2. Match Journey Interfaces

The shared mentorship journey interface is a major milestone addition. It visualizes mentorship history through participant-contributed milestones and makes the relationship history more transparent and meaningful for both sides of a match.

### 2.1 Web Journey Interfaces

**Repository code links**

- Match conversation / connection route: [web/src/routes/_authorized/connections.$matchId.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/connections.$matchId.tsx)
- Timeline queries: [web/src/lib/queries/TimelineQueries.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/TimelineQueries.ts)

**User experience contribution**

On web, the journey-related flow strengthens continuity between active communication and mentorship history, helping participants understand progress and previous milestones while interacting with the same relationship.

**Screenshot**

<img width="2000" height="800" alt="web-journey" src="https://github.com/user-attachments/assets/5d6978e0-055a-48a2-828b-9def8da1351f" />

### 2.2 Mobile Journey Interfaces

**Repository code links**

- Journey route: [mobile/app/(tabs)/connections/timeline/[matchId].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/connections/timeline/[matchId].tsx)
- Timeline event list: [mobile/components/timeline/TimelineEventList.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventList.tsx)
- Timeline event card: [mobile/components/timeline/TimelineEventCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventCard.tsx)
- Timeline event composer: [mobile/components/timeline/TimelineEventComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventComposer.tsx)
- Timeline event edit sheet: [mobile/components/timeline/TimelineEventEditSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/timeline/TimelineEventEditSheet.tsx)

**User experience contribution**

The mobile journey interface turns mentorship progress into a scrollable, interpretable narrative. This improves clarity for users by making achievements, progress notes, and social milestones easier to review and update from a single screen.

**Screenshot**

<img width="350" height="800" alt="mobile-journey" src="https://github.com/user-attachments/assets/d7ae29cf-af3b-44a9-b9ca-1d37eb416eb8" />

---

## 3. Profile Interfaces

The profile interfaces received major expansion in this milestone. Beyond existing profile presentation, they now expose richer self-expression and interaction surfaces such as LinkedIn links, audio and video introduction fields, posts, reviews, workshops, and broader profile-content organization.

### 3.1 Web Profile Interfaces

**Repository code links**

- Profile route: [web/src/routes/profiles.$username.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/profiles.$username.tsx)
- Main profile view: [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- Edit profile modal: [web/src/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/EditProfileModal.tsx)
- Availability calendar: [web/src/components/profile/AvailabilityCalendar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/AvailabilityCalendar.tsx)
- Profile posts section: [web/src/components/profile/ProfilePostsSection.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePostsSection.tsx)

**User experience contribution**

These changes make profiles more useful for both discovery and decision-making. Users can communicate credibility and personality more effectively through richer media, while visitors can evaluate mentorship fit through reviews, posts, workshops, and availability in one place.

**Screenshots**

<img width="2000" height="800" alt="web-profile-1" src="https://github.com/user-attachments/assets/f8754507-b75c-42b1-a1ec-77855373146a" />
<img width="1800" height="700" alt="web-profile-2" src="https://github.com/user-attachments/assets/b0af58e5-79c0-4e4a-9136-89ef5a17ced7" />

### 3.2 Mobile Profile Interfaces

**Repository code links**

- Profile route: [mobile/app/(tabs)/profile/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/profile/index.tsx)
- Public user profile route: [mobile/app/(tabs)/user/[username]/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/user/[username]/index.tsx)
- Profile header: [mobile/components/profile/ProfileHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileHeader.tsx)
- Edit profile modal: [mobile/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/EditProfileModal.tsx)
- Profile posts preview: [mobile/components/profile/ProfilePostsPreview.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfilePostsPreview.tsx)
- Profile reviews: [mobile/components/profile/ProfileReviews.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileReviews.tsx)
- Profile workshop card: [mobile/components/profile/ProfileWorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileWorkshopCard.tsx)

**User experience contribution**

The mobile profile redesign improves readability, content grouping, and mobile interaction quality. It provides a more complete user identity and allows users to engage with profile content without navigating across fragmented screens.

**Screenshot**

<img width="350" height="800" alt="mobile-profile" src="https://github.com/user-attachments/assets/ea04984b-64bb-45fa-a627-8eb8c00af8fd" />

---

## 4. Discovery Interfaces

The discovery interfaces were significantly improved in this milestone. They support a more effective mentor-finding experience through filtering, richer profile preview cards, and more informative search interactions.

### 4.1 Web Discovery Interfaces

**Repository code links**

- Discover route: [web/src/routes/_public/discover.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_public/discover.tsx)
- Search bar: [web/src/components/features/discover/DiscoverSearchBar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/discover/DiscoverSearchBar.tsx)
- Filter panel: [web/src/components/features/discover/DiscoverFilterPanel.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/discover/DiscoverFilterPanel.tsx)
- Profile card: [web/src/components/features/discover/ProfileCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/features/discover/ProfileCard.tsx)

**User experience contribution**

These updates reduce friction in mentor discovery by making search and filtering more legible and actionable. They help users narrow results faster and compare mentors with less navigation overhead.

**Screenshot**

<img width="2000" height="800" alt="image" src="https://github.com/user-attachments/assets/80a1ca8f-75ad-4444-9221-0a365d247329" />

### 4.2 Mobile Discovery Interfaces

**Repository code links**

- Discover route: [mobile/app/(tabs)/discover.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/discover.tsx)
- Discover search bar: [mobile/components/discover/DiscoverSearchBar.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/discover/DiscoverSearchBar.tsx)
- Discover filter modal: [mobile/components/discover/DiscoverFilterModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/discover/DiscoverFilterModal.tsx)
- Mentor card: [mobile/components/discover/MentorCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/discover/MentorCard.tsx)

**User experience contribution**

The mobile discovery flow improves compact filtering and touch interaction patterns, making it easier to search and compare mentors on smaller screens.

**Screenshot**

<img width="350" height="800" alt="mobile-discovery" src="https://github.com/user-attachments/assets/0a669a34-1e2f-409a-90f5-5a60e0b90681" />

---

## 5. Notification Interfaces

Notification interfaces were introduced or significantly expanded in this milestone. They improve user awareness of relevant events such as messages, workshops, and mentorship-related changes without requiring users to revisit every feature area manually.

### 5.1 Web Notification Interfaces

**Repository code links**

- Authorized header notification integration: [web/src/components/layout/AuthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/AuthorizedHeader.tsx)
- Notification item: [web/src/components/notifications/NotificationItem.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/notifications/NotificationItem.tsx)

**User experience contribution**

The web notification design improves awareness and responsiveness by surfacing unread status and contextual event summaries directly in the main authenticated interface.

**Screenshot**
<img width="2345" height="350" alt="web-notification" src="https://github.com/user-attachments/assets/b6f52192-a040-41bb-904d-a00165ff533f" />


### 5.2 Mobile Notification Interfaces

**Repository code links**

- Notifications route: [mobile/app/notifications.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/notifications.tsx)
- Notification bell: [mobile/components/notifications/NotificationBell.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/notifications/NotificationBell.tsx)
- Notification list item: [mobile/components/notifications/NotificationListItem.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/notifications/NotificationListItem.tsx)

**User experience contribution**

The mobile notification design creates a clearer event hub for users and shortens the path from awareness to action, especially for new messages and workshop-related updates.

**Screenshot**

<img width="350" height="800" alt="mobile-notif" src="https://github.com/user-attachments/assets/9d1050bd-4ea8-4e86-8c95-211f33bb650f" />

---

## 6. Messaging Interfaces

Messaging interfaces should also be considered a significant part of this milestone. They support private communication between mentorship participants and were extended with richer interaction patterns such as conversation-focused layouts, reporting actions, and notification-aware message access.

### 6.1 Web Messaging Interfaces

**Repository code links**

- Messages route: [web/src/routes/_authorized/messages.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/messages.tsx)
- Match conversation route: [web/src/routes/_authorized/connections.$matchId.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/connections.$matchId.tsx)
- Report message dialog: [web/src/components/ReportMessageDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportMessageDialog.tsx)
- Report user dialog: [web/src/components/ReportUserDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportUserDialog.tsx)
- Media attachment component: [web/src/components/MediaAttachment.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/MediaAttachment.tsx)

**User experience contribution**

These interfaces improve the usability of direct mentorship communication by keeping conversation access, attachment rendering, and moderation/reporting actions close to the message flow itself. This reduces friction for ordinary communication while also making safety-related actions more accessible.

**Screenshot**

<img width="2000" height="800" alt="web-messaging" src="https://github.com/user-attachments/assets/5eab709a-4d80-4b60-9ee7-7a203e07fd29" />

### 6.2 Mobile Messaging Interfaces

**Repository code links**

- Messages list route: [mobile/app/messages/index.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/messages/index.tsx)
- Conversation route: [mobile/app/messages/[conversation_id].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/messages/[conversation_id].tsx)
- Message card: [mobile/components/connections/MessageCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/connections/MessageCard.tsx)
- Report sheet: [mobile/components/report/ReportSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/report/ReportSheet.tsx)

**User experience contribution**

The mobile messaging flow improves message readability, conversation continuity, and moderation accessibility in a compact interface. This is especially important because private communication is one of the most frequently revisited actions in the platform.

**Screenshot**

<img width="350" height="800" alt="mobile-messaging" src="https://github.com/user-attachments/assets/bdf6b235-ae49-4d52-a393-c002a651ee7f" />

---

## 7. Smaller but Significant User Interface Improvements

In addition to major page-level changes, several smaller interface designs in this milestone produced meaningful improvements in ease of use, task clarity, and perceived cohesion.

### 7.1 Workshop Design Improvements

Workshop cards, workshop detail views, and workshop editing surfaces improved the visibility of time, capacity, participation status, and organizer information.

**Repository code links**

- Web workshop card: [web/src/components/community/WorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopCard.tsx)
- Web workshop detail modal: [web/src/components/community/WorkshopDetailModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/community/WorkshopDetailModal.tsx)
- Mobile workshop detail page: [mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/app/(tabs)/community/[tagId]/workshops/[workshopId].tsx)
- Mobile workshop card: [mobile/components/community/WorkshopCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/WorkshopCard.tsx)

### 7.2 Post Composition and Post Presentation Improvements

Post creation and presentation designs improved content contribution workflows and helped user-generated content feel more native to the platform instead of secondary to mentorship matching.

**Repository code links**

- Mobile community post composer: [mobile/components/community/CommunityPostComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/community/CommunityPostComposer.tsx)
- Mobile profile post composer: [mobile/components/profile/ProfilePostComposer.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfilePostComposer.tsx)
- Mobile profile post card: [mobile/components/profile/ProfilePostCard.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfilePostCard.tsx)
- Web profile posts section: [web/src/components/profile/ProfilePostsSection.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePostsSection.tsx)

### 7.3 Rich Profile Media and External Identity Improvements

The addition of LinkedIn, audio, and video profile interactions improved profile expressiveness and helped users communicate trust, personality, and communication style more effectively.

**Repository code links**

- Web profile edit media fields: [web/src/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/EditProfileModal.tsx)
- Web profile display fields: [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- Mobile profile edit modal: [mobile/components/profile/EditProfileModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/EditProfileModal.tsx)

### 7.4 Review and Feedback Interaction Improvements

Review and feedback interfaces improved the visibility of reputation-related information and made post-session evaluation workflows more direct. These changes support better trust formation between users and make the feedback loop feel like a built-in part of the mentorship lifecycle rather than an afterthought.

**Repository code links**

- Web rating modal: [web/src/components/RatingModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/RatingModal.tsx)
- Web profile reviews presentation: [web/src/components/profile/ProfilePageView.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/profile/ProfilePageView.tsx)
- Mobile feedback bottom sheet: [mobile/components/connections/FeedbackBottomSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/connections/FeedbackBottomSheet.tsx)
- Mobile profile reviews: [mobile/components/profile/ProfileReviews.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/profile/ProfileReviews.tsx)

### 7.5 Reporting Modal and Safety Interaction Improvements

Reporting dialogs and sheets improved moderation accessibility by allowing users to take action directly from relevant interaction surfaces. This reduces friction when reporting problematic behavior or communication and improves the perceived safety of the platform.

**Repository code links**

- Web report message dialog: [web/src/components/ReportMessageDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportMessageDialog.tsx)
- Web report user dialog: [web/src/components/ReportUserDialog.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/ReportUserDialog.tsx)
- Mobile report sheet: [mobile/components/report/ReportSheet.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/mobile/components/report/ReportSheet.tsx)

### 7.6 Admin and Moderation Interface Improvements

Admin-facing interfaces are also part of the user interface scope of the system, since administrators are one of the defined user types in the SRS. The moderation interface improvements in this milestone make user-account management and report handling more structured, reducing the effort required to review platform health and take account-level moderation actions.

**Repository code links**

- Admin moderation route: [web/src/routes/_authorized/admin-moderation.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_authorized/admin-moderation.tsx)
- Admin queries: [web/src/lib/queries/AdminQueries.ts](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/lib/queries/AdminQueries.ts)

### 7.7 Guest-Facing About Page and User Agreement Improvements

Guest-facing informational interfaces also contribute to the overall user experience, especially for unauthenticated users evaluating the platform before registration. The about page and legal/user-agreement surfaces improve transparency, clarify platform expectations, and support guest-view usability by making important product and policy information accessible without requiring an account.

**Repository code links**

- About route: [web/src/routes/_unauthorized/about.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/about.tsx)
- Unauthorized route wrapper: [web/src/routes/_unauthorized/route.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/routes/_unauthorized/route.tsx)
- Legal modal: [web/src/components/common/LegalModal.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/common/LegalModal.tsx)
- Unauthorized header: [web/src/components/layout/UnauthorizedHeader.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedHeader.tsx)
- Unauthorized footer: [web/src/components/layout/UnauthorizedFooter.tsx](https://github.com/bounswe/bounswe2026group5/blob/main/web/src/components/layout/UnauthorizedFooter.tsx)
