# 02 — System Design

## 1. System overview

The current application is a Docker-deployable web application with a Next.js browser UI, a FastAPI API, SQLAlchemy persistence, and provider adapters. The API process also owns the APScheduler instance. Optional OpenAI calls and outbound integrations are made from the backend services.

The repository includes both an implemented system and broader architecture notes. The diagram and descriptions below reflect the implementation in `backend/app`, `frontend/src`, `docker-compose.yml`, and `render.yaml`. Redis-backed queues, a separate worker, and S3 storage are **not** part of the current runtime.

```mermaid
flowchart LR
    U[Job seeker in browser]
    FE[Next.js 16 / React 19 UI]
    API[FastAPI v1 API]
    AUTH[JWT auth and policy checks]
    SVC[Domain services]
    ADAPTERS[Job-source adapters]
    AI[Optional OpenAI API]
    NOTIFY[Email / Telegram / Slack / WhatsApp adapters]
    SCHED[APScheduler in API process]
    DB[(PostgreSQL + pgvector<br/>or SQLite in local dev)]
    FILES[(Local DATA_DIR/uploads)]
    REDIS[(Redis container in Compose<br/>not currently used by app)]

    U --> FE
    FE -->|JSON, bearer access token,<br/>httpOnly refresh cookie| API
    API --> AUTH
    AUTH --> SVC
    SVC --> DB
    SVC --> ADAPTERS
    ADAPTERS -->|HTTP APIs / public boards / RSS| EXT[External job sources]
    SVC -. optional AI .-> AI
    SVC --> NOTIFY
    NOTIFY --> EXTMSG[Configured mail / messaging providers]
    SCHED --> SVC
    API --> FILES
    SVC --> FILES
```

The frontend talks directly to the configured API base URL; no Next.js API proxy is present in the current client. The browser uses `/api/v1/...` endpoints.

## 2. Frontend architecture

### Stack and layout

- Next.js App Router, React, and TypeScript.
- Shared layout, authenticated application shell, navigation, toast messages, reusable fields, tables, dialogs, loading/error states, and theme support.
- Feature pages are grouped into:
  - **Work:** overview, Job Hunt, jobs, applications, analytics.
  - **Career brain:** resumes, Answer Bank, profile.
  - **Policy:** preferences, matching rules, job sources.
  - **Operations:** automations, integrations, notifications, settings.

These routes are visible in `frontend/src/app` and `frontend/src/components/Nav.tsx`.

### API client and session handling

`frontend/src/lib/api.ts` is the typed fetch layer. It:

- Uses `NEXT_PUBLIC_API_URL` (defaults to `http://localhost:8000`).
- Sends JSON and includes browser credentials for cookies.
- Keeps the short-lived access token in module memory, not local storage.
- Uses the `httpOnly` refresh cookie to obtain a new access token.
- Shares one in-flight refresh promise when multiple requests receive 401 responses.
- Normalizes API errors into an `ApiError` with status, code, message, and details.
- Handles upload `FormData` and authenticated file downloads.

`AuthProvider` restores the session on initial load, calls `/api/v1/auth/me`, and clears the signed-in state when refresh fails. The API independently enforces authentication; hiding a page in the UI is not the security boundary.

### Main user journeys

- `OverviewView` reads `/api/v1/dashboard` and `/api/v1/followups`, displays counts, source health, application-cap and AI-usage information, and can request discovery.
- Job Hunt setup previews queries and assessments before saving; the board reads shortlist and result endpoints and can request a discovery run or re-rank.
- Jobs pages list, filter, score, and display individual jobs.
- Applications pages display status and allow approval, preparation, and either sending through the configured email lane or recording the user’s manual submission.

## 3. Backend architecture

### API and request lifecycle

