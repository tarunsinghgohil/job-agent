# 04 — Failure Modes and Edge Cases

## 1. Failure-handling model

The project has several explicit recovery boundaries:

- API validation and domain errors use a consistent JSON error envelope.
- Request-scoped database work commits on success and rolls back when an exception escapes.
- Job-source failures are isolated per source so one failing provider does not prevent other sources from running.
- AI is optional for the main deterministic workflow; semantic Job Hunt scoring can fall back to local TF-IDF.
- Notification adapter failures are recorded and do not intentionally abort the business operation that triggered the notification.
- Application submission failures are recorded as `failed`, not represented as a successful submission.
- Scheduler run history and agent steps retain status/error summaries.

These mechanisms improve diagnosability, but they do not make the application a distributed, exactly-once system.

## 2. Failure and edge-case catalogue

| Scenario | Current behavior in code | Recovery / user-visible result | Evidence or limitation |
|---|---|---|---|
| Browser cannot reach API | The typed client converts fetch failures to `ApiError` with `network_error`; screens use async boundaries, retry controls, and toasts. | User can retry after the backend/network recovers. | `frontend/src/lib/api.ts`; no offline queue is implemented. |
| Access token expires | On 401, the client shares one refresh request across concurrent calls. Backend rotates the refresh token. | A valid cookie restores the session; failed refresh clears auth and returns user to login. | `frontend/src/lib/api.ts`, `frontend/src/lib/auth.tsx`, `backend/app/services/auth.py`. |
| Invalid request data | Pydantic/FastAPI validation returns a 422 `validation_error` envelope including field errors. | User can correct the request; invalid input is not passed to the domain handler. | `backend/app/core/errors.py`. |
| Unhandled API exception | The request is logged with request context and returns a generic 500 error envelope. | User receives a non-sensitive generic error; operator uses logs/request ID for investigation. | Error detail is not returned in the generic 500 body. |
| Database is unavailable | `/health/ready` executes `SELECT 1`; database failure returns 503. Request/session scopes roll back on escaping errors. | Container health check becomes unhealthy; restore DB availability and retry. | `/health` alone does not prove DB readiness. |
| Migration or database startup failure | The entrypoint waits up to 60 seconds for the DB, then runs `alembic upgrade head` before serving. `set -e` stops startup on failure. | Container exits and needs configuration/DB/migration repair. | `backend/docker-entrypoint.sh`; migration is not silently skipped. |
| One job source is unavailable | The source layer retries transport failures once; source failures are captured per source and discovery continues. After three consecutive failed attempts, health becomes `failing` (before then `degraded`). | Other sources can still contribute jobs; run summary and source health expose the failure. | HTTP status errors are not retried by the shared HTTP helper. |
| Some generated search queries fail | For adapters that need individual queries, failed query signatures are recorded; a source is treated as failed only when every attempted query fails. Duplicate provider results are filtered within the query run. | Successful queries can still return results; diagnostics include query error counts. | `backend/app/services/discovery.py`. |
| Unknown adapter configuration | Adapter lookup raises `UnknownAdapterError`; discovery records the source error rather than treating it as a successful sync. | Correct the adapter type or configuration. | An unknown adapter is not equivalent to “no jobs found.” |
| Malformed job description / prompt injection text | Source sanitization strips markup, invisible controls, and recognized instruction-like lines; AI prompts also label descriptions as untrusted data. | Sanitized text can still contain unusual or misleading content; user review remains important. | This is defense in depth, not a guarantee against all prompt injection. |
| Missing or unparseable salary | Salary remains `None` when no reliable value can be extracted. Deterministic scoring treats unknown salary neutrally instead of assuming zero. | User sees an unknown/absent value and must verify it from the posting. | Do not interpret absence as meeting a salary floor. |
| Duplicate job returned by a provider | Ingest checks source ID, canonical URL, normalized company/title/location, fuzzy title similarity, and sufficiently long description hash; it enriches missing fields on an existing row. A database uniqueness constraint also protects `(user_id, dedupe_key)`. | The existing job records additional sightings and source links instead of creating a second normal result. | Similarity heuristics can miss duplicates or merge overly similar openings. Under a concurrent unique-key collision, the code does not use a savepoint around each ingest item; a flush error may leave the current SQLAlchemy transaction unusable. |
| Resume file empty, oversized, unsupported, or extension/content mismatch | Upload validation rejects the file before parsing/storing it. | API returns a validation error; user can upload an allowed PDF/DOCX under the size limit. | The default maximum is 10 MiB. Malware scanning is not implemented. |
| Resume parses but yields no usable text | The version is retained with `parse_status="failed"` and a parse error; tailoring refuses a version without extracted text. | User can inspect the status and upload a readable version. | `backend/app/services/resume/service.py` and `parser.py`. |
| AI key is missing | AI-only requests report an AI-disabled error. Main deterministic matching continues; embedding-mode Job Hunt falls back to local similarity; application preparation returns a warning and can proceed without a generated cover letter. | Configure a key only if the optional feature is needed. | OpenAI is the implemented AI provider. |
| AI budget exhausted or provider fails | The AI service checks a monthly budget, applies configured timeouts/retries through the SDK, records usage/failure, and returns a typed AI error. Embedding-based Job Hunt falls back to local semantic similarity on failure. | User can review budget/status or retry when provider service recovers. | Embedding calls are not guaranteed to have the same fallback behavior as every AI drafting endpoint. |
| AI returns invalid JSON / misses required fields | `complete_json` validates that a JSON object is returned and required keys exist; otherwise it raises an AI error. | The operation fails visibly or is converted to a warning by a caller that treats drafting as optional. | Pydantic does not validate every field of every provider response beyond the checks implemented by each caller. |
| Generated resume claim is unsupported | Resume-tailoring prompt is evidence-grounded; deterministic validation flags unsupported numeric/year-like claims and records evidence IDs. | The output is a draft; user must review before use. | The validator is a backstop, not a complete semantic fact-checker. |
| Notification provider is misconfigured or down | Adapter result is recorded as a failed notification event; dispatch is designed not to raise into the triggering business flow. | User can inspect channel/event status and retest after correcting credentials/configuration. | External send occurs before the caller’s DB transaction commits; a later commit failure could leave a delivered message without a durable event row. |
| SMTP server does not support STARTTLS | The email submission and notification adapters fail instead of sending plaintext. | Configure an SMTP endpoint that supports STARTTLS (typically port 587); retry after checking the mail provider. | Email delivery is an external side effect and cannot be made atomic with the database transaction. |
| SMTP connection drops around message acceptance | The system can observe a send exception without knowing whether the remote server accepted the message. | A retry might send a duplicate; verify with the mailbox/provider before retrying an ambiguous attempt. | There is no provider-side idempotency key for SMTP delivery. |
| Application is not approved, uses a restricted channel, or has no published email | Submission policy rejects the action unless required approval/user confirmation is present; auto-submit is limited to the email lane with a published address. | Approve the application or submit manually and explicitly record that action. | LinkedIn, ATS, and company portals are intentionally manual. |
| Daily cap is already exhausted | Submission policy rejects when used submissions meet or exceed the configured cap; a cap of zero pauses submissions. | Wait until the next cap window or change the preference intentionally. | The count and send are not protected by a cross-process lock; concurrent submit attempts can race. The current counting boundary uses the host’s `date.today()` rather than the configured user timezone. |
| Two requests queue the same application simultaneously | Application creation first queries for an existing active application and then inserts. | A sequential duplicate is rejected with a conflict. | `Application` has no database uniqueness constraint covering an active `(user_id, job_id)` application, so simultaneous requests can both pass the check. |
| Concurrent scoring/re-ranking | Each score run marks prior current matches non-current and inserts a current match. | Normal sequential rescoring preserves the score history. | There is no database constraint ensuring exactly one current match per job, so concurrent re-scores could leave more than one current row. |
| Invalid cron expression | Hunt setup validates user cron input; scheduler reconciliation marks invalid stored schedules and removes their in-process job. | Correct the schedule and reconcile/restart; next-run time is unavailable while invalid. | Scheduler jobs are process-local. Multiple API replicas can independently execute the same database schedule. |
| Agent throws during a run | The registry writes a failed `AgentRun`/step with an error summary and attempts a failure notification. | Inspect run history and correct the underlying configuration/provider/data issue. | Agent failures are captured as run state; they are not automatically repaired. |
| Local storage and database transaction disagree | Filesystem writes/deletes and relational commits are separate operations. | Operator may need to remove orphan files or restore missing files from backups. | A rollback after a successful file write can leave an orphan; deleting a file before a later DB rollback can leave a row referencing a missing file. |

