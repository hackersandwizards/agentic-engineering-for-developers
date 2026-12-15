# Agentic Engineering for Developers and QA

The practice codebase for [Agentic Engineering for Developers and QA](https://www.hackersandwizards.dev/trainings/agentic-engineering-for-developers/),
the two-day hands-on training by hackers&wizards. You clone it at the start and
work in it with your coding agent for both days.

It is a small CRM: login and signup, contacts, user administration for a
superuser, profile settings and a REST API. Built with Next.js 16 (App Router),
React 19, Chakra UI 3, TanStack Query, React Hook Form, Prisma 7 on SQLite and
TypeScript 7 in strict mode.

## Run it

You need Node.js 22 (22.22.2 or newer), 24 (24.15 or newer) or 26, the range
every dependency accepts (checked on 2026-11-07 with Node 26 and npm 12). The repo uses npm, and
`package-lock.json` is its lockfile.

```bash
npm install                                  # dependencies
npm run db:migrate && npx prisma generate    # SQLite schema and Prisma client
npm run db:seed                              # the three users below and their contacts
npm run dev                                  # http://localhost:3000
```

On a fresh clone none of these commands asks a question: `db:migrate` applies
the committed migration, and `prisma generate` writes the client that
`db:migrate` leaves out. Log in with one of the seeded users:

| Email             | Password         | Role      |
| ----------------- | ---------------- | --------- |
| dev@example.com   | DevPassword      | Superuser |
| alice@example.com | AlicePassword123 | User      |
| bob@example.com   | BobPassword123   | User      |

`npm run db:reset` drops the database and migrates it again; run
`npm run db:seed` after it to get the users back. The
committed `.env` holds the database path, a development-only JWT secret and the
seeded superuser. Never reuse it for a real deployment.

## Check your work

`npm run lint` runs ESLint (Next.js core web vitals and TypeScript rules).
`npm run typecheck` generates the Prisma client, then checks the types with
TypeScript 7. `npm run build` builds the app, then runs the same type check.
ESLint and Next.js use the TypeScript 6 compatibility package for now.
`package.json` pins every dependency to an exact version.

## Where things are

```
app/(auth)/          login and signup pages
app/(dashboard)/     contacts, admin and settings pages (logged in)
app/api/v1/          REST API routes
app/brand.css        colours, fonts, light and dark mode (Chakra reads them in
                     app/providers.tsx)
proxy.ts             sends a visitor without a token to /login
components/          layout, contact and admin dialogs, shared table and forms
lib/                 Prisma client, JWT and password helpers, API helpers,
                     frontend API client and hooks (lib/client/)
prisma/              schema, migrations, seed script
public/              the hackers&wizards wordmark, light and dark
```

The repository starts without agent configuration, tests or test tooling: you
add them during the training.

## REST API

Base URL `/api/v1`. Every endpoint except login, signup, logout and the health
check needs a token, sent as `Authorization: Bearer <token>` or as the
`access_token` cookie that login sets.

```text
POST   /login/access-token     # { "username": "dev@example.com", "password": "DevPassword" }
                               # -> { "access_token": "...", "token_type": "bearer", "user": {...} }
POST   /login/test-token       # verify a token
POST   /logout                 # clear the access_token cookie
GET    /health-check           # -> { "status": "ok" }

GET    /users/me               # current user
PATCH  /users/me               # update email / full_name
DELETE /users/me               # delete own account
PATCH  /users/me/password      # change password
POST   /users/signup           # public signup

GET    /users                  # superuser: list users
POST   /users                  # superuser: create user
GET    /users/{id}             # own user, any user as superuser
PATCH  /users/{id}             # superuser: update user
DELETE /users/{id}             # superuser: delete user

GET    /contacts               # list
POST   /contacts               # create { organisation, description? }
GET    /contacts/{id}          # read
PUT    /contacts/{id}          # update
DELETE /contacts/{id}          # delete
```

## License

PolyForm Strict License 1.0.0, plus a permission for training participants and their employer and one for hackers&wizards trainers, see [LICENSE](LICENSE).
