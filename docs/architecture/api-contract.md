# CareRoster HTTP contract · v1

The [OpenAPI 3.0 contract](openapi.yaml) defines each method, path, parameter, request body, success schema and error envelope. Mount it under `/api/v1`. Strict Pydantic input schemas reject unknown fields. Response serializers project only fields allowed for the current actor. The [workflow diagrams](state-machines.md) define command guards and side effects.

## Route families and authority

| Client task | Resources | Server authorization and result |
| --- | --- | --- |
| Sign in, restore, sign out | `/session` | Organization slug, login and password choose a pre-provisioned account. Rotate session and CSRF secrets. Return only the caller's capabilities and current organization. |
| Maintain directory | `/departments`, department `/catalog`, `/staff`, `/membership`, `/availability`, `/templates` | Managed departments only for management projections. Staff may read basic metadata for their own departments. A multi-department profile read filters other memberships and hides shared-profile editing unless the manager controls all affected departments. |
| Set up a week | `/rosters`, `/rosters/drafts`, `/revisions/{id}`, `/slots/{id}/assignment` | Managers generate selected local dates and edit draft assignments. A revision read returns its bounded weekly grid, coverage and per-slot conflicts. |
| Publish and correct | revision `/publish`, assignment `/absence`, `/coverage` | Manager for the duty's department. Assignment and absence use the owning roster's version. Coverage is qualified-filled/required and counts invalid occupied slots as missing. |
| Cover a vacancy | slot `/recommendations` and `/offers`, `/offers/{id}/{action}` | Manager reads rank and exclusions or sends an offer. The candidate can read their offer without the manager-only ranking snapshot. The candidate accepts/declines. The manager confirms, cancels or creates another offer after terminal state. |
| Staff self-service | `/me/duties`, `/me/swap-options`, `/leave-requests`, `/swaps` | Derive the staff ID from the session. Only own live duties and own/participating requests. Swap-options requires an owned future assignment and returns minimal same-department duty and peer identifiers. |
| Review decisions | request detail, leave `/impact`, request action routes | Scope each decision to its designated review department. A peer may consent to a swap and only an independent supervisor may approve. |
| Inspect fairness and policy | `/workload`, `/scheduling-policy` | Department manager. Workload asOfDate is the exclusive local end of the window. Policy is read-only in the manager interface. |
| Inbox and history | `/notifications`, notification `/read`, `/audit` | Inbox recipient only. Audit manager scope is checked per event department. Resolve every notification deep link with fresh access checks. |

Directory provisioning creates organizations, departments, credentials, access grants, stable catalog items and versioned policies through setup. Managers can edit/archive their department, maintain its roster of nurses and attest qualifications. Department archival requires resolution of active memberships, open requests and future scheduled work. A manager posting an org-wide declared unavailability block also needs shared-profile edit authority. Leave approval has a separate scope. The home department approves the staff member's own request, and the service performs mandatory withdrawals elsewhere without granting that manager access to the other department's roster.

### Session and input rules

Use a random opaque `__Host-careroster` cookie with Path=/, Secure, HttpOnly and SameSite=Lax on HTTPS. Store only a digest and expiry server-side. Same-origin check at login and CSRF token plus trusted origin on all authenticated mutations including logout. Protected responses and errors use `Cache-Control: no-store`. Sessions are revocable, and permission changes apply on the next request. Return generic sign-in failures. The client cannot select another tenant by adding an organization ID, header or filter.

Use UUIDs for IDs, offset-bearing RFC 3339 for concrete instants and ISO dates for week/date inputs. Time ranges use inclusive start and exclusive end. Require start earlier than end and minute precision for scheduling intervals. Template time is local HH:mm. Validate selected dates inside the requested Monday week, tag uniqueness, active references, positive minima and date coverage. Return field paths for individual rows. Bounded operational reads return the complete selected week or the department's candidate pool. Limit generation to seven selected dates per template per week and reject duplicates. Displayed times include the organization's zone and an end date for an overnight duty.

### Filtering and pagination

Collections return `{items, nextCursor?}`; absence of the cursor ends the list. Default limit 25, maximum 100. Allowlist query fields in OpenAPI. An omitted department filter means only accessible departments. Duty and availability filters include any intersecting interval. Queue state, week, department, unread and active filters combine with AND. Reject reversed ranges, invalid state values, unsupported filters and malformed cursors with 422. Scope and filter **before** counting or paging. No unscoped total counts.