## 3. Data consistency and concurrency

### Transaction boundaries

Normal FastAPI routes use one SQLAlchemy session and commit on success. A route exception rolls back. The email-send failure path deliberately commits the application's `failed` status and audit rows before raising a 502, so the failure record survives the request rollback behavior.

External HTTP calls and local filesystem operations are not part of a relational transaction. A database rollback cannot undo a mail delivery, source API call, or file write.

### Idempotency

The code has several useful idempotency mechanisms:

- Job dedupe keys and `JobSource`/job bookkeeping prevent routine duplicate ingestion.
- `HuntResult` has a unique `(user_id, job_id)` constraint and assessments are upserted.
- The scheduler uses deterministic job IDs and reconciles process-local jobs against database schedule rows.
- Notification dispatch supports a dedupe key with a 24-hour lookup window.
- Application creation rejects a sequential duplicate in active states.

These mechanisms are not universal exactly-once guarantees. In particular, application creation, daily-cap enforcement, outbound SMTP, and multiple scheduler replicas need stronger database/distributed coordination if concurrent or multi-instance operation becomes a requirement.

### Appropriate future hardening (proposed)

1. Add request idempotency keys and appropriate database constraints for queue operations.
2. Make daily-cap reservation atomic (transactional row lock or a dedicated usage ledger).
3. Use an outbox for notifications and external submission intents; reconcile ambiguous provider outcomes.
4. Add a partial unique constraint or serialized update strategy for one current match per job.
5. Use database advisory locks or a distributed scheduler/queue before running multiple API replicas.
6. Coordinate file writes/deletes with transaction commit using staged writes and compensating cleanup.
7. Decide and test the daily-cap timezone contract explicitly.

