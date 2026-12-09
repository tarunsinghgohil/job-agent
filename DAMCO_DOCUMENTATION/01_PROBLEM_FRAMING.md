# 01 — Problem Framing

## Project snapshot

**Project:** AI Job Application Agent

**Challenge track:** Engineer

**Evidence basis:** Repository source and documentation, reviewed 9 December 2026.

This repository implements a personal career-operations dashboard. It brings job discovery, normalization, deduplication, explainable matching, resume organization, application preparation, approval, and follow-up tracking into one workflow. The current product requirements identify one primary user; the data model nevertheless scopes most records by user ID.

## The problem

### Candidate problem statement

> A job seeker who searches across several job sources has to repeatedly find postings, interpret inconsistent descriptions, compare each role with personal requirements, avoid duplicate listings, choose relevant application material, and keep application status and follow-ups current. These disconnected steps make it difficult to spend attention on the opportunities that are genuinely worth pursuing.

This is the problem the product is designed to address. The repository demonstrates the workflow and the engineering approach; it does **not** prove that the candidate personally experienced every part of this problem or establish how much time or effort the project saves. For the video, describe only the parts that are true to your own experience. Do not present invented time savings, application counts, interview rates, or other outcomes.

### Personal relevance — candidate confirmation

The README and product requirements describe a personal job-search agent, and the code contains a seeded career profile and editable job-search preferences. Those are evidence of the project's intended user and use case, not independent evidence of a personal story. Frame the first-person account in your own words and confirm which specific frustrations you have personally faced.

## Target users and their challenges

### Primary user

The product requirements define one primary user: the account owner managing their own career profile, job preferences, resumes, applications, and integrations. The dashboard's main users are therefore:

- **Job seeker:** configures target roles, locations, salary and experience preferences; reviews matches; maintains application state.
- **Account owner/operator:** configures sources, credentials, notifications, and schedules.

The code supports user-scoped records and authenticated sessions, but the product is not documented or tested as a public multi-tenant SaaS service. Do not describe it as such.

### Friction addressed by the implementation

| Job-search friction | How the current project addresses it |
|---|---|
| Job listings arrive from different providers with different fields and units. | Source adapters map provider records into a shared `RawJob` contract; normalization converts fields such as salary and employment type into common representations. |
| The same opening can appear on multiple sources. | Layered deduplication uses source IDs, canonical URLs, company/title/location, fuzzy title similarity, and long-description hashes; re-sightings enrich missing fields. |
| A title alone does not establish whether a job is suitable. | Deterministic matching evaluates role, skills, salary, experience, location, employment type, exclusions, and user-authored rules, then records an explanation and factor breakdown. |
| Search priorities can vary by location and work mode. | The 3x Job Hunt supports ordered location tiers and classifies jobs into `apply_first`, `review`, and `not_match` with reasons. |
| Job descriptions and compensation data are incomplete or inconsistent. | Parsers and signals normalize selected fields. Unknown salary is kept unknown rather than silently treated as zero; the UI exposes warnings and missing information. |
| Reusing and tailoring application materials takes repeated effort. | Resume versions, a reusable Answer Bank, evidence retrieval, optional AI drafts, and an application preparation flow bring relevant material together. |
| Applications and follow-ups are easy to lose track of. | Applications have explicit statuses and history; the project also stores follow-ups and displays due items and recent activity. |
| Automated submission can be risky or unauthorized. | Approval, daily-cap, and source-policy checks gate submission. Only the email lane to an address published in the job posting can send automatically; other lanes require the user to confirm their own submission. |

These are capabilities visible in the repository. They are not claims about measured user outcomes.

## Why the problem matters

The job-search workflow combines information retrieval, judgment, document preparation, and deadline tracking. A poor match wastes review effort; a duplicate listing can waste an application attempt; an unsupported resume claim can misrepresent a candidate; and a mistaken external submission is harder to undo than an internal edit.

The product therefore prioritizes:

1. **Relevance before volume:** apply hard constraints and explain the score instead of presenting an opaque AI verdict.
2. **Consistency:** normalize and deduplicate jobs before the user acts on them.
3. **Evidence:** keep career facts and resume evidence available to generation functions.
4. **User control:** make external actions explicit and policy-bounded.
5. **Continuity:** retain application history and follow-up state.

No measured impact is claimed in this document. To demonstrate impact honestly, use a repeatable scenario and report only results you actually measure.

## Proposed solution and current behavior

The implemented end-to-end loop is:

1. The user configures job-source adapters and search preferences, or adds a job manually.
2. Discovery calls enabled source adapters.
3. Source records are sanitized, normalized, and deduplicated.
4. Jobs are scored using deterministic rules; Job Hunt adds work-mode, location-tier, skill-overlap, experience, freshness, and application-link signals.
5. The dashboard presents scores, factors, explanations, warnings, and shortlist categories.
6. The user may queue a job, choose a resume version, prepare materials, and review or edit answers.
7. Submission remains subject to approval and policy checks. A permitted email submission can be sent; LinkedIn, ATS, and company-portal submission remains manual.
8. The application tracker, audit history, notifications, and follow-ups retain the subsequent state.

OpenAI is optional. The ordinary matching path is deterministic. Optional AI assists include job review, resume advice/tailoring, cover letters, answer drafting, and embeddings; generation uses stored evidence and records evidence references. Local Job Hunt semantic scoring can use TF-IDF without a provider key.

## Scope and non-goals

### In scope today

- Personal profile, preferences, rules, saved searches, source configuration, and manual job entry.
- Supported public/API/feed/ATS-board discovery adapters.
- Job normalization, deduplication, deterministic match scoring, and a 3x Job Hunt shortlist.
- Resume upload/versioning and extraction for PDF/DOCX.
- Application queue, preparation, approval, manual-submission recording, permitted email submission, history, and follow-ups.
- Notification routing and scheduled runs through the in-process scheduler.

### Explicitly not claimed

- A live integration with every employer or job board.
- A production-ready distributed worker system or Redis-backed queue.
- S3/object-storage resume storage.
- Automated filling or submission of LinkedIn, ATS, or company-portal forms.
- A proven reduction in application time or an improved interview rate.
- A public multi-user SaaS scale guarantee.

## Suggested demo framing

Use synthetic or otherwise safe job examples:

1. Show an editable target profile and ordered location tiers.
2. Preview generated queries before running discovery.
3. Run a hunt or add a synthetic job manually.
4. Open the assessment and explain a positive factor and a rejection/review reason.
5. Queue a job, show the approval boundary, and demonstrate that a manual lane is recorded only after user confirmation.
6. Show the application history and a due follow-up.
7. Demonstrate one edge case, such as a job with unknown salary, an excluded keyword, or an unsupported submission channel.

Do not claim an external integration works during the video unless it has been configured and tested in the demo environment. Do not expose real personal records or credentials.

## One-sentence video version

> “This project turns a fragmented personal job search into an explainable workflow: it gathers and deduplicates supported job postings, ranks them against editable rules, prepares evidence-backed application materials, and keeps consequential submission under the user’s control.”

Adjust the first-person story to match what you have actually experienced.
