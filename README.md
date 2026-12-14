# dotfiles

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
Codex, Cursor, Antigravity, and DeepSeek Harness can discover the shared
skills in `~/.agents/skills/`. Start a new session and ask for a commit
message in plain language to check automatic skill selection.

To look for obsolete Claude rules, preview deletions only inside the rules
directory with `rsync -avin --checksum --delete .claude/rules/ "$HOME/.claude/rules/"`.
Do not use `--delete` across `~/.claude/`, which also contains local settings,
sessions, and plugins.
