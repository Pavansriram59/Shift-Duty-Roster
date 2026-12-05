# Architecture decision records

ADR-01 through ADR-06 are selected for the prototype design. Product and workflow validation with hospital stakeholders is pending. Decisions use the [Phase 1 scope](../../product/mvp-scope.md), [requirements](../../product/requirements.md) and [engineering baseline](../engineering-baseline.md).

## ADR-01 · Same-origin modular monolith

**Context.** One developer has four weeks. A confirmation needs a single consistent roster, request, audit and notification outcome.

**Decision.** Use Angular standalone features, FastAPI use cases and PostgreSQL under one origin. Keep rule evaluation in an import-independent Python module. Use one synchronous session per request and in-app notifications in the committing transaction.

**Trade-off.** Independent scheduling services, workers and a message bus would add delivery failures and deployment work to the central demo. A single database couples release and migration cadence, but gives the developer one recovery boundary. Reconsider asynchronous delivery when an external notification channel has a delivery guarantee of its own.

## ADR-02 · Organization-scoped identities and department authority

**Context.** The demo has one hospital and multiple departments. A nurse may be committed elsewhere and managers have narrower visibility than the rule engine.

**Decision.** Bind the session to an organization. Enforce tenant-prefixed FKs and scope every persistence entry point. Use department grants for management and record-specific consent for staff. Let scheduling inspect all of the person's duties internally and redact other wards' details.

**Trade-off.** Composite references add columns and test fixtures. They reject cross-organization writes at the database boundary. Read isolation still depends on the service and repository queries. Test with two organizations and an out-of-scope department. Database-per-tenant and PostgreSQL RLS can be revisited before expanding tenancy beyond the prototype.

## ADR-03 · Revision snapshots and distinct required slots

**Context.** Editing a template or draft must preserve the nurse's published view. A charge vacancy can coexist with a covered general slot on the same shift.

**Decision.** Materialize each required slot with copied qualifications. Keep one draft and one current publication per roster. Preserve superseded versions. Apply live changes to the publication with a version bump and an append-only event. Reject a stale draft base before publication.

**Trade-off.** Snapshotting duplicates bounded weekly rows and a republish can make an old request stale. Stable lineage IDs allow history comparison; explicit re-offer restores consent against the new duty identity. Event sourcing and automatic three-way merging would cost more to implement and explain. Revisit revision reuse if republishing becomes frequent.

## ADR-04 · Serialized scheduling writes per organization

**Context.** A lock on a single vacancy cannot prevent two supervisors from assigning the same nurse to different duties. A leave approval can touch multiple weeks.

**Decision.** Acquire the organization row lock before reading mutable inputs for every scheduling or authorization write. Reload the projection and validate the version, consent and hard rules. Commit the outcome, notification, receipt and audit together. Use optimistic versions and scoped retry keys for the client.

**Trade-off.** Concurrent reads remain available. Writes in different wards of one hospital queue briefly. This buys a simple ordering invariant at two-department demo scale. Measure lock waits under representative writes before introducing a stable multi-lock order by roster, vacancy and staff. Exercise two real PostgreSQL connections at the week-two gate.

## ADR-05 · Versioned policy and explainable human decisions

**Context.** Phase 1 defines fictional rest and history fixtures, deterministic ranking and consent. Local employment agreements and safe staffing minima have not been validated.

**Decision.** Separate hard checks from the lexicographic ranking. Persist policy version, ranking inputs and the supervisor's selection reason. Keep workload caps optional and versioned. Label incomplete history. Recheck safety and consent at confirmation. Use organization setup to configure the demo; a policy editor and advanced ranking are stretch work.

**Trade-off.** A stable UUID can repeatedly win an exact tie. Report the tie-break and leave the supervisor an explained choice among eligible people. History has no FTE or external-work adjustment. A scoring optimizer could hide those assumptions. Revisit the policy only with a new rule version, stakeholder review and fixtures.

## ADR-06 · Public-shell PWA with online decisions

**Context.** A phone may be shared or disconnected mid-offer. A locally cached accepted offer could be stale when the nurse returns.

**Decision.** Cache installable public assets only. Keep protected data in memory, clear it on account or network transitions, and fetch current session and records on reconnect. Use HTTP-only opaque sessions, explicit CSRF tokens and same-origin transport. Show the deadline and distinct acceptance/confirmation states.

**Trade-off.** Staff need connectivity to see duties and respond. This avoids exposing a previous user's roster or reconciling offline consent. Revisit only if approved device, identity, privacy and conflict-resolution requirements change.
