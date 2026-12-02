# NotesHub – Collaborative Notes Sharing Platform for Colleges

A web platform where college students upload, browse and download study notes.
Every upload is checked by a moderator before it is published, and students can
rate, comment on and search notes by subject and topic.

## Features
- Subject and topic categorization (Department → Subject → Topic, plus tags)
- File upload and download
- Peer review / approval workflow (Student uploads → Moderator approves or rejects)
- Ratings and comments
- Search, filters, sorting and pagination
- Role-based access: Student, Moderator, Admin

## Tech Stack
| Layer    | Technology |
|----------|------------|
| Frontend | React (Vite), React Router, Axios, Material UI |
| Backend  | Spring Boot 3 (Java 21), Spring Security + JWT, Spring Data JPA |
| Database | MySQL 8, Flyway migrations |
| Tools    | Git, GitHub, Postman, Swagger (springdoc-openapi) |

## Architecture
![Architecture](docs/architecture.png)

**Request flow:** React → Axios (JWT in header) → Spring Security filter → Controller → Service → Repository → MySQL / file storage → JSON response → React.

## Database Design
![ER Diagram](docs/er-diagram.png)

## Repository Structure
```
noteshub/
├── backend/                         Spring Boot REST API
│   └── src/
│       ├── main/java/com/noteshub/
│       │   ├── config/              Security, CORS, Swagger configuration
│       │   ├── controller/          REST endpoints
│       │   ├── dto/                 Request / response objects
│       │   ├── entity/              JPA entities (User, Note, Subject, Topic ...)
│       │   ├── repository/          Spring Data JPA repositories
│       │   ├── service/             Business logic
│       │   ├── security/            JWT utilities and filter
│       │   └── exception/           Global exception handling
│       ├── main/resources/
│       │   └── db/migration/        Flyway SQL scripts
│       └── test/java/com/noteshub/  Unit tests
├── frontend/                        React + Vite client
│   ├── public/
│   └── src/
│       ├── api/                     Axios instance and API calls
│       ├── assets/                  Images, icons
│       ├── components/              Reusable UI components
│       ├── context/                 Auth context
│       ├── pages/                   Login, Browse, Upload, Review Queue ...
│       ├── routes/                  Protected / role-based routes
│       └── utils/                   Helpers and constants
└── docs/                            Technical plan, diagrams, API list, wireframes
```

## Team
| Member | Role |
|--------|------|
| Name 1 | Team Lead, Backend – Security & Authentication |
| Name 2 | Backend – Notes, Storage & Categories |
| Name 3 | Backend – Review Workflow, Ratings & Search |
| Name 4 | Frontend Lead – Auth, Browse & Search UI |
| Name 5 | Frontend + QA – Upload, Review Queue & Admin |

## Project Status
- [x] Requirements and design (architecture, ER diagram, API list)
- [x] Repository and folder structure setup
- [ ] Sprint 1: Authentication (JWT) and categories
- [ ] Sprint 2: Note upload and download
- [ ] Sprint 3: Review workflow, ratings and comments
- [ ] Sprint 4: Search, admin dashboard and deployment

## Git Workflow
- `main` – stable, protected (changes only through pull requests)
- `develop` – integration branch
- `feature/<name>` – one branch per task, e.g. `feature/note-upload`

Commit format: `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`, `refactor: ...`

## Documentation
- Technical & development plan: [docs/NotesHub_Technical_Plan.pdf](docs/NotesHub_Technical_Plan.pdf)
- API endpoints: [docs/api-endpoints.md](docs/api-endpoints.md)
- Sprint 1 tasks: [docs/sprint-1-tasks.md](docs/sprint-1-tasks.md)
