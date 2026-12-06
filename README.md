# Ravi Programming Academy

A self-hosted coding education platform built for a single real academy (50–300 students) — students solve Programming and SQL problems and get graded automatically; admins manage problems, students, and payments from their own dashboard.

- **Live site:** https://ravi-programming-academy.vercel.app
- **Admin login:** https://ravi-programming-academy.vercel.app/admin/login
- **Repository:** https://github.com/Hithaa09/Ravi-Programming-Academy
- **Health check:** https://ravi-programming-academy.vercel.app/health

Built with Next.js 14 (App Router) + TypeScript + Tailwind, Prisma over PostgreSQL (via Supabase), Supabase Auth, Judge0 for code grading, and a custom isolated child-process SQL judge.

## Features

**For students**
- Email/password signup and login, plus Google Sign-In
- Two problem types: **Programming** (C, C++, Java, Python, JavaScript, Perl, VB) and **SQL**
- Two execution modes for Programming problems: **Full Program** (stdin/stdout) and LeetCode-style **Function-Only** (write just the function, the platform generates the wrapper — see `lib/wrappers/`)
- Run (test against sample input) and Submit (graded against hidden test cases), with pass/fail feedback, official solutions, and submission history/comparisons
- Leaderboard and a personal dashboard
- Lifetime access via Razorpay checkout (when enabled by an admin)

**For admins**
- Separate `/admin/login`, with optional TOTP two-factor authentication
- Create/edit/delete Programming and SQL problems (including bulk upload)
- Manage students: activate/suspend, grant/revoke manual lifetime access
- View purchases, and an audit log of every admin action that changes state
- A live on/off switch and price control for payments, without a redeploy

**Platform-wide**
- Row-Level Security enabled on every table
- Rate limiting on auth, Run/Submit, checkout, and the payment webhook
- Cloudflare Turnstile bot protection on all login/signup forms
- Sentry error tracking, a `/health` endpoint, and standard security headers
- CI dependency auditing (`.github/workflows/dependency-audit.yml`) + GitHub Dependabot

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Next.js 14 (App Router), TypeScript |
| Styling | Tailwind CSS |
| Database | PostgreSQL via Supabase, accessed only through Prisma (no direct Supabase Data API usage) |
| Auth | Supabase Auth (email/password, Google OAuth, TOTP MFA) |
| Code grading | Judge0 (currently via RapidAPI; self-hosting is fully supported in code but not in use — see `DEPLOYMENT.md`) |
| SQL grading | A custom child-process-isolated SQLite judge (`lib/sql/`) |
| Payments | Razorpay (checkout + webhook, admin-toggleable) |
| Error tracking | Sentry |
| Bot protection | Cloudflare Turnstile |
| Hosting | Vercel |

## Project structure

```
app/              Routes (App Router) — (shell) is the student area, admin/ the admin area
lib/
  actions/        Server Actions (problems, students, submissions, settings, audit log...)
  auth/           Auth helpers, password policy/history, MFA
  payments/       Razorpay checkout, webhook handling, access control
  sql/            The isolated SQL judge (child process + SQLite)
  wrappers/       Function-Only mode wrapper generation
  judge0.ts       Judge0 client (programming language grading)
  rate-limit.ts   In-memory sliding-window rate limiter
  log.ts          Structured logging + Sentry hook
  turnstile.ts    Cloudflare Turnstile server-side verification
prisma/
  schema.prisma   Data model
  migrations/     All schema changes — see "Database" below
scripts/
  set-admin-role.js    Grant a signed-up account admin access (the only way to do so)
  reset-admin-mfa.js   Emergency admin 2FA recovery
```

## Local development

```bash
npm install
npx prisma migrate deploy   # apply migrations to the database in DATABASE_URL
npm run dev
```

Open http://localhost:3000.

### Environment variables

Copy these into `.env.local` (never commit real values — this file is gitignored):

```
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
NEXT_PUBLIC_SITE_URL=

# Database (Prisma)
DATABASE_URL=
DIRECT_URL=

# Judge0 (programming language grading)
JUDGE0_MODE=rapidapi   # or "selfhosted"
JUDGE0_URL=
JUDGE0_TOKEN=
JUDGE0_RAPIDAPI_HOST=  # only needed when JUDGE0_MODE=rapidapi

# Razorpay (payments)
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=

# Sentry (error tracking)
SENTRY_DSN=

# Cloudflare Turnstile (bot protection)
NEXT_PUBLIC_TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=
```

### Database

Schema changes always go through Prisma migrations — never `prisma db push` against a database that already has migration history:

```bash
npx prisma migrate dev     # local: create + apply a new migration
npx prisma migrate deploy  # production: apply pending migrations
```

### Granting admin access

There's no self-service way to become an admin, by design. The account must sign up as a student first, then:

```bash
node scripts/set-admin-role.js someone@example.com
```

They can then log in at `/admin/login` with the same credentials.

## Deployment

See `DEPLOYMENT.md` for the full deploy/rollback runbook, post-deploy verification checklist, and the self-hosted-Judge0 migration guide (not currently in use — see below).

## Notes on current scope

- **Judge0**: running on RapidAPI by deliberate choice, not self-hosted. The code fully supports `JUDGE0_MODE=selfhosted` if that changes later.
- **Payments**: Razorpay is wired up end-to-end (checkout, webhook, refund handling) but stays admin-disabled until live-mode credentials are in place.
- **Dependencies**: a handful of Next.js/PostCSS advisories only resolve via a Next.js 14→16 major upgrade, deliberately deferred as its own dedicated, tested task rather than an automatic bump — see the Dependabot PRs and `.github/workflows/dependency-audit.yml` for current status.
