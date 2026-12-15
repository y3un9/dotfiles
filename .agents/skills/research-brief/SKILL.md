---
name: research-brief
description: Diagnose why existing code or a system behaves unexpectedly, trace a request to its result, verify a claim, or compare sources. Use for diagnosis-only requests and code-level root cause analysis even when the cause looks straightforward. Skip simple definitions.
---

# Produce a research brief

1. Identify the question and what decision it informs. Inspect primary evidence where available. For a system trace, follow the actual entry point through the relevant code, configuration, and runtime observations. For a comparison, use the same criteria across the alternatives.
2. Lead with the findings that affect the decision. Give a checkable source for each key claim. Distinguish source inspection, runtime observations, inferences, and what remains unverified. For conflicting results, show the conflict and the check that could resolve it.
3. For a diagnosis-only request, finish with the diagnosis and the checks that support it. When the user also asks for a plan, bring the findings that affect the decision into `draft-change-plan` when available. Carry forward a checkable source for each finding, what the evidence actually establishes, and which open questions could change the choice. Keep the diagnosis and proposed changes distinct.
4. Return the brief in chat. When it has lasting value, plan to save it under the repository's documentation conventions. Write or update files only after the applicable edit approval.
