# Relational model

PostgreSQL stores the full scheduling decision. A roster identifies a department and local week. A revision owns its concrete shifts and slots. A slot with no current eligible assignment is a coverage gap. Coverage is computed from the required slots, so declining an offer cannot accidentally clear a shortage.

```mermaid
erDiagram
    ORGANIZATION ||--o{ DEPARTMENT : owns
    ORGANIZATION ||--o{ USER_ACCOUNT : authenticates
    ORGANIZATION ||--o{ POLICY : configures
    USER_ACCOUNT ||--o{ SESSION : starts
    USER_ACCOUNT ||--o| STAFF : identifies
    USER_ACCOUNT ||--o{ ACCESS_GRANT : holds
    DEPARTMENT ||--o{ ACCESS_GRANT : scopes
    ROLE ||--o{ ACCESS_GRANT : permits
    ROLE ||--o{ STAFF : classifies
    STAFF ||--o{ MEMBERSHIP : works_in
    DEPARTMENT ||--o{ MEMBERSHIP : admits
    STAFF ||--o{ STAFF_QUALIFICATION : holds
    QUALIFICATION ||--o{ STAFF_QUALIFICATION : attests
    DEPARTMENT ||--o{ TEMPLATE : defines
    TEMPLATE ||--|{ TEMPLATE_REQUIREMENT : requires
    TEMPLATE_REQUIREMENT ||--o{ TEMPLATE_TAG : needs
    QUALIFICATION ||--o{ TEMPLATE_TAG : identifies
    DEPARTMENT ||--o{ ROSTER : schedules
    ROSTER ||--o{ REVISION : versions
    REVISION ||--o{ SHIFT_INSTANCE : contains
    TEMPLATE ||--o{ SHIFT_INSTANCE : generated
    SHIFT_INSTANCE ||--|{ SLOT : requires
    SLOT ||--o{ SLOT_TAG : needs
    QUALIFICATION ||--o{ SLOT_TAG : identifies
    SLOT ||--o{ ASSIGNMENT : staffed_by
    STAFF ||--o{ ASSIGNMENT : works
    STAFF ||--o{ AVAILABILITY : blocks
    STAFF ||--o{ LEAVE_REQUEST : requests
    LEAVE_REQUEST ||--o| AVAILABILITY : authorizes
    ASSIGNMENT ||--o{ SWAP_REQUEST : offered_duty
    ASSIGNMENT ||--o{ SWAP_REQUEST : requested_duty
    SLOT ||--o{ REPLACEMENT_REQUEST : opens_for
    STAFF ||--o{ REPLACEMENT_REQUEST : receives
    POLICY ||--o{ REPLACEMENT_REQUEST : explains
    USER_ACCOUNT ||--o{ NOTIFICATION : receives
    USER_ACCOUNT ||--o{ AUDIT_LOG : acts
    USER_ACCOUNT ||--o{ COMMAND_RECEIPT : retries
```

### Identity, ownership and time

Use `organization.id` as the root UUID PK. Except for the junctions below, each tenant row has PK `(org_id, id)` with a stable UUID and a non-null FK to organization. Every tenant FK below includes `org_id`, even when only the local name is shown. Never infer organization from a supplied child ID. For junctions, the listed unique pair is the composite PK prefixed by `org_id`. Prefix every index and unique constraint below with `org_id` except the globally unique organization slug and session-token digest. Index referencing FK columns used for joins or restrictive deletes. Name constraints for stable error mapping.

Use `timestamptz` for every instant, UTC connections and RFC 3339 on the wire. Dates and time-of-day fields represent local calendar concepts only. Timed intervals use `[start,end)`, with a named check for `start < end`. Mutable aggregates carry an integer version starting at one and UTC creation/update timestamps. Child edits bump the containing aggregate version. Use check-constrained text for the states in the [workflow diagrams](state-machines.md). Fields denoted optional may be null. A null upper validity bound means ongoing.

### Directory and policy

