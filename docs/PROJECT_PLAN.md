# LEARNFLOW — Project Plan

**Tagline:** Learn smarter. Track progress. Achieve more.
**Status:** Phase 0 (audit + planning) — awaiting approval at Gate 0.

## 1. Phase 0 audit findings (sandbox)
| Check | Result |
|---|---|
| Workspace | Empty (no existing project files, no conflicts) |
| Node.js | v22.23.5 |
| npm | 10.9.9 |
| Git | 2.43.0 (no repo initialised yet) |
| MongoDB | **Not installed**; sandbox has no network access |
| Env | No `.env` present |

**Implications**
- Backend tests that need MongoDB cannot run in this sandbox. Plan: use `mongodb-memory-server` as a *dev-only* dependency (needs network once to download the binary) OR run tests on your machine against a local `mongod` / Atlas test DB.
- Pure logic (progress, streaks, goals, validation) is written as dependency-free modules so it is unit-testable anywhere.
- The frontend (static files + Express static serving) can be built and previewed without a database using a temporary mock layer.

## 2. Decisions needing your input
1. **Where will this be built?** Here in chat (I produce files you download) or in Claude Code on your machine (recommended: real MongoDB, real browser, Git checkpoints).
2. **MongoDB:** local `mongod` or Atlas free tier?
3. **Dev dependency for tests:** allow `mongodb-memory-server`? (Prompt says avoid unnecessary deps; this is dev-only.)
4. **Fonts:** no CDN allowed, so system font stack (default) or self-hosted font files you supply?
5. **Password reset:** no email provider is specified. Plan: dev-mode reset token written to server log; real email deferred to deployment phase.
6. **Dependency list approved?** `express`, `mongoose`, `bcrypt`, `jsonwebtoken`, `helmet`, `cookie-parser`, `express-rate-limit`, `express-validator` (or `zod`-free custom validators), `dotenv`, `cors`. No sanitizer package: custom `$`/`.` key stripping to avoid an extra dependency.

## 3. Phased roadmap (approval gates)
| Gate | Scope | Exit evidence |
|---|---|---|
| 0 | Audit, architecture, schema, API, UI, security, test plans | These documents |
| 1 | Design tokens, app shell, sidebar, navbar, dashboard with mock data, SVG charts, responsive | Screenshots at 9 breakpoints, no console errors |
| 2 | Auth (register/login/logout/me, forgot/reset), CSRF, Helmet, rate limits | Auth + security tests executed |
| 3 | Models, indexes, seed script, base API, dashboard APIs | API tests, seed idempotency run twice |
| 4 | Courses, lessons, enrollment, progress | Tests + UI walkthrough |
| 5 | Assignments CRUD + text submission | Tests + UI walkthrough |
| 6 | Activity page, planner, goals | Tests + UI walkthrough |
| 7 | Achievements, notes, notifications, global search | Tests + UI walkthrough |
| 8 | Full test run, security audit, docs, deployment doc | Test report, git diff review |

## 4. Working rules
Small commits per task, no secrets in Git, no fabricated test output, stop at every gate with the report format from the brief (implemented, files created/modified, tests run + results, issues, remaining, git status, next phase).

## 5. Risks
- Vanilla JS with no build step: needs disciplined modules and a tiny component helper to avoid duplication.
- Strict "no innerHTML for user data": all rendering through a small `dom.js` helper (`h()`), enforced by a test that greps for `innerHTML`.
- CSRF with SPA-style fetch: double-submit token pattern (see SECURITY_PLAN).
- Streak/timezone bugs: store activity timestamps in UTC, compute days in the user's timezone (stored on profile, default `Asia/Kolkata`).
