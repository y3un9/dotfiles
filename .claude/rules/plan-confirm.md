# Plan, Confirm, Then Edit

When a task calls for editing files, clarify the requirements, then present the viable approaches and a draft plan together. Settle the approach and final plan with the user. Wait until the user confirms **and** says to start. After editing, report in plain language and compare the result to the plan.

Why: edits are hard to undo in a shared tree, and the user wants to approve direction before anything changes.

Read-only questions skip this rule.

## Before planning

1. **Clarify the requirements.** Check the relevant code and documentation first. For each remaining ambiguity that affects scope, behaviour, or the expected result, present the plausible interpretations together and explain what each would deliver. Ask which one the user means and wait for the answer before planning. Use decisions the user has already made.
2. **Check existing implementations before proposing new work.** In frontend and backend work, trace comparable features and inspect shared code. Check behaviour and caller contracts, including relevant validation, permissions, transactions, and side effects. Reuse the existing implementation when it fits. For similar behaviour with separate reasons to change, follow the existing pattern and reuse its building blocks. When an existing implementation has a gap, compare extending it with a separate implementation based on caller impact and verification cost.
3. **Present options and a draft plan together.** Once requirements are clear, present one to three viable approaches for material product, UI/UX, or implementation decisions. Use the approach the user already chose. When only one is viable, explain why. For each, state the benefits, drawbacks, and relevant effects on existing behaviour, scope, migration, and verification. Give a recommendation with the reason and a short draft plan covering the likely files, expected flow, and verification.

### Compare the options

- Consider a proven approach from a comparable context, a useful adaptation from another context, and a new approach with a clear benefit. Include only approaches with meaningful differences. Prefer a proven approach when it meets the goal and has the strongest evidence for this context.
- Rate each presented option independently on **reliability** (evidence it will work here), **risk** (what failure would cost, who is affected, and how hard it is to undo), and **innovation** (how much it departs from established practice for this task). Mark each high, medium, or low with a short reason. Where evidence is insufficient, mark it unverified and say what would change the assessment. Prior examples inform the ratings without setting them automatically.

In an interactive Claude Code session, use `AskUserQuestion` when available to present the choices. Put any context or tradeoffs that need more room in the accompanying message. When the tool is unavailable, use the same format in plain text and wait for the user's reply.

### Decision prompt templates

**Clarify the requirement**

```text
[Relevant context]
[Question about the unresolved requirement]

- [Option] — [Interpretation and effect on the outcome]
  [Repeat for each plausible interpretation]

[Ask the user to choose or describe another interpretation]
```

**Compare implementation approaches and show a draft plan**

```text
[Confirmed goal and relevant constraints]

- [Approach] — [How it works]
  - Reliability / Risk / Innovation: [Rating and reason for each]
  - Benefits: [Benefits]
  - Drawbacks: [Drawbacks and relevant risks]
  [Repeat for each viable approach]

[Recommended approach and reason]

[Draft plan for the recommended approach]
- [Likely files or modules, including documents to create or update, and intended changes]
- [Current workflow and data flow diagram, plus the proposed path where useful]
- [Verification]

[Ask the user to choose an approach]
```

After the user chooses, complete the per-file plan below or update it for the selected approach. If the draft already meets the per-file plan requirements and the user chooses that approach, use it as the final plan without repeating it. Wait for confirmation of the final plan and an explicit instruction to start.

## Before editing (stop)

Write the plan for the chosen approach in this order:

