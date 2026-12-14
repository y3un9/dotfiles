---
name: draft-change-plan
description: Prepare an actionable change plan when the user asks how to change something or wants a plan before a material edit. Use after investigation when the request asks for both findings and a change plan. Skip diagnosis-only requests and quick factual questions.
---

# Draft a change plan

1. Classify the request before drafting the implementation plan. For a new product, new feature, or material change to a user workflow, open and follow `draft-prd` when available, even if the user only describes the desired behaviour. Reuse or draft the requirements in chat. If that skill is unavailable, cover the primary user, user journey, scope, and acceptance criteria in the draft. Routine fixes or minor changes that preserve the intended workflow do not need a new PRD.
2. State the concrete outcome and scope. Inspect the current implementation and comparable patterns first. Use decisions the user already made. Clarify only unresolved choices that materially affect scope, behaviour, or the result. When the user also asks for an investigation, establish the evidence using `research-brief` when available before comparing changes.
3. Draw the current workflow for a behaviour or workflow change. Begin at the real trigger, show the relevant handoffs, data, and states, and cite the evidence. If there is no known current path, say so and draw only the proposed path. Use Mermaid when supported, otherwise use a fenced text diagram.
4. Present one to three viable approaches for material decisions. Rate reliability, risk, and innovation independently with reasons. Prefer a proven approach when it fits the goal and has the strongest evidence for the context. Give the recommendation and its draft plan together. Explain when only one approach is viable.
5. Give a per-file plan scoped to the work, including documentation, the expected result, verification, risks, and blockers. If a PRD is needed, list the dedicated Markdown path as the first edit. Reuse the existing topic PRD or the project's PRD location. With no project convention, use `docs/YYYY-MM-DD-topic/prd.md`. Use the [plan templates](references/plan-templates.md) for the decision prompt when useful. Reuse a sufficient draft as the final plan when the choice and scope are settled.
6. Apply the repository's edit approval workflow. With the shared `plan-confirm` rule, wait for plan confirmation and an explicit instruction to start before editing. A request for a plan authorizes investigation and a proposal, not implementation.

## Check the handoff after approval

- Before the first write, record the affected files' Git baseline. If the plan includes a PRD, save or update it first under the repository's documentation conventions. Then work through the approved implementation.
- When reporting an approved change, use the [delivery report template](references/plan-templates.md#delivery-report). Show a before/after diagram for changed behaviour and list actual file changes with line counts against the captured baseline. Identify pre-existing work separately. Close with the verification results and any gaps.