| Relation | Fields, references and constraints | Ownership, indexes and lifecycle |
| --- | --- | --- |
| organization | id, unique normalized slug, display_name, valid IANA timezone, active flag | Root of isolation and write serialization. Lock timezone after generating the first roster. Seed another organization in isolation tests. |
| department | code, name, active | Unique code. An authorized manager edits their department. Archive if future work is resolved. Provision departments and initial grants together through setup. |
| user_account | normalized_login, password_hash, active | Unique login within organization. Disable login and revoke sessions on deactivation. Historical actors survive. |
| role / access_grant | role has unique (kind, code), kind access or staff_job. Grant junction (user_id, department_id, role_id), active | Constrain access role to manager or staff. A nursing job tag has no management permissions. Provision grants, recheck them on every object read/write. |
| session | user_id, globally unique token_digest, csrf_digest, expires_at, revoked_at optional | Index expiry. Opaque token stored only in secure cookie client-side. Revoke on logout, purge expired session rows. |
| staff | optional unique user_id, employee_code, display_name, job_role_id, employment_start, employment_end optional, active, home_department_id | Unique employee_code. User link required before self-service. Check role kind and home membership. Manager may edit shared profile/organization-wide attestations only with scope over all active memberships. Keep past assignment references. |
| membership | staff_id, department_id, valid_from, valid_until optional, active | Unique (staff_id,department_id,valid_from). Prevent overlapping effective terms per pair. Index (department_id,active,staff_id). Active membership covering the whole shift authorizes work there. |
| qualification | code, label, archived_at optional | Unique code. Organization catalog seeded for MVP. Archival prevents new tags. Existing slot requirements retain their identities. |
| staff_qualification | staff_id, qualification_id, attesting_user_id, valid_from, valid_until optional, revoked_at optional | Unique (staff_id,qualification_id,valid_from), index by staff/tag and dates. Manager-attested evidence. End validity on revocation and preserve earlier evidence. |
| policy | version_no, rule_version, rest_minutes, history_days, max_week_minutes optional, week_start, night_order, day_order, effective_at, created_by | Unique version_no and effective_at. Append an entire validated org configuration. Select latest effective row at decision time. Index effective_at. Demo values and bounded choices in [scheduling](scheduling.md). Capture policy FK on publication, offer and final decision. |

### Roster and coverage

| Relation | Fields, references and constraints | Ownership, indexes and lifecycle |
| --- | --- | --- |
| template | department_id, name, shift_kind (day/evening/night), local_start, local_end, end_day_offset (0 or 1), active | Unique active name in department. Validate a positive duration of at most one local day. Archive for future generation. |
| template_requirement / template_tag | requirement has template_id, label, ordinal, minimum_slots > 0. Unique (template_id,ordinal). Tag junction (requirement_id,qualification_id) | At least one requirement per active template. A general profile may have zero tags. Replace template children in one edit transaction. |
| roster | department_id, week_start_date, version | Unique (department_id,week_start_date), Monday local. Stable aggregate version tracks all writes, including draft changes. List by department/week. |
| revision | roster_id, number, status, optional base_live_revision_id and base_live_version, live_version, published_at/by and policy_id optional | Unique (roster_id,number). Partial unique per roster for each of draft and published. Same-roster composite FK for base revision. A draft can exist alongside a publication. live_version advances only for operational changes to that publication. |
| shift_instance | revision_id, template_id, lineage_id, copied name/kind, start_at, end_at, zone | Unique (revision_id,lineage_id). Validate department equals roster and template department. Unique generated (revision_id,template_id,local_start_date), persist local start date. Index revision/start and interval lookups. |
| slot (instantiated staffing requirement) / slot_tag | slot has shift_id, lineage_id, profile_label, ordinal > 0. Unique (shift_id,ordinal) and (shift_id,lineage_id). Tag junction (slot_id,qualification_id) | Expand minimum N into N distinct required slots. Copy tag IDs and labels into the snapshot. A charge-qualified nurse fills at most one slot per shift. |
| assignment | slot_id, staff_id, created_by, status assigned/withdrawn, assigned_at, withdrawn_at and withdrawal_code optional | Partial unique (slot_id) where assigned. Index (staff_id,status,slot_id). Current duties join only published revisions and assigned rows. Withdraw with actor/time, retain original. Use same-staff interval queries across departments. |

Revision lineage IDs survive cloning, while concrete row IDs differ. Generate a first draft or clone the publication then add selected template occurrences. Duplicate generation is rejected by the occurrence key. Replace a live revision only if the draft's base revision and live version still match. Compare all already-started duties including their slots and assignees by lineage and require equality to preserve history. On republish verify that each open future live slot keeps its lineage, interval, tags and vacant status. Operational replacement must finish on the publication before a new draft can carry the assignee. Read analytics only from the current publication for each week. Republish supersedes old physical assignments and expires/stales open requests against their old IDs, with notification. Delete/recreate a stale draft from the current publication for the MVP. Draft-only actions never push a staff notification.

