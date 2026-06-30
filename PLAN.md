# End of Us — Rewrite Plan

Full rewrite of the original PHP/MySQL browser game into a modern stack, with a Flutter mobile app planned for a later phase.

## Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14+ (App Router), TypeScript, Tailwind CSS |
| Backend | Next.js API Routes (REST) |
| ORM | Prisma |
| Database | PostgreSQL |
| Auth | NextAuth.js (session-based) |
| Background jobs | pg-boss (PostgreSQL-backed queue, runs in a sidecar container) |
| Real-time | Server-Sent Events → upgrade to WebSockets when needed |
| Mobile (later) | Flutter (consumes the same REST API) |
| Infrastructure | Docker Compose |

## API-first note

Because a Flutter app will consume the backend, all game logic must live in API routes — never in Next.js Server Components or server actions exclusively. Every feature gets a documented REST endpoint so the mobile app can use it identically.

## Architecture principles

**Clean architecture layers** — strictly enforced in `/src`:

```
src/
  domain/          # Pure game logic, no framework deps
    entities/      # Plain TS types/classes (User, Attack, Unit…)
    services/      # Business rules (CombatService, TrainingService…)
    repositories/  # Interfaces only — no Prisma here
  infrastructure/  # Implementations of domain interfaces
    db/            # Prisma repository implementations
    jobs/          # pg-boss job handlers
    mail/          # Email sending
  app/             # Next.js wiring
    api/           # Route handlers — thin: validate → call service → respond
    components/    # React UI components
    lib/           # DI wiring, auth helpers
```

Rules:
- `domain/` has zero imports from `infrastructure/` or `app/` — it is plain TypeScript
- API routes only validate input and call a domain service; no SQL in route handlers
- Domain services receive repositories via constructor injection (testable without a DB)

## Testing strategy

| Layer | Tool | What gets tested |
|---|---|---|
| Domain services | Vitest (unit) | Game logic in isolation, repositories mocked |
| API routes | Vitest + supertest | Request/response contracts |
| DB repositories | Vitest (integration) | Against a real test PostgreSQL instance in Docker |
| UI | Playwright (e2e) | Critical user flows (register, login, attack) |

Test files live next to the code they test (`*.test.ts` / `*.spec.ts`). Integration tests are tagged so they can be skipped in fast local runs.

---

## Phases

### Phase 0 — Project scaffold
- [ ] Initialize Next.js 14 project with TypeScript and Tailwind
- [ ] Set up Prisma with PostgreSQL
- [ ] Docker Compose: Next.js app + PostgreSQL + pgAdmin + test DB
- [ ] NextAuth.js setup (credentials provider)
- [ ] Base project structure per clean architecture above
- [ ] ESLint, Prettier, TypeScript strict mode
- [ ] Vitest configured (unit + integration modes)
- [ ] Playwright configured
- [ ] Path aliases (`@/domain/*`, `@/infrastructure/*`, `@/app/*`)

---

### Phase 1 — Authentication & accounts
- [ ] Prisma schema: `User` model (username, email, password hash, race, language, active)
- [ ] Registration page + API (`POST /api/auth/register`)
- [ ] Login / logout (NextAuth)
- [ ] Email activation flow
- [ ] Account deactivation / deletion
- [ ] Remember me (session persistence)
- [ ] Image CAPTCHA on registration (port of `image_code.php`)

---

### Phase 2 — Player profile & resources
- [ ] Prisma schema: resources (metal, crystal, energy…), race attributes
- [ ] Profile page (stats, race, rank display)
- [ ] My account page (change password, email, avatar)
- [ ] Resource tick daemon (pg-boss job, runs every N minutes)
- [ ] `GET /api/me` — current player state

---

### Phase 3 — Armory (unit purchasing)
- [ ] Prisma schema: `Unit` types, `PlayerUnit` inventory
- [ ] Armory page — list units available by race, buy UI
- [ ] `GET /api/armory` — available units
- [ ] `POST /api/armory/buy` — purchase units, deduct resources

---

### Phase 4 — Command center (buildings)
- [ ] Prisma schema: `Building` types, `PlayerBuilding` levels
- [ ] Command center page — list buildings, upgrade UI
- [ ] Build queue with timer
- [ ] `GET /api/buildings` — player buildings
- [ ] `POST /api/buildings/upgrade` — start upgrade

---

### Phase 5 — Training
- [ ] Prisma schema: training queue
- [ ] Training page — assign units to training
- [ ] pg-boss job: complete training when timer expires
- [ ] `GET /api/training` — active queue
- [ ] `POST /api/training/start`

---

### Phase 6 — Upgrades / research
- [ ] Prisma schema: `Research` types, `PlayerResearch`
- [ ] Upgrades page
- [ ] `GET /api/research`, `POST /api/research/start`

---

### Phase 7 — Combat system
- [ ] Prisma schema: `Attack`, `AttackLog`, battle outcome fields
- [ ] Port combat formula from `attack.php`
- [ ] Attack page — target selection, unit deployment
- [ ] Attack report pages (attacker view, defender view, public log)
- [ ] Semaphore/locking: use PostgreSQL advisory locks (replaces the `semafor` table)
- [ ] `POST /api/attack` — launch attack
- [ ] `GET /api/attacks/[id]` — attack report

---

### Phase 8 — Spy system
- [ ] Prisma schema: `SpyMission`, `SpyLog`
- [ ] Spy page — target selection
- [ ] Port spy formula from `spy.php`
- [ ] `POST /api/spy`, `GET /api/spy/[id]`

---

### Phase 9 — Rankings
- [ ] Leaderboard page (overall, by race, weekly top)
- [ ] pg-boss job: recalculate ranks daily/weekly
- [ ] `GET /api/rankings`

---

### Phase 10 — In-game mail
- [ ] Prisma schema: `Message` (sender, recipient, subject, body, read)
- [ ] Mail inbox / compose / read pages
- [ ] New mail notification in nav
- [ ] `GET /api/mail`, `POST /api/mail/send`, `DELETE /api/mail/[id]`

---

### Phase 11 — Alliances
- [ ] Prisma schema: `Alliance`, `AllianceMember`, `AllianceApplication`
- [ ] Alliance list, create, join, manage pages
- [ ] `GET /api/alliances`, `POST /api/alliances/create`, etc.

---

### Phase 12 — Live feed / real-time events
- [ ] Replace `live.php` polling with Server-Sent Events
- [ ] Live event stream: attacks resolved, new messages, build completions
- [ ] `GET /api/live` — SSE endpoint

---

### Phase 13 — Admin panel
- [ ] Auth-gated admin routes (`/admin/*`)
- [ ] Player management (view, delete, ban)
- [ ] Attack log viewer
- [ ] Mass mail
- [ ] Server restart / maintenance mode

---

### Phase 14 — Flutter app
- [ ] Project scaffold: Flutter + Dart, targeting iOS + Android
- [ ] Shared API client package (Dio + generated types from OpenAPI spec)
- [ ] Auth screens (login, register)
- [ ] Core game screens mirroring the web app
- [ ] Push notifications for attacks, messages, build completions
- [ ] Offline-tolerant resource display

---

## Completed

Nothing yet — starting from scratch.

---

## Decisions log

| Date | Decision |
|---|---|
| 2026-06-30 | Stack chosen: Next.js + TypeScript + PostgreSQL + Prisma + NextAuth |
| 2026-06-30 | Feature-by-feature approach, API-first for Flutter compatibility |
| 2026-06-30 | pg-boss for background jobs (daemon replacement) |
| 2026-06-30 | PostgreSQL advisory locks to replace PHP semaphore table |
