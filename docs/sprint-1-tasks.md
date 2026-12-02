# Sprint 1 Tasks (Weeks 1–2) – Authentication & Categories

Create each item below as a GitHub Issue, assign it, and add it to the Project board.

| # | Issue title | Owner | Branch |
|---|-------------|-------|--------|
| 1 | Set up MySQL locally and verify Flyway creates all tables | All | – |
| 2 | Implement JwtUtil (generate + validate token) | Member 1 | feature/jwt-util |
| 3 | Implement JwtAuthFilter and plug it into SecurityConfig | Member 1 | feature/jwt-filter |
| 4 | POST /api/auth/register with validation and BCrypt | Member 1 | feature/auth-register |
| 5 | POST /api/auth/login returning token + user | Member 1 | feature/auth-login |
| 6 | Admin CRUD APIs for departments, subjects, topics | Member 2 | feature/category-admin |
| 7 | Note entity review + StorageService interface (local disk) | Member 2 | feature/storage-service |
| 8 | Review service design + ReviewService skeleton | Member 3 | feature/review-skeleton |
| 9 | Connect Login and Register pages to the auth APIs | Member 4 | feature/auth-ui |
| 10 | Role-based navbar and ProtectedRoute testing | Member 4 | feature/protected-routes |
| 11 | Upload page UI with cascading subject/topic dropdowns | Member 5 | feature/upload-ui |
| 12 | Create shared Postman collection for Sprint 1 APIs | Member 5 | – |

## Definition of Done
- Merged into `develop` through a reviewed pull request
- API visible in Swagger and added to Postman
- Tested manually in the browser
- No secrets committed
