# LEARNFLOW — Test Plan

Runner: `node --test`. Principle: a test is only reported as passed if it was executed; every gate report includes real command output.

## Unit (no DB) — `backend/tests/unit`
progress percentage, streak (gaps, timezone boundary, today-not-yet-active), goal progress, assignment overdue derivation, validators (valid/invalid/boundary), dashboard aggregation, achievement rules.

## API integration — `backend/tests/api`
Needs MongoDB (local `mongod`, Atlas test DB, or `mongodb-memory-server` if approved). Each suite uses a throwaway database name and drops it afterward. Covers register, login, logout, me, dashboard, courses, enroll (duplicate -> 409), lessons complete (idempotent, progress update), assignments CRUD + submit, study sessions, goals, notes, notifications, profile, search.

## Security — `backend/tests/security`
401 on every protected route without cookie; user A cannot read/modify/delete user B's assignments, notes, sessions, goals, notifications, activity, profile; CSRF missing/invalid token -> 403; login rate limit -> 429; invalid ObjectIds -> 400; `{"email":{"$gt":""}}` rejected; password never in responses; cookie flags (HttpOnly, SameSite, Secure in prod); static scan test that no `innerHTML`, inline `<script>`/`style=`, or CDN URLs exist in `frontend/`.

## UI / manual + browser (Gate-by-gate)
Navigation, forms + validation messages, modals (focus trap/Esc), global search keyboard flow, filters, charts hover/focus, loading/empty/error states. Responsive checks at 1440, 1366, 1280, 1024, 768, 430, 390, 360 with no horizontal overflow (`scrollWidth <= clientWidth` assertion). Browser automation (Playwright) only if you approve it as a dev dependency or run it on your machine; otherwise manual checklist + screenshots you confirm.

## Exit criteria per gate
All new tests executed and results pasted; no critical console errors; `npm audit` reviewed; git status clean or explained.
