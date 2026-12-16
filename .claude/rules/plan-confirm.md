# Plan, Confirm, Then Edit

Use `draft-change-plan` when available for an explicit plan request or a
material change that needs a plan. The requirements below apply even when
the skill is unavailable. Read-only questions skip the edit workflow, and
requests for a plan authorize investigation and a proposal only.

## Before planning

- Check the relevant code and documentation. Use settled decisions and base the plan on findings when investigation was requested. If an ambiguity affects scope, behaviour, or expected results, explain what each plausible interpretation would deliver and ask the user to choose before planning.
- In frontend and backend work, inspect comparable implementations, shared code, and caller contracts before proposing new work. Reuse what fits. Where there is a gap, compare extending the existing implementation with adding a separate one based on caller impact and verification cost.
- For a material decision, present one to three viable approaches with their pros, cons, and effects on behaviour, scope, migration, and verification. Explain when only one is viable. Rate reliability, risk, and innovation independently as high, medium, or low with reasons. Mark unsupported ratings as unverified. Give the recommended approach and draft plan together. Reuse the selected draft if it already meets the plan requirements.
- In interactive Claude Code, use `AskUserQuestion` to present choices when available. Otherwise, present the choices in plain text.

## Before editing (stop)

Write the plan in order. State the desired result, current implementation
and evidence, where the new state lives and who reads or writes it, the
per-file plan, expected effects, verification, risks, and blockers. Use a
table with Repository, File, and Planned change columns, even for one file.
Include [documentation](documentation.md) updates and any material
cross-repository release dependency. Explain gaps in existing implementations
before proposing new code.

For a behaviour or workflow change, show the current flow from its real
trigger with source links and verification status. Use Mermaid or a fenced
text diagram. Include the current workaround if it is known. Show the
proposed path, labelled as such, when useful for review or when the current
path is unknown. The [plan and delivery templates](../../.agents/skills/draft-change-plan/references/plan-templates.md)
provide formats and examples.

## Start only on explicit go

Stop before checkout, editing, or committing. Edit only after the user
confirms the presented plan **and** says to start. The user can do both
in the same reply after seeing the plan.

After approval, handle routine implementation adjustments within the chosen approach and scope. If new evidence or a user request makes a material change necessary, revisit the affected decisions, present the revised plan, and wait for confirmation and an explicit start before doing the affected work. See autonomous-agent for how to review and correct course during implementation.

Before the first edit, check the Git status and record the starting state of affected files, including any existing staged, unstaged, or untracked changes relevant to the task. Preserve that context so the report can distinguish the task's changes from work already present.

## After editing

Report in plain language and compare the result with the approved plan.

- Summarize affected behaviour, planned items missed, changes outside the plan, and verification results or blockers.
- For behaviour or workflow changes, show before and after from the same trigger in Mermaid or a fenced text diagram. Include the affected data flow and relevant branches, and say what was verified.
- For any file changes, use a four-column table with file, status, additions/deletions, and change, even for one file. Where supported, link each existing file directly from its File cell using an absolute path as the target and the literal filename or repository-relative path as the label. Report whether each file was added, modified, deleted, or renamed. Include new untracked files and count against the task-start working tree. List pre-existing edits separately, flag overlap, and mark uncertain attribution or counts as unavailable.
- Follow [commit-message](commit-message.md) for commit messages and report any commit or pull request created. End with a concrete suggested follow-up supported by the results, if one exists. Follow [autonomous-agent](autonomous-agent.md) for choosing it.
