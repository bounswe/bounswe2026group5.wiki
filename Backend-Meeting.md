# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time | 📝 Note Taker |
|:---------:|:--------------:|:---------:|:---------:|
| March 12, 2026 | Google Meet | 20.20 - 20.40 | Mehmet Ali Özdemir |

---

## 👥 Participants
| Name                     | Status |
|--------------------------|:------:|
| Barkın Akkol             | ✅     |
| Göksel Deniz Çelik       | ✅     |
| Mehmet Ali Özdemir       | ✅     |

---

## 📋 Agenda

1. Creation of database schemas and tables.
2. Planning API endpoints and routing structure.
3. Generating Swagger API documentation using drf-spectacular.

---

## 💬 Discussion Summary

### Database Schemas and Backend Basics

**Key points discussed:**
* Need to create database schemas (like User, Profile) by referencing Class diagrams.
* Development will take place in the backend folder; API Endpoints (URLs) need to be prepared for the frontend to send requests to.

**Decisions made:**
* Mehmet Ali Özdemir will take on the task of creating the tables and database schemas.

### API Endpoints and Routing

**Key points discussed:**
* Discussed design decisions regarding how to separate the routing structure for different user roles (e.g., admin, student, mentor).
* Routes should be determined according to standard RESTful conventions.

**Decisions made:**
* Barkın Akkol will research and plan the routing design and how the endpoints will be structured.

### API Documentation with Swagger

**Key points discussed:**
* The frontend team needs endpoint documentation to consume the API correctly.
* Automatic Swagger documentation will be generated directly from the Python (Django) code using the `drf-spectacular` package.

**Decisions made:**
* Göksel Deniz Çelik will research how to use `drf-spectacular` to integrate and generate the Swagger documentation.

---

## ✅ Action Items

| Task | Responsible | Due Date | Status |
| --- | --- | --- | --- |
| Create database tables and schemas based on Class diagrams | Mehmet Ali Özdemir | ASAP | Pending |
| Research and design API routing structure | Barkın Akkol | ASAP | Pending |
| Research and implement Swagger documentation using `drf-spectacular` | Göksel Deniz Çelik | ASAP | Pending |
| Add meeting notes to the Wiki | Mehmet Ali Özdemir | ASAP | Pending |
---

## 🧠 Decisions Made

* Backend development will start with setting up the database infrastructure, routing, and Swagger documentation before moving on to the Login/Register pages.
* Database synchronization across development environments will be handled via Docker Compose and migrations.

---

## 🔜 Next Meeting

* *TBD. The team will meet to start building the Login and Register pages once the current action items are completed.*

## 📎 Additional Notes

* Emphasized the importance of keeping all decisions and documentation transparent on the Wiki. Documenting the backend APIs is critical to facilitate the frontend team's workflow.

## 🔗 Links, Documents, References

- [drf-spectacular documentation](https://drf-spectacular.readthedocs.io/en/latest/)
- [Swagger Official Site](https://swagger.io/)
- [API Design Guide on Postman Website](https://www.postman.com/api-platform/api-design/)