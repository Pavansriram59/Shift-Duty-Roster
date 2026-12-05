# Engineering baseline

The [system architecture](system-architecture.md) links the schema, HTTP contract, scheduling rules, workflow diagrams, decision records and interface designs.

## Deployment and boundaries

Deploy the Angular PWA and FastAPI under one origin, with API routes under `/api/v1` and PostgreSQL on the internal network. Compose runs these components for development and the runnable release. The API is the source of truth for role and record access, current roster state, and eligibility decisions.

Use Angular feature routes for roster, staffing, requests, replacement, and workload. Keep HTTP clients and response types adjacent to their features. Put auth, session and request handling in shared infrastructure. Use route-level loading and error states with actionable retry cues. Keep protected responses `Cache-Control: no-store` and out of service-worker data groups.

Organize `apps/api/app` into `api`, `services`, `domain`, and `persistence`. Use dependency injection at the application boundary. Use synchronous SQLAlchemy sessions with synchronous handlers for database-backed routes. Publish a versioned OpenAPI contract. Use a consistent error envelope containing code, message, request ID and safe details. Return 401 for missing or expired sessions, 403 for denied operations known to the caller, 404 for inaccessible records whose existence is private, 409 for stale or competing state, and 422 for invalid input.

Use Argon2 password hashing and server-side, revocable sessions with hashed opaque tokens, expiry and rotation at sign-in. Enforce CSRF protection, HTTPS and per-record permissions. Keep demo credentials synthetic and environment supplied. Demonstrate sign-out and account switching without protected data leakage.

## Scheduling consistency

Use PostgreSQL constraints for identity, references, valid intervals and uniqueness of the active offer per vacancy. Preserve published versions and audit operational changes. Give roster mutations a single service-owned transaction. Adopt a consistent lock ordering and require all operations that can affect eligibility to participate, including membership, qualification, leave and availability changes. Serialize by affected staff across department boundaries as well as changed roster records or vacancy. Reread current inputs under lock. Use version checks to detect stale commands and distinct database identities or uniqueness constraints to deduplicate decisions and events. Test races involving one vacancy and separate vacancies competing for the same person with independent connections.

Keep eligibility pure over an explicit snapshot and timestamp. Keep ranking separate from eligibility and use the 28-day Phase 1 inputs and stable tie-break. Record the policy version and explanations at offer time. Revalidate at confirmation. Record audit and in-app notification rows in the transaction. Test rollback with simulated write failures and keep the vacancy visible on stale eligibility.

## Stable dependency baseline

Use the following exact application pins and runtime targets when scaffolding. Framework packages listed on one row share the listed version. Record transitive resolution in `package-lock.json` and a hash-pinned Python lock. Build from those locks in CI and Compose. Review current advisories and pin container digests and Actions commit SHAs in the foundation phase.

| Component | Selected version |
| --- | --- |
| Node.js and npm | 24.22.3 and 11.19.1 |
| Angular framework | 21.2.27 for core, common, compiler, compiler-cli, forms, router, platform-browser and service-worker |
| Angular tooling and PWA schematic | CLI, build and `@angular/pwa` 21.2.32 |
| Angular CDK | 21.2.14 when used |
| TypeScript, RxJS, tslib | 5.9.3, 7.8.2, 2.8.1 |
| Tailwind CSS, Tailwind PostCSS plugin, PostCSS | 4.1.18, 4.1.18, 8.5.34 |
| Playwright | `@playwright/test` 1.58.2 with its matching Chromium revision |
| Python and pip | 3.12.14 and 26.2.2 |
| FastAPI, Pydantic and Uvicorn | 0.165.1, 2.14.4, 0.55.0 |
| SQLAlchemy, Alembic and Psycopg | 2.1.9, 1.20.1, `psycopg[binary]` 3.3.9 |
| Authentication | `pwdlib[argon2]` 0.4.2 |
| Backend tests | pytest 9.2.0 and HTTPX 0.29.0 |
| PostgreSQL | 17.12. Pin the image digest at the foundation gate. |
| Docker Compose | 2.40.3 reference CLI |
| GitHub Actions | GitHub-hosted Ubuntu 24.04 runner and official checkout/setup actions. Verify stable revisions and pin SHAs in the foundation phase. |

Use Angular's built-in zoneless mode and keep the PWA schematic as a setup tool. Angular Build declares TypeScript 5.9 support and the selected PWA schematic requires CLI 21.2.32 or compatible. Angular CDK accepts Angular 21 and RxJS 7.8. Keep browser tests on the application and service-worker build used for the release. Use Python's standard libraries where practical and avoid adding a state store, background queue or extra service until a requirement justifies it.

Registry sources and release documentation. [npm registry](https://registry.npmjs.org/) · [PyPI](https://pypi.org/) · [Angular version compatibility](https://angular.dev/reference/versions) · [PostgreSQL image release metadata](https://github.com/docker-library/postgres/blob/master/versions.json)
