# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

**End of Us** — a full rewrite of a browser-based MMO strategy game (originally PHP/MySQL, source in `../endofus.net`). Players build armies, attack each other, form alliances, and compete on leaderboards. Stack: Next.js 14 + TypeScript + PostgreSQL + Prisma + NextAuth.js, with a Flutter mobile app planned.

See **[PLAN.md](./PLAN.md)** for the full phased plan, progress tracking, and decisions log. Check off items in PLAN.md as work is completed.

## Running the app

```bash
# Start all services (Next.js on :3000, PostgreSQL on :5432, pgAdmin on :5050)
docker-compose up

# Dev server only (requires PostgreSQL running separately)
npm run dev

# Run database migrations
npx prisma migrate dev

# Open Prisma Studio
npx prisma studio

# Lint and format
npm run lint
```

## Testing

```bash
# Unit tests (domain logic, no DB)
npm run test

# Integration tests (requires test DB)
npm run test:integration

# E2E tests
npm run test:e2e

# Run a single test file
npx vitest run src/domain/services/CombatService.test.ts
```

## Architecture

Clean architecture with three layers — **never import upward** (domain has no knowledge of infrastructure or Next.js):

```
src/
  domain/            # Pure TypeScript — no framework imports
    entities/        # Plain types/classes: User, Attack, Unit, Building…
    services/        # Business logic: CombatService, TrainingService…
    repositories/    # Interfaces only (IUserRepository, IAttackRepository…)
  infrastructure/    # Implements domain interfaces
    db/              # Prisma repository implementations
    jobs/            # pg-boss job handlers (daemon replacements)
    mail/            # Email sending
  app/               # Next.js wiring
    api/             # Route handlers — thin: validate → call service → respond
    components/      # React UI components
    lib/             # DI composition root, auth helpers
```

**API routes are thin.** All logic lives in `domain/services/`. Routes only: parse/validate input → call service → return response. No SQL in route handlers.

**All game logic is exposed via REST API** so the Flutter app can consume it identically to the web frontend.

**Path aliases** — use `@/domain/*`, `@/infrastructure/*`, `@/app/*` for imports across layers.

**Combat locking** — PostgreSQL advisory locks replace the original PHP `semafor` table; no separate locking table needed.

## Testing conventions

- Unit tests (`*.test.ts`) live next to the file they test, in `src/domain/`
- Integration tests (`*.integration.test.ts`) live in `src/infrastructure/db/`
- E2E tests live in `e2e/`
- Domain service tests mock repositories via interfaces — never touch a real DB
- API route tests use Vitest + supertest (request/response contracts)
- Integration tests run against the `endofus_test` PostgreSQL database in Docker

## Original game reference

The original PHP source lives at `../endofus.net`. Useful when porting game formulas (combat, spy, resource calculations). The original DB schema is at `../endofus.sql`.
