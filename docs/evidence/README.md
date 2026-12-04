# CareRoster Codex Evidence Pack

Capture evidence as each phase happens. Preserve actual inputs and observed outputs. Record missing information as **pending**. A planned check has no result until executed. Never infer a model or reasoning effort from output, UI defaults or agent identity.

1. Copy the [session template](session-template.md) into a dated evidence record or append it to the phase log. Preserve the exact task prompt and material follow-up instructions. If content cannot be published, mark redactions explicitly and keep the original reference in a user-approved private location when available. Use synthetic examples and remove secrets, real employee data and private logs.
2. Record the model name and reasoning effort from the user's explicit confirmation, with the date and source. Mark each unconfirmed field pending. [Model decisions](model-decisions.md) records the rationale separately from actual settings.
3. List the tools used and what they accomplished, changed paths, and each validation command with its working directory, input or environment, exit status and test counts where applicable. Attach sanitized output or a CI link. Distinguish passed, failed, skipped and unrun. Record real timings with reproducible conditions.
4. Record review findings, fixes, remaining risks and human decisions with attribution. Identify solo self-review explicitly. Mark any external review pending until received.
5. Update the [phase log](phase-log.md) and [traceability matrix](traceability-matrix.md). Record the full commit SHA after the phase commit exists. In a later evidence-only change reference that commit rather than inventing a self-reference. Link the validated release SHA and workflow run when available.