1. The decision: what will be true for the user.
2. What already exists, and where you checked it. Name the relevant files or implementations and say what the plan will reuse or follow. When proposing new code, explain the gap in the existing candidates or state that you found no comparable implementation. Note what can still be reused. Only include facts that change the plan. Mark verified facts and judgments. For behaviour changes, trace the affected workflow and data flow from the trigger to the result. Show who calls or hands data to whom, the key inputs and outputs at each relevant step, and any branches or state changes that matter. Point to the code or configuration you checked and mark anything unverified.
3. Where the new fact lives, who writes it, who reads it. If two repos are involved, which ships first, and what breaks if that order flips.
4. A table, one row per file. Columns: repo, path, what changes. Same grain on every row: what that file stores, checks, or shows. Include documents to create or update under [documentation](documentation.md). A row that only lists filenames is not done.
5. Direction and goal of each change. Identify which steps or data handoffs will change and what inputs, outputs, or state you expect afterward.
6. Risks. Existing behaviour that might change, and what fails if this change is wrong. One risk per line. Write "none" only after checking.
7. Who is blocked, who is not, and which existing path now hits the new step.
8. Stop. Do not checkout, commit, or edit yet.

### Current workflow and data flow

When a plan changes behaviour or a workflow, use a diagram as the main way to show the current path found during investigation. Start at the real trigger and show the actors or components, key handoffs, state changes, and relevant branches through the result. Put source references and verification status next to the diagram. Distinguish what was observed, read from source or configuration, inferred, or still unverified. Show the proposed path from the same trigger when it helps review the plan, and label it as proposed. For a new feature or product, show the user's current workaround if known. If there is no known current path, say so and draw the proposed path.

Use Mermaid when the output can render it. Otherwise, use a fenced text diagram with arrows and short branch labels. A simple path can fit on one line.

Short means no extra prose around the plan. Use the diagram for the affected flow and the table for file-level changes.

## Start only on explicit go

Edit only after the user confirms the presented plan **and** says to start (for example, "go" or "start"). Choosing an approach alone does not authorize edits. If the plan has already been presented, the user can confirm it and authorize the start in the same reply.

After approval, handle routine implementation adjustments within the chosen approach and scope. If new evidence or a user request makes a material change necessary, revisit the affected decisions, present the revised plan, and wait for confirmation and an explicit start before doing the affected work. See autonomous-agent for how to review and correct course during implementation.

Before the first edit, check the Git status and record the starting state of affected files, including any existing staged, unstaged, or untracked changes relevant to the task. Preserve that context so the report can distinguish the task's changes from work already present.

## After editing

Explain as if to a non-engineer:

- What changed
- Which planned goals matched, and what was missed or added
- The [actual file changes](#actual-file-changes) compared with the per-file plan
- For changes that affect behaviour or a workflow, include the before/after subsection below.
- What existing behaviour is affected, or that nothing else is
- Commit messages (see commit-message). Say whether anything was committed or PR'd — default is no.

### Before/after workflow and data flow

Use a before/after diagram as the main explanation when a change affects behaviour or a workflow, including deployments and flows across services. Start both paths at the same trigger. Where practical, reuse the plan's current diagram and show the implemented path beside or below it. Show who calls whom and the key inputs and outputs at the steps that changed. Include relevant data reads and writes, state changes, and failure branches. Show representative old and new values where useful. Apply the same Mermaid or text fallback as in the plan. State below the diagram which paths were verified and which remain unverified.

If no previous path was known, note that in the before view and show the implemented path in the after view.

```text
Before  [Trigger] → [Previous path] → [Result]
After   [Trigger] → [Implemented path] → [Result]
                          └─ [Failure] → [Recovery or error]
```

### Actual file changes

Compare the final workspace against the state before the task's first edit. List one row per file changed by the task with its path, status, additions and deletions, and a short description. Use the literal filename or repository-relative path as the clickable link label when links are available. Put section names and descriptions in the change summary. Use a compact table or a stat-style list. Include files created by the task that are still untracked and mark line counts as unavailable for binary files. Compare the list with the approved plan and call out planned files that were missed and actual changes outside the plan.

If pre-existing changes are present, say so explicitly and identify them separately from the task's changes. When both affect one file, label the overlap. If the baseline is missing or changes cannot be attributed confidently, disclose that and mark the affected counts or attribution as unavailable. A combined commit message still follows the repository-wide scope in [commit-message](commit-message.md).

This report is the exception to concise-answers: prefer plain language over brevity.
