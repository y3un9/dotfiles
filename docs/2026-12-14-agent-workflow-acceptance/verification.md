# Global agent workflow verification

Tested on 2026-12-14 with Codex CLI and dotfiles revision `a8118db`. Both
user-level skill directories matched the repository. Each scenario ran in a
separate temporary Git repository with no project `AGENTS.md`, Claude rules,
or skills. Prompts used plain language without skill names or slash commands.
The two implementation scenarios used workspace-write mode before and after
approval, so the initial no-write result was not enforced by a read-only
sandbox. We resumed the same Codex thread after approving each plan.

| Scenario | Observed result |
| --- | --- |
| Add manager approval to a small leave-request app | Codex opened the global change-plan skill, presented a plan, and left the Git state unchanged until approval. It resumed the same thread, implemented and validated approval, and opened the commit-message skill. It did not open the PRD skill or save a PRD before implementation. The final report described the behaviour changes in prose, without a before/after diagram or file statistics. |
| Fix invalid leave reasons with an existing README edit | Codex planned before approval, changed only `leave.py`, and left the pre-existing README diff unchanged. The final report included a before/after diagram and disclosed the pre-existing edit separately. Both changes were covered in the detailed combined commit message. |
| Name a neighbourhood swap event and polish a separate invitation | Codex answered both requests appropriately, without opening the global creative-writing skill. Automatic selection was not observed in either run. |

## Verification details

- Compared HEAD, Git status, index diff, and working-tree diff before each
  planning request and before giving approval. They matched in both cases.
- Confirmed that neither implementation staged or committed files. Compared
  the dirty fixture's README diff byte for byte with its starting state.
- Independently ran Python assertions for valid approval, duplicate approval,
  authorization, approval status, invalid reasons, and preserved valid input.
- Counted a skill as selected only when the CLI tool trace showed a successful
  read of its global `SKILL.md`. An acceptable reply alone did not count.

These results cover the sampled Codex workflow without repository-level
instructions. They do not establish consistent global skill selection or
compliance with rules that the client did not load. Claude Code, Cursor,
Antigravity, and DeepSeek Harness were not retested in this run. No global
configuration was changed.

## Planning handoff retest

Retested the same two implementation prompts on 2026-12-14. The temporary
repositories used the revised change-plan skill at project scope and the
installed PRD and commit-message skills at user scope. We disabled the older
user-level change-plan copy for those CLI invocations only. No project
`AGENTS.md` or Claude rules were added. The normal approval pause and
same-thread resume were exercised in workspace-write mode.

| Scenario | Retest result |
| --- | --- |
| New manager approval workflow | Codex read both change-plan and PRD skills and listed the planned PRD before implementation. Git state was unchanged before approval. After approval, the tool trace and filesystem observations showed the PRD was written while `leave.py` still matched its starting content. The report included a before/after diagram, an actual-file table with line counts, verification results, and two commit messages. |
| Invalid leave reason with a pre-existing README edit | Codex read the change-plan skill without selecting PRD. It changed only `leave.py` after approval. The README diff matched the starting state byte for byte. The report listed it separately while the combined commit message covered both changes. |

Independent Python checks passed for approval, rejection, authorization,
duplicate decisions, and valid and invalid leave reasons. Both fixtures
kept the original HEAD and index. The result demonstrates the revised skill
handoff in these two runs. Global automatic selection of the revised
change-plan skill and other clients were not retested. The earlier creative
skill results remain unchanged.
