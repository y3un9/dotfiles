# dotfiles

[English](README.md)

用于 macOS 和 Windows（WSL）的个人配置仓库。这里集中存放 Shell 和编辑器配置、软件包清单、安装脚本，以及编程助手的规则。

## 仓库结构

```text
.
├── .agents/skills/                  # 共用技能
├── .claude/
│   ├── CLAUDE.md                    # Claude Code 指令和规则导入
│   ├── references/                  # 按需查阅的工程案例
│   └── rules/                       # 共用规则
├── .cursor/rules/claude-rules.mdc    # Cursor 使用共用规则的入口
├── AGENTS.md                        # 本仓库的编程助手指令
├── .bash_profile                    # Bash 登录配置
├── .bashrc                          # Bash 交互配置
├── .gitconfig                       # Git 配置
├── .tmux.conf                       # tmux 配置
├── .vimrc                           # Vim 配置
├── .vim/                            # Vim 配色和运行时文件
├── .wslconfig                       # Windows 宿主机上的 WSL 2 配置
├── brew/
│   ├── formulae                     # Homebrew formula 清单
│   └── casks                        # Homebrew cask 清单
├── node_deps                        # Node.js 软件包清单
├── scripts/
│   ├── brew.sh                      # Homebrew 安装脚本
│   ├── config_git.sh                # 个人 Git 配置脚本
│   ├── macos_zsh_to_bash.sh          # macOS 登录 Shell 配置脚本
│   └── nvm.sh                       # Node Version Manager 安装脚本
├── karabiner-elements/              # macOS 键位映射配置
├── PowerToys/Backup/                # Windows PowerToys 配置备份
└── subscriptions.opml               # 订阅源导出
```

## 使用配置

按自己的平台和工具选择需要的文件。软件包清单和脚本可以独立使用。
`scripts/config_git.sh` 会设置全局 Git 身份，`scripts/macos_zsh_to_bash.sh` 会更改登录 Shell。运行前先查看对应脚本。

## 共用技能

用自然语言描述需求即可。下面的请求示例展示了各技能适合自动触发的场景。

| 技能 | 请求示例 |
| --- | --- |
| [creative-writing](.agents/skills/creative-writing/SKILL.md) | 帮我们的社区活动想几个名字。 |
| [draft-change-plan](.agents/skills/draft-change-plan/SKILL.md) | 我想加 CSV 导出，先给我计划，等我确认再改。 |
| [draft-commit-message](.agents/skills/draft-commit-message/SKILL.md) | 给我一条覆盖所有未提交改动的综合 commit message。 |
| [draft-prd](.agents/skills/draft-prd/SKILL.md) | 我们想让采购申请由主管审批，帮我梳理需求。 |
| [research-brief](.agents/skills/research-brief/SKILL.md) | 查一下为什么订单筛选返回了所有订单，把依据给我。 |
| [review-frontend-design](.agents/skills/review-frontend-design/SKILL.md) | 帮我看看这个表单在手机上好不好用，并给出改进建议。 |

### 日常请求

- **规划新功能**：「给订单加 CSV 导出。先起草一份 PRD，我们一起讨论。」确认 PRD 后，再看逐文件实施计划。批准计划并说「开始」后才动手。
- **调查问题**：「查一下为什么订单列表是空的，把原因和证据给我。」加上「查完给我修复计划」，就能得到基于调查结果的改动方案。
- **换个会话继续同一主题**：「继续做订单导出。看看已有的主题文档，告诉我还剩什么。」如果仓库里有多个主题在进行，可以直接点名要继续的主题。

## 同步全局规则、参考资料和技能

在 macOS 或 WSL 上进入 dotfiles 仓库，运行下面这段命令，一起更新全局规则、参考资料和技能。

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

把 `sync_flags` 改为 `-avin` 可以预览三次复制。预览可能创建缺少的目标目录，目录里的文件保持原样。
同步从当前工作区读取文件，包含未提交的改动，也会保留本机额外的规则和技能。

`AGENTS.md` 是给当前仓库使用的指令，放在仓库根目录即可。其他工具的全局指令单独配置。

Claude Code 会读取同步后的规则，以及 `~/.claude/skills/` 里的技能。
`~/.agents/skills/` 是 [Codex](https://learn.chatgpt.com/docs/build-skills)、
[Cursor（本地）](https://cursor.com/docs/skills)、
[Antigravity App 和 CLI](https://antigravity.google/docs/skills/) 和
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/skill-filesystem/README.zh.md)
共用的技能目录。

如果想检查本机有哪些过时的 Claude 规则，可以只在规则目录里预览删除。

`rsync -avin --checksum --delete .claude/rules/ "$HOME/.claude/rules/"`

`~/.claude/` 还包含本机设置、会话和插件。请把这项预览限定在 `~/.claude/rules/`。
