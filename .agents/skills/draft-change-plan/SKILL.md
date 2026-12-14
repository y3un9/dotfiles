---
name: draft-change-plan
description: Prepare an actionable change plan when the user asks how to change something or wants a plan before a material edit. Use after investigation when the request asks for both findings and a change plan. Skip diagnosis-only requests and quick factual questions.
---

# Draft a change plan

1. State the concrete outcome and scope. Inspect the current implementation and comparable patterns first. Use decisions the user already made. Clarify only unresolved choices that materially affect scope, behaviour, or the result. When the user also asks for an investigation, establish the evidence using `research-brief` when available before comparing changes.
2. Draw the current workflow for a behaviour or workflow change. Begin at the real trigger, show the relevant handoffs, data, and states, and cite the evidence. If there is no known current path, say so and draw only the proposed path. Use Mermaid when supported, otherwise use a fenced text diagram.
3. Present one to three viable approaches for material decisions. Rate reliability, risk, and innovation independently with reasons. Prefer a proven approach when it fits the goal and has the strongest evidence for the context. Give the recommendation and its draft plan together. Explain when only one approach is viable.
4. Give a per-file plan scoped to the work, including documentation, the expected result, verification, risks, and blockers. Use the [plan templates](references/plan-templates.md) for the decision prompt when useful. Reuse a sufficient draft as the final plan when the choice and scope are settled.
5. Apply the repository's edit approval workflow. With the shared `plan-confirm` rule, wait for plan confirmation and an explicit instruction to start before editing. A request for a plan authorizes investigation and a proposal, not implementation.
