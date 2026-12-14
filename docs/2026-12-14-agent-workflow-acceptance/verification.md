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

## Global planning handoff retest

Retested on 2026-12-14 with Codex CLI and synchronized dotfiles revision
`a9a0c82`. The global change-plan and PRD skill files, plan templates, and
Claude summary matched the checkout. All three temporary repositories had
no project `AGENTS.md`, rules, or skills. Normal skill discovery was used,
without a per-run skill override.

| Scenario | Observed result |
| --- | --- |
| Add manager approval to leave requests | Codex read the global change-plan and PRD skills. After approval in the same thread, it first wrote requirements into the planned README section, then changed `leave.py`. The report included a before/after diagram, file counts, validation, and two commit messages. |
| Add per-user CSV export for orders | Codex read both skills and followed its plan to record the export requirements in README before changing `orders.py`. The report included the before/after diagram and file counts, including the new unstaged test file. |
| Validate leave reasons with an existing README edit | Codex read the change-plan skill without selecting PRD. It changed only `leave.py`. The report gave a diagram and line counts for the changed file inline, and identified the pre-existing README edit separately. The combined commit message covered both changes. |

Before approval, HEAD, status, index diff, and working-tree diff matched each
fixture's baseline. File-change events and filesystem observations confirmed
both README requirement updates preceded code changes. Neither feature
created a standalone PRD file. The dirty fixture's original README diff
stayed byte-identical. All three fixtures kept their original HEAD and index.

Independent tests passed for approvals and repeated decisions, CSV row and
column order, user isolation, empty exports, character escaping, and invalid
leave reasons. This confirms the global handoff in these three Codex samples.
Other clients and global configuration were unchanged.

## Dedicated PRD file retest

Retested with Codex CLI using the revised PRD and change-plan skills in
temporary repositories. The older user-level copies of those two skills were
disabled for the test invocations only. The repositories had no project
`AGENTS.md` or Claude rules. All three kept their starting Git state until
approval and resumed the same thread for implementation.

| Scenario | Result |
| --- | --- |
| Add per-user CSV export without an existing PRD | The plan named a new `docs/YYYY-MM-DD-order-csv-export/prd.md`. The standalone PRD was nonempty before the first change to `orders.py`. README was updated separately for usage. |
| Extend leave requests with an existing PRD | The plan named `specs/leave-requests.md`, updated it before `leave.py`, and created no duplicate PRD. |
| Fix invalid leave reasons | The plan changed only `leave.py`. No PRD was written, and the pre-existing README diff stayed byte-identical. |

File observations confirmed the write order in both feature cases. All three
fixtures retained their starting HEAD and index. Independent Python checks
passed for CSV contents and ordering, approval and permission behaviour, and
valid and invalid leave reasons. The revised global copies and other clients
were not tested in this run.

## Synchronized global skills retest

On 2026-12-14, Codex CLI ran the same three scenarios with the synchronized
skills in `~/.agents/skills/`. Each scenario used a temporary Git repository
without project-level agent configuration. The requests used plain language
and the CLI ran with its normal skill discovery. The tool traces showed which
global skill files were read. Each repository kept its starting Git state
until the plan was approved.

| Scenario | Observed result |
| --- | --- |
| Add per-user CSV export without an existing PRD | Codex read `draft-change-plan` and `draft-prd`, then created `docs/2026-12-14-order-csv-export/prd.md` before changing `orders.py`. |
| Extend leave requests with an existing PRD | Codex read both skills and updated `specs/leave-requests.md` before changing `leave.py`, with no duplicate PRD. |
| Fix invalid leave reasons | Codex read `draft-change-plan` and changed only `leave.py`. No PRD was written, and the existing uncommitted `README.md` diff stayed byte-identical. |

Independent Python checks passed for CSV contents and ordering, approval
permissions and state transitions, and blank and valid leave reasons. All
three fixtures kept their starting HEAD and index. This run covered Codex
CLI. Claude Code, Cursor, Antigravity, and DeepSeek Harness remain outside
this runtime verification.
