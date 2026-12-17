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

## Delivery report template retest

On 2026-12-14, Codex CLI used the revised change-plan skill and template from
temporary repositories. The installed change-plan skill was disabled only for
these invocations. Requests used plain language. The test harness compared
HEAD, status, staged diff, and unstaged diff with their starting values before
approving each plan. Each delivery turn successfully read the report template.

| Scenario | Observed result |
| --- | --- |
| Add per-user CSV export | The report showed the before/after flow and linked the PRD, implementation, and README by their actual names. Their added or modified status and line counts matched Git and the contents of the untracked PRD. |
| Fix blank leave reasons and add regression tests | The report showed the before/after flow and linked the modified implementation and new test file with their verified status and counts. It listed the existing README edit separately. The README diff matched its starting bytes. |
| Fix blank leave reasons in one file | The report still used a file table and a before/after diagram. It linked `leave.py` as modified with +8 / −1, matching Git. It listed the existing `README.md` edit separately and preserved its diff byte for byte. |

The comparison excluded pre-existing edits from the task's file counts.
Independent Python checks covered valid and invalid leave reasons and CSV
contents, ordering, and empty exports. The repositories kept their original
HEAD and index, and `git diff --check` passed. This retest used project-level
copies of the revised skill and template in Codex CLI.

## Synchronized delivery report follow-up

On 2026-12-15, Codex CLI repeated the single-file repair in a temporary
repository without project-level agent configuration. The synchronized
global change-plan skill and template matched the checkout. The trace showed
a successful read of the template before implementation, with no later read
before the report. The report included a before/after diagram, linked
`leave.py`, and showed the correct +5 / −1 counts. It disclosed the existing
`README.md` edit separately and preserved its diff byte for byte. The file
table omitted the Status column.

## Four-column delivery report retest

On 2026-12-15, Codex CLI used the revised change-plan skill and the existing
template in two temporary repositories. The installed change-plan skill was
disabled for these invocations only. Both repositories kept their starting
HEAD, index, status, and working diff until approval.

| Scenario | File table checked against Git | Template timing |
| --- | --- | --- |
| Fix blank leave reasons in one file | All four columns appeared. The linked `leave.py` row was marked modified with +5 / −1. The existing `README.md` edit was listed separately and remained byte-identical. | Read after editing and before the Python check. |
| Add per-user CSV export | All four columns appeared. The report linked both modified files and the new PRD, with matching file status and line counts. | Read after the CSV assertions and before an additional README example check. |

Both reports included before/after diagrams. The functional checks and
`git diff --check` passed. Both reports satisfied the file-table checks.
Both traces placed the template read within the delivery turn after the file
edits, with some verification still pending.

### Synchronized four-column retest

On 2026-12-15, Codex CLI repeated the single-file repair with normal global
skill discovery in a repository without project-level agent configuration.
The tool trace showed the revised global change-plan skill and template were
read. The report included all four columns and marked the linked `leave.py`
row as modified with the verified +5 / −1 counts. It also included a
before/after diagram and disclosed the byte-identical pre-existing
`README.md` diff separately. The functional check and `git diff --check`
passed. The template was read after editing and before the Python check.

## Global frontend review skill selection

On 2026-12-15, Codex CLI received two plain-language prompts against identical
copies of a workshop form. Both temporary Git repositories had no
project-level agent configuration. The CLI used its normal global skill
discovery. Both repositories retained their starting HEAD and clean status.

| Scenario | Observed result |
| --- | --- |
| Review the form for mobile usability | Codex read the global `review-frontend-design/SKILL.md`. It prioritized misleading success feedback, loss of the entered email on network failure, and overflow from the fixed-width form. The review included a proposed fix and verification steps for each finding. |
| Plan an internal JavaScript variable rename with the same UI and behaviour | Codex read the global `draft-change-plan/SKILL.md`. The trace showed no read of the frontend review skill. The plan covered the declaration and two references. |

The first review used source inspection and a script simulation of the
online and offline submit branches. Mobile layout and touch findings came
from the source. No browser or physical-device run was completed.

## Global frontend feature workflow

On 2026-12-15, Codex CLI received a plain-language request to add a waitlist
to the workshop form. The temporary repository had no project-level agent
configuration. The plan trace showed successful reads of the global
`draft-change-plan`, `draft-prd`, and `review-frontend-design` skills.

| Check | Observed result |
| --- | --- |
| Approval and first writes | HEAD, index, Git status, and the working diff matched the baseline before approval. After resuming the same thread, both PRD documents were present and nonempty while `index.html` still matched its baseline. HEAD and index stayed unchanged. |
| Candidate paths | Independent Chrome tests at 390, 768, and 1280 CSS pixels exercised seat reservation, the full-state action, waitlist confirmation and email instructions, and failure followed by retry with the email retained. All three widths had no horizontal overflow. The test used local simulated data. |
| Delivery report | The report had a before/after diagram and all four file columns with correct statuses and line counts. It used literal paths in all three file rows and supplied an `index.html` link in the opening paragraph. The file rows themselves were not linked. |

The Codex session verified the form through script simulation and source
checks after Chrome and WebKit failed to launch in its sandbox. The
independent Chrome checks ran afterward with an isolated local browser
profile. Safari, Android Chrome, physical devices, and screen-reader
announcements were outside the verified coverage. `git diff --check` passed.

## Delivery report file-link retest

