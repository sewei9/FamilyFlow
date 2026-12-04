# FamilyFlow

![Status](https://img.shields.io/badge/status-pre--MVP-orange)
![Architecture](https://img.shields.io/badge/architecture-modular%20monolith-blue)
![API](https://img.shields.io/badge/API-OpenAPI-6BA539?logo=openapiinitiative&logoColor=white)
![Backend planned](https://img.shields.io/badge/backend-Go%20(planned)-00ADD8?logo=go&logoColor=white)
![Frontend planned](https://img.shields.io/badge/frontend-React%20(planned)-61DAFB?logo=react&logoColor=black)
![Database planned](https://img.shields.io/badge/database-PostgreSQL%20(planned)-4169E1?logo=postgresql&logoColor=white)
![Automation planned](https://img.shields.io/badge/automation-n8n%20(planned)-EA4B71?logo=n8n&logoColor=white)
![Cloud native](https://img.shields.io/badge/direction-cloud--native-326CE5?logo=kubernetes&logoColor=white)
[![Issues](https://img.shields.io/github/issues/sewei9/FamilyFlow)](https://github.com/sewei9/FamilyFlow/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/sewei9/FamilyFlow)](https://github.com/sewei9/FamilyFlow/pulls)

**Less mental load. More family time.**

FamilyFlow is a planned, privacy-conscious family organization platform that combines proactive reminders, shared responsibilities, workflow automation and recipe management in one coherent experience.

> Project status: **Design / pre-MVP**. This README describes the intended product and proposed architecture, not an already deployed application. Setup commands and implementation details will be added when the corresponding components exist.

## Table of contents

- [Vision](#vision)
- [Product principles](#product-principles)
- [Capabilities](#capabilities)
- [Example workflows](#example-workflows)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [API and domain model](#api-and-domain-model)
- [Repository structure](#repository-structure)
- [Development and delivery](#development-and-delivery)
- [Deployment strategy](#deployment-strategy)
- [Security and privacy](#security-and-privacy)
- [Reliability and observability](#reliability-and-observability)
- [Testing strategy](#testing-strategy)
- [Roadmap](#roadmap)
- [Open decisions](#open-decisions)

## Vision

Managing a household involves more than completing tasks. Remembering appointments, anticipating recurring responsibilities, coordinating family members and planning meals all require continuous cognitive effort.

FamilyFlow aims to reduce this invisible work by making responsibilities explicit, automating predictable routines and providing timely information through channels families already use.

The platform should not become another application that someone needs to manage. Its primary purpose is to remove work, not create additional administrative overhead.

## Product principles

- **Mental load first:** prioritize features that reduce the need to remember, coordinate and follow up.
- **Shared ownership:** responsibilities should be visible and transferable rather than implicitly assigned to one person.
- **Proactive, not intrusive:** deliver relevant reminders at useful times, with configurable notification preferences.
- **Conversation first:** allow natural-language interaction through familiar messaging channels.
- **Human control:** users can correct, reschedule, cancel or override automated decisions.
- **Privacy by design:** minimize collection and external transmission of family data.
- **API first:** keep domain capabilities independent of messaging channels and user interfaces.
- **Evolutionary architecture:** introduce infrastructure complexity only when it solves a real problem.

## Capabilities

All capabilities below are planned; the exact MVP scope remains open.

| Capability | Intended outcome | Proposed priority |
| --- | --- | --- |
| Task management | Capture, assign and complete responsibilities | MVP |
| Recurring tasks | Automatically calculate future occurrences | MVP |
| Reminder delivery | Notify the responsible person at the right time | MVP |
| WhatsApp assistant | Interact without opening another application | MVP |
| Daily briefing | Summarize upcoming responsibilities | Next |
| Weekly planning | Coordinate upcoming household work | Next |
| Calendar integration | Combine appointments and tasks | Next |
| Recipe import | Consolidate recipes from different websites | Next |
| Recipe library | Search and display recipes consistently | Next |
| Meal planning | Plan meals using saved recipes | Candidate |
| Shopping lists | Derive and consolidate ingredients | Candidate |

### Family Assistant

The Family Assistant is the initial product area. WhatsApp is the preferred interaction channel, with n8n orchestrating inbound messages and outbound notifications.

Planned functionality includes natural-language task capture, assignment, recurring schedules, completion, snoozing, daily summaries and weekly planning. Voice transcription and calendar synchronization are potential extensions.

### Recipe Manager

The Recipe Manager addresses the fragmentation of recipes across websites and other sources. A user should be able to submit a recipe URL and receive a consistently structured recipe in a personal or shared collection.

A normalized recipe may contain title, source URL, servings, preparation time, cooking time, ingredients, instructions and optional tags. Prefer structured Recipe metadata (Schema.org JSON-LD) where available; use a controlled extraction fallback when necessary. Users should be able to review and correct imported information. Respect source terms, attribution and copyright; do not assume every page can be imported.

Meal planning, ingredient scaling and shopping-list generation are possible later extensions, not committed requirements.

## Example workflows

### Create a recurring task

Illustrative WhatsApp interaction in German:

```text
User: Erinnere mich jeden zweiten Sonntag daran, die Bettwäsche zu wechseln.
FamilyFlow: Soll ich dich alle zwei Wochen sonntags um 09:00 Uhr erinnern?
User: Ja.
FamilyFlow: Die wiederkehrende Aufgabe wurde angelegt.
```

The assistant extracts intent and schedule, asks for missing or ambiguous details, and calls the task API only after any required confirmation. The backend validates and persists the recurrence rule. The scheduler produces due occurrences and dispatches reminders through the notification workflow.

### Complete or postpone a task

```text
FamilyFlow: Heute steht Bettwäsche wechseln an.
User: Erledigt.
FamilyFlow: Abgehakt. Die nächste Erinnerung bleibt wie geplant bestehen.
```

The system records completion for the relevant occurrence, not the entire recurring series. Ambiguous replies must be resolved before changing state.

### Import a recipe

```text
User: Speichere dieses Rezept: https://example.com/recipe
FamilyFlow: Ich habe die Zutaten und Zubereitung erkannt. Bitte prüfe das Rezept.
```

The importer validates the URL, extracts available metadata, normalizes ingredients and instructions, and stores the reviewed result with source attribution.

## Architecture

The following is a proposed logical architecture. Domain modules are not necessarily separate deployable microservices. Start with a modular backend and extract services only when justified.

```mermaid
flowchart TD
    U[Family members] --> WA[WhatsApp]
    U --> WEB[Web application]
    WA <--> WF[n8n workflow orchestration]
    WF <--> AI[AI provider]
    WF <--> API[FamilyFlow API]
    WEB <--> API
    API --> TASK[Task and recurrence module]
    API --> REC[Recipe module]
    API --> FAM[Household and identity module]
    TASK --> DB[(PostgreSQL)]
    REC --> DB
    FAM --> DB
    SCHED[Scheduler / worker] --> DB
    SCHED --> WF
    REC --> SRC[External recipe sources]
```

### Responsibility boundaries

| Component | Responsibility |
| --- | --- |
| Web application | Shared overview, task and recipe editing, settings |
| WhatsApp adapter / n8n | Channel integration, workflow orchestration, delivery and retries |
| AI adapter | Structured intent extraction and optional recipe normalization |
| FamilyFlow API | Authorization, validation, business rules and state transitions |
| Scheduler / worker | Due occurrence generation, reminder dispatch and retry coordination |
| PostgreSQL | Authoritative persistent domain state |

n8n should orchestrate workflows rather than become the sole location of core business rules. AI output is untrusted input and must be validated by the application. The backend remains the source of truth.

### Proposed n8n workflows

- `message-handler`: validate inbound events and route supported intents.
- `voice-transcription`: optional voice-message processing.
- `task-create-update`: invoke authorized task operations.
- `reminder-dispatcher`: send scheduled notifications and report outcomes.
- `daily-briefing`: assemble and deliver a daily summary.
- `weekly-planning`: prepare an upcoming-week overview.
- `calendar-sync`: optional synchronization with external calendars.
- `error-handler`: capture failures and coordinate safe retries.

### Recurrence and scheduling

Use RFC 5545 RRULE as the proposed recurrence representation. Store the start date, IANA time zone and recurrence rule; distinguish task templates from individual occurrences. Handle daylight-saving changes, exceptions, completion, snoozing and schedule edits explicitly. Use persistent scheduling state and idempotency keys so retries do not produce duplicate notifications.

## Technology stack

The stack is a proposal, not a set of accepted architecture decisions.

| Layer | Proposed technology |
| --- | --- |
| Backend | Go |
| Frontend | React / Next.js |
| API contract | OpenAPI |
| Database | PostgreSQL |
| Schema migrations | Liquibase |
| Workflow automation | n8n |
| Messaging | WhatsApp Cloud API |
| AI integration | OpenAI API, behind an adapter |
| Source control | GitHub |
| CI/CD | GitHub Actions |
| Container registry | GitHub Container Registry (GHCR) |
| Local development | Docker Compose |
| Infrastructure as Code | OpenTofu |
| Container orchestration (later) | Kubernetes / K3s |
| Deployment packaging (later) | Helm |
| GitOps (later) | Argo CD |
| PostgreSQL operator (later) | CloudNativePG |
| Certificate management (later) | cert-manager |
| Ingress (candidate) | Traefik |
| Observability | OpenTelemetry, Prometheus |
| Event transport (optional) | NATS / CloudEvents |

The CNCF-oriented direction is intentional, but Kubernetes, GitOps and messaging infrastructure are not MVP prerequisites.

## API and domain model

### Proposed API surface

Use versioned REST endpoints and maintain an OpenAPI contract. The following routes are illustrative, not implemented.

| Method | Path | Purpose |
| --- | --- | --- |
| GET / POST | `/api/v1/tasks` | List or create tasks |
| GET / PATCH / DELETE | `/api/v1/tasks/{id}` | Read, update or remove a task |
| GET | `/api/v1/tasks/{id}/occurrences` | List scheduled occurrences |
| POST | `/api/v1/occurrences/{id}/complete` | Complete an occurrence |
| POST | `/api/v1/occurrences/{id}/snooze` | Postpone a reminder |
| GET / POST | `/api/v1/recipes` | List or create recipes |
| POST | `/api/v1/recipe-imports` | Request recipe extraction |
| GET | `/api/v1/recipe-imports/{id}` | Retrieve import status and result |
| GET / PATCH / DELETE | `/api/v1/recipes/{id}` | Manage a recipe |
| GET | `/api/v1/households/{id}/members` | List household members |

Use consistent error responses, pagination for collections, explicit authorization checks and idempotency for retryable mutations. The final API and authentication scheme require an ADR.

### Conceptual domain model

```mermaid
erDiagram
    HOUSEHOLD ||--o{ MEMBERSHIP : contains
    USER ||--o{ MEMBERSHIP : joins
    HOUSEHOLD ||--o{ TASK : owns
    TASK ||--o{ OCCURRENCE : generates
    OCCURRENCE ||--o{ REMINDER : schedules
    HOUSEHOLD ||--o{ RECIPE : owns
    RECIPE ||--o{ INGREDIENT : contains
```

Task assignments, time zones, recurrence rules, reminder delivery status and audit timestamps should be modeled explicitly. Household boundaries must be enforced server-side. The diagram is conceptual rather than a database migration specification.

## Repository structure

Proposed private monorepository layout:

```text
familyflow/
├── .github/
│   ├── workflows/
│   └── ISSUE_TEMPLATE/
├── apps/
│   └── web/
├── services/
│   └── backend/
│       ├── cmd/
│       │   ├── api/
│       │   └── worker/
│       └── internal/
│           ├── household/
│           ├── task/
│           ├── recurrence/
│           ├── recipe/
│           └── notification/
├── api/
│   └── openapi.yaml
├── database/
│   └── migrations/
├── workflows/
│   └── n8n/
├── infrastructure/
│   └── opentofu/
├── deploy/
│   └── helm/
├── docs/
│   ├── architecture/
│   ├── adr/
│   └── runbooks/
├── tests/
├── compose.yaml
├── .env.example
├── AGENTS.md
└── README.md
```

This layout is a starting point; directories should be introduced alongside working code rather than scaffolded unnecessarily.

## Development and delivery

GitHub is the intended engineering system of record. Notion can hold product discovery and knowledge; executable contracts, architecture decisions and deployment configuration should be version-controlled alongside code.

### Local development

Planned prerequisites: Git, Docker with Compose, Go and Node.js (versions to be pinned during implementation). The intended local environment includes PostgreSQL, the API, worker, n8n and the web application. External messaging and AI providers should be mockable so routine development does not require live credentials.

No verified installation or startup command exists yet. Once the Compose configuration and application code are available, document exact commands, environment variables, migrations and smoke tests here.

### GitHub workflow

1. Describe a user outcome and acceptance criteria in a GitHub Issue.
2. Prioritize it in GitHub Projects.
3. Implement a small, reviewable change on a feature branch, optionally with Codex.
4. Open a pull request linked to the issue.
5. Run automated checks and review security, behavior and documentation.
6. Merge after required checks pass and publish versioned artifacts where appropriate.

Use `AGENTS.md` to document repository conventions and expectations for coding agents. Never provide production secrets or unnecessary personal data to an agent.

### CI/CD quality gates

- Formatting, linting, compilation and unit tests.
- Integration tests against disposable PostgreSQL instances.
- OpenAPI validation and compatibility checks.
- Database migration validation.
- Dependency, secret and container vulnerability scanning.
- Container build and publication to GHCR after successful checks.
- Deployment smoke tests and rollback procedures when environments exist.

Use Dependabot for dependency updates and least-privilege GitHub Actions permissions. Pin external actions to reviewed immutable revisions where practical.

## Deployment strategy

Hosting is deliberately undecided. Hetzner, Cloudflare and free-tier alternatives have been discussed; none has been selected. Compare actual workload support, persistent storage, costs, privacy, backups and operational effort before choosing.

### Stage 1: minimal deployment

Use a small container-based environment with persistent PostgreSQL storage, HTTPS, secure configuration, backup and recovery. Docker Compose is the proposed starting point.

### Stage 2: cloud-native evolution

If operational needs or learning goals justify it, introduce K3s/Kubernetes, Helm and Argo CD. Use OpenTofu for infrastructure provisioning, cert-manager for certificates and CloudNativePG where operating PostgreSQL in Kubernetes is appropriate.

Keep the application portable and avoid coupling domain logic to a hosting provider. Cloudflare services may be useful at the edge, but their suitability for each persistent workload must be evaluated separately.

## Security and privacy

FamilyFlow may process sensitive household information. The following are design requirements, not claims about existing controls.

- Authenticate users and link WhatsApp identities to authorized household memberships.
- Enforce household-level authorization for every resource and operation.
- Verify messaging webhook signatures and deduplicate inbound events.
- Store secrets outside source control; use separate development and production credentials.
- Encrypt transport, restrict database access and protect backups.
- Minimize data sent to AI and messaging providers; document retention and deletion policies.
- Validate AI-generated intents against schemas and require confirmation for ambiguous or consequential changes.
- Treat imported webpages as untrusted content; protect URL fetching against SSRF, unsafe redirects, oversized responses and prompt injection.
- Respect notification preferences, quiet hours and applicable WhatsApp template and messaging rules.
- Avoid recording message contents, personal details or credentials in logs by default.
- Support data export and deletion as appropriate to the final privacy model.

Before any wider release, review applicable GDPR obligations, provider agreements, data processing locations and user consent requirements. No compliance certification is implied.

## Reliability and observability

Instrument the application with structured logs, metrics and distributed tracing where useful. Use correlation identifiers across inbound messages, API operations, scheduling and outbound delivery.

Proposed service indicators:

| Indicator | Measurement |
| --- | --- |
| Reminder timeliness | Delay between scheduled and actual dispatch |
| Delivery success | Provider-accepted notifications / attempted notifications |
| Duplicate rate | Duplicate deliveries / notification occurrences |
| API reliability | Successful valid requests / valid requests |
| Import success | Successfully normalized recipes / supported import attempts |
| Recovery | Verified backup restoration and recovery duration |

Provider acceptance is not equivalent to delivery or reading by a recipient. Track those states separately when available. Set numerical SLOs only after collecting baseline data. Use bounded retries, persistent delivery state and actionable alerts; verify backups through restoration tests.

## Testing strategy

| Level | Focus |
| --- | --- |
| Unit | Domain rules, recurrence, time zones, ingredient normalization |
| Integration | PostgreSQL persistence, migrations, authorization, scheduler |
| Contract | OpenAPI compatibility, webhook payloads, AI structured output |
| End-to-end | Task creation through reminder delivery and completion |
| Security | Cross-household access, webhook verification, SSRF, secret handling |
| Resilience | Duplicate events, provider failures, worker restarts, backup restoration |

Use synthetic test data and mock external providers by default. Include daylight-saving transitions, ambiguous dates, concurrent updates and retry behavior in scheduling tests.

## Roadmap

The following version mapping is a proposed planning baseline, not a committed release schedule.

| Version | Focus | Proposed outcome |
| --- | --- | --- |
| v0.1 | Foundation | Repository, API contract, local environment, CI and data model |
| v0.2 | Family Assistant MVP | WhatsApp task capture, recurrence, reminders and completion |
| v0.3 | Shared organization | Household membership, assignments, task overview and preferences |
| v0.4 | Planning | Daily briefing, weekly planning and optional calendar integration |
| v0.5 | Recipe Manager | URL import, normalized recipes, review and searchable collection |
| v0.6 | Product extensions | Evaluate meal planning and shopping lists |
| v0.9 | Operational readiness | Security review, observability, recovery and deployment hardening |
| v1.0 | Stable release | Validated family workflows, reliable operation and documented support |

### Proposed MVP acceptance criteria

- A household member can create a recurring task through WhatsApp.
- Ambiguous schedules are clarified before persistence.
- The task survives application and worker restarts.
- A due occurrence triggers a reminder without duplicate delivery during normal retries.
- The responsible person can complete or postpone the relevant occurrence.
- Unauthorized users cannot access another household's data.
- The end-to-end workflow is covered by automated tests.

## Open decisions

| Decision | Status |
| --- | --- |
| Exact MVP scope and first user journey | Open |
| Hosting provider and operating budget | Open |
| Authentication and WhatsApp identity linking | Open |
| API contract and database schema | Proposed |
| Scheduling implementation and delivery guarantees | Open |
| Recipe extraction and content retention policy | Open |
| AI provider abstraction and data minimization | Proposed |
| Kubernetes adoption and timing | Open |
| Repository visibility and licensing | Private repository preferred; license undecided |

Record significant decisions in ADRs with context, alternatives, decision, consequences and status. Revisit proposals when implementation evidence warrants it.

## Contributing and license

FamilyFlow is currently intended as a private family project. Contribution rules and licensing have not been finalized. No open-source license is implied by this README.

---

**FamilyFlow — technology should simplify family life, not become another responsibility.**
