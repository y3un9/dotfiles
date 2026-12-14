# Agent rules

Shared rules live in `.claude/rules/`. For each rule below, read the file in
this repo first; if it does not exist, read `~/.claude/rules/<same name>`.
A repo-level file replaces the global one of the same name.

Rules: karpathy-guidelines, concise-answers, language-policy, commit-message,
plan-confirm, autonomous-agent, concept-explainer, research-answers, creative-work,
coding-style, frontend-design, product-design, documentation,
engineering-influences, ponytail

Also read `.claude/CLAUDE.md` (fall back to `~/.claude/CLAUDE.md`) for the summary.

Discover shared skills in `.agents/skills/` and select them based on the
task. Automatically use `draft-commit-message` for commit message requests and
post-edit commit message handoffs when available.

## Maintain shared rules and skills

- Edit rules and skills in this repository. After changing a rule or skill,
  remind the user to run the sync block in [README.md](README.md). The user
  runs the sync, which updates the global Claude rules and the copies in
  `~/.claude/skills/` and `~/.agents/skills/`.
- For every rule or skill change, check `.claude/CLAUDE.md` and update the
  affected summary, rule import, or skill selection instructions when they
  change. For rule additions, renames, or removals, check this file and the
  Cursor rule list as well. Keep detailed workflows in their skill files.
