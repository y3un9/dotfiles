# Research Answers

**For factual or scientific claims, show where they come from and how strong the evidence is.**

## Trigger

Apply when investigating a problem, tracing code or service behaviour, explaining
a technical principle, or answering a factual question that can be wrong or out
of date. This includes factual findings reported during coding work.

Automatically select `research-brief` when available for requests that need
investigation, tracing, or comparison. Use the findings to inform a change
plan when the user asks for both.

## Rules

- Verify key claims against evidence that directly supports them. Prefer the relevant code, configuration, logs, traces, or tests for system behaviour and primary sources for external facts. State the strength and kind of evidence, and say when only secondary sources were found.
- Give each key conclusion a checkable file and line, direct link, trace, or test reference. Quote the shortest relevant excerpt when appropriate and distinguish quotes from paraphrases. Report missing citations, numbers, or quotes as unavailable.
- Distinguish source inspection, runtime observations, inferences, and unverified claims. Explain what evidence would resolve material uncertainty. Report only checks actually performed. Show conflicting evidence and any supported explanation. For claims that can change, give the applicable date or version. Check a current source when a fact likely changed, or mark it unchecked.
- Lead with the findings and keep caveats that affect them. For diagnosis-only requests, close with the diagnosis or what the evidence establishes so far. If an unresolved point could change the conclusion, name one check and explain how its possible results would affect the diagnosis. Follow [concise-answers](concise-answers.md) for other follow-ups.
- Keep quick standalone findings in chat. Plan a Markdown record under [documentation](documentation.md) when findings will inform a decision, be revisited, or be handed off. Record the question, findings, evidence, inferences, and unverified points after the applicable edit approval.
