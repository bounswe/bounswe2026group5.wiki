Project Retrospective
Overview
This retrospective reflects on the team's work from project initialization through the MVP Milestone (March 13 – April 7, 2026), covering methodology, key decisions, and their real effects on development velocity and product quality.

Methodology and Task Management
The team of eight adopted a quasi-agile workflow centered around weekly Wednesday sync meetings on Google Meet. Each meeting was used to review the GitHub Projects backlog and redistribute issues based on current workload. Between meetings, progress was tracked asynchronously on the board. The team was divided into Backend, Web, and Mobile sub-teams, though in practice responsibilities were cross-functional — backend members contributed to DevOps, and frontend members contributed to documentation. Communication ran through three separate WhatsApp groups (general, frontend, backend), which kept discussions focused without fragmenting important announcements.

What Went Well
Parallel development across platforms. During the final two weeks, backend and frontend tracks ran simultaneously with minimal blocking. All three platforms delivered functional features in time for the demo, which required a level of coordination that paid off.

Time management. The team completed core implementation ahead of the deadline, which created space for deployment setup, manual testing, and demo preparation — none of which were rushed.

Documentation. Wiki pages, meeting notes, UML diagrams, and requirements were kept consistently up to date throughout the milestone. This was a genuine team effort rather than a last-minute catch-up.

Infrastructure established early. Docker Compose and the GitHub Actions CI pipeline were in place within the first two weeks. This gave everyone a consistent local environment from the start and prevented a class of environment-related bugs from ever accumulating.

What Was Challenging
The dual-role account design. Early in the milestone, the system allowed a single account to act as both mentee and mentor via an app_usage_mode field. This created more UI and API complexity than anticipated — different response shapes, mode-switching flows, conditional rendering. The team eventually resolved it with a different approach, but not before the design had already shaped several endpoints and screens. In hindsight, the full downstream cost of this decision only became clear during implementation.

API and database design instability. The absence of a finalized API contract at the start meant that backend endpoints were frequently revised in response to frontend feedback — missing fields, parameter changes, response shape mismatches. This created a reactive loop: mobile or web integration would reveal a gap, the backend would be updated, and the consuming side would need to adjust. Several issues were opened with titles like "Mobile Needed Endpoints" or "Backend Endpoint Changes for Mobile," which reflects how late in the process these gaps were discovered.

Migration conflicts. Multiple developers modifying the database schema in parallel without coordination led to migration conflicts that required dedicated fix PRs. Resolving these mid-sprint is both time-consuming and risky, particularly close to a demo.

PR review bottlenecks. The mandatory peer review policy is the right call, but in practice reviews sometimes took 2–3 days. For tasks with dependencies, this effectively blocked progress — proceeding without merging risked severe conflicts, so developers were left waiting.

Late-milestone integration pressure. A significant number of PRs were merged in the final days before the demo. While everything landed in time, the clustering of merges at the end left little room for catching integration-level bugs before the presentation.

Lessons for the Next Milestone
Define API and data contracts before parallel implementation begins. The mentor/mentee design issue and the repeated endpoint revisions both stem from the same root cause: implementation started before the design was stable. A short but thorough design review at the start of a milestone — even just documenting expected request/response shapes — would prevent the reactive back-and-forth that cost the team time here.

Write tests alongside implementation. Tests were added near the end of the milestone, limiting their usefulness as a development tool. The goal for the next milestone is to include test coverage in the same PR as the implementation.

Set a PR review SLA. Agreeing on a 24-hour review window within each sub-team would reduce the bottleneck without removing the review requirement.