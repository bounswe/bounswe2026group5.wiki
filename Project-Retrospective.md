# Project Retrospective
## Overview
This retrospective reflects on the team's work from project initialization through the MVP Milestone (March 13 – April 9, 2026), covering methodology, key decisions, and their real effects on development velocity and product quality.

## Methodology and Task Management

The team was divided into Backend, Web, and Mobile sub-teams, and some responsibilities were shared:  Each team contributed to DevOps and documentation.

Communication ran through three separate WhatsApp groups (general, frontend, backend), which kept discussions focused without fragmenting important announcements.

The team of eight adopted a workflow centered around weekly meetings on Google Meet. Each meeting was used to synchronize members on each other's progress, and to distribute the issue backlog. Between meetings, members reached out to each other on the general and focus-specific Whatsapp groups, to request time-sensitive changes and reviews.


## What Went Well

### Project initialization
The project requirements, class diagrams, tech stack decisions and other initial considerations were created without much issue. Experienced members shared their experience with the rest of the team, which streamlined progress.

### Parallel development across platforms
During the final two weeks, backend and frontend tracks ran simultaneously with minimal blocking. All three platforms delivered functional features in time for the demo, which required a level of coordination that paid off.

### Time management
The team completed core implementation 3 days ahead of the deadline, which created space for deployment setup, manual testing, and demo preparation.

### Documentation
Wiki pages, meeting notes, UML diagrams, and requirements were kept consistently up to date throughout the milestone. This effort culminated in a clean and detailed project wiki.

### Infrastructure
The project infrastructure was established early. Docker Compose and the GitHub Actions CI pipeline were in place within the first two weeks. This gave everyone a consistent local environment from the start and prevented environment-related bugs.

## What Was Challenging
### The dual-role account design
Early in the milestone, the system allowed a single account to act as both mentee and mentor via an app_usage_mode field. This created more UI and API complexity than anticipated, including different response shapes, mode-switching flows, conditional rendering.

The team eventually resolved it with a different approach, but not before the design had already shaped several endpoints and screens. In hindsight, the full downstream cost of this decision only became clear during implementation. This approach change in dual-role account design was made late in the project, so the MVP implementation was shipped with remnants of the dual-design.

### API and database design uncertainty
A lack of exhaustive initial design for the database tables and API contracts meant that backend endpoints were frequently revised in response to frontend feedback like missing fields, parameter changes, and response shape mismatches. This created a reactive loop: mobile or web integration would reveal a gap, the backend would be updated, and the consuming side would need to adjust. Several backend issues were opened by the frontend team requesting such changes.

### PR review bottlenecks
The mandatory peer review policy was the right call, but in practice reviews sometimes took 2–3 days. For tasks with dependencies, this effectively blocked progress.

### Schedule disruptions and initial velocity
The initial warming-up period and other responsibilities such as Midterms meant that the project progressed slower than usual sometimes.