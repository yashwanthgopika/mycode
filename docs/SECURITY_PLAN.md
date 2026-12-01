# LEARNFLOW — Security Plan

| Area | Control |
|---|---|
| Passwords | bcrypt (cost 12), min length 10 + complexity, never logged or returned |
| Sessions | JWT (HS256, 7d, `jti`) in HttpOnly cookie, `SameSite=Lax` (Strict where flows allow), `Secure` in production; token never exposed to JS |
| CSRF | Double-submit: `csrf` cookie (readable) + `X-CSRF-Token` header must match, verified on every non-GET; plus Origin/Referer check against `CLIENT_ORIGIN` |
| Headers | Helmet with strict CSP: `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; object-src 'none'; frame-ancestors 'none'` (works because no inline JS/CSS) |
| Rate limiting | Auth routes 10/15min/IP; global API 300/15min/IP; stricter on forgot-password |
| Validation | Whitelist per-endpoint validators; unknown fields stripped; length/enum/type limits; ObjectId checks |
| NoSQL injection | Middleware strips keys beginning with `$` or containing `.` in body/query/params; validators coerce to primitives; search input regex-escaped |
| CORS | Allowlist from `CLIENT_ORIGIN`; credentials true; no wildcard |
| Authorization | `req.user.id` only; every query includes `userId`; cross-user access returns 404; tests prove isolation per resource |
| Request limits | `express.json({ limit: '100kb' })`; no file uploads |
| Secrets | `.env` git-ignored; `.env.example` only; `env.js` refuses to boot with weak/missing secrets |
| Errors/logs | Central handler, no stack traces in production, structured logs with redaction |
| Enumeration | Generic login error; forgot-password always 200; constant-ish timing via dummy bcrypt compare |
| Frontend | No `innerHTML` with data (lint-style test), `textContent` only, `rel="noopener"` on links, no `eval` |
| Dependencies | Minimal list, `npm audit` before each gate, lockfile committed |

## Known limitations to decide on
- Password reset emails are dev-logged only until an email provider is chosen.
- JWT logout is cookie-clearing; add server-side token denylist (by `jti`) if you want hard revocation (small extra collection) — recommended, needs approval.
