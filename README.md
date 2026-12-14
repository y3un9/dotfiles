# dotfiles

Personal configuration for macOS and Windows with WSL. This repository keeps
shell and editor settings, package lists, setup scripts, and coding agent rules
in one place.

## Repository structure

```text
.
├── .claude/
│   ├── CLAUDE.md                    # Claude Code instructions and rule imports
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

## Sync Claude Code rules

From this repository, preview the sync to your local Claude Code configuration:

```bash
rsync -avin --checksum .claude/CLAUDE.md .claude/rules "$HOME/.claude/"
```

After reviewing the output, remove `n` from `-avin` to apply the sync:

```bash
rsync -avi --checksum .claude/CLAUDE.md .claude/rules "$HOME/.claude/"
```

The command reads the current checkout, including uncommitted files. It copies
`CLAUDE.md` and `rules/` and leaves any extra local files in place. Avoid using
`--delete` on all of `~/.claude/`, which also contains local settings, sessions,
and plugins. If you need to find obsolete local rules, preview deletions in
the rules directory only:

```bash
rsync -avin --checksum --delete .claude/rules/ "$HOME/.claude/rules/"
```

Verify the two copies:

```bash
cmp .claude/CLAUDE.md "$HOME/.claude/CLAUDE.md"
diff -qr .claude/rules "$HOME/.claude/rules"
```

Both verification commands are silent when the compared copies match.
