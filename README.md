# dotfiles

[简体中文](README.zh-CN.md)

Personal configuration for macOS and Windows with WSL. This repository keeps
shell and editor settings, package lists, setup scripts, and coding agent rules
in one place.

## Repository structure

```text
.
├── .agents/skills/                  # Shared agent skills
├── .claude/
│   ├── CLAUDE.md                    # Claude Code instructions and rule imports
│   ├── references/                  # Engineering examples read when relevant
│   └── rules/                       # Shared agent rules
├── .cursor/rules/claude-rules.mdc    # Cursor entry point for the shared rules
├── AGENTS.md                        # Repository instructions for coding agents
├── .bash_profile                    # Bash login shell configuration
├── .bashrc                          # Interactive Bash configuration
├── .gitconfig                       # Git configuration
├── .tmux.conf                       # tmux configuration
├── .vimrc                           # Vim configuration
├── .vim/                            # Vim color scheme and runtime directories
├── .wslconfig                       # Windows host configuration for WSL 2
├── brew/
│   ├── formulae                     # Homebrew formula list
│   └── casks                        # Homebrew cask list
├── node_deps                        # Node.js package list
├── scripts/
│   ├── brew.sh                      # Homebrew installer
│   ├── config_git.sh                # Personal Git settings
│   ├── macos_zsh_to_bash.sh          # macOS login shell setup
│   └── nvm.sh                       # Node Version Manager installer
├── karabiner-elements/              # macOS keyboard remapping settings
├── PowerToys/Backup/                # Windows PowerToys settings backup
└── subscriptions.opml               # Feed subscription export
```

## Use the configuration

Start with the files for your platform and tools. The package lists and scripts
can be used independently. Review `scripts/config_git.sh` before running it
because it sets the global Git identity. Review
`scripts/macos_zsh_to_bash.sh` before running it because it changes the login
shell.

## Shared skills

Describe what you want in plain language. These examples show when each skill
can be selected automatically.

| Skill | Example request |
| --- | --- |
| [creative-writing](.agents/skills/creative-writing/SKILL.md) | Suggest names for our community event. |
| [draft-change-plan](.agents/skills/draft-change-plan/SKILL.md) | Give me a plan for adding CSV export before making changes. |
| [draft-commit-message](.agents/skills/draft-commit-message/SKILL.md) | Give me a combined commit message for all uncommitted changes. |
| [draft-prd](.agents/skills/draft-prd/SKILL.md) | We want purchase requests to go through manager approval. Help me work out the requirements. |
| [research-brief](.agents/skills/research-brief/SKILL.md) | Trace why the order filter returns all orders. Show me the evidence. |
| [review-frontend-design](.agents/skills/review-frontend-design/SKILL.md) | Review this form on mobile and suggest usability improvements. |

### Everyday requests

- **Plan a feature.** “Add CSV export for orders. Work out the requirements
  and give me a file-by-file plan before editing.” Review the PRD path and
  acceptance checks in the plan, then say “Start” to approve the edits.
- **Investigate a problem.** “Find out why the order list is empty. Give me
  the cause and evidence.” Add “Then propose a fix” to get a change plan
  based on the findings.
- **Resume a topic in a new session.** “Continue the order export work.
  Check the existing topic docs and tell me what is left.” If the repo has
  several active topics, name the one you want to continue.

## Sync global agent rules, references, and skills

From the dotfiles checkout on macOS or WSL, run this block to update your
global rules, references, and skills together:

```bash
(
  set -e
  sync_flags=-avi
  mkdir -p "$HOME/.claude/skills" "$HOME/.agents/skills"
  rsync "$sync_flags" --checksum .claude/CLAUDE.md .claude/rules .claude/references "$HOME/.claude/"
  rsync "$sync_flags" --checksum .agents/skills/ "$HOME/.claude/skills/"
  rsync "$sync_flags" --checksum .agents/skills/ "$HOME/.agents/skills/"
)
```

Set `sync_flags=-avin` to preview all three copies. The preview can create
missing destination directories, but it leaves their files untouched.
The block reads the current checkout, including uncommitted files. It
preserves extra local rules and skills.

`AGENTS.md` contains instructions for working in this repository. Keep it at
the repository root. Global instructions for other tools are configured separately.

Claude Code reads the copied rules and the skills in `~/.claude/skills/`.
`~/.agents/skills/` is shared by [Codex](https://learn.chatgpt.com/docs/build-skills),
[Cursor locally](https://cursor.com/docs/skills),
[Antigravity App and CLI](https://antigravity.google/docs/skills/), and
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/skill-filesystem/README.md).

To look for obsolete Claude rules, preview deletions only inside the rules
directory with `rsync -avin --checksum --delete .claude/rules/ "$HOME/.claude/rules/"`.
Do not use `--delete` across `~/.claude/`, which also contains local settings,
sessions, and plugins.
