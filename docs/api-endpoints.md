# NotesHub – REST API Endpoints

Base URL: `http://localhost:8080/api`
Auth: `Authorization: Bearer <JWT>` for every endpoint except Public ones.

| Method | Endpoint | Access | Purpose | Sprint | Status |
|--------|----------|--------|---------|--------|--------|
| GET | `/health` | Public | API health check | 1 | ⏳ |
| GET | `/departments` | Logged in | List departments | 1 | ⏳ |
| GET | `/subjects?departmentId=` | Logged in | List subjects | 1 | ⏳ |
| GET | `/subjects/{id}/topics` | Logged in | Topics of a subject | 1 | ⏳ |
| POST | `/auth/register` | Public | Create student account | 1 | ⏳ |
| POST | `/auth/login` | Public | Login, returns JWT | 1 | ⏳ |
| POST/PUT/DELETE | `/admin/subjects`, `/admin/topics` | Admin | Manage categories | 1 | ⏳ |
| POST | `/notes` | Student+ | Upload note (multipart) | 2 | ⏳ |
| GET | `/notes/{id}` | Logged in | Note details | 2 | ⏳ |
| GET | `/notes/{id}/download` | Logged in | Download (count +1) | 2 | ⏳ |
| GET | `/notes/my` | Student+ | My uploads with status | 2 | ⏳ |
| GET | `/reviews/pending` | Moderator | Review queue | 3 | ⏳ |
| POST | `/reviews/{noteId}` | Moderator | Approve / reject with remarks | 3 | ⏳ |
| POST | `/notes/{id}/ratings` | Student+ | Rate a note (1–5) | 3 | ⏳ |
| GET/POST | `/notes/{id}/comments` | Logged in | List / add comments | 3 | ⏳ |
| POST | `/notes/{id}/report` | Student+ | Report a note | 3 | ⏳ |
| GET | `/notes?q=&subjectId=&topicId=&type=&sort=&page=&size=` | Logged in | Search, filter, paginate | 4 | ⏳ |
| GET | `/admin/stats`, `/admin/users` | Admin | Dashboard, user management | 4 | ⏳ |

## Response format
```json
{ "success": true, "data": { }, "message": "Note uploaded" }
{ "success": false, "error": "VALIDATION_FAILED", "message": "title: must not be blank" }
```

## Sample: login (Sprint 1)
Request
```json
POST /api/auth/login
{ "email": "student@college.edu", "password": "secret123" }
```
Response
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiJ9...",
    "user": { "id": 1, "name": "Asha", "email": "student@college.edu", "role": "STUDENT" }
  }
}
```
