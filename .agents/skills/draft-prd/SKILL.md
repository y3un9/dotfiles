---
name: draft-prd
description: Turn a plain-language request for a new product, feature, or material change to a user workflow into a product requirements draft. Use even if the request only asks to add or build the capability. Skip routine bug fixes and minor changes that preserve the intended workflow.
---

# Draft a product requirements document

Use [product-design](../../../.claude/rules/product-design.md) for the required PRD content and approval workflow where available.

1. Inspect existing product documentation and the closest implementation. Use feedback, observation, or usage data when available. Identify each role with distinct needs and locate the friction in the current journey. For each core story, state the role, situation, desired outcome, and why it matters, then give an observable acceptance criterion.
2. Walk through the natural task order from the actual entry point. Check what information users need at each decision and what they can recover after failure or interruption. Diagram the current and proposed journeys where useful and trace data separately. When practical, observe representative users attempting the task from a goal without instructions.
3. Use comparable products or internal work to explain what can carry over. For a material product choice, recommend an option and show which assumption could change the choice and how to test it. Use read-only feasibility checks to inform the discussion.
4. Present the draft requirements and material open choices in chat. Discuss revisions and wait for explicit confirmation of the applicable PRD before giving a per-file implementation plan. Where the user has already confirmed those requirements, carry forward the confirmed scope, open risks, acceptance criteria, and dedicated Markdown path to `draft-change-plan`.
5. Reuse the existing PRD path or the project's convention. With no convention, use `docs/YYYY-MM-DD-topic/prd.md`. Follow the repository's language conventions. If implementation is requested, write the PRD after the plan is approved and the user says to start, before editing implementation files. Separately authorized PRD writes and PRD-only requests follow the documentation edit workflow.

Scale the draft to the feature. Keep a small but complete draft when the task is straightforward.
