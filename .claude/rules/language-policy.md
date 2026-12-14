# Language Policy

Language requirements for agent instructions, code comments, replies, and documentation.

## Agent instructions

- Write agent instructions and rule files in English only, including files under `.claude/rules/`. Treat these files as instructions. The requirements for project documentation apply to documents such as PRDs, research notes, and guides.

## Code comments

- **Always English.** Every comment, JSDoc, docstring, and inline annotation in code is written in English, regardless of the language the user asked in.

## Replies (chat answers)

- **Match the question's language.** If the user asks in a non-English language, reply in that same language. If the user asks in English, reply in English.
- Code, identifiers, commands, and file paths stay as-is — only the prose around them follows the question's language.

## Project documentation and formal deliverables

- Documentation created for work projects and formal documents prepared for delivery must have two separate files: one in Simplified Chinese and one in English, regardless of the language of the request. Give each file one language for its prose. Keep both versions in sync, use the same structure and equivalent content, and link them to each other.
- Personal projects and repositories, such as `dotfiles` and `my-doc`, can keep everyday docs and notes in one language. Follow the language the user specifies or the existing convention.
