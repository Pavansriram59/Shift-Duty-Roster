# CareRoster system architecture

**Decision for the four-week prototype.** Serve a same-origin Angular PWA and one FastAPI application backed by PostgreSQL. A supervisor can trace a Friday night vacancy from the missing qualification through candidate ranking, staff consent and the final roster change in one database transaction at confirmation. The organization is the data boundary, the department is the manager's authority boundary, and the published assignment is the source of scheduled work.

| Design artifact | Question it answers |
| --- | --- |
| [Data model and ER diagram](data-model.md) | Which rows own slots, permissions, history and decisions? |
| [Scheduling rules](scheduling.md) | Who can work the entire duty and why does one candidate rank first? |
| [State machines](state-machines.md) | Which actor can move a request forward and what commits with it? |
| [HTTP contract](api-contract.md) and [OpenAPI](openapi.yaml) | What can a client read, send, retry and disclose? |
| [Routes and interactions](../design/screens.md) and [responsive wireframes](../design/wireframes.html) | What can the manager and nurse see and do at desktop and phone widths? |
| [Decision records](adr/decisions.md) and [design review](design-review.md) | Which trade-offs fit the month and how will failures be verified? |

The [product requirements](../product/requirements.md), [scope](../product/mvp-scope.md), [stories](../product/user-stories.md), [engineering baseline](engineering-baseline.md) and [implementation gates](../planning/implementation-plan.md) govern this design. The synthetic single-hospital demonstration is the release target. Organization keys and permissions already apply with one organization.

## Deployment

```mermaid
flowchart LR
    M[Supervisor browser] --> HTTPS[Same-origin HTTPS entry]
    S[Nurse phone or installed PWA] --> HTTPS
    HTTPS -->|Public shell and assets| Web[Angular standalone application]
    HTTPS -->|/api/v1 with session cookie| API[FastAPI modular monolith]
    API -->|One unit of work| PG[(PostgreSQL 17)]
    Seed[Synthetic seed and Alembic] --> PG
```

Use Compose for the runnable release. Run migrations before the API becomes ready. The web service serves static assets and proxies the API. Only the public shell goes into the service worker cache. Protected data lives in the tab's memory with no-store responses. After logout, account change, session expiry or offline transition, clear protected views. Reconnect requires a fresh session check and current reads before enabling writes.

## Inside the API

```mermaid
flowchart TD
    Router[Versioned FastAPI routers] --> DTO[Pydantic request and response schemas]
    Router --> Auth[Session and CSRF adapter]
    Router --> Service[Use case services and object authorization]
    Service --> Rules[Pure eligibility, coverage and ranking]
    Rules --> Types[Domain types and reason codes]
    Service --> Repo[Persistence queries and unit of work]
    Repo --> Rows[SQLAlchemy mappings and PostgreSQL]
```

| Planned location | Responsibility and boundary |
| --- | --- |
| `apps/api/app/api/v1`, `app/schemas` | Thin synchronous HTTP handlers. Parse, validate, call one service and map a typed result or error. Schemas define field allowlists and separate staff and manager projections. |
| `app/auth` | Argon2 password verification, opaque session rotation and expiry, CSRF and actor resolution. Resolve current capabilities on the server. |
| `app/services` | Directory, roster, requests, replacement and inbox use cases. Decide record access, own the transaction and orchestrate pure checks. Use shared publish/withdraw/assign primitives for all roster changes. |
| `app/domain`, `app/domain/scheduling` | Typed values for intervals, slots, candidate evidence, policy and decisions. Pure functions accept a complete snapshot and explicit instant. No HTTP, database, process clock or Angular imports. |
| `app/persistence`, `apps/api/alembic` | ORM models, tenant-scoped projections, batch snapshot queries, named constraints and migrations. One session per request. Commit only at the use case boundary. |
| `apps/api/tests/{unit,integration}` | Python fixtures call the rules directly. HTTP and PostgreSQL tests exercise authorization, snapshot replacement, concurrency and fault rollback with independent connections. |
| `apps/web/src/app/{core,features,shared}` | Core owns the session and HTTP error handling. Strict standalone routes own feature clients and screens. Signals hold derived view state, RxJS cancels obsolete reads. CDK manages dialogs and focus. |
| `tests/e2e`, `infra`, `scripts` | Playwright checks the two-session journey, Compose runs the baseline stack, scripts seed fictional repeatable history. |

## One write boundary

```mermaid
sequenceDiagram
    actor Nurse
    actor Manager
    participant API as Request service
    participant DB as PostgreSQL
    participant Rules as Pure scheduling rules
    Nurse->>API: Accept own active offer
    API->>DB: Commit accepted state and manager notification
    Manager->>API: Confirm accepted offer with version and key
    API->>DB: Lock organization row and reread scope, offer, slot, policy and duties
    API->>Rules: Evaluate candidate on current schedule
    alt Eligible, consent current and slot open
        API->>DB: Insert assignment, bump live version, finalize offer, audit, notify and receipt
        DB-->>API: Commit succeeds
        API-->>Manager: Confirmed duty and coverage available on refresh
    else Domain state changed
        API->>DB: Record stale outcome when applicable, audit and notify
        API-->>Manager: Conflict, current status and permitted reasons
    end
```

Use PostgreSQL READ COMMITTED. Every scheduling, permission, organization configuration and workflow mutation first obtains the same organization row lock inside its transaction. Under that lock reload session/role/scope, then the request and its dependencies. This serializes writes to all affected staff, slots and rosters, including across departments, and avoids races on an initially empty slot. Only session/inbox operations unrelated to eligibility use narrower row locks. A multi-query recommendation or impact preview uses one read-only repeatable-read snapshot. Bound lock waits and transaction length. Return a retryable busy response on transaction timeout. Compute outside locks only for previews.

Write audit entries, recipient-specific notifications, revision increments and the command receipt before commit. Unhandled failures roll everything back. A domain outcome such as an expired consent can itself commit a terminal decision and receipt with a conflict response. A stale client version produces a conflict without applying the requested decision. See the [contract](api-contract.md) for replay behavior.

## Operational boundaries

Pre-provision synthetic accounts. Resolve a normalized organization slug at login and bind the session to that organization. Validate session, CSRF, role, department and object on direct API requests. Scope queries before pagination or counting. Managers receive only their department's records. The engine can consult other departments internally for a conflict and return a generic reason. Audit and inbox reads use dedicated projections. Keep credentials, session tokens, request bodies and personal details out of logs. Log request ID, event name, outcome and duration. Show the [prototype disclaimer](../product/problem-statement.md#prototype-disclaimer) at entry.

Build the week-one directory and draft on these boundaries. Use the same rules for the week-two absence-to-confirmation path and the week-three leave and swap paths. Week four is reserved for verification and release. At demo scale the principal cost is loading history, so fetch candidates, credentials, blocks and published duties in batches using the tenant and time indexes. Measure the seeded ranking target before introducing a cache or worker.
