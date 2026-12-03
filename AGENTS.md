# FamilyFlow — Agent instructions

## Mission
Reduce mental load, not add administrative work. Read README.md and the assigned issue before implementing. The project is pre-MVP; proposed technologies are not finalized ADRs.

## Architecture
- Prefer a Go modular monolith with explicit household, task, recurrence, notification and recipe boundaries.
- OpenAPI is the API contract; update it alongside behavior. PostgreSQL is authoritative. Use versioned migrations (Liquibase proposed).
- n8n orchestrates integrations; domain rules and authorization belong in the backend.
- Treat AI outputs and external content as untrusted. Validate structured intents and confirm ambiguous mutations.
- Start with Docker Compose; defer Kubernetes, Helm, Argo CD and event brokers until justified. Record consequential decisions in docs/adr.
- Keep provider adapters replaceable; do not select hosting or paid services without owner approval.

## Implementation
- Follow the issue's acceptance criteria. Keep changes small, focused and reviewable.
- Go: idiomatic packages, explicit errors, context propagation, gofmt, table-driven tests where useful. Avoid premature abstractions.
- Web: typed React components, accessible controls, explicit loading/error states.
- Enforce household membership on every resource operation; deny by default.
- Store recurrence timezone and rules explicitly; distinguish templates from occurrences. Test DST, retries and concurrent updates.
- Persist dispatch state; use idempotency and bounded retries. Do not promise exactly-once external delivery.
- Never commit secrets, real household data or production credentials. This repository is public.
- Verify webhook signatures, reject replay/duplicates, minimize data sent to providers. Protect URL imports against SSRF, unsafe redirects, oversized payloads and prompt injection.
- Use synthetic fixtures and mocked providers; no live provider calls in routine tests.

## Quality gates
Run applicable formatting, lint, build, unit, integration, contract and migration checks. Use disposable PostgreSQL for integration tests. Add regression tests for fixes. Report actual commands and outcomes; do not claim tests passed if not run. If commands do not exist yet, document that limitation rather than inventing them.
Use least-privilege CI permissions and reviewed pinned actions. Avoid logging personal data. Add useful structured logs, metrics and correlation IDs without exposing secrets.

## Delivery
- All repository changes (code, documentation, diagrams, ADRs, infrastructure, configuration, workflows and generated artifacts) MUST use a dedicated feature branch from main and a pull request targeting main.
- Direct writes to main are prohibited without exception, including trivial fixes. Never bypass branch protection, force-push main, merge pull requests or enable auto-merge. The repository owner alone reviews and merges changes.
- Use descriptive branch names such as feature/7-recurring-task-scheduling, docs/architecture-diagrams or fix/issue-description. Link the relevant issue when available.
- Open a reviewable PR with scope, rationale, testing evidence, limitations and a review checklist. Address requested changes on the same branch; request renewed review after changes. Do not treat automated checks as human approval.
- Update documentation and ADRs with changes. Keep README implementation status accurate.
- Do not silently expand scope, add dependencies or alter public contracts; explain trade-offs.
- Before completing, summarize changes, tests, limitations and unresolved decisions.