These are recommendations, not features currently present.

## 4. Testing strategy and observed evidence

### Automated coverage in the repository

- `backend/tests/test_matching.py`: hard filters, weighted scores, explanations, semantic blend gating, rules, and resume recommendations.
- `backend/tests/test_hunt.py`: query generation, location/work-mode/seniority/freshness signals, categorization, source orchestration, previews, board, and alert behavior.
- `backend/tests/test_sources_and_dedupe.py`: sanitization, provider parsing, transport retry behavior, credential redaction, dedupe layers, enrichment, and partial provider failures.
- `backend/tests/test_api_flows.py`: login/session handling, preferences, manual jobs, application approval/cap behavior, resume upload, integrations, rules, dashboard, and audit flow.
- `backend/tests/test_submission.py`: published-email extraction, source policy, approval, daily cap, email composition/failure states, and STARTTLS refusal.
- `backend/tests/test_notifications_and_scheduler.py`: quiet hours, routing, dedupe, channel failures, schedule reconciliation, invalid cron, and agent run records.
- `backend/tests/test_suggest.py`: suggestion normalization, ranking, filtering, and API authentication.

The backend suite primarily uses SQLite and fake providers so it does not depend on live job APIs, SMTP, or OpenAI for ordinary tests. CI additionally runs migrations against PostgreSQL with pgvector and checks for ORM/migration drift. CI also type-checks and builds the frontend; the repository does not include a frontend browser end-to-end test runner.

### Verification snapshot

The latest recorded backend verification in this workspace ran:

```powershell
backend\.venv\Scripts\python.exe -m pytest backend\tests -q
```

**Result:** 280 passed, 6 dependency deprecation warnings (9 December 2026). Frontend `npm.cmd run typecheck` and `npm.cmd run build`, run from `frontend`, also completed successfully. These are point-in-time results, not a guarantee about another machine or future code revision.

## 5. Known limitations to say plainly in the video

- The project is a personal workflow tool; production multi-tenant isolation and scale are not established by its current test suite.
- Source coverage is limited to implemented/configured adapters and the providers’ current behavior.
- The scheduler is embedded in the API process; Redis is provisioned locally but unused.
- Files are local, not S3-backed, and are not malware-scanned by the application.
- Some consistency edges under concurrent requests are not protected by database constraints or distributed locks.
- A remote SMTP acceptance can be ambiguous after a connection error.
- Optional AI can fail, cost money, or produce incorrect text; output remains reviewable draft content and evidence checks are incomplete.
- No load test, browser E2E suite, or independent security review is evidenced in this repository.
- Personal relevance and impact must come from the candidate’s truthful account; code alone cannot establish them.
