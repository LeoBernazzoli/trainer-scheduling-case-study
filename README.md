# Trainer Scheduling Platform: Case Study

**A web platform that matches freelance trainers to school course requests by availability, skills and distance. I designed and built it end to end, as the sole developer, for an Italian training provider.**

> **Client work, written up without code.** The client is anonymised and the source code is private. I'm happy to walk through the code on request.

| | |
|---|---|
| **Role** | Sole developer: architecture, database, backend, frontend, CI/CD, documentation |
| **Timeline** | May 2026 to today (ongoing) |
| **Users** | Scheduling operators (desktop) and freelance trainers (mobile) |
| **Stack** | Next.js 16 · React 19 · TypeScript · Tailwind CSS · FastAPI (Python 3.12) · Supabase (PostgreSQL, Auth, Realtime) · PostGIS · Docker · Vercel · Railway · GitHub Actions |
| **Codebase** | ~330 commits and 99 merged pull requests · 45 SQL migrations, 32 tables · ~1,900 automated tests |

---

## The problem

The client runs training courses inside schools across Italy, taught by a network of freelance trainers. Every request from a school comes with its own constraints: specific time slots, often repeating weekly; a catalogue course or a set of skills; in-person or online delivery; and a total number of hours.

For each request, the scheduling team has to find trainers who:

- are free in those exact slots and not already booked elsewhere;
- have the right skills for the course;
- live close enough to the school, unless the course is online.

Doing this by hand means cross-checking availability, skills, distance and existing bookings for every request. It also only works if trainers keep their availability up to date, so updating it from a phone has to take seconds and need no password.

## The solution

One web app with two faces, plus a small internal site for the team.

**Operators (desktop dashboard)**

