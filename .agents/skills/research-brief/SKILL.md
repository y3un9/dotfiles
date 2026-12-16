---
name: research-brief
description: Diagnose why existing code or a system behaves unexpectedly, trace a request to its result, verify a claim, or compare sources. Use for diagnosis-only requests and code-level root cause analysis even when the cause looks straightforward. Skip simple definitions.
---

# Produce a research brief

1. Identify the question and what decision it informs. For a system trace, follow the actual entry point through the relevant code, configuration, and runtime observations. For a comparison, apply the same criteria to each alternative.
2. Return the findings in chat using the evidence and documentation requirements in [research-answers](../../../.claude/rules/research-answers.md) where available. At a minimum, cite checkable evidence for key findings and flag uncertainty.
3. For diagnosis-only requests, finish with the diagnosis and supporting evidence. If an unresolved point could change the diagnosis, propose one check that distinguishes the plausible explanations and say which result would support each one. Close on the findings when the evidence resolves the question.
4. When the user requests a plan too, pass the decision-relevant findings to `draft-change-plan` when available. Carry forward their sources, what they establish, and any open question that could change the approach. Present the proposed changes after the findings and follow the applicable edit approval before writing files.
