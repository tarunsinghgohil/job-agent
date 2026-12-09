# 03 — Technical Decisions and Trade-offs

## Reading this document accurately

This document explains the engineering fit and trade-offs of technologies visible in the repository. Unless a choice is explicitly recorded in an ADR or source comment, the explanation below is an engineering interpretation—not a claim about the author's original decision history.

## 1. Technologies and their roles

| Technology | Version / status in repository | Current role |
|---|---|---|
| Python | 3.12 in the backend Docker image | Backend services and domain logic. |
| FastAPI | 0.116.1 | HTTP API, dependency injection, validation, OpenAPI in non-production. |
| Pydantic / pydantic-settings | 2.11.7 / 2.7.1 | Request/response schemas and environment-backed settings. |
| SQLAlchemy | 2.0.36 | ORM, query construction, and transaction/session handling. |
| Alembic | 1.14.0 | Versioned schema migrations, run before the API container starts. |
| PostgreSQL + pgvector | PostgreSQL 16 in Compose; pgvector 0.3.6 Python package | Persistent relational data, JSONB, and vector columns in the deployed stack. |
| SQLite | Local default from `.env.example`; also used by backend tests | Lightweight local database. JSON/vector types degrade to text-backed representations. |
| Next.js / React / TypeScript | 16.1.0 / 19.2.0 / 5.9.3 | Browser dashboard, feature routes, UI components, and typed API client. |
| Node.js | 22 Alpine in the frontend Docker image | Build and serve the frontend. |
| HTTPX | 0.28.1 | Outbound HTTP calls to job sources and messaging APIs. |
| OpenAI SDK | 3.14.0 | Optional chat-completion and embedding calls; OpenAI is the implemented provider. |
| APScheduler | 3.11.0 | In-process cron scheduling for agents and recurring tasks. |
| PyMuPDF / python-docx | 1.26.4 / 1.2.0 | Extract text from PDF and DOCX resume uploads. |
| bcrypt / PyJWT / cryptography | 4.2.1 / 2.10.1 / 44.0.0 | Password hashing, signed tokens, and Fernet secret encryption. |
| Docker Compose / Render Blueprint | Present | Local multi-container run and a hosted PostgreSQL + API + web deployment definition. |
| Redis | Redis 7 container in Compose, **not used by current application code** | Not currently a queue, cache, lock, or rate-limit backend. |

The backend versions are pinned in `backend/requirements.txt`; the frontend versions are in `frontend/package.json` and its lockfile.

## 2. Important decisions and alternatives

### A. A layered monolith with adapters

**Current implementation:** One FastAPI application contains routers, domain services, adapters, and agent wiring. External job sources, notifications, and AI calls are behind service/adapter boundaries.

**Why this fits the codebase:** The product has one primary user and cohesive workflows that share the same job, profile, and application records. A single API transaction can update domain state and its audit information without coordinating multiple services. Adapter interfaces keep provider-specific parsing out of the domain matcher.

**Alternative — split microservices:** Independent scaling and fault isolation are possible, but deployment, service authentication, network failure, data ownership, and cross-service consistency become additional problems. There is no demonstrated workload that currently requires that complexity.

**Trade-off:** The API process currently also hosts the scheduler. That is simple for a small deployment but means scheduled work shares lifecycle and resources with HTTP requests.

### B. PostgreSQL with pgvector; SQLite for local development/tests

**Current implementation:** SQLAlchemy models use relational keys and indexes. `JSONColumn` maps to JSONB on PostgreSQL; `Vector` maps to pgvector on PostgreSQL. SQLite maps both to serialized text-compatible values. The ADR `docs/adr/0003-postgres-pgvector.md` records PostgreSQL + pgvector as the primary storage decision.

**Why it fits:** The product needs relational links between a user, job, match, resume, and application. PostgreSQL supports those relationships and the optional vector retrieval path without introducing a second persistent service. SQLite makes local and unit-test setup simpler.

**Alternative — separate vector database:** This could be useful at much larger embedding volume or with dedicated vector-index operations, but adds a second service, synchronization, backup, and failure boundary. The current dataset and product scope do not establish that need.