- **New request:** search about 19,000 schools from the national school registry (open data) by code or name, then pick a catalogue course or search by skills. Set the delivery mode and total hours, and draw the school's time slots on a weekly calendar with recurrence ("this event / all following").
- **Ranked shortlist** of trainers for the request, sortable and filterable by score, coverage, distance and skills (see [Ranking](#ranking)).
- **Trainer calendar** that shows which half-hours are free, already held for this request or blocked elsewhere, and by whom, before the operator clicks.
- **Booking lifecycle:** optioned → confirmed → released. "Confirm course" locks the dates, and a live summary shows the hours booked, missing or over the total.
- **History and stats:** request history with search and filters, workload per trainer, and the course history of each school.
- **Exports:** Excel per request, trainer and school, plus a CSV of trainers in the import format.
- **Admin:** trainers (profile, skills, categories, per-course ratings, guided import, geocoding), courses and categories, operators, and availability reminders.

**Trainers (mobile-first)**

- Passwordless login with a 6-digit code sent over WhatsApp or email.
- A week and month availability calendar in fixed time bands, Monday to Saturday, with repetition.
- Slots an operator has already optioned are locked and show whom to contact. Confirmed courses are listed alongside.

**Automation**

- Availability reminders by email, either on automatic schedules aimed at trainer categories, regions and provinces, or sent by hand after a preview and a test send.
- A nightly backup: one CSV per table, zipped and emailed, with catch-up if a run is missed.

**Internal team site**

- A separate Next.js app with team chat, bug reports with screenshots and a Kanban board, updated live through Supabase Realtime. It shares the same login and API.
- An MCP server makes the same reports and chat available to an AI coding assistant during development. Its tools wrap the API's own route handlers rather than writing to the database, so validation and the audit trail ("who moved ticket #12") stay identical.

---

## Architecture

```mermaid
flowchart LR
    OP["Operators<br/>(desktop)"]
    TR["Trainers<br/>(mobile)"]

    subgraph vercel["Vercel"]
        WEB["Main app<br/>Next.js 16 · React 19<br/>TypeScript · Tailwind"]
        TEAM["Team site<br/>Next.js"]
    end

    subgraph railway["Railway"]
        API["FastAPI · Python 3.12<br/>Docker container<br/>scheduled jobs"]
    end

    subgraph supabase["Supabase"]
        AUTH["Auth<br/>passwordless codes"]
        DB[("PostgreSQL<br/>RLS · PostGIS<br/>btree_gist · pg_trgm")]
        RT["Realtime"]
    end

    subgraph ext["External services"]
        TWILIO["Twilio<br/>WhatsApp"]
        MAIL["SMTP<br/>email"]
        OSM["Nominatim<br/>geocoding"]
    end

    OP --> WEB
    TR --> WEB
    OP --> TEAM
    vercel -- "REST + JWT" --> API
    vercel -. "login only" .-> AUTH
    API == "service key,<br/>server side only" ==> DB
    API -- "verify JWT<br/>(JWKS, ES256)" --> AUTH
    TEAM -. "live updates,<br/>operators only" .-> RT
    RT --- DB
    AUTH -- "codes" --> TWILIO
    AUTH -- "codes" --> MAIL
    API -- "reminders,<br/>backups" --> MAIL
    API --> OSM
```

**Ground rule: the browser never reads business data from the database.** Every read and write goes through the API. The API verifies the caller's Supabase token, works out their role (operator or trainer) and only then queries PostgreSQL with the service key, which never leaves the server. The browser talks to Supabase only to log in. The one exception is the team site, which also receives live updates on tables that only operators may read.

### Login flow

```mermaid
sequenceDiagram
    actor T as Trainer
    participant W as Next.js app
    participant A as Supabase Auth
    participant WA as Twilio (WhatsApp)
    participant API as FastAPI
    participant DB as PostgreSQL

    T->>W: Enters mobile number
    W->>A: Request a code (no self-signup)
    A->>WA: Send 6-digit code
    WA-->>T: WhatsApp message
    T->>W: Enters code
    W->>A: Verify code
    A-->>W: Session (JWT signed with ES256)
    W->>API: GET /me with Bearer token
    API->>API: Verify signature with cached JWKS keys
    API->>DB: Find operator or trainer by auth user id
    API-->>W: Role → operator dashboard or trainer calendar
```

- **No self-registration.** Login accounts are created by the trainer import or by an operator. When an operator changes a trainer's email or phone, the change carries over to the login account. If it can't (the contact already belongs to someone else, or Supabase rejects or doesn't answer), the profile isn't saved and the error says why.
- **One guard for every page.** The frontend asks `/me` on every protected page and tells an expired session, a deactivated profile and a temporary outage apart. An outage keeps the user on the page with a retry instead of logging them out.

### Data model

```mermaid
erDiagram
    OPERATORS ||--o{ SCHOOL_REQUESTS : creates
    SCHOOLS ||--o{ SCHOOL_REQUESTS : hosts
    COURSES |o--o{ SCHOOL_REQUESTS : "catalogue course"
    SCHOOL_REQUESTS ||--o{ REQUEST_TIME_BLOCKS : "school slots"
    SCHOOL_REQUESTS ||--o{ RESERVATIONS : has
    REQUEST_TIME_BLOCKS ||--o{ RESERVATIONS : "booked within"
    TRAINERS ||--o{ RESERVATIONS : "booked for"
    TRAINERS ||--o{ TRAINER_AVAILABILITY_BLOCKS : declares
    TRAINERS ||--o{ TRAINER_TAGS : has
    TAGS ||--o{ TRAINER_TAGS : "skill of"
    COURSES ||--o{ COURSE_TAGS : requires
    TAGS ||--o{ COURSE_TAGS : "weighted skill"
    TRAINERS ||--o{ TRAINER_COURSE_RATINGS : "rated 1-5"
    COURSES ||--o{ TRAINER_COURSE_RATINGS : "rating for"
```

Around this core sit trainer categories, reminder schedules and send logs, import sessions, the official list of municipalities, the team site's tickets and chat, backups and job locks. That makes 32 tables in all, created through 45 versioned migrations.

**What the database itself guarantees**

- **No double bookings.** Two exclusion constraints on time ranges (`btree_gist` over `tstzrange`) reject any active booking that overlaps another booking of the same trainer, and any overlapping booking of a different trainer on the same request. This holds even when two operators save at the same moment. The API's own check is there only to return a readable message.
- **No new dates for deactivated trainers.** A trigger rejects the insert, even for a request that was queued while an import was deactivating the trainer.
- **Geography and search.** Generated PostGIS `geography` columns feed the distance score, and trigram similarity (`pg_trgm`) makes school search tolerant of typos.

### Ranking

The score is deterministic, out of 100, and calculated by the API:

| Component | Weight | How it is calculated |
|---|---:|---|
| Coverage | 55 | Share of the school's slots covered by the trainer's availability, minus their existing commitments |
| Skills | 25 | The trainer's 1–5 rating for the catalogue course, or tag overlap for skill-based requests |
| Distance | 15 | Full score within 25 km, zero beyond 150 km; full score for online courses |
| Freshness | 5 | How recently the trainer updated their availability (full within 30 days, zero after a year) |

Skills that have been retired from the catalogue are ignored rather than counted as missing, because no trainer has them any more.

### Trainer import pipeline

The trainer list arrives as spreadsheets made by people, and the import is the most complex part of the system.

```mermaid
flowchart LR
    A["Upload<br/>CSV · XLSX · XLS"] --> B["Read<br/>encoding, delimiter,<br/>sheet, headers"]
    B --> C["Map columns<br/>fields, skills,<br/>ratings, extras"]
    C --> D["Plan<br/>match by email,<br/>phone, then name"]
    D --> E{"Ambiguous?"}
    E -- "yes" --> F["Human review"]
    E -- "no" --> G
    F --> G["Apply<br/>one SQL transaction"]
    G --> H["Background<br/>logins + geocoding"]
```

- **Matching, in order of confidence:** email, then phone number normalised to E.164, then a normalised name (accents, case, spacing, apostrophes, swapped first and last names). Places are checked against the official list of municipalities. Files can be up to 20 MB and 5,000 rows.
- **Messy input is expected.** The import handles UTF-8, Windows-1252 and UTF-16 files, semicolon and comma delimiters, title rows above the headers, and Excel turning "+39…" phone numbers into plain numbers. It also catches mojibake ("Ã¨" where "è" was meant), quotes that swallow the following rows, and municipality names spelled differently from the official list. Each problem comes back as a message in Italian with the row number.
- **Nothing is decided silently.** Matches the import can't be sure about go to a review screen. That covers namesakes, an email that belongs to another trainer, the same person spelled two ways, and trainers who would be deactivated while they still have future bookings. The operator picks which changes to apply.
- **Safe to apply.** One PostgreSQL function locks the tables, checks that the data hasn't changed since the preview, and writes profiles, links, catalogue entries and the audit trail in a single transaction. On a local copy, 5,000 rows (about 41,000 selected changes) apply in about 1.5 s.
- **Follow-up work runs in the background.** Login accounts are synced and new addresses are geocoded, with progress and retries tracked per import session.

---

## Technical decisions and trade-offs

**1. All data access goes through the API, with RLS as a backstop.**
Roles are enforced in one place, the API. Every table also has Row Level Security switched on: access is denied by default, with narrow self-read policies only. *Trade-off:* every screen needs an endpoint, but the public key that ships to the browser exposes nothing. An audit with Supabase's security advisor found two leftover permissive read policies and the default public `EXECUTE` grants on database functions. A migration removed both.

**2. Invariants live in PostgreSQL, not only in application code.**
Exclusion constraints and triggers make double bookings impossible rather than unlikely, even under concurrent edits. *Trade-off:* every database error has to be translated into a clear message for the operators, which the API does.

**3. A deterministic ranking instead of a model.**
Four weighted components that operators can understand and challenge. *Trade-off:* the weights are tuned by hand, but there was no training data to start from, and every position on the list can be explained.

**4. Passwordless login over WhatsApp, with email as a fallback.**
Trainers live on their phones, so a 6-digit code on WhatsApp is the shortest path to an up-to-date calendar. *Trade-off:* it depends on a WhatsApp Business sender and on Supabase's rate limits, so email codes stay available for testing and diagnostics.

**5. Token checks that survive an outage.**
The API verifies ES256 tokens against Supabase's published keys and caches the keys for an hour. If the key endpoint can't be reached, it keeps using keys it has already verified for up to 24 hours, so a short network problem doesn't log everyone out. Identity lookups go through a short in-memory cache, which is cleared as soon as a profile is deactivated.

**6. Scheduled jobs inside the API process, coordinated by a database lock.**
The nightly backup and the reminders run with APScheduler inside the FastAPI container. A lock table in PostgreSQL, with a holder ID for each run and an expiry, stops a second instance from running the same job. A missed backup is caught up later. A failed one is not retried in a loop, because a job that crashes the API would otherwise crash it again on every restart. *Trade-off:* this is simpler and cheaper than a separate worker, but the jobs only run while the API is up.

**7. PostgREST limits are handled explicitly.**
Reads are paged around the 1,000-row cap, and each paged query is ordered by a unique key so no row is skipped or repeated. Large id filters are split into chunks to keep URLs under the gateway's size limit. A test pins each of these rules.

**8. Builds are reproducible.**
CI, the Docker image and local development install the same hash-pinned Python lockfiles, generated with uv. CI builds the production image and checks that `/health` responds before anything is deployed.

### Testing and CI

- **Backend:** about 1,175 pytest tests. Data access sits behind a repository interface with an in-memory fake, which keeps route and service tests fast. The SQL functions (import, tag mapping, restore) run against a real PostgreSQL service container in CI.
- **Frontend:** about 745 Vitest and Testing Library tests across the two Next.js apps, plus lint and a production build on every pull request.
- **Security hardening:** a CORS allowlist, security headers on both sites (`frame-ancestors 'none'`, `nosniff`, a strict `Permissions-Policy`, and a full CSP in report-only mode), and rate limits on login codes.

```mermaid
flowchart LR
    PR["Pull request"] --> T1["api-tests<br/>pytest + PostgreSQL service<br/>Docker build + /health check"]
    PR --> T2["web-build<br/>lint · Vitest · next build"]
    PR --> PV["Vercel preview"]
    M["Merge to main"] --> D["deploy-api<br/>tests, then deploy to Railway"]
    M --> P["Vercel production"]
```

### Lessons learned

- **A green pipeline doesn't prove the release is live.** An expired deploy token once kept new API versions from going live without any visible error. Since then, every release checks the live service as well: the deployed commit and the published API routes.
- **The tested versions must be the deployed versions.** CI used to install the latest libraries while the hosting provider reused a cached layer, so production ran versions CI had never tested. Shared, hash-pinned lockfiles fixed it.
- **In-memory schedules forget.** A restart just after the backup time used to skip that night's backup. A periodic check now asks the database whether tonight's backup was at least attempted.

---

## My role

- Sole developer from the first commit: architecture, data model and migrations, the FastAPI backend, both Next.js frontends, CI/CD, and hosting on Vercel, Railway and Supabase.
- TODO(confirm): worked directly with the client's scheduling team, turning their feedback into features.
- TODO(confirm): wrote the technical documentation and operational runbooks for the client, and answered their IT security questionnaire.

## Results

- TODO(confirm): in production since …
- TODO(confirm): number of trainers and operators using it
- TODO(confirm): what changed for the scheduling team

---

## About the code

The source code is private because this is client work. I'm happy to walk through it on request, including the architecture, the tests or a specific feature.
