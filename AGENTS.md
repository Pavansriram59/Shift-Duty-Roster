# CareRoster repository instructions

## Product and scope

Use [Phase 1 requirements](docs/product/requirements.md) and [MVP scope](docs/product/mvp-scope.md) as the product authority. CareRoster is a single-hospital nursing roster prototype. Prioritize explainable replacement eligibility and ranking, staff consent, and manager confirmation. Keep scheduling, leave, swaps, workload, notifications, audit history, and installable PWA behavior within MVP scope. Defer stretch work and exclude patient data, automatic assignment, emergency override, and compliance claims. Use synthetic data and the [prototype disclaimer](docs/product/problem-statement.md#prototype-disclaimer).

## Layout and code

| Path | Responsibility |
| --- | --- |
| `apps/web` | Angular standalone app, feature routes, and frontend tests |
| `apps/api` | FastAPI application, Alembic migrations, and backend tests |
| `infra` | Compose, networking, and deployment configuration |
| `scripts` | Repeatable checks, synthetic seed, and demo utilities |
| `tests/e2e` | Playwright scenarios across web, API, and PostgreSQL |
| `.github/workflows` | GitHub Actions validation |
| `docs/product`, `docs/architecture`, `docs/planning`, `docs/evidence` | Scope, technical decisions, delivery gates, and evidence |

- Use strict TypeScript and strict Angular templates. Organize by feature under `src/app/features`. Use standalone components, Signals for local and derived UI state, and RxJS for async streams. Release subscriptions on destroy. Use Tailwind and CDK where they simplify accessible behavior. Keep common UI and session/HTTP infrastructure small. Avoid unsafe casts and validate uncertain boundary data.
- Use typed Python 3.12, explicit Pydantic schemas and SQLAlchemy 2-style queries. Route handlers translate HTTP, services enforce permissions and coordinate transactions, domain functions decide scheduling rules, and persistence owns queries and mappings. Domain logic stays independent of FastAPI and SQLAlchemy. Keep ORM rows behind the service boundary and use one session per request.
- Review Alembic output and use named constraints. New revisions extend applied history. Test fresh upgrade and upgrade from the previous release on PostgreSQL. Review locks, data backfills and rollback or forward recovery before merging a destructive migration. Keep demo seeding separate.

## Authorization, safety and operations

- Authorize every read and write by actor, role, department and record. Managers see their departments. Staff see their own published duties, requests and offers, plus the minimal coworker fields for initiating a swap. Frontend guards are for navigation. Apply server-side object checks and test direct unauthorized requests.
- Use pre-provisioned accounts, hashed passwords, same-origin opaque sessions, secure HTTP-only cookies on HTTPS, and CSRF protection for mutations. Keep secrets in the environment and protected data out of caches, general logs, public artifacts, and evidence.
- Honor Phase 1 time, qualification, rest, coverage and ranking rules. Store UTC instants with an IANA hospital zone for local dates. Validate half-open intervals across weeks and departments. A reasoned shortage acknowledgement applies only to coverage gaps. Preserve published state across draft edits.
- Recheck permissions, eligibility and current state inside the write transaction. Serialize competing writes by roster, vacancy and affected staff as applicable. Commit assignment changes, notifications and audit together. Make retries safe, swaps atomic, and stale offers fail with an actionable explanation and current status.
- Return consistent error codes and safe user messages. Use structured logs with event name, request ID, outcome and duration. Exclude credentials, health details and request bodies. Access to audit records follows department permissions.
- Support keyboard access, labeled controls, visible focus and text status at 360 px and desktop widths. Cache only the public PWA shell. Disable writes offline and fetch fresh authenticated state on reconnect.

## Validation and phase completion

Run the applicable commands in the [validation contract](docs/planning/implementation-plan.md#validation-commands) after scaffolding provides them. Include PostgreSQL-backed migration and concurrency checks, focused unit tests, permission checks, and a relevant Playwright journey. Report skipped, failed and unrun checks explicitly.

For each phase, confirm scope and dependencies, implement a reviewable slice, validate against its acceptance criteria, and review the diff and risks. Resolve blocking findings and record deferred ones. Preserve unrelated edits and stage only the phase changes. Follow the [plan](docs/planning/implementation-plan.md) for phase gates.

## Mandatory evidence collection

Invoke `$codex-evidence-collector` after a phase completes and after each significant feature implementation, architecture decision, major debugging session, testing milestone, security or code review, deployment or automation activity. Skip isolated formatting changes unless they are part of a significant task. If collection is incomplete, report the missing information or environment limitation. [Collector instructions](.agents/skills/codex-evidence-collector/SKILL.md) · [Evidence index](docs/evidence/README.md)

1. Complete implementation.
2. Validate implementation against the acceptance criteria.
3. Run relevant tests and security checks.
4. Invoke `$codex-evidence-collector`.
5. Review the generated evidence for accuracy, privacy and scope.
6. Invoke `$git-commit-push` when Git actions are authorized. [Git skill](.agents/skills/git-commit-push/SKILL.md)
7. Commit the authorized changes and push only to the authorized destination when requested. Keep phase commits separate.
8. Report the actual commit SHA and push status when available.
