---
name: draft-commit-message
description: Draft detailed and short Git commit messages from the requested repository changes. Use for commit message requests and post-edit commit message handoffs.
---

# Draft a commit message

Draft text only. A commit message request does not authorize staging, committing, pushing, or opening a pull request.

1. For each affected repository, use the requested scope. By default, cover all uncommitted changes, including work from before this task. Inspect `git status --short --branch`, the staged and unstaged diffs, and non-ignored untracked files. Read relevant new files before describing them. Count staged and unstaged changes to the same file once, while noting meaningful differences between the two versions. Skip clean repositories and already committed changes.
2. Check the branch for a ticket and recent subjects for the local convention. Use an English imperative subject in the form `TNS-XXXX type(scope): subject`. The scope is optional. Ask for the ticket if its applicability is unclear. Omit the prefix when the branch and repository convention show that no ticket applies.
3. Choose a subject that covers the common intent. For mixed changes, use the most significant applicable type and omit the scope when it would be misleading. In the detailed body, use separate bullets for distinct changes and explain why they matter.
4. Give one detailed and one short message per repository, in that order, in separate code blocks. Use the same subject for both. The detailed version includes the body. The short version has just the subject and trailer, separated by a blank line.

When the messages accompany a delivery report, end the entire reply after both versions with one **Suggested next step**. Use the report's substantive suggestion if present, or provide one concrete follow-up grounded in what changed or was verified. Before sending, compare it with earlier suggestions and retain a repeated action only while it remains the most useful unresolved step. Explain what still depends on it. Put routine reminders such as syncing updated skills in a separate sentence in the handoff body. If there is no concrete follow-up, say so. A standalone request for commit messages ends with the requested messages.

Use the harness-prescribed co-author trailer if one exists. Otherwise use the identity of the agent that did the work. For Claude, use `Co-Authored-By: Claude <actual model> <noreply@anthropic.com>`. For Codex, use `Co-Authored-By: Codex <noreply@openai.com>`. Use a configured identity on other clients. If the identity is unavailable, ask or mark it as pending instead of inventing one.

Use the Git convention `Revert "<original subject>"` for reverts and explain why in the detailed body. Mark breaking changes with `!` after the type or scope and include a `BREAKING CHANGE:` footer in the detailed message describing the migration.