- `backend/app/main.py` creates the FastAPI application, CORS middleware, request IDs, response hardening headers, exception handlers, router registration, health endpoints, and scheduler startup/shutdown.
- `backend/app/api/v1/__init__.py` aggregates feature routers beneath `/api/v1`.
- Routers validate request/response data through Pydantic schemas and call services rather than embedding all business logic in the UI.
- `Context`, `CurrentUser`, `CurrentProfile`, and `CurrentPreferences` dependencies provide authenticated user context and request-scoped state.
- `get_db()` commits a successful request and rolls back an exception. Background/CLI work uses `session_scope()`.
- API errors have the common form `{"error":{"code":"...","message":"...","details":{...}}`. Validation errors are 422; unhandled errors return a generic 500 response while server details are logged.

### Domain and integration services

| Concern | Main implementation |
|---|---|
| Identity and profile | `backend/app/services/auth.py`, `backend/app/api/v1/routers/profile.py` |
| Job source configuration and discovery | `backend/app/services/sources/`, `backend/app/services/discovery.py` |
| Text/salary/experience normalization | `backend/app/services/normalize.py` |
| Duplicate detection and enrichment | `backend/app/services/dedupe.py` |
| Job persistence, score snapshots, and events | `backend/app/services/jobs.py` |
| Deterministic matcher and dynamic rules | `backend/app/services/matching.py`, `backend/app/services/rules.py` |
| 3x Job Hunt query generation and assessment | `backend/app/services/hunt/` |
| Resume storage, parsing, versioning, and evidence | `backend/app/services/resume/` |
| Optional AI calls and evidence retrieval | `backend/app/services/ai/` |
| Application lifecycle and policy | `backend/app/services/applications.py`, `backend/app/services/submission.py` |
| Notifications and follow-ups | `backend/app/services/notifications/`, `backend/app/services/followups.py` |
| Agent runs and scheduling | `backend/app/agents/`, `backend/app/services/scheduler.py` |
| Audit records | `backend/app/services/audit.py` |

### Job-source adapters

The adapter registry exposes `RawJob`, `SourceQuery`, configuration schemas, and a common test/search interface. Implemented adapter types are:

- Remotive and Adzuna (search-capable).
- Greenhouse, Lever, and Ashby (company board APIs).
- RSS feeds.
- Manual/no-op source.

The registry is populated by importing `backend/app/services/sources`. Adapters map source data into common units and do not expose provider payloads as the API’s domain contract. The source layer sanitizes untrusted descriptions, uses HTTPX with bounded requests, and redacts query strings from transport errors.

## 4. Database and file architecture

### Database

SQLAlchemy models are in `backend/app/db/models`; Alembic migrations are in `backend/alembic/versions`.

- **Docker Compose:** PostgreSQL 16 with pgvector.
- **Local default:** SQLite, as specified by `.env.example`.
- **Render Blueprint:** managed PostgreSQL; migrations run in the API container entrypoint before Uvicorn starts.
- `JSONColumn` stores JSONB on PostgreSQL and serialized text on SQLite.
- `Vector` stores pgvector values on PostgreSQL and JSON-encoded lists on SQLite.
- The PostgreSQL migration enables the `vector` extension before creating vector-backed tables.

### Core records and relationships

```mermaid
erDiagram
    USER ||--|| CAREER_PROFILE : owns
    USER ||--|| JOB_PREFERENCE : configures
    USER ||--o{ JOB_SOURCE : configures
    USER ||--o{ JOB : owns
    JOB ||--o{ JOB_MATCH : receives
    USER ||--o{ HUNT_CONFIG : configures
    JOB ||--o| HUNT_RESULT : assessed_as
    USER ||--o{ RESUME : owns
    RESUME ||--o{ RESUME_VERSION : versions
    RESUME_VERSION ||--o{ RESUME_CHUNK : indexed_as
    USER ||--o{ APPLICATION : tracks
    JOB ||--o{ APPLICATION : applied_for
    APPLICATION }o--o| RESUME_VERSION : uses
    APPLICATION ||--o{ APPLICATION_ANSWER : snapshots
    APPLICATION ||--o{ APPLICATION_ASSET : prepares
    APPLICATION ||--o{ FOLLOW_UP : schedules
    USER ||--o{ AGENT_RUN : records
    USER ||--o{ NOTIFICATION_EVENT : receives
```

