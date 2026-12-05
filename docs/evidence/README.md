# CareRoster evidence index

Start with the [Codex Evidence Pack](CODEX-EVIDENCE-PACK.md). It summarizes the project and links to observations that support the five competition criteria.

## Collect evidence after significant work

Run `$codex-evidence-collector` from the CareRoster repository in Codex CLI or Codex Cloud where repository skills are supported. For example, enter “Use $codex-evidence-collector to record this task and update the evidence pack.” For a follow-up, supply the existing session ID and the new verified artifacts or Git results. The [root instructions](../../AGENTS.md#mandatory-evidence-collection) require collection and review before an authorized Git handoff. Workspace instructions drive this behavior during the task. If automatic discovery is unavailable, open and follow the [collector instructions](../../.agents/skills/codex-evidence-collector/SKILL.md) directly.

- Start from the [session template](session-template.md). Store new records in `sessions/`. Preserve the [planning](phase-log.md#phase-2-planning-session), [design](architecture-design-session.md) and [Git workflow](git-workflow-session.md) records at their current paths.
- Keep task progress separate from phase and lifecycle completion. Use the official stage mapping when supplied. Mark settings individually as **Awaiting user confirmation.** when the actual values are unavailable.
- Keep screenshots in `screenshots/` and reports in `reports/testing/`, `reports/debugging/`, `reports/security/`, `reports/code-review/`, `reports/deployment/` and `reports/automation/`. Use synthetic data and sanitize all artifacts before saving or linking them.
- Review the evidence for accuracy, privacy and links. If authorized to commit or push, use the Git workflow after evidence review. Add observed Git references in a later authorized evidence update.

## Tracking documents

- [Phase log](phase-log.md) for project phases and historical sessions.
- [Model decisions](model-decisions.md) for actual settings, rationale and observed outcomes.
- [Capability matrix](capability-matrix.md) for capability fit and concrete contributions.
- [Lifecycle coverage](lifecycle-coverage.md) for stage activities, exit criteria and evidence depth.
- [Requirements traceability](traceability-matrix.md) for implementation and verification per requirement.
- [Judging criteria](judging-criteria-matrix.md) for the official weights, supporting artifacts and gaps.
