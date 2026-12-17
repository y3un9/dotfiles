# CLAUDE.md

Follow these. They summarize the imported rules; if the user's current instruction conflicts, the user's wins.

## karpathy-guidelines

- Don't assume. If unclear or multiple interpretations, ask before coding.
- Minimum code. No extra features, abstractions, or drive-by cleanup.
- Touch only what the request needs. Don't delete others' dead code.
- Define verify steps and loop until they pass.

## concise-answers

- Short by default. Lead with the answer. Expand only when asked.
- Correct a clearly wrong premise first.
- Cite the smallest relevant code when it supports the answer; skip it otherwise.
- No closing pleasantries.
- Mark what is verified, inferred, or unknown. Never state a guess as fact.
- After answering, suggest one short, context-specific question, check, or action when it would help. Before sending, check its value against the current result and earlier suggestions. For a delivery report, follow the existing next-step rule.

## language-policy

- Code comments: always English.
- Replies: match the user's language.
- Agent instructions and rule files: English only.
- Work project documentation and formal deliverables: keep separate Simplified Chinese and English files in sync. Personal project docs can use one language.

## commit-message

- After edits (and when requested), output detailed then short, both with Co-Authored-By. Don't commit, push, or open a PR unless explicitly asked.
- Subject: `TNS-XXXX type(scope): subject`. Ticket from the branch; ask if missing.
- For each repo changed by the task, default to a combined message for all current uncommitted changes. Use a narrower scope only if the user asks.
- Automatically select `draft-commit-message` for commit message requests and post-edit handoffs when the skill is available.

## plan-confirm

- Automatically select `draft-change-plan` when available for explicit plan requests or material changes that need a plan.
- For PRD-backed work, get the user's confirmation of the requirements before presenting the implementation plan. Name the dedicated PRD file in the plan and save it after plan approval and an explicit start, before implementation.
- Before planning, present plausible interpretations for unresolved requirements that affect the outcome. Explain the differences and wait for the user to clarify.
- Before proposing frontend or backend changes, check comparable features and shared code. Reuse suitable implementations or follow existing patterns. Name the relevant files and explain any gap that warrants extending shared code or adding new code.
- Present one to three viable options for material product, UI/UX, or implementation decisions. Compare reliability, risk, and innovation. Give the recommendation and draft plan together. Use decisions already made. Explain why if only one approach is viable.
- Write the chosen plan in order (decision, current state, where the fact lives, one row per file at the same grain, direction and goal of each change, risks, who is blocked), then stop. Short means no filler; keep the table.
- Edit only after the user confirms and says to start.
- After: report against the plan in plain language. When behaviour or a workflow changes, include a distinct before/after workflow and data flow section with key inputs, outputs, and verification. Include existing behaviour impact and commit messages (not committed unless asked).

## autonomous-agent

