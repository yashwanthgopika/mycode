# LEARNFLOW — Architecture

## 1. Overview
Single Node/Express process serving (a) JSON API under `/api` and (b) static frontend from `/frontend`. No build step. MongoDB via Mongoose.

```
Browser (ES modules) --fetch + cookies--> Express
   pages/*.html + assets/js/*               |-- middleware (helmet, cors, rate-limit, cookies, csrf, sanitize)
                                            |-- routes -> controllers -> services -> models -> MongoDB
                                            `-- error handler (central), logger
```

## 2. Repository layout
```
learnflow/
  .env.example  .gitignore  package.json  README.md
  docs/                      (planning documents)
  backend/
    app.js server.js
    config/      env.js db.js
    controllers/ routes/ services/ validators/ models/ middleware/ utils/
    seed/        seed.js data/*.js
    tests/       unit/ api/ security/
  frontend/
    pages/ assets/{css,js/{core,components,pages},img}/
```

## 3. Layer responsibilities
- **routes**: path + middleware + controller binding only.
- **controllers**: parse request, call service, shape response. No business logic.
- **services**: business rules (enrollment, progress, streaks, achievements, dashboard aggregation).
- **models**: Mongoose schemas, indexes, validation.
- **validators**: per-endpoint schema functions returning cleaned data or throwing `ValidationError`.
- **middleware**: `auth`, `csrf`, `rateLimit`, `sanitize`, `validate`, `errorHandler`, `requestLogger`.
- **utils**: `AppError`, `logger` (JSON lines), `dates` (timezone-safe), `pagination`.

## 4. Pure-logic modules (unit-testable without DB)
`progress.js` (percent from completed/total), `streak.js`, `goals.js`, `assignmentStatus.js` (derives *overdue*), `dashboardStats.js`.

## 5. Frontend architecture
- Multi-page (one HTML file per page as specified) sharing `core/` and `components/`.
- `core/api.js`: fetch wrapper (credentials include, attaches CSRF header, normalises errors, 401 -> redirect to login).
- `core/auth.js`: guard (`/api/auth/me`) run at the top of every protected page.
- `core/dom.js`: `h(tag, props, ...children)` using `createElement`/`textContent`/`append` only.
- `core/router.js`: query-string helpers (`course-details.html?id=...`) and active-nav detection.
- `components/`: sidebar, navbar, modal, toast, charts (SVG), skeleton/empty/error states.
- CSP forbids inline scripts/styles, so every page uses `<script type="module" src>` and external CSS.

## 6. Cross-cutting
- **Config**: `env.js` validates required vars at boot (fail fast). Required: `MONGODB_URI`, `JWT_SECRET` (>=32 chars), `CLIENT_ORIGIN`, `NODE_ENV`.
- **Errors**: `AppError(status, code, message, details)`; handler hides stack traces in production.
- **Logging**: structured JSON, never logs passwords/tokens/cookies.
- **Pagination**: `?page=&limit=` (limit capped at 100), response `{ data, meta:{page,limit,total,pages} }`.
- **Response envelope**: `{ data }` or `{ error:{ code, message, details } }`.
- **Auth identity**: `req.user.id` from verified JWT only; user IDs in bodies/params are never trusted for ownership.

## 7. Content model decision
Courses are a shared catalog (seeded by admin/seed script); students *enroll*. Students cannot create courses in v1. Assignments, notes, sessions, goals are per-user. Lessons are a separate collection (as specified); `Course.modules` holds module metadata `{ _id, title, order }` and lessons reference `moduleId`.
