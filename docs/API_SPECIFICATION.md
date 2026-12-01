# LEARNFLOW — API Specification

Base: `/api`. JSON only. Success: `{ "data": ... , "meta"?: {...} }`. Error: `{ "error": { "code", "message", "details"? } }`.
Auth = HttpOnly cookie. Mutating requests (POST/PATCH/DELETE) require header `X-CSRF-Token`. "Auth" below means authenticated user required.

## Common
- Status codes: 200, 201, 204, 400 (validation), 401, 403 (CSRF/ownership), 404, 409, 429, 500.
- Invalid ObjectId -> 400 `INVALID_ID`. Another user's resource -> 404 (no existence leak).
- Pagination on lists: `page`, `limit` (<=100), `sort`.

## Auth (rate-limited: 10 attempts / 15 min / IP on login+register+forgot)
| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | /auth/csrf | no | Issues CSRF token cookie + returns token |
| POST | /auth/register | no | name, email, password (min 10, upper/lower/digit), confirmPassword |
| POST | /auth/login | no | email, password; sets cookie; generic error on failure |
| POST | /auth/logout | yes | clears cookie |
| GET | /auth/me | yes | current user (no passwordHash) |
| POST | /auth/forgot-password | no | always 200; dev: token logged |
| POST | /auth/reset-password | no | token, password, confirmPassword |

## Dashboard
GET `/dashboard` (combined payload), `/dashboard/stats` (totalCourses, completedCourses, learningHours, streak, dailyGoal progress), `/dashboard/activity` (recent 10 + weekly hours Mon-Sun for current week).

## Courses / Lessons / Progress
| Method | Path | Notes |
|---|---|---|
| GET | /courses | q, category, status (per-user enrollment state), sort, page |
| GET | /courses/:id | detail + modules + user's progress |
| POST | /courses/:id/enroll | 201; 409 if already enrolled |
| GET | /enrollments | user's enrollments with course summary |
| GET | /courses/:id/lessons | lessons grouped by module + completed flags |
| GET | /lessons/:id | single lesson + prev/next ids (requires enrollment) |
| POST | /lessons/:id/complete | idempotent; updates progress, activity, achievements, goals |
| GET | /progress | per-course progress summary |

## Assignments
GET `/assignments` (status, priority, courseId, q, page), GET `/assignments/:id`, POST `/assignments`, PATCH `/assignments/:id` (title, description, dueDate, priority, status), DELETE `/assignments/:id`, POST `/assignments/:id/submit` (answer; sets status=submitted, submittedAt). Marks/feedback are read-only to students in v1 (seed-provided); documented limitation.

## Activity
GET `/activity` — filters: from, to, courseId, type, page. Also returns aggregates `?view=daily|weekly|monthly|heatmap|byCourse`.

## Study sessions, goals, notes
Standard CRUD: `/study-sessions` (filters: from, to, status), `/goals`, `/notes` (q, tag, courseId). PATCH on a study session with `status: completed` records study minutes, activity, goal progress.

## Notifications
GET `/notifications` (isRead, type, page; meta.unreadCount), PATCH `/notifications/:id/read`, POST `/notifications/read-all`, DELETE `/notifications/:id`. Preferences live in profile (`PATCH /profile` -> notificationPrefs).

## Profile
GET `/profile`, PATCH `/profile` (name, email, university, department, yearOfStudy, bio, dailyStudyGoal, avatar, timezone, notificationPrefs). Email change checks uniqueness. Password change: `POST /profile/password` (additional endpoint, proposed).

## Search (addition, needed for global search)
GET `/search?q=` -> `{ courses[], lessons[], assignments[], notes[] }` (max 5 each, user-scoped, regex-escaped input).

## Proposed additions beyond the brief
`/auth/csrf`, `/auth/forgot-password`, `/auth/reset-password`, `/profile/password`, `/search`, `/lessons/:id`. Flagged for your approval.
