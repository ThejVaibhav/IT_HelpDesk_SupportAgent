# Leila — IT Help Desk

An internal IT help desk dashboard. Single-pane-of-glass view of tickets,
access requests, knowledge base articles, automations, audit log, and
analytics.

---

## Table of contents

1. [Overview](#1-overview)
2. [High-level architecture](#2-high-level-architecture)
3. [Repository layout](#3-repository-layout)
4. [The three layers](#4-the-three-layers)
5. [Request flow — page load](#5-request-flow--page-load)
6. [Request flow — user interactions](#6-request-flow--user-interactions)
7. [Database schema](#7-database-schema)
8. [API surface](#8-api-surface)
9. [Aiven and PostgreSQL](#9-aiven-and-postgresql)
10. [Docker deployment](#10-docker-deployment)
11. [Configuration & secrets](#11-configuration--secrets)
12. [Resilience & graceful degradation](#12-resilience--graceful-degradation)
13. [Security posture](#13-security-posture)
14. [Local development](#14-local-development)
15. [Deployment checklist](#15-deployment-checklist)

---

## 1. Overview

Leila is an IT help desk dashboard for managing tickets, access requests,
knowledge articles, and automations. The frontend is a React single-page app
served by a FastAPI backend on Python 3.12. Operational data persists in
PostgreSQL hosted on Aiven; reference and aggregate data is computed in
memory. The whole project ships as a single Docker image built in two stages
— Node compiles the frontend, Python serves it. Every mutating action is
recorded in an append-only audit log, and the app gracefully degrades to
in-memory mode if the database is unreachable.

| Layer    | Technology                                  |
|----------|---------------------------------------------|
| Frontend | React 18 + Vite, single-page app            |
| Backend  | FastAPI (Python 3.12), served by Uvicorn    |
| Storage  | PostgreSQL hosted on Aiven (managed cloud)  |
| Packaging| Docker — single image, two-stage build      |

**Design principle.** One Docker container serves both the API and the built
frontend. Users only ever talk to one origin. The database is *optional* —
the app gracefully falls back to in-memory data if Postgres is unreachable.

---

## 2. High-level architecture

```
                            +-----------------------------+
                            |      USER'S BROWSER         |
                            |   React SPA (built bundle)  |
                            +--------------+--------------+
                                           |
                                           |  HTTPS
                                           |  (HTML, JS, CSS, /api/* JSON)
                                           v
+-------------------------------------------------------------------+
|                       DOCKER CONTAINER                            |
|                                                                   |
|   +-----------------------------------------------------------+   |
|   |               UVICORN  (port 5000)                        |   |
|   |   +---------------------+   +-------------------------+   |   |
|   |   |  STATIC FILE SERVE  |   |   FASTAPI ROUTERS       |   |   |
|   |   |  /  -> index.html   |   |   /api/system/*         |   |   |
|   |   |  /assets/* -> .js   |   |   /api/dashboard        |   |   |
|   |   |             .css    |   |   /api/tickets/*        |   |   |
|   |   +---------------------+   |   /api/articles/*       |   |   |
|   |                             |   /api/access/*         |   |   |
|   |                             |   /api/resources/*      |   |   |
|   |                             |   /api/tools            |   |   |
|   |                             |   /api/automations/*    |   |   |
|   |                             |   /api/export/*.csv     |   |   |
|   |                             |   /api/notifications*   |   |   |
|   |                             +-----------+-------------+   |   |
|   |                                         |                 |   |
|   |   +-------------------------------------v---------------+ |   |
|   |   |  IN-MEMORY DASHBOARD dict (data.py)                 | |   |
|   |   |   - KPIs, charts, ratings, agents, employees        | |   |
|   |   |   - notifications buffer (40 items)                 | |   |
|   |   |   - live activity feed (20 items)                   | |   |
|   |   |   - mirrors of persisted entities                   | |   |
|   |   +-----------------------------------------------------+ |   |
|   |                                                           |   |
|   |   +-----------------------------------------------------+ |   |
|   |   |  REPOSITORY LAYER (db/repos.py)                     | |   |
|   |   |  list_*  / get_*  / insert_*  / update_*            | |   |
|   |   +-----------+-----------------------------------------+ |   |
|   +---------------|-------------------------------------------+   |
|                   |                                               |
+-------------------|-----------------------------------------------+
                    |
                    |  TLS  (sslmode=require)
                    |  SQLAlchemy 2.0 over psycopg2
                    v
        +------------------------------------+
        |        AIVEN  -  PostgreSQL        |
        |        schema: "leila"             |
        |                                    |
        |  tickets       articles            |
        |  tools         resources           |
        |  automations   access_requests     |
        |  gap_log       conversations       |
        |  audit (append-only)               |
        +------------------------------------+
```

---

## 3. Repository layout

```
IT_HelpDesk_webpage/
|
+-- backend/                       FastAPI server
|   |-- run.py                     dev launcher (uvicorn :5000 --reload)
|   |-- requirements.txt           Python dependencies
|   |-- Dockerfile                 production image (two-stage)
|   |-- .env                       SECRET — Aiven connection string
|   |-- .env.example               template
|   `-- app/
|       |-- main.py                FastAPI app, CORS, startup, static mount
|       |-- core.py                shared helpers, fan-out functions
|       `-- routers/
|           |-- system.py          health, dashboard, notifications
|           |-- tickets.py         queue claim, ticket reassign
|           |-- articles.py        KB articles + draft from gap-log
|           |-- catalog.py         tools, resources, automations
|           |-- access.py          approve/deny access requests
|           |-- people.py          conversation + employee lookups
|           `-- export.py          CSV export for 10 entity kinds
|
+-- db/                            persistence layer
|   |-- const.py                   schema name, env-var name
|   |-- connection.py              SQLAlchemy engine, db_status()
|   |-- models.py                  9 ORM models + to_dict/from_dict
|   |-- repos.py                   every read/write goes here
|   |-- seed.py                    idempotent first-boot seed
|   `-- data.py                    single source of truth
|
`-- frontend/                      React 18 + Vite SPA
    |-- index.html                 Vite shell
    |-- vite.config.js             dev server (5173) + proxy to :5000
    |-- package.json               react, react-dom, vite
    |-- src/
    |   |-- main.jsx               ReactDOM mount
    |   |-- app.jsx                <App> root, routing state
    |   |-- apps.js                APPS registry (page metadata)
    |   |-- api.js                 apiCall, downloadFile, hooks, toast
    |   |-- icons.jsx              SVG icon registry
    |   |-- styles.css             design tokens
    |   |-- components/            shared widgets (Card, Tag, ...)
    |   |-- chrome/                desktop launcher, top bar, dock
    |   `-- pages/                 one file per page (Overview, ...)
    `-- dist/                      production build output (Vite emits)
        |-- index.html
        `-- assets/
            |-- index-XXXX.js
            `-- index-XXXX.css
```

---

## 4. The three layers

### 4.1 Frontend

- **React 18 + Vite SPA.** Source under `frontend/src/`, built to
  `frontend/dist/` by `npm run build`. The backend serves the built bundle
  in production.
- **11 pages**, all defined in the `APPS` registry: Overview, LiveOps,
  Tickets, Conversations, Analytics, Knowledge, Employees, Tools, Resources,
  Automations, Audit.
- **Single piece of routing state** lives in `<App>`. Switching pages is an
  `id` change; the chrome and dock are stable.
- **Data fetching.** `useDashboardData()` does one `fetch('/api/dashboard')`
  and exposes `{ data, error, refresh }`. After every mutation the page calls
  `refresh()` to re-pull the snapshot.
- **Toast bus.** `window.toast(message, kind)` is global so any component can
  fire a popup without prop drilling.

### 4.2 Backend

- **`main.py`** wires everything: creates the FastAPI app, adds CORS, mounts
  static files at `/assets`, defines `/` to return
  `frontend/dist/index.html`, registers a startup hook that initialises the
  DB, and includes the seven routers.
- **`core.py`** holds shared helpers:
  - `START_TIME` for `/api/system/status` uptime.
  - `NOTIFICATIONS` list (capped at 40) for the bell.
  - Time helpers (`now_clock`, `now_full`).
  - **Fan-out functions** — every mutating endpoint calls these so one user
    action lights up three live surfaces:
    - `push_notification` — bell badge.
    - `push_audit` — append to Postgres audit table + in-memory mirror.
    - `push_activity` — append to the LiveOps streaming feed.
- **Routers.** One focused module per API surface (see [section 8](#8-api-surface)).

### 4.3 Database layer

- **9 SQLAlchemy 2.0 models** in `models.py`. Each has `to_dict()` so the row
  serialises into the exact JSON shape the frontend expects, and
  `from_dict()` so seeding maps cleanly the other way.
- **Persisted (survives restart):** Ticket, Article, Tool, Resource,
  Automation, AccessRequest, GapLog, Conversation, Audit.
- **Not persisted (in-memory only):** KPIs, hourly/daily trends, categories,
  ratings, funnel, value, agents, employees, notifications, live activity.
  Reference / aggregate / transient data — kept in `data.DASHBOARD`.
- **Repository pattern.** `repos.py` is the single place reads & writes
  happen. Reads return `None` when the DB is offline so callers can
  transparently fall back to the in-memory copy.

---

## 5. Request flow — page load

```
   Browser                FastAPI / Uvicorn              Aiven Postgres
   -------                -----------------              --------------
      |                          |                              |
      |  GET /                   |                              |
      |------------------------->|                              |
      |                          | serve_index() reads          |
      |                          | frontend/dist/index.html     |
      |  200 + HTML              |                              |
      |<-------------------------|                              |
      |                          |                              |
      |  GET /assets/index-X.js  |                              |
      |------------------------->|                              |
      |  200 (StaticFiles)       |                              |
      |<-------------------------|                              |
      |                          |                              |
      |  GET /assets/index-X.css |                              |
      |------------------------->|                              |
      |  200 (StaticFiles)       |                              |
      |<-------------------------|                              |
      |                          |                              |
      |  React mounts <App>,                                    |
      |  fires fetch('/api/dashboard')                          |
      |                          |                              |
      |  GET /api/dashboard      |                              |
      |------------------------->|                              |
      |                          |  repos.list_tickets()        |
      |                          |----------------------------->|
      |                          |  SELECT * FROM leila.tickets |
      |                          |<-----------------------------|
      |                          |  (same for articles, tools,  |
      |                          |   resources, automations,    |
      |                          |   access_requests, gap_log,  |
      |                          |   conversations, audit)      |
      |                          |                              |
      |                          | merge DB rows on top of      |
      |                          | DASHBOARD reference data,    |
      |                          | return one big JSON          |
      |  200 + dashboard JSON    |                              |
      |<-------------------------|                              |
      |                          |                              |
      |  Parallel: GET /api/system/status,                      |
      |            GET /api/db/health,                          |
      |            GET /api/notifications                       |
      |                          |                              |
      |  React renders the dashboard.                           |
```

---

## 6. Request flow — user interactions

### 6.1 Generic mutation pattern

Every mutating endpoint follows the same five-step shape:

```
   Browser                FastAPI route               Aiven Postgres
   -------                -------------               --------------
      |                         |                            |
      |  POST /api/.../action   |                            |
      |------------------------>|                            |
      |                         | 1. validate payload        |
      |                         |    (Pydantic model)        |
      |                         |                            |
      |                         | 2. mutate DASHBOARD        |
      |                         |    (in-memory mirror)      |
      |                         |                            |
      |                         | 3. repos.update_*()        |
      |                         |--------------------------->|
      |                         |    UPDATE/INSERT SQL       |
      |                         |<---------------------------|
      |                         |                            |
      |                         | 4. core.push_audit()       |
      |                         |    -> Postgres audit row   |
      |                         |    -> in-memory mirror     |
      |                         |                            |
      |                         | 5. core.push_activity()    |
      |                         |    core.push_notification()|
      |                         |    (in-memory only)        |
      |                         |                            |
      |  200 { ok: true, ... }  |                            |
      |<------------------------|                            |
      |                         |                            |
      |  toast() shows popup,                                |
      |  refresh() re-pulls /api/dashboard,                  |
      |  UI re-renders with updated data.                    |
```

### 6.2 Mutation surface

| User action               | Frontend call                              | Persists to                  | Side effects |
|---------------------------|--------------------------------------------|------------------------------|--------------|
| Approve / deny access     | `POST /api/access/{id}/decide`             | `access_requests.status`     | audit + activity + notification |
| Publish article           | `POST /api/articles`                       | new `articles` row           | audit + activity + notification |
| Increment article views   | `POST /api/articles/{id}/view`             | `articles.views`             | none |
| Draft from gap-log        | `POST /api/gaps/{id}/draft`                | new `articles`, delete `gap_log` row | audit + activity + notification |
| Register tool             | `POST /api/tools`                          | new `tools` row              | audit + activity + notification |
| Register resource         | `POST /api/resources`                      | new `resources` row          | audit + activity + notification |
| Toggle automation         | `POST /api/automations/{id}/toggle`        | `automations.enabled`        | audit + notification |
| Reassign ticket           | `POST /api/tickets/{id}/reassign`          | `tickets.assignee, .status`  | audit + activity + notification |
| Take ticket from queue    | `POST /api/queue/{id}/take`                | `tickets.assignee, .status`  | audit + activity + notification |
| Export CSV                | `GET /api/export/{kind}.csv`               | nothing (read-only)          | browser download |
| Clear notifications       | `POST /api/notifications/clear`            | nothing (in-memory only)     | bell empties |

---

## 7. Database schema

Schema name: **`leila`** (created on first boot if absent).

```
+-----------------------+      +-----------------------+
| leila.tickets         |      | leila.articles        |
+-----------------------+      +-----------------------+
| id          PK str    |      | id          PK str    |
| title       str       |      | title       str       |
| user        str       |      | category    str       |
| user_email  str       |      | status      str       |
| priority    str       |      | views       int       |
| status      str       |      | helpful     int       |
| topic       str       |      | updated     str       |
| assignee    str       |      | stale       bool      |
| created     str       |      | is_new      bool      |
| updated     str       |      | author      str       |
| messages    int       |      | read_min    int       |
| sla_pct     int       |      | tags        json      |
| csat        int?      |      | related     json      |
| waited      str       |      | body        json      |
+-----------------------+      | created_at  timestamp |
                               +-----------------------+

+-----------------------+      +-----------------------+
| leila.tools           |      | leila.resources       |
+-----------------------+      +-----------------------+
| name        PK str    |      | id            PK str  |
| calls       int       |      | name          str     |
| error_rate  float     |      | category      str     |
| owner       str       |      | status        str     |
| status      str       |      | risk_level    str     |
| avg_ms      int       |      | owner         str     |
| perms       str       |      | owner_email   str     |
| created_at  timestamp |      | description   str     |
+-----------------------+      | eligibility   str     |
                               | approval_cascade json  |
                               | open_requests  int     |
                               | total_requests int     |
                               | created_by     str     |
                               | created        str     |
                               | updated        str     |
                               | tags           json    |
                               | created_at     ts      |
                               +-----------------------+

+-----------------------+      +-----------------------+
| leila.automations     |      | leila.access_requests |
+-----------------------+      +-----------------------+
| id          PK str    |      | id         PK str     |
| name        str       |      | user       str        |
| trigger     str       |      | resource   str        |
| action      str       |      | requested  str        |
| enabled     bool      |      | status     str        |
| runs_today  int       |      +-----------------------+
| last_run    str       |
| owner       str       |      +-----------------------+
+-----------------------+      | leila.gap_log         |
                               +-----------------------+
                               | id        PK str      |
                               | question  str         |
                               | asked     int         |
                               | category  str         |
                               +-----------------------+

+-----------------------+      +-----------------------+
| leila.conversations   |      | leila.audit           |
+-----------------------+      +-----------------------+
| id            PK str  |      | id         PK int auto|
| user          str     |      | ts         str        |
| user_email    str     |      | actor      str        |
| started       str     |      | event      str        |
| duration_sec  int     |      | target     str        |
| messages      int     |      | detail     str        |
| topic         str     |      | created_at timestamp  |
| outcome       str     |      +-----------------------+
| sentiment     str     |        APPEND-ONLY
| csat          int?    |
| channel       str     |
| ticket_id     str     |
| transcript    json    |
+-----------------------+
```

**Notes**

- All tables live in the `leila` schema, not `public`.
- `audit` is append-only — every mutating endpoint writes one row; no
  endpoint updates or deletes rows here.
- JSON columns (`tags`, `body`, `transcript`, `approval_cascade`) store
  nested structures so the row maps 1-to-1 with the frontend's expected
  shape.
- IDs are application-generated strings (`T-1042`, `KB-205`, `RES-101`).
  Audit is the only auto-increment integer PK.

---

## 8. API surface

| Method | Path                                   | Module       | Purpose |
|--------|----------------------------------------|--------------|---------|
| GET    | `/`                                    | main.py      | Returns built `index.html` |
| GET    | `/assets/{file}`                       | main.py      | Static JS / CSS bundle |
| GET    | `/favicon.ico`                         | main.py      | 204 No Content |
| GET    | `/api/system/status`                   | system.py    | Healthcheck — uptime, version |
| GET    | `/api/db/health`                       | system.py    | Postgres connection state |
| GET    | `/api/dashboard`                       | system.py    | Big snapshot — DB rows merged on memory |
| GET    | `/api/notifications`                   | system.py    | Bell items |
| POST   | `/api/notifications/clear`             | system.py    | Empties bell |
| POST   | `/api/queue/{id}/take`                 | tickets.py   | Claim a ticket |
| GET    | `/api/tickets/{id}`                    | tickets.py   | Single ticket + related conversations |
| POST   | `/api/tickets/{id}/reassign`           | tickets.py   | Reassign assignee |
| GET    | `/api/articles/{id}`                   | articles.py  | Article + related |
| POST   | `/api/articles/{id}/view`              | articles.py  | Increment view count |
| POST   | `/api/articles`                        | articles.py  | Create new article |
| POST   | `/api/gaps/{id}/draft`                 | articles.py  | Auto-draft from gap |
| GET    | `/api/resources/{id}`                  | catalog.py   | Resource detail + open requests |
| POST   | `/api/resources`                       | catalog.py   | Register new resource |
| POST   | `/api/tools`                           | catalog.py   | Register new tool |
| POST   | `/api/automations/{id}/toggle`         | catalog.py   | Flip enabled flag |
| POST   | `/api/access/{id}/decide`              | access.py    | Approve / deny |
| GET    | `/api/conversations/{id}`              | people.py    | Single conversation |
| GET    | `/api/employees/{id}`                  | people.py    | Profile + tickets + chats |
| GET    | `/api/export/{kind}.csv`               | export.py    | CSV download |

Valid `{kind}` values: `queue`, `audit`, `articles`, `tools`, `access`,
`tickets`, `conversations`, `employees`, `automations`, `resources`.

---

## 9. Aiven and PostgreSQL

**PostgreSQL** is an open-source relational database engine. Stores rows in
tables, supports SQL, transactions, JSON columns, and indexes.

**Aiven** is a managed-database service in the cloud. Aiven runs PostgreSQL
for you so you do not have to operate the server, take backups, apply
patches, or configure replication. From the application's point of view there
is zero difference between a local Postgres install and Aiven Postgres — same
SQL, same drivers, same SQLAlchemy code. Only the connection string changes.

| Concern             | Self-hosted Postgres | Aiven Postgres |
|---------------------|----------------------|----------------|
| Install / upgrade   | You                  | Aiven          |
| Hardware            | You                  | Aiven          |
| Backups             | You configure        | Automatic      |
| Patching            | You apply            | Automatic      |
| High availability   | You set up replicas  | Click-to-enable|
| TLS encryption      | You configure certs  | Required by default |
| Code changes needed | none                 | none           |

### 9.1 How writes reach Aiven

```
   FastAPI handler
        |
        |  repos.update_ticket("T-1042", status="in_progress", ...)
        v
   db/repos.py
        |
        |  with SessionLocal() as s:
        |      row = s.get(Ticket, "T-1042")
        |      row.status = "in_progress"
        |      s.commit()
        v
   SQLAlchemy ORM
        |
        |  generates SQL:
        |  UPDATE leila.tickets
        |     SET status='in_progress', assignee='...', updated='...'
        |   WHERE id='T-1042';
        v
   psycopg2 driver
        |
        |  TLS connection (sslmode=require)
        v
   Aiven PostgreSQL
        |
        |  applies write, replicates to standby, returns OK
        v
   commit acknowledged
```

### 9.2 First-boot sequence

When the container starts with a real `DB_CON_STR`:

1. `init_engine()` creates a SQLAlchemy engine with a connection pool
   (5 base + 5 overflow, `pool_pre_ping=True`).
2. Verifies connectivity with `SELECT 1`.
3. `init_and_seed()` runs:
   - `CREATE SCHEMA IF NOT EXISTS "leila";`
   - `Base.metadata.create_all()` creates every table in `models.py` if
     absent.
   - For each operational table, checks `SELECT 1 FROM ... LIMIT 1`. If
     empty, copies rows from `DASHBOARD`. If not empty, skips.
   - Same for `audit` (append-only, seed only when empty).

On every subsequent boot, all tables are non-empty, so seeding is a no-op
and real data accumulates.

---

## 10. Docker deployment

### 10.1 Why two stages

```
   Stage 1: frontend-build (node:20-alpine)
   ----------------------------------------
   - npm install (Vite, React, dev tools)
   - copy frontend/index.html, vite.config.js, src/
   - npm run build  ->  /build/dist/{index.html, assets/*.js, *.css}
   - This stage is ~1 GB; it never ships.

   Stage 2: runtime (python:3.12-slim)
   -----------------------------------
   - apt install curl    (only for HEALTHCHECK)
   - pip install -r backend/requirements.txt
   - COPY backend/ /app/backend/
   - COPY db/ /app/db/
   - COPY --from=frontend-build /build/dist /app/frontend/dist   (ONLY dist/)
   - non-root user 'app' for security
   - EXPOSE 5000
   - HEALTHCHECK every 30s on /api/system/status
   - CMD: uvicorn backend.app.main:app --host 0.0.0.0 --port 5000

   Final image: ~150 MB (no node_modules, no node, no source).
```

### 10.2 Build & run

```bash
# Build  (run from repo root so the build context sees frontend/, backend/, db/)
docker build -f backend/Dockerfile -t yourname/ithd-mvp:latest .

# Run  (--env-file injects DB_CON_STR; never bake secrets into the image)
docker run --rm -p 5000:5000 --env-file backend/.env yourname/ithd-mvp:latest

# Verify
curl http://127.0.0.1:5000/api/system/status
```

### 10.3 What runs inside the container

```
   Container
   ---------
   PID 1: python -m uvicorn backend.app.main:app
            |
            +--- serves /                from /app/frontend/dist/index.html
            +--- serves /assets/*        from /app/frontend/dist/assets/
            +--- serves /api/*           via FastAPI routers
            +--- holds connection pool   to Aiven (5 + 5 overflow, pre-ping)
            +--- in-memory state         DASHBOARD, NOTIFICATIONS, activity
```

One process. One port. One image. Stateless except for in-memory transient
buffers — if you scale horizontally, every container has the same view of
persistent state because everything important goes through Aiven.

### 10.4 Production deployment options

The image is provider-agnostic. Any of these work:

- A VM with `docker run` and a reverse proxy (nginx, Caddy, Traefik) for TLS.
- A managed container service (Render, Fly.io, Railway, Cloud Run).
- Kubernetes Deployment + Service + Ingress.
- ECS / App Runner.

In every case, two requirements:

1. Pass `DB_CON_STR` and `CORS_ORIGINS` as runtime env vars.
2. Terminate TLS in front of the container (the container itself listens on
   plain HTTP at port 5000).

---

## 11. Configuration & secrets

| Variable        | Required | Default                         | Purpose |
|-----------------|----------|---------------------------------|---------|
| `DB_CON_STR`    | No       | unset (in-memory mode)          | Aiven Postgres URL |
| `DATABASE_URL`  | No       | unset (alias for `DB_CON_STR`)  | Conventional fallback name |
| `CORS_ORIGINS`  | No       | localhost dev origins           | Comma-separated allow-list, or `*` |
| `ITHD_HOST`     | No       | `127.0.0.1`                     | Bind host (dev launcher) |
| `ITHD_PORT`     | No       | `5000`                          | Bind port (dev launcher) |

**Secret hygiene**

- `backend/.env` contains the live Aiven password. Never commit it.
- The Dockerfile does **not** `COPY backend/.env`. Credentials enter only at
  runtime via `--env-file` or platform secret managers.
- The Aiven URL accepts `postgres://` or `postgresql://`. Either is fine —
  `connection.py` normalises to the SQLAlchemy form.

---

## 12. Resilience & graceful degradation

```
   Aiven UP                      Aiven DOWN / not configured
   --------                      ---------------------------

   /api/dashboard                /api/dashboard
     repos.list_tickets()          repos.list_tickets() -> None
        -> [rows]                     -> caller falls back to
        -> override DASHBOARD            DASHBOARD["tickets"] mirror
                                      -> response still 200

   POST /api/queue/T-1/take      POST /api/queue/T-1/take
     repos.update_ticket()         repos.update_ticket() -> False
        -> UPDATE persisted          -> in-memory queue still updated
                                     -> NOTE: change is lost on restart
```

Every read in `repos.py` is wrapped in `try/except` and returns `None` on
failure. Every write returns `False`. Callers (route handlers) treat
`None`/`False` as "use the in-memory copy". The user sees a working app even
when the DB is unreachable — the only loss is durability of writes during
the outage. This means demos, local development, and CI can run without any
database at all.

---

## 13. Security posture

| Concern                | Mitigation in this project |
|------------------------|----------------------------|
| Code-execution exploit | Container runs as non-root user `app` |
| Credential leakage     | `.env` injected at runtime, never baked in image, never committed |
| In-flight DB traffic   | Aiven enforces `sslmode=require` (TLS) |
| Cross-origin abuse     | CORS allow-list configurable via `CORS_ORIGINS` |
| Malformed input        | Pydantic models validate every POST body; FastAPI returns 422 on mismatch |
| SQL injection          | All DB access goes through SQLAlchemy ORM with parameterised queries |
| Audit trail tampering  | `audit` table is append-only; no endpoint deletes or updates it |

**Open items.** This MVP has no authentication on the API surface. Production
deployments should put the app behind an SSO-aware reverse proxy or add an
auth dependency at the FastAPI level. The container speaks plain HTTP on
port 5000 — TLS is intended to be terminated by the reverse proxy or platform
load balancer in front of it.

---

## 14. Local development

### Backend

```bash
# from repo root
python -m venv .venv
source .venv/bin/activate         # Windows: .\.venv\Scripts\activate
pip install -r backend/requirements.txt
python backend/run.py             # uvicorn :5000 with autoreload
```

Set `DB_CON_STR` in `backend/.env` to enable Postgres persistence; leave it
empty to run on the in-memory `DASHBOARD`.

### Frontend

```bash
cd frontend
npm install
npm run dev                       # vite dev server on :5173 with HMR
```

The Vite dev server proxies `/api/*` to the FastAPI backend on port 5000, so
both processes feel like one origin.

### Production build

```bash
cd frontend
npm run build                     # outputs frontend/dist/
```

The FastAPI app then serves `frontend/dist/index.html` at `/` and the hashed
JS / CSS at `/assets/*`. No separate frontend server is needed in production.

---

## 15. Deployment checklist

- Rebuild the frontend so `frontend/dist/` matches latest source
  (`cd frontend && npm run build`). The Docker build does this automatically;
  this step is only critical when serving `dist/` directly.
- Build the Docker image end-to-end:
  `docker build -f backend/Dockerfile -t ithd:test .`
- Run with the real `.env`:
  `docker run --rm -p 5000:5000 --env-file backend/.env ithd:test`
- Restart the container and confirm changes persist (proves Aiven persistence
  end-to-end).
- Set `CORS_ORIGINS` to your production domain in the runtime environment.
- Confirm TLS termination is handled by the reverse proxy / load balancer in
  front of the container.
- Add a `.gitignore` before any `git init`:
  ```
  backend/.env
  __pycache__/
  *.pyc
  node_modules/
  frontend/dist/
  .DS_Store
  ```
- Rotate the Aiven password if `.env` was ever committed or shared.
