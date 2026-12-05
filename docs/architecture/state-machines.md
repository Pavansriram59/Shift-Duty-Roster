# Workflow states and transaction effects

A command carries the observed version, the actor's current session and a retry key. Validate the record belongs to that actor or their managed department. Use database time after acquiring the organization lock as the decision instant. At the exact start of a duty it is too late to offer, accept, confirm or trade it. Each diagram shows persisted states. A shortage is a derived property of a required slot.

## Weekly roster revisions

```mermaid
stateDiagram-v2
    [*] --> draft : manager generates or clones
    draft --> draft : assign or correct
    draft --> discarded : manager discards draft
    draft --> published : manager publishes validated draft
    published --> published : audited operational change
    published --> superseded : replacement revision publishes
    discarded --> [*]
    superseded --> [*]
```

Each new draft is a separate revision. A discarded draft can be deleted after its discard event has been recorded. At most one published and one draft revision exist for a department/week. Staff read only the publication. Publish locks the organization, compares the aggregate version and draft base, checks the full proposed schedule and counts uncovered slots. A hard conflict on **any assigned slot** blocks publication. If vacancies remain, require the exact current set of missing slot IDs and a controlled shortage reason from the manager. A changed gap list requires fresh acknowledgement. Retain the list, counts and reason in audit. Vacant slots stay visible after publication.

Supersede the prior revision, promote the draft, bump versions and notify affected staff (including removed assignees) in one commit. Invalidate outstanding requests tied to superseded IDs. A sudden absence, approved leave, confirmed replacement or swap edits the live revision through the operational service, bumps its live version and marks a draft based on the old version stale. Do not let a draft overwrite a more recent absence or consent. On republish require every open future slot lineage from the base live revision to survive with the same time, qualifications and empty assignment. Apply the same check to edits of that lineage in the draft. An initial draft can assign any eligible staff. A previously published vacancy requires an offer, consent and confirmation before a fresh draft can incorporate the change. Direct assignment is restricted to drafts. Once published, a vacant future duty goes through the offer workflow.

## Leave and staff-submitted unavailability

```mermaid
stateDiagram-v2
    [*] --> pending : staff submits own interval
    pending --> approved : responsible manager approves
    pending --> denied : responsible manager denies
    pending --> cancelled : requester withdraws
    approved --> [*]
    denied --> [*]
    cancelled --> [*]
```

Submit a future interval to the home department. Display authorized affected duties, count of other affected duties and an impact token. On approval recompute that set and reject a changed token for a refreshed review. Insert one block, withdraw **all** intersecting not-yet-started live assignments across the organization, bump each affected roster, notify the requester and each affected department, and flag intersecting drafts for fresh validation. If review occurs after the interval begins, show a separate in-progress warning. Approval blocks the interval and opens vacancies on intersecting future duties. Preserve already-started assignment history for supervisor follow-up. Approvers cannot decide their own requests. A manager-declared block or sudden absence takes effect immediately and uses the same revalidation path. Neither denial nor withdrawal creates a block.

## One-for-one swap

```mermaid
stateDiagram-v2
    [*] --> awaiting_peer : proposer consents by submitting
    awaiting_peer --> awaiting_manager : peer accepts
    awaiting_peer --> declined : peer declines
    awaiting_peer --> cancelled : proposer withdraws
    awaiting_manager --> cancelled : either participant withdraws consent
    awaiting_manager --> approved : manager approves both legs
    awaiting_manager --> denied : manager denies
    awaiting_peer --> expired : earliest duty starts
    awaiting_manager --> expired : earliest duty starts
    awaiting_peer --> stale : source duty changed
    awaiting_manager --> stale : duty changed or either leg fails
```

Distinct nurses must currently own the two specified assignments in one department. The initiating staff view exposes only the permitted prospective peer, department, duty and slot reference. At submission and peer consent check the current owners, times and proposed exchange. At manager approval verify both consents, current owners and both resulting assignments under the lock. Withdraw both old assignment rows, insert both new rows, bump all affected rosters, mark approved and notify both nurses in one commit. Conflicting open swaps become stale. A stale, denied, declined, expired or cancelled request leaves both original duties as they were immediately before that decision. A manager who is a participant cannot approve the trade.

## Replacement offer for a published vacancy

```mermaid
stateDiagram-v2
    [*] --> offered : manager offers an eligible candidate
    offered --> accepted : named staff accepts
    offered --> declined : named staff declines
    offered --> cancelled : manager cancels
    accepted --> cancelled : manager cancels or candidate withdraws
    accepted --> confirmed : manager rechecks and confirms
    offered --> expired : duty starts
    accepted --> expired : duty starts
    offered --> stale : vacancy or candidate changed
    accepted --> stale : current hard check fails or slot changed
```

An offer and an acceptance leave the slot open. Recompute eligibility and rank on offer creation. Require a selection reason for any current rank below one and reject a changed recommendation context before sending. An accepted offer is the only state that permits manager confirmation. The confirming manager must manage the vacancy and cannot confirm their own assignment. Confirmation inserts one assignment, updates the publication, recalculates coverage, records the final decision and policy version, and notifies the candidate and responsible managers. If another offer is needed, create a new request for the still-open slot after the prior request is terminal. Re-offering never transfers prior consent.

Use the indexed expiry instant to project expiry on reads even before a row is finalized. Before any action involving an active request or opening a new offer on a slot, finalize elapsed requests under the organization lock and emit expiry events once. Apply the same pattern for stale duty references. No background scheduler is needed for the prototype. In-app expiry notifications can lag until the next relevant write. A rejected stale confirmation returns the authorized current request state, coverage and a safe reason. The manager can refresh recommendations from the vacancy. If there are zero eligible candidates, keep the shortage visible and leave escalation with the supervisor.

## Invalid command outcomes

| Situation | HTTP result and persisted effect |
| --- | --- |
| Same actor, retry key and identical command after a lost response | Replay the recorded outcome after authorization. One business event. |
| Version mismatch or preview token changed | 409 with current permitted state and refresh action. Preserve the latest decision. |
| Action is invalid in current state or lacks required consent | 409 with permitted status. No assignment changes. |
| A previously accepted offer or swap fails current eligibility | Commit the stale outcome, reason, audit and appropriate notices. Return 409. |
| Notification or audit insertion fails | Roll back the entire transaction including assignment, request state and receipt. |
| Wrong actor or inaccessible object | 403 for a forbidden capability, 404 for a private out-of-scope object. No existence leak. |