The diagram is a simplified view, not a complete schema. Models also include career facts/evidence, projects and education, application status history, interviews/offers, rules, saved searches, source health, notification preferences, encrypted secrets, schedules, audit logs, and AI usage/cache records.

### File storage

Resume uploads are stored under the configured local `DATA_DIR/uploads` directory. The storage service accepts PDF and DOCX based on content signatures and filename extension, enforces the configured size ceiling (10 MiB by default), generates a random stored filename, and checks that resolved paths remain under the upload directory. Resume metadata, extracted text, parsed skills, and versions are stored in the database.

S3/object storage is discussed in the broader architecture but is not implemented in the current runtime.

## 5. Main API interactions

All endpoints below are under `/api/v1` unless otherwise stated. Authentication is required for application data.

### Discovery and Job Hunt

1. `GET /hunt/config` loads the persisted hunt configuration.
2. `POST /hunt/queries/preview` previews generated queries against saved or unsaved settings.
3. `POST /hunt/preview` assesses pasted job data without persisting it.
4. `POST /hunt/run` invokes the `job_hunt` agent; `{ "discover": false }` skips source discovery and only reassesses stored jobs.
5. The pipeline generates queries, calls enabled source adapters, normalizes/deduplicates imported jobs, scores unscored jobs, computes per-job hunt assessments, and creates alerts for new apply-first results.
6. `GET /hunt/board`, `/hunt/results`, `/hunt/jobs/{job_id}`, and `/hunt/runs` display the persisted results and run history.

The standard discovery endpoint is `POST /jobs/discover`; manual creation is `POST /jobs`. Job lists are paginated and can filter by status, decision, source, text, and score.

### Application preparation and submission

1. `POST /applications` creates a queue item for a job owned by the signed-in user.
2. `POST /applications/{id}/approve` records user approval when required.
3. `POST /applications/{id}/prepare` resolves configured answers and may create an optional AI cover-letter draft.
4. `POST /applications/{id}/submit` either:
   - sends through email when the employer published an application email and the policy permits it; or
   - records a submission the user says they completed manually.
5. `GET /applications/{id}` returns status, history, answers, assets, and follow-ups.

Status transitions are explicitly checked in the application service. LinkedIn, ATS, and company-portal submissions are not driven by browser automation.

### Other API groups

- `/auth`: login, refresh, logout, current user, password change, and session revocation.
- `/profile`, `/preferences`, `/rules`, `/saved-searches`: candidate data and matching policy.
- `/sources`: adapter descriptors, source CRUD, connection tests, and sync.
- `/resumes`, `/answers`: uploaded versions, extraction, tailoring, and answer resolution.
- `/notifications`, `/integrations`, `/agents`, `/schedules`: operations configuration and run controls.
- `/dashboard`, `/analytics`, `/ai/status`, `/ai/usage`, `/audit`, `/system`: dashboard and operational views.

## 6. Background work and deployment

The API lifespan wires agents and, when enabled, starts APScheduler. Schedule rows in the database are reconciled into in-process jobs. The scheduler uses a thread pool with a maximum of three concurrent jobs and one instance of a given job per scheduler process.

There is **no separate Celery/worker service** in the current Compose or Render setup. Redis is started by Compose but the repository notes it is not currently used by the app. Each API replica would have its own scheduler; distributed coordination is not implemented.

Docker starts:

- `web`: production Next.js server on port 3000.
- `api`: FastAPI/Uvicorn on port 8000 (or host-assigned `PORT`), with migrations first.
- `db`: PostgreSQL 16 with pgvector.
- `redis`: Redis 7 container, currently unused by application code.

Render deploys a managed PostgreSQL database plus separate API and web services. The frontend’s API URL is baked into the client bundle at build time.

`GET /health` checks application response only. `GET /health/ready` checks database connectivity. The container health check uses the readiness endpoint.
