# CareRoster four-week implementation plan

[Phase 1 scope](../product/mvp-scope.md) and [acceptance stories](../product/user-stories.md) govern delivery. The solo developer owns implementation and review. Record product-owner input when available and keep unvalidated hospital-policy assumptions visible. Week numbers follow implementation start. The product and engineering planning phases precede scaffolding.

| Week and phase | Dependencies and milestone | Acceptance criteria and review gate |
| --- | --- | --- |
| Week 1 · Foundation | Phase 1 product scope and Phase 2 engineering plan. Establish the monorepo, locked dependencies, local Compose stack, CI, database migrations, deterministic synthetic seed, secure sessions and department access. | Clean checkout starts with documented commands, initial Alembic upgrade succeeds and seed can be reapplied. Real HTTP permission tests cover unauthenticated, staff, manager and wrong-department access. Review session and CSRF behavior, dependency advisories, migration and CI before the foundation commit. |
| Week 1 · Scheduling setup | Foundation. Add department membership, qualification and availability editors, templates, weekly generation and draft assignment. | US-01 and US-02 scenarios execute where applicable. Draft routes keep staff from seeing unpublished duties. Test template snapshots, deactivation, qualifications, overnight intervals and cross-week rest. Review write paths and confirm rules match Phase 1 before the scheduling setup commit. |
| Week 2 · Publication and replacement | Scheduling setup. Deliver publish and coverage review, absence, eligibility and ranking, consent, manager confirmation, and transactional audit and notification writes. | Finish US-01 and US-03–US-06. Verify shortage acknowledgement and the seeded rank explanation. Demonstrate stale eligibility, empty candidates, one active offer, confirmation retries, competing vacancies and rollback. Review authorization and transaction boundaries before committing. End the week with the complete P0 workflow. |
| Week 3 · Requests, insights and PWA | Published rosters and transactional write services. Deliver leave, swaps, workload view, full notification inbox and audit views, responsive behavior and installable shell. | Finish US-07–US-10. Verify leave opens each affected future vacancy and flags drafts, swaps commit both duties together, partial history is labeled, and protected data stays out of offline caches. Review permissions, keyboard access and 360 px usability. Verify install, offline, reconnect and account switching on the production build before committing. |
| Week 4 · Release and evidence | All MVP phases. Freeze feature scope, fix release blockers, run complete acceptance in a clean checkout, and prepare the live demo or runnable tagged release. Reserve the final two days for fixes and submission. | Pass all P0 and P1 acceptance cases, including the PostgreSQL concurrency suite. Record the NFR-05 p95 using 30 post-warm-up runs on the 50-person dataset and rehearse the seeded demo under two minutes three consecutive times. Verify the disclaimer, sanitized Evidence Pack, repository guidance, release instructions and runnable artifact. Commit release work separately and tag only the verified commit. |

Review open high-impact risks weekly. If the week-two gate slips, stop stretch work and retain the P0 scope while updating dates for the remaining MVP. Use the tested runnable release if a hosted demo is unreliable.

## Phase workflow

1. Confirm the phase's dependencies, applicable FR/NFR and story IDs, acceptance checks, scope decisions and relevant risks. Record the actual prompt and any user-confirmed Codex settings.
2. Implement the scoped slice and its checks. Use independent review of the diff or a documented solo self-review. Ask the project owner to decide material product changes and record their decision if supplied.
3. Run the relevant local and CI checks. Record exact commands, environment, exit statuses, counts and skipped or unrun checks. Review the diff against scope and failure paths. Fix blocking findings and rerun affected checks. Document deferred findings with an owner.
4. Stage only reviewed phase files. Commit with a descriptive imperative message, separate from other phases. Confirm the resulting SHA and clean status for the slice, then add the SHA to the phase log and traceability in a separate evidence-only update when needed. Start dependent work only after the gate passes. Publish only when requested.

## Validation commands

These are commands to provide during scaffolding and use from the repository root. The planning phase verifies documentation and dependency resolution. Application commands are pending.

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the root lock for the web workspace and Playwright. |
| `npm run build --workspace apps/web` | Compile strict TypeScript and Angular templates and build the PWA. |
| `docker compose -f infra/compose.yml config --quiet` | Validate deployment configuration. |
| `docker compose -f infra/compose.yml up --build -d --wait` | Build and start the stack with readiness checks. |
| `docker compose -f infra/compose.yml run --rm api alembic upgrade head` | Apply migrations against the configured development database. Test fresh and prior-revision upgrades separately against disposable databases. |
| `docker compose -f infra/compose.yml run --rm api python -m pytest -q` | Run service and PostgreSQL integration tests with isolated test databases. Compose or its test profile builds the API test dependencies. |
| `npx playwright install --with-deps chromium` | Set up the matching Chromium build on supported CI runners. |
| `npx playwright test --config tests/e2e/playwright.config.ts` | Run tagged journeys against the ready, seeded stack. Start with acceptance cases for the current phase and run all for release. |
| `git diff --check` and `git diff --cached --check` | Check whitespace before staging and against the final staged diff. |

Provide a deterministic synthetic seed entry point and document reset, isolated test databases, and readiness order during foundation work. Use migration and seed jobs before app startup or an explicit documented startup sequence. Exercise the same lockfiles, database engine and build in CI and release.