**Trade-offs and boundaries:**

- SQLite tests do not prove PostgreSQL-specific JSONB or pgvector behavior.
- The CI workflow separately applies migrations to PostgreSQL and checks for model drift.
- Vector search is an optional capability; local Job Hunt semantic scoring also has a TF-IDF path.
- PostgreSQL connection pooling is configured with `pool_pre_ping`, a pool size of 5, and max overflow of 10.

### C. Deterministic rules first; AI as an optional assist

**Current implementation:** The matching engine calculates a weighted score and records its factor breakdown. Hard failures determine rejection and are not overridden by semantic score. User-authored rules are evaluated in the deterministic rule engine. Optional semantic scoring can blend into scores only when enabled. The AI service also provides structured JSON output, caching, usage/cost records, retries/timeouts, and a monthly budget check.

**Why it fits:** Salary floors, excluded companies, application policy, and other explicit preferences should behave reproducibly. AI is useful for semantic context and drafting, but it should not silently override hard rules or invent candidate facts.

**Alternative — AI-only ranking:** It could interpret ambiguous text flexibly, but may be nondeterministic, harder to explain, cost-sensitive, and unsafe as the final authority for a hard constraint.

**Alternative — deterministic-only product:** It would avoid provider costs and network dependence, but would lose optional semantic judgments, evidence-grounded drafts, and embeddings. The current design keeps the deterministic workflow usable without AI.

**Important distinction:** AI-generated resume and application text is still a draft for user review. The evidence and prompts reduce fabrication risk; they do not prove that every generated sentence is correct.

### D. Provider adapters instead of one universal scraper

**Current implementation:** Remotive and Adzuna expose search-capable adapters. Greenhouse, Lever, Ashby, and RSS adapters use their supported board/feed shapes; manual input is also available. The common source interface normalizes data and limits network calls.

**Why it fits:** Providers differ in query semantics, payloads, and restrictions. Explicit adapters make those differences visible and testable, while the domain services receive a shared `RawJob`.

**Alternative — scrape arbitrary websites:** It could increase coverage but would create brittle parsing, terms-of-service, privacy, and anti-bot concerns. The repository instead documents an allowed-source policy and avoids covert browser automation.

**Trade-off:** Coverage depends on configured supported sources; a visible adapter does not mean every board or role is reachable or that a third-party provider is always available.

### E. In-process APScheduler instead of a distributed queue

**Current implementation:** APScheduler runs in a background thread pool in the API process. Database `Schedule` rows are the source of truth; startup reconciliation recreates the process-local jobs. The maximum thread pool is three; one scheduled job ID allows one instance at a time in that scheduler process.

**Why it fits:** For a small personal deployment, this avoids a separate broker/worker operational burden and keeps schedule configuration in the existing database.

**Alternative — Celery/RQ/managed queue plus workers:** A queue would support durable work, independent scaling, retries, and worker separation. It would also require broker operations, task serialization, idempotency, and a strategy for coordinating migrations and deployments.

**Not implemented:** Redis is present in `docker-compose.yml`, but the app does not use it as a queue, cache, distributed lock, or shared rate limiter. The Render Blueprint also does not provision Redis.

### F. Local file storage for resume versions

**Current implementation:** Uploads are stored in a configured local directory with random names and path checks; metadata and parsed content are stored in the database.

**Why it fits:** Local storage keeps a personal/self-hosted install simple and avoids adding an object-storage account.

**Alternative — S3-compatible storage:** It would better support multiple stateless API replicas, managed durability, and deployment-independent file retention. It requires credentials, lifecycle policies, access control, and signed-download behavior.

**Trade-off:** A container filesystem may be ephemeral unless a persistent volume is mounted. The current Render Blueprint sets a data directory but does not define an object-storage adapter.

### G. Browser-based Next.js UI calling a versioned API

**Current implementation:** A client-side typed fetch helper calls `/api/v1` directly. The API owns validation, authentication, and business rules. The frontend keeps the access token in memory and relies on an httpOnly refresh cookie.