Use keyset pagination with (created_at DESC, id DESC) for requests, inbox and audit. Audit uses occurred_at. Use (start_at ASC, id ASC) for duties, coverage and swap options, (week_start_date DESC, id ASC) for rosters and (id ASC) for directory, templates, availability and workload. Bind an opaque signed cursor to actor, tenant, effective scope, filters and sort key. Reauthorize every page. A changed filter or scope requires a fresh cursor. Live queues may change between pages; refresh from page one after a decision. The fixed-week roster and recommendations return an aggregate snapshot with a version.

### Versioning, retries and errors

Version-bearing responses include an ETag. Send the quoted `If-Match` version from the representation the action edits. Slot assignment, absence, recommendations, draft generation within a week, publication and draft deletion use the **roster aggregate** version. Request decisions use the request version. A block creation and membership edit use the staff version. Standalone resource updates use their own version. Opening a draft on an existing week requires `baseRosterVersion` in the body. First creation requires the week to remain empty. A recommendation context token binds the slot, observed vacancy/roster, hard eligibility and ranking inputs, policy and viewer to a digest that can be recomputed under lock. Leave impact uses an analogous digest over the entire affected assignment set. Exclude incidental read timestamps from both digests.

Send a UUID `Idempotency-Key` on business mutations. Under the write lock, check current authorization, then check the receipt **before** evaluating the old version or action preconditions. Same key, route, object, body and precondition replays the stored status and safe response; a different payload yields `KEY_REUSED`. Replaying a historical result cannot grant new access or imply that it is current. Limit replay projections to currently authorized records, else return 404. Independent concurrent clicks with different keys compete on version/state, yielding at most one successful decision. Retry a network timeout with the original key; refresh and use a new key for an intentional revised command.

| Status | Representative codes | Client behavior |
| --- | --- | --- |
| 200 / 201 / 204 | Read or committed change / resource created / successful empty response | Replace local state with the returned representation, or refetch its aggregate. |
| 401 / 403 / 404 | SESSION_EXPIRED / FORBIDDEN or CSRF_FAILED / NOT_FOUND | Clear expired session, disable forbidden action, or show a private unavailable view. |
| 409 | VERSION_CONFLICT, IMPACT_CHANGED, RANKING_CHANGED, HARD_CONFLICT, SHORTAGE_ACK_REQUIRED, OFFER_ACTIVE, OFFER_STALE, DUTY_STARTED, INVALID_STATE, KEY_REUSED | Show current permitted status, details and refresh action. Keep typed form values where appropriate. |
| 422 | VALIDATION_ERROR, LOCAL_TIME_INVALID, WEEK_START_INVALID, PRECONDITION_REQUIRED, INVALID_CURSOR | Field paths and safe text. Focus the error summary and link to the invalid control. |
| 503 | WRITE_BUSY | Let the user retry the identical command with the same key. |

**Example · staff acceptance.** After the nurse receives offer version 1, the client sends `POST /api/v1/offers/{requestId}/accept` with the session cookie, CSRF token, retry UUID and `If-Match: "1"`. Empty body. A 200 Offer has state `accepted` and version 2. The manager still sees one open slot.

**Example · stale confirmation.** A supervisor records explicit unavailability for the candidate after acceptance. A manager posts `/api/v1/offers/{requestId}/confirm` with the observed offer version. Once revalidation finds the block, the service commits the stale outcome. The permitted response can include the current slot count.

```json
{
  "code": "OFFER_STALE",
  "message": "This nurse is unavailable for the duty. The charge slot is still open.",
  "requestId": "req-demo-42",
  "details": [{"code": "INELIGIBLE", "reasonCodes": ["UNAVAILABLE"]}],
  "currentStatus": "stale",
  "currentVersion": 3,
  "coverage": {"required": 2, "qualifiedFilled": 1, "missing": 1}
}
```

The staff response never includes other candidates, rank inputs, medical explanations or out-of-scope conflicting duty details. General logs contain request IDs and outcome codes. Audit records store controlled reasons, actor, target and sanitized before/after values.
