# Repository Git skill and design handoff · 2026-12-05

The checkout started this phase at `4e98f8d6838fa31b09e1afa9763a0326203db6f7`. The feature branch was `work`. A direct read of GitHub reported `main` at `a2b06792f1b7c0f1540b2f119e2862376f884da8` and no `work` ref before delivery. User-confirmed model, reasoning effort and external review are pending.

## Actual prompts

> Use $skill-creator to create a repository-level\
> skill named git-commit-push.\
> \
> Place it at:\
> \
> .agents/skills/git-commit-push/SKILL.md\
> \
> The skill must be reusable across all CareRoster\
> development phases.\
> \
> Its responsibilities are:\
> \
> 1\. Inspect repository status and Git configuration.\
> 2\. Verify task completion and acceptance criteria.\
> 3\. Run relevant tests, linting, and build commands.\
> 4\. Check for secrets and sensitive healthcare data.\
> 5\. Review all changes and exclude unrelated files.\
> 6\. Update affected project documentation.\
> 7\. Collect actual Codex competition evidence.\
> 8\. Stage only relevant files.\
> 9\. Generate meaningful Conventional Commit messages.\
> 10\. Commit validated changes.\
> 11\. Push to the authorized feature branch.\
> 12\. Verify the actual commit and push status.\
> 13\. Handle Codex Cloud GitHub access limitations.\
> 14\. Prepare pull request information when direct\
> &#x20;   pushing is unavailable.\
> \
> Never force-push, bypass protected branches, commit\
> secrets, fabricate evidence, or discard user changes.\
> \
> Use an instruction-only skill unless scripts are\
> genuinely required.\
> \
> Update the root AGENTS.md to invoke this skill during\
> the task completion workflow whenever committing\
> and pushing are authorized.\
> \
> Validate the skill structure and YAML front matter.\
> \
> Do not modify unrelated application functionality.

> $git-commit-push\
> \
> Finalize the changes completed in this task.\
> \
> Run relevant validation checks, update the competition\
> evidence, create meaningful commits, and push the\
> changes to the current authorized feature branch.\
> \
> If direct pushing is unavailable, prepare the changes\
> for the Codex Cloud pull request workflow.

## Changes and observed checks

The upstream OpenAI skill-creator initialized the instruction-only skill and generated its UI metadata. The repository instructions now invoke it for authorized delivery. The terminal was used for Git inspection and validation. The cloud environment status confirmed the selected workspace was running. Solo self-review confirmed the skill covers all fourteen requested responsibilities and uses the existing CareRoster phase gates and evidence workflow. The architecture phase and its evidence are already committed and are included in the intended feature branch range. [Architecture design session](architecture-design-session.md)

Checks ran from the CareRoster checkout on Codex Cloud:

| Command or procedure | Observed outcome |
| --- | --- |
| `python /workspace/work/skill-creator/scripts/quick_validate.py .agents/skills/git-commit-push` | Exit 0. Skill structure and front matter valid. |
| `python /workspace/work/check_git_skill.py` | Exit 0. Parsed both YAML files and checked the exact skill layout, AGENTS.md invocation, plan and evidence paths, outgoing file scope, whitespace and credential patterns. |
| `python /workspace/work/check_design.py` | Exit 0. Checked contract operations, mutation headers and the stale-offer example. Rendered nine Mermaid diagrams and exercised the wireframe layout and navigation at 360, 768 and 1440 px. |
| Swagger Parser 12.1.0 validate, as recorded in the design session | Exit 0. Valid OpenAPI 3.0.3 contract. |
| `git diff --check` and `git diff --cached --check` | Exit 0. No whitespace errors. |
| Targeted privacy review of outgoing documents and synthetic examples | No credential or real healthcare-data finding identified. No dedicated secret scanner was installed. |

Application tests, lint, build, migrations and benchmarks remain unrun because the checkout is documentation-only. Wireframe browser checks cover the design artifact. The architecture review lists the application-level verification gates.
