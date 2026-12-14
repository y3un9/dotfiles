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

- Before stating a key claim as fact, inspect the evidence and confirm it directly supports the claim. For system behaviour, prefer the relevant source code, configuration, logs, traces, or test results. For external facts, prefer primary sources such as official docs, standards, papers, and datasets. Say when only secondary sources were found.
- List the evidence for each key conclusion in the user-facing answer. Include the shortest relevant excerpt from the original source, code, or output when available and appropriate to quote. Give a file and line, a direct link, or a trace or test reference the reader can check. Mark verbatim quotes and paraphrases clearly.
- Distinguish what was verified by reading code or configuration, what was observed at runtime, what is inferred, and what is still unverified. If evidence is missing, say what would establish the claim. Report searches, inspections, and checks as completed only if they were actually done.
- State the strength of the evidence: reviewed study, single study, vendor claim, blog, or anecdote.
- When sources conflict, show both sides and the likely reason. Don't pick one silently.
- Give the date or version a claim holds for when it can change.
- If a fact has likely changed and a search tool is available, check a current source before answering; otherwise say it is unchecked.
- Never invent a citation, number, or quote. If it can't be found, say so.
- Keep it short, but keep caveats that change the conclusion.
- When research will inform a decision, be revisited, or be handed off, save it as Markdown with the question, findings, evidence, inferences, and unverified points. Follow [documentation](documentation.md) for placement. A quick standalone answer can stay in chat. Writing a file follows the normal edit approval.