**Why it fits:** The separation allows UI pages to change without moving matching or submission policy into client code. A stable API prefix gives the backend a version boundary.

**Alternative — server actions/BFF:** A server-side proxy could reduce browser exposure to API-origin configuration and simplify some cookie/CORS deployment issues, but would add another request layer and deployment responsibility.

## 3. Performance and scalability

### Current safeguards

- Paginated API endpoints cap page sizes.
- Common list and lookup columns have database indexes.
- Source HTTP requests use a bounded timeout; the shared helper retries a transport error once but does not retry an HTTP status error.
- Remotive batches Job Hunt variations into one public API request to respect its documented rate limits.
- Job Hunt stores `HuntResult` rows so the board can query assessed results instead of recomputing every card on every read.
- AI output caching and budget tracking reduce repeated provider calls and make estimated usage observable.
- The scheduler limits in-process concurrent jobs.

### Current scale limits

- The API, scheduler, and agent runs share one process/container.
- Scheduler coordination and the login/AI/general rate limiters are process-local; multiple API replicas would not share their state.
- There is no Redis-backed queue or cross-instance lock.
- Some matching, profile evidence retrieval, and re-scoring paths operate over the user's stored jobs/resume chunks in application code. Very large corpora may require query/index and batching work.
- Fuzzy dedupe scans at most 500 same-company rows for the similarity step. This is a practical bounded search, not a proof of perfect duplicate detection at arbitrary scale.
- Provider rate limits and public API availability constrain discovery independently of local compute.
- No benchmark or production traffic measurement is included in the repository.

### Sensible evolution path (proposed, not implemented)

1. Measure request latency, source duration, and job counts before optimizing.
2. Add pagination/batching and database query plans where measurements show a bottleneck.
3. Move durable, long-running work to a queue and separate worker if API contention or multiple replicas become real requirements.
4. Add distributed locks/idempotency and shared rate limits before running multiple worker/API replicas.
5. Move files to S3-compatible storage when deployments need stateless replicas or managed persistence.

## 4. Security and privacy considerations

### Implemented controls

- Password hashes use bcrypt; password validation requires length, letters, and digits.
- Access and refresh tokens are signed; refresh tokens are stored as hashes and rotated.
- The refresh token is delivered as an httpOnly cookie; the browser keeps the access token in memory.
- Protected API access checks active users and scopes records by user ID.
- Login attempts are rate-limited and repeated failures lock the account temporarily.
- Integration credentials are encrypted with Fernet and APIs expose masked hints rather than plaintext.
- Production configuration rejects a short/default application key, SQLite, wildcard CORS, and non-HTTPS external origins.
- Resume upload checks PDF/DOCX signatures and size, uses random storage names, and constrains resolved paths to the upload directory.
- Third-party job descriptions are sanitized and framed as untrusted input for AI prompts.
- Application submission is policy-gated; the automated email lane requires an employer-published address. The code does not automate LinkedIn or portal form submission.
- Email submission and notification delivery require SMTP STARTTLS; the app fails rather than falling back to plaintext.
- Consequential operations write audit records; request IDs and durations are logged.

### Residual risks and operational requirements

- Resume files and extracted text are sensitive personal data. File-level encryption, malware scanning, retention/backup controls, and restricted persistent-volume access are deployment responsibilities not fully implemented in the app.
- Rotating `APP_SECRET_KEY` makes previously encrypted integration credentials unreadable; rotate/re-enter secrets as an intentional operational procedure.
- The job seeker’s profile, compensation preferences, applications, and generated materials are personal data. Use synthetic records in public demos.
- Prompt sanitization and evidence validation reduce risk but cannot guarantee that every malicious posting or generated claim is handled perfectly.
- STARTTLS support is required; a provider that only permits plaintext SMTP will fail rather than deliver.
- A successful SMTP call and a database commit are not one atomic transaction. A connection loss after a mail server accepts a message can leave delivery status ambiguous.
- The application has not been independently audited or penetration-tested. Do not describe it as “fully secure.”
