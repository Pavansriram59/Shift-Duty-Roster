# Requirement and evidence traceability

The checks below are release targets derived from Phase 1. Pending means execution evidence is unavailable. Replace it with a verified run, relevant assertion and commit SHA when available. See [requirements](../product/requirements.md) and [stories](../product/user-stories.md).

| Requirement and stories | Owning phase | Planned verification | Evidence |
| --- | --- | --- | --- |
| FR-01, NFR-01 · US-01 | Foundation, publication and replacement | HTTP object and department isolation, session/CSRF tests, staff sees published duties | Pending |
| FR-02–03 · US-02, US-03 | Scheduling setup | Qualification expiry, deactivation history, template snapshots and draft slot generation | Pending |
| FR-04 · US-03 | Publication and replacement | Half-open intervals, rest, overnight conflicts, shortage acknowledgement and stable published snapshots | Pending |
| FR-05 · US-04 and US-07 | Publication and replacement, requests | Absence and approved leave open vacancies, declined and pending requests preserve duties | Pending |
| FR-06 · US-05 | Publication and replacement | Eligibility exclusions, rank order, tie-break, incomplete history and zero eligible candidates | Pending |
| FR-07 · US-06 | Publication and replacement | Consent, expiry, concurrency across vacancies, retry deduplication and stale confirmation | Pending |
| FR-08 · US-08 | Requests, insights and PWA | Two-party consent, approval, conflict and atomic rollback | Pending |
| FR-09 · US-09 | Requests, insights and PWA | 28-day workload totals, exclusion of withdrawn assignments and incomplete history | Pending |
| FR-10 · US-03, US-04, US-06–US-09 | Publication and replacement, requests | Transactional audit and notifications, read permissions and unread state | Pending |
| NFR-02 | Foundation and release | Synthetic data review, log and artifact inspection, data minimization | Pending |
| NFR-03–04 · US-10 | Requests, insights and PWA | 360 px and desktop keyboard walkthrough, installation, offline cache and reconnect | Pending |
| NFR-05 | Release | 30 post-warm-up requests with 50 staff, two departments and four weeks of history | Pending |
| NFR-06 | Foundation through release | Clean-checkout runbook, seed, migration, integration and scripted demo smoke | Pending |

The [architecture review](../architecture/design-review.md) maps the design to every FR, NFR and story. The [design session](architecture-design-session.md) records contract, diagram and wireframe checks. Validated design commit `2ce47fdd3779c6d9a94e1fd304a40973e95d4da9`. Runtime evidence remains pending.

## Implementation and verification updates

Requirement-specific updates record the story, acceptance criterion, phase, implementation paths, related tests and observed results, session, Git references and implementation status. Requirements in the planning table above have pending runtime verification. Preserve planned checks and record observed verification here as it becomes available.

| Requirement ID | Story and acceptance criterion | Phase | Implementation | Tests and observed results | Session and Git | Status |
| --- | --- | --- | --- | --- | --- | --- |

## Competition evidence

The [judging criteria matrix](judging-criteria-matrix.md) carries current criterion-level evidence and gaps. The entries below preserve the original planning and design mapping.

| Judging criterion | Evidence to link | Status |
| --- | --- | --- |
| Lifecycle coverage · 30 | Product commit, architecture and phase log, testing, release and retrospective | Phase 1 and [Phase 2 planning](https://github.com/Pavansriram59/Shift-Duty-Roster/commit/fa9af6973102811b06c8a4a8dac281e6f95a2149) recorded. Implementation and release artifacts pending. |
| Codex capabilities · 25 | Observed tool use, changes, diagnosis and review with linked sessions | Planning and design sessions recorded. The [Git workflow session](git-workflow-session.md) records skill validation and design handoff. Implementation evidence pending. |
| Model discipline · 20 | User-confirmed settings, rationale and human review | Pending |
| Engineering craft · 15 | CI, authorization, migrations, concurrency and reproducible release | Pending |
| Problem value and originality · 10 | Explained replacement demo, consent, and measured rehearsal | Pending |
