---
name: codex-evidence-collector
description: >-
  Collect, verify, and maintain CareRoster competition evidence after a significant
  Codex task. Use for phase completion, substantial features, architecture decisions,
  major debugging, testing milestones, security or code reviews, deployment,
  automation, and follow-up evidence updates. Skip isolated formatting unless it
  contributes to a significant task.
---

# Collect CareRoster development evidence

1. **Establish context.** Read applicable `AGENTS.md` files, requirements, user stories, implementation plan, relevant architecture decisions, and the existing evidence index and records. Identify the original prompt, material steering, acceptance criteria and current project phase. Identify the task's lifecycle stage separately. Use the official stage names and exit criteria when supplied. Otherwise label the mapping **Provisional**. Inspect repository root, branch, HEAD, recent commits, staged and unstaged diffs, and untracked paths. Attribute only the changes supported by the task context.
2. **Find or create the session.** Read [the tracking guide](references/evidence-tracking.md) for the layout, session identity, and update rules. Use [the repository session template](../../../docs/evidence/session-template.md). Look for an existing match before allocating an ID. Save observed results and source links, including failed, skipped and unrun checks. When artifacts or tools are inaccessible, record what is missing and why. For scheduling, authorization or staffing work, consult [CareRoster domain evidence](references/careroster-domain.md).
3. **Verify and sanitize.** Classify claims as verified fact, user-confirmed information, Codex recommendation, unverified assumption or missing information. Record actual model and reasoning effort from trusted session metadata or explicit user confirmation, with provenance. Mark each unavailable setting **Awaiting user confirmation.** Never infer settings, selection rationale, costs, token counts, comparative outcomes, reviews, performance, research, Git, CI, deployment or security results. Sanitize prompts, URLs, commands, excerpts, screenshots and logs before writing. Exclude secrets, keys, passwords, access tokens, sensitive environment variables, real patient or employee information, confidential company source and unredacted sensitive logs. If an artifact cannot be safely shared, record the gap.
4. **Update the trackers.** Update the matching session and only affected rows or summaries in the phase log, model decisions, capability, lifecycle, traceability and judging matrices, and main evidence pack. Preserve historical entries and use dated corrections or additions when facts change. Keep the pack concise and link to detailed records. A completed task alone cannot close a phase, stage or requirement.
5. **Review and report.** Inspect changed and new files for accurate attribution, privacy, duplicate session IDs, status claims, relative links and formatting. Use the report below. Mark readiness **Yes** only if the scoped change and evidence can pass their applicable checks and no blocking issue remains. Report unavailable nonblocking evidence separately.

The task completion order is implementation, acceptance validation, relevant tests and security checks, evidence collection, evidence review, and then `$git-commit-push` when authorized. The Git skill owns staging, committing, verifying the remote and pushing, and reports the actual SHA and push status. The collector writes evidence only. Do not change application behavior, stage, commit, push, deploy, or invoke the Git skill from this skill. Add verified Git results to the existing session in a follow-up after the commit exists.

## Final response

Use this field order under **Evidence collection summary**.

- **Task** — title
- **Development phase** — project phase
- **Lifecycle stage** — official or provisional mapping
- **Session identifier** — stable ID
- **Evidence record path** — repository-relative path
- **Model** — actual setting or confirmation status
- **Reasoning effort** — actual setting or confirmation status
- **Codex capabilities demonstrated** — observed use only
- **Tests verified** — actual results and any relevant unrun checks
- **Documentation updated** — affected paths
- **Judging criteria supported** — criteria with evidence links
- **Missing evidence** — information or artifacts still unavailable
- **Unresolved blockers** — outstanding blockers or none observed
- **Ready for commit** — Yes or No