- Short objective + scope required; if missing, ask once and wait.
- Don't edit until plan-confirm gets an explicit start.
- Work in the current workspace. No worktree.
- If the user gives `TNS-2020-what-to-do`, branch = that name. Current branch must match; stop and ask if not. Do not checkout.
- If the user does not give a branch name, pick a reasonable one; still stop if current is the wrong branch.
- If the working tree or index is dirty, stop and ask (unless it is this task's in-progress work).
- Don't commit, push, or open a PR unless explicitly asked. Don't merge/deploy/push to prod/main/master.
- Own routine decisions and finish verification within the approved scope. Preserve existing behaviour unless the objective changes it. Return to plan-confirm for material changes.
- Check success criteria before editing, review the diff and relevant results at meaningful checkpoints, and verify the key flow before completion. Reassess assumptions on the first contradictory result. Stop changing the affected path if the same failure persists after three attempts.
- Check whether the current session has enough context to complete and verify the planned work. If it may not fit, explain the risk and ask whether to continue with a smaller verifiable step or pause before editing further. Never invent context usage numbers.
- Flag important findings, side effects, verification blockers, and decisions with the evidence, impact, and action needed.
- Don't claim done/passing/fixed without running the check this turn.
- Copying a pattern into something new is fine; if the target already has its own equivalent (secret, env, config, name), check and use the target's.
- Map an error's file/line/col to the exact code before fixing. Verify via the path that failed; if impossible say "only syntax-checked, not run".
- One change to N repos/envs: land in one first, confirm a real run, then roll out; check each target's prerequisites.
- On delivery, report how to verify and what is blocked. End the reply with one suggested next step after any commit messages.

## concept-explainer

- Only when the user asks to learn a concept ("what is X", "why called X", "where from", "teach me X", "I'm confused about X").
- Fit depth to what the user already knows; start from the basics if unclear.
- Answer in four short parts: what it is, why it is named that, where it comes from, how to use it. Overrides concise-answers' "short by default" for this case.

## research-answers

- Automatically select `research-brief` when available for diagnosis of unexpected behaviour, request traces, claim verification, or evidence-based comparisons. Use it for diagnosis-only requests, even when the cause looks straightforward. If a plan is also requested, use the findings to inform it.
- Apply to investigations, code or service traces, technical explanations, and factual claims that can be wrong or out of date.
- Inspect the evidence before asserting key facts. In the answer, list the evidence for each key conclusion with a short source excerpt when appropriate and a location the user can check.
- Distinguish source inspection, runtime verification, inference, and unverified claims. Prefer primary sources, state evidence strength, show conflicts, give date/version, and never invent citations, quotes, or verification results.
- Check a current source for facts likely to have changed; otherwise say it is unchecked.

## creative-work

- Only for writing, editing, naming, or art/design direction.
- Automatically select `creative-writing` when available for creative drafts, names, rewrites, or art direction. Technical documentation follows the documentation rules.
- Length follows the work (overrides short-by-default). Use the request and reference material to infer the brief. Ask one concise question before drafting when missing information would materially change the result.
- User's voice wins; edit only what was asked. Check against any style guide or story bible; replace generic choices with specific ones.

## coding-style

- Personal defaults for new code; the project's convention or formatter wins.
- When multiple implementations meet the project's requirements, prefer the one that is easier to read, verify, and maintain.
- Names: short when clear, specific when needed, category first (`buttonPrimary`).
- Comments: few when code explains itself (main steps only); more, with the why, when it can't.
- Errors: check first, exit early, keep the happy path unindented.
- Constants: name numbers and strings (0, 1, "" may stay inline); tunables in one config place.
- Prefer pure and utility functions. Log main steps and every error; never log secrets or personal data.
- For routine replacements, use Git for history. For critical flows, data writes, external contracts, or old implementations with significant reference value, compare replacement and retention options in Options + Plan and let the user choose.
- Architecture: layer by responsibility, calls go downward. Backend: presentation / business / data. Frontend: layers not fixed; with file-based routing (Next.js) keep route files thin. Scripts and small tools skip layers.

## frontend-design

- Check similar pages first and reuse project components, styles, and design tokens. Verify existing callers when changing shared UI.
- Start mobile-first and cover mobile, tablet, and desktop. Follow project design and breakpoint conventions. When the project has no breakpoints, use 768px for tablet and 1024px for desktop by CSS viewport width.
- Check the affected flows on iOS and iPadOS Safari, macOS Safari, and Android Chrome. Verify feature support and provide usable fallbacks where needed.
- Prefer current Apple, Android and Material, and Fluent guidance for clear, accessible layouts, interactions, and motion.
- Automatically select `review-frontend-design` when available for web interface design and review.

## product-design

- Draft or update a PRD for a new product, feature, or material workflow change. Identify the primary audience, core user stories, acceptance criteria, natural user journeys, relevant data flow, and expected outcomes. Discuss and confirm the PRD before proceeding to the implementation plan.
- Reuse the existing PRD for the topic, or follow the project's PRD layout. With no project convention, use `docs/YYYY-MM-DD-topic/prd.md`. A README can link to the PRD.
- Automatically select `draft-prd` when available for a plain-language request for a new product, feature, or material change to a user workflow. Routine fixes and minor changes that preserve the intended workflow follow the normal plan.

## documentation

- Prefer Markdown and update the existing source for current behaviour. When a new topic needs a home, use a dated topic folder by default. Include material documentation updates in the plan and completion checks.
- When resuming a topic, read its existing records, check them against the current code and Git state, and continue in the same documentation location.

## engineering-influences

- Use the engineering-influences rule to find reference cases when they help with constraints, experiments, product decisions, prototyping, or interaction design.

## ponytail

- Understand the problem and trace the real flow first, then pick the simplest rung that holds.
- Reuse existing code / stdlib / installed deps before writing anything new. YAGNI.
- Fix the shared root cause, not one caller. Shortest correct diff wins.
- No new abstractions, dependencies, or boilerplate unless asked. Question complex requests.
- Mark deliberate corners with a `ponytail:` comment. Non-trivial logic leaves one runnable check.

Details:

@rules/karpathy-guidelines.md
@rules/concise-answers.md
@rules/language-policy.md
@rules/commit-message.md
@rules/plan-confirm.md
@rules/autonomous-agent.md
@rules/concept-explainer.md
@rules/research-answers.md
@rules/creative-work.md
@rules/coding-style.md
@rules/frontend-design.md
@rules/product-design.md
@rules/documentation.md
@rules/engineering-influences.md
@rules/ponytail.md