### Requests and evidence

| Relation | Fields, references and constraints | Ownership, indexes and lifecycle |
| --- | --- | --- |
| availability | staff_id, start_at, end_at, source (declared/leave/absence), optional leave_request_id or absent_assignment_id, created_by, revoked_at optional | Negative intervals are explicit blocks. Enforce source/FK consistency and same staff as linked request or assignment. Unique linked leave/absence ID when present. Index active staff intervals. Revoke only a manager-declared block via directory editor. |
| leave_request | staff_id, review_department_id, kind (leave/unavailability), start_at, end_at, state, submitted_at, decided_by/at optional | Review department captured from home department at submission. Index (review_department_id,state,submitted_at,id) and staff/time. No medical reason field. One approved request yields one availability row. |
| swap_request | from_assignment_id, to_assignment_id, proposer_staff_id, peer_staff_id, department_id, state, consented_at, decided_at/by optional, expires_at | Different assignments and staff, same department, both current future published at submission. Validate both assignment-owner pairs. Index peer/state and department/state. Expire at the earliest start. |
| replacement_request | slot_id, candidate_staff_id, offered_by, policy_id, state, expires_at, rank_snapshot, selection_reason_code optional, accepted_at, decided_at/by, decision_policy_id optional | Partial unique on slot_id for offered or accepted. Index candidate/state and state/expiry. Snapshot stores rank, ordered keys, observed inputs, history coverage, window and evaluation instant. Verify slot still open at confirmation. Each re-offer creates a new row. |
| notification | recipient_user_id, event_id, kind, target_type/id, created_at, read_at optional | Unique (recipient_user_id,event_id,kind). Index recipient/created_at/id and unread subset. Service allowlists destination type and reauthorizes deep link. |
| audit_log | actor_user_id optional for system expiry, actor_kind, event_id, department_id optional, action, target_type/id, safe before/after fields, reason_code optional, occurred_at, policy_id optional | Append only. Unique (event_id,department_id,action,target_type,target_id) with NULLS NOT DISTINCT. Index department/occurred_at/id. One department-scoped event per affected department for multi-department changes. Org-only administration records stay outside manager feeds. |
| command_receipt | actor_user_id, key, route_and_payload_hash, result_status, safe_result, event_id, created_at | Unique (actor_user_id,key). Retain receipts through demo reset. Recheck access before any replay. Same business transaction as the recorded outcome. |

Target type/id in audit and notifications is a deliberate logical reference. A service allowlist validates the target in the same organization, and the audit snapshot remains legible when a draft disappears. Other references use relational FKs. For eligibility and leave previews, combine indexes on staff/status, shift interval (GiST on the half-open timestamp range as history grows), and revision/status. A home-department review may trigger system withdrawals elsewhere. Limit the approver's preview to permitted details and a count of additional affected duties. Other supervisors see only the vacancy in their department.

### Deletion and changes to eligibility

Default tenant and history FKs use ON DELETE RESTRICT. Archive catalogs, disable accounts, end memberships, withdraw assignments and retain decided requests. Only unpublished, unreferenced draft descendants and replaceable template children cascade on explicit discard or parent edit. Published or superseded revisions are retained. Audit and notification records have independent retention. Organization-wide synthetic reset belongs to demo tooling. Real retention periods require a separate privacy decision.

Directory edits reconcile effective-dated memberships and attestations. Removing an existing entry closes its effective term and records the change in audit. Re-evaluate affected duties within the same transaction.

Under the organization lock, re-evaluate future affected published duties after a qualification, membership, employment, availability or policy change. Past-duty coverage is evaluated against evidence applicable at the time and retained decision snapshots. Capture policy version and eligibility-at-commit in the assignment audit. A newly invalid future assignee is withdrawn, the slot becomes vacant and the affected staff and managers are notified. Recompute affected draft conflicts and coverage on read and before publication. An in-progress duty keeps its actual assignment history and displays a qualified-coverage warning for supervisor follow-up. New policy activation is an explicit setup transaction at effective time in the MVP. Exclude retroactive policy changes. This avoids silently changing committed schedules when the clock passes a future policy date.
