# Project Journal: Task Tracker API

> Goal: A REST API for a small task-tracking app with login
> Started: 2026-11-20 · Agent(s): Claude Code · Stack: Node.js, Express, PostgreSQL, JWT
>
> *Illustrative example of what the skill produces. Not a real project.*

## Snapshot
A REST API with user signup/login (JWT) and CRUD for tasks, backed by PostgreSQL, deployed as a frontend on Vercel and API on Render. Tested with Jest. Known limits: no refresh tokens, no rate limiting.

## Timeline

### S-001 · 2026-11-20 · Scaffold Express app and Postgres schema
- **What:** Created Express server, `users` and `tasks` tables, migration script.
- **Why:** Postgres over SQLite because the app will be deployed with concurrent users.
- **Files/commands:** `src/server.js`, `db/migrations/001_init.sql`
- **Verified by:** `GET /health` returns 200 locally.

### S-002 · 2026-11-21 · Add JWT authentication
- **What:** `/signup` and `/login`, bcrypt password hashing, auth middleware.
- **Why:** Stateless JWT avoids a session store for a small deployment; rejected server sessions for that reason.
- **Files/commands:** `src/auth.js`, `src/middleware/auth.js`
- **Verified by:** Jest tests for valid login, wrong password, expired token.

### S-003 · 2026-11-23 · Deploy frontend (Vercel) and API (Render)
- **What:** Split deployment, environment variables for the API URL and DB connection.
- **Why:** Free tiers on both; frontend and API scale independently.
- **Verified by:** Signup works from the deployed frontend (after P-001).

## Problems & Solutions

### P-001 · CORS blocked the frontend in production only · Medium
- **Symptom:** Browser console: "No 'Access-Control-Allow-Origin' header" on /api/login, fine locally.
- **Context:** First deploy, during S-003.
- **Investigation:** Set origin to `*`: still failed because cookies were in use. Checked Render logs: request arrived, response lacked the header. Preflight OPTIONS was being rejected by auth middleware.
- **Root cause:** Credentials mode forbids `*`, and preflight hit auth before the CORS middleware.
- **Fix:** Explicit origin from an env var, CORS middleware moved above auth.
- **Why it works:** Preflight now answers before auth runs, with an origin the browser accepts alongside cookies.
- **Lesson:** Middleware order is behaviour. Test cross-origin early.
- **Say it in an interview:** Login worked locally but failed once deployed. I traced it to preflight requests being rejected by auth middleware before CORS ran. Reordering middleware and pinning the origin fixed it, and I now test cross-origin early.

## Interview Prep

**30-second pitch:** A task-tracking REST API with JWT login on Node and Postgres, deployed across Vercel and Render. The hardest part was a production-only CORS failure caused by middleware order (P-001).

**Key decisions**

| Choice | Why | Alternative | Trade-off |
|---|---|---|---|
| PostgreSQL | Concurrent users in production | SQLite | More setup |
| JWT | No session store needed | Server sessions | Harder to revoke tokens |

**What I'd do differently:** Add refresh tokens and rate limiting; test cross-origin from day one.

**Likely question: What was the hardest bug?** See P-001: preflight rejected by auth middleware before CORS ran; fixed by reordering middleware and pinning the origin.
