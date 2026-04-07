# Project Plan: Campus-Neighborhood Mentorship Network

## Overview

A platform connecting users interested in learning new skills (hereby called "Mentees") with neighborhood experts (hereby called "Mentors") for skill sharing, career guidance, and community building. The application is delivered as a web frontend (React), a mobile application (React Native), and a backend API (Django REST Framework / PostgreSQL / PostGIS), all deployed via a CI/CD pipeline.

---

## Timeline Summary

| Milestone | Description | Target Date |
|-----------|-------------|-------------|
| **Milestone 1 — MVP** | Foundation & core mentorship flow | **7 April 2026** |
| **Milestone 2** | Core interaction & communication | **21 April 2026** |
| **Milestone 3 — Final** | Advanced features, polish & handoff | **14 May 2026** |

---

## Milestone 1: Minimum Viable Product (MVP) — Foundation & Core Flow

**Target Date:** 7 April 2026

**Description:**
The MVP delivers a functional, deployable end-to-end baseline. The primary goal is a working mentor–mentee mentorship meeting flow accessible to real users, without complex secondary features.

### Implementation Tasks

**Project Management & Infrastructure**
- Repository initialization with issue templates and team role assignments
- CI/CD pipeline configuration for automated building and testing (backend, web, mobile)
- Database schema design and initial backend / frontend scaffolding
- Initial deployment to a live staging or production environment
- Mobile application delivered via React Native alongside the web platform

**User Management & Security**
- Account registration and login with unique emails and hashed passwords
- Implementation of the three access levels: Guest, User, and Admin
- Basic session management and secure routing

**Profiles & Discovery**
- Customizable user profiles supporting set roles (Mentor / Mentee)
- Profile visibility toggles (public vs. hidden fields, initials vs. full name)
- Search and filtering system for discovering mentors by skills/topics (available to registered users, to be added for guests later)

**Mentorship Workflow**
- Mentor availability slot management
- Mentorship request system: optional cover letter, one active/pending request per mentor
- Accept / reject workflow for mentors receiving requests
- Match creation on acceptance and upcoming session listing for mentees

### Documentation & Non-Implementation Tasks

- **Project Plan** — this document (deliverable for Issue #292)
- **Responsibility Assignment Matrix (RAM)** — contributor/reviewer/opener matrix for all MVP issues and PRs (deliverable for Issue #293)
- **MVP Demo Documentation** — step-by-step walkthrough of the demo personas and flow (deliverable for Issue #288)
- **Communication Plan** — team communication channels, meeting cadence, and escalation paths (deliverable for Issue #289)
- **Repository README** — setup instructions, environment variables, and local development guide

### Milestone 1 Deliverables

- Publicly accessible deployed application (web + mobile APK)
- All MVP-scoped issues closed and PRs merged
- Project management documents (plan, RAM, demo doc, communication plan) submitted

---

## Milestone 2: Core Interaction & Communication

**Target Date:** 21 April 2026

**Description:**
Building on the MVP's matching foundation, this milestone completes the interaction loop between mentors and mentees with messaging, scheduling, and mutual feedback.

### Implementation Tasks

**Communication & Feedback**
- Basic private text-based messaging between matched users
- Mutual feedback and rating system tied to specific mentorship relationships

**Scheduling & Calendar**
- User availability schedule management and interactive calendar view for upcoming sessions
- Rescheduling and cancellation workflow for mentorship sessions

**Enhanced Discovery & UI**
- Dynamic home page lists: "Recently Added Listings," "Popular Mentors"
- Mentor profile improvements based on MVP user feedback

**Admin**
- Admin panel page for user and content management

### Documentation & Non-Implementation Tasks

- **API Documentation Update** — new endpoints (messaging, scheduling, ratings) added to the Swagger spec
- **Test Coverage Report** — unit and integration test results for Milestone 2 features
- **Architecture Diagram Update** — updated system diagram reflecting new services and data flows
- **Changelog / Release Notes** — summary of changes since MVP for stakeholders

### Milestone 2 Deliverables

- Deployed application with messaging, scheduling, and feedback features live
- Search and filtering system for discovering mentors by skills/topics added for guests as well
- Updated API documentation
- Test coverage report

---

## Milestone 3: Final Release & Handoff — Advanced Features & Platform Expansion

**Target Date:** 14 May 2026

**Description:**
The final phase completes external integrations, advanced security, and map-based discovery, and transforms the application into a polished, production-ready product.

### Implementation Tasks

**Advanced Authentication & Security**
- Third-party OAuth integration (Google, Apple, Facebook)
- Admin moderation interface for processing user reports while preserving message privacy

**Advanced Scheduling & Integrations**
- Google Calendar integration for availability syncing
- Group session and workshop management with participant thresholds

**Advanced Discovery**
- Map-based mentor discovery using OpenStreetMap or Google Maps with radius filtering

**Advanced Communication & Privacy**
- Markdown formatting and in-chat file sharing (PDFs, images, audio) in messaging
- Mentor rating visibility threshold algorithm (anonymity preservation)

**Platform Polish**
- (Optional) Community forum for guest reading and user posting
- Final QA pass: cross-browser testing, mobile device testing, accessibility audit

### Documentation & Non-Implementation Tasks

- **Comprehensive API Documentation** — complete, reviewed Swagger/OpenAPI spec covering all endpoints across all milestones
- **Deployment Guide** — infrastructure setup, environment configuration, migration steps, and rollback procedures
- **Final Project Report** — summary of the project scope, decisions made, features delivered, known limitations, and lessons learned
- **Production Handoff Package** — credentials handoff, monitoring setup, and post-launch runbook for the client
- **Final Test Report** — end-to-end test results, performance benchmarks, and security scan summary

### Milestone 3 Deliverables

- Production release with all external integrations live
- Comprehensive API documentation
- Deployment guide and production handoff package
- Final project report

---

## Cross-Cutting Concerns

The following tasks span multiple milestones and are maintained continuously throughout the project:

| Concern | Activity |
|---------|----------|
| **Testing** | Unit tests for all new backend endpoints; component tests for frontend features; end-to-end tests for critical flows |
| **Code Review** | All PRs require at least one approving review before merge |
| **CI/CD** | Automated lint, test, and build checks on every pull request; deployment pipeline to staging on merge to `main` |
| **API Documentation** | Swagger spec kept up to date with every new or modified endpoint |
| **Accessibility** | WCAG 2.1 AA compliance checked during UI development |
| **Security** | Dependency vulnerability scanning and authentication/authorization review at each milestone |