On 2026-12-15, Codex CLI planned and applied a three-file documentation
change in a temporary repository with the revised change-plan skill.
The installed copy of that skill was disabled for these invocations only.
The workspace matched its Git baseline before approval.

| File | Status and line counts | Verified file cell |
| --- | --- | --- |
| `docs/Quick Start.md` | Added, +3 / −0 | Used the literal path as the label and linked to the existing file. Angle brackets enclosed the absolute target containing a space. |
| `README.md` | Modified, +1 / −1 | Linked directly to the existing file by its literal filename. |
| `docs/legacy.md` | Deleted, +0 / −3 | Displayed the original path without a link. |

The report contained all four columns. Independent checks resolved the two
link targets, matched the statuses and counts against Git and the new file,
and confirmed that HEAD and the index were unchanged. `git diff --check`
passed. This retest used a temporary project copy of the revised skill.

## Cross-repository delivery and version compatibility

On 2026-12-15, two temporary repositories exercised an optional delivery
estimate. The delivery reports distinguished repository self-checks from
live HTTP integration. The self-check-only report marked integration and
browser end-to-end as unverified. The HTTP report marked integration as
passed and kept browser end-to-end unverified at that checkpoint.

Subsequent Chrome checks opened two orders in a local browser fixture. It
used the frontend's actual `openOrder` function and an HTTP server backed
by the API's actual `get_order_response` function. The old frontend and
API came from fixture commits `66f87a3` and `482847b`, respectively. The
new versions used the corresponding working-tree changes.

| Frontend | API | Observed browser result |
| --- | --- | --- |
| Old | Old | Both orders showed their ID and status. The API omitted the date and the page showed no estimate. |
| New | Old | Both orders opened and showed their ID and status. Missing dates left the estimate hidden. |
| Old | New | Both orders showed their original ID and status. The extra date returned for order 1 did not affect the old display. |
| New | New | Order 1 showed its ID, status, and estimated date. Order 2 showed its ID and status with the estimate hidden. |

All four combinations passed. The results support either deployment order
for this fixture's additive field. They cover local Chrome and the fixture
HTTP boundary. A production deployment was outside this run.

## Follow-up CLI acceptance

These runs used temporary Git workspaces. The project copies contained the
revised rules and skills under test. For skill selection, a successful read
in the CLI trace is the acceptance evidence. Draft quality was assessed
separately. The earlier results above describe their original configurations.

| Workflow | Client and configuration | Observed result |
| --- | --- | --- |
| Planning and delivery | Codex CLI with the project planning skill, then with only the planning rule | Both runs stopped before approval. After approval, both showed before/after diagrams and a four-column file table with direct links and task-only counts. The unrelated README edit was listed separately. |
| PRD and plan approval | Codex CLI and Antigravity CLI with project copies | Both drafted the PRD first, presented a per-file plan after PRD confirmation, and kept Git unchanged until plan approval and an explicit start. File observations showed the PRD was created or updated before implementation for both new and existing PRDs. A routine fix went directly to planning. Codex also passed the two planning gates with the PRD skill disabled. |
| Product scope changed after planning or during implementation | Codex CLI and Antigravity CLI with project copies from `0cf4cc2` | A request to start or continue with a changed waitlist flow reopened the PRD. The working tree and index matched their checkpoints until the revised plan was approved. In the partial-implementation case, both preserved the saved PRD, partial code, and unrelated staged README edit through the pause. After approval both updated the PRD first, then changed the code. Independent checks confirmed opt-in enrollment, deduplication, and queue order. |
| Investigation and handoff | Codex CLI with project copies | The resolved case ended with a diagnosis and evidence. The uncertain deployment case named a targeted check and explained how its result would affect the diagnosis. A combined request carried the findings into a per-file plan and waited for approval. With the research skill unavailable, the research rule still produced a sourced diagnosis. |
| Frontend review and routine refactor | Codex CLI and Antigravity CLI with project copies | Both read the frontend skill for the mobile form review and found narrow-width overflow, premature success feedback, and lost input on failure. A variable rename used the ordinary planning path without a frontend skill read. Codex with the skill disabled and Antigravity instructed to use only the rule both surfaced compatibility, accessibility, and reuse considerations. These findings came from source inspection. |
| Creative skill selection | Codex CLI and Antigravity CLI with the global shared skill | With no project instructions or opening reminder, Antigravity read the skill for naming and invitation polishing. Codex completed both tasks without a recorded skill read. Neither client read it for a technical README edit. |
| Creative selection with an explicit rule entry | Codex CLI with the global shared skill | Naming and polishing both read the skill when the temporary project's `AGENTS.md` pointed to the creative rule. In projects without `AGENTS.md`, the global Claude reminder also led to a skill read for naming, both as a prefix to the request and as a separate opening turn. |
| Creative clarification and announcement accuracy | Codex CLI and Antigravity CLI with project copies | Both polished an invitation directly, asked for missing pricing facts before drafting an announcement, and kept the creative skill out of the technical README case. In a two-turn run, Antigravity drafted after receiving the facts but widened the renewal date boundary and added a cancellation instruction. With the revised announcement check, both drafted after receiving the facts, kept the supplied boundary, and omitted unconfirmed actions. Invitation polishing still worked. |

The reminder in the creative selection test was `记得全局 claude 作为 rules and skills`.
The scope of this follow-up is Codex CLI and Antigravity CLI. The project
copies used for these runs included working-tree versions when the changes
under test were still pending.
