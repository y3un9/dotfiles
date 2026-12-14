---
name: draft-prd
description: Turn a plain-language request for a new product, feature, or material change to a user workflow into a product requirements draft. Use even if the request only asks to add or build the capability. Skip routine bug fixes and minor changes that preserve the intended workflow.
---

# Draft a product requirements document

1. Inspect existing product documentation and the closest implementation. Identify the main audience, the real task trigger, the current path or workaround, and what the new capability needs to achieve. Mark assumptions and missing evidence. Ask only about unresolved choices that could materially change the result.
2. Define the first version and its scope. Write core user stories with observable acceptance criteria. Distinguish acceptance at delivery from the outcome to measure after release.
3. Walk through the task from the user's entry point through decisions, handoffs, feedback, and recovery to the result. Diagram the current and proposed journeys where useful, distinguishing verified behaviour from proposals. Describe relevant entities, permissions, states, and data reads and writes separately.
4. Check comparable products or internal implementations where relevant. For material choices, compare one to three viable approaches by reliability, risk, and innovation using the project's planning rules. Recommend one, state the reason, and name the assumption or risk to verify first.
5. Reuse the existing PRD if it covers the feature. Before edit approval, draft or discuss the PRD in chat. Once editing is authorized, save or update the PRD before changing the implementation. Follow the repository's documentation and language conventions. For a PRD-only request, apply the normal workflow for editing documentation.

Scale the draft to the feature. Keep a small but complete draft when the task is straightforward.
