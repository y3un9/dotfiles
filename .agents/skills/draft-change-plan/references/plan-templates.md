# Plan templates

**Clarify the requirement**

```text
[Relevant context]
[Question about the unresolved requirement]

- [Option] — [Interpretation and effect on the outcome]
  [Repeat for each plausible interpretation]

[Ask the user to choose or describe another interpretation]
```

**Compare implementation approaches and show a draft plan**

```text
[Confirmed goal and relevant constraints]

- [Approach] — [How it works]
  - Reliability / Risk / Innovation: [Rating and reason for each]
  - Benefits: [Benefits]
  - Drawbacks: [Drawbacks and relevant risks]
  [Repeat for each viable approach]

[Recommended approach and reason]

[Draft plan for the recommended approach]
- [Likely files or modules, including documents to create or update, and intended changes]
- [Current workflow and data flow diagram, plus the proposed path where useful]
- [Verification per core PRD criterion, including any required environment or dependency. For work without a PRD, list the relevant checks briefly.]

[Ask the user to choose an approach]
```

For material decisions, consider a proven approach from a comparable
context, an adaptation from another context, and a new approach with a clear
benefit. Use only options with meaningful differences and explain what
evidence would resolve an unverified rating.

For behaviour changes, show the current flow from the real trigger with
actors, handoffs, key inputs and outputs, state changes, and relevant
branches. Cite the source and distinguish runtime checks, source
inspection, and inference. Show the proposed flow from the same trigger
when it clarifies the decision.

| Repository | File | Planned change |
| --- | --- | --- |
| [Repository] | [Path] | [What will change, why, and how to verify it] |

**Example for a persisted data format change**

| Stage | Plan and verification |
| --- | --- |
| Compatibility | Deploy a reader that accepts both JSON formats while writers still produce the old format. Verify both readers can consume the data during the rollout. |
| Cutover and retry | Switch writers only after all readers are compatible. Convert via a temporary file and replace the original atomically. Simulate interruption before replacement and rerun to check that records are preserved and the conversion is safe to retry. |
| Rollback | If deployed readers fail, stop new-format writes. Keep the compatible reader in service, or convert the current data to the old format where conversion preserves the records and fields needed for recovery. Check records written after cutover and run the old reader and writer before restoring the old version. |

**Example for an API field consumed by a separate frontend repository**

Verify the API and frontend checkouts and branches. Agree on the field's
type, meaning, and absence behaviour before the two teams develop in parallel.

| Step | Dependency and check |
| --- | --- |
| Develop | The API adds an optional delivery estimate. The frontend tests responses with and without the field using the agreed contract. |
| Release and verify | Check that the old frontend still works with the new API and that the new frontend shows its existing fallback with the old API. Verify the field through the actual API endpoint. |
| Enable | Enable the estimate in the target environment after the new frontend and API pass a check through the order details page. Keep the fallback usable if either side is rolled back. |

## Delivery report

Start both paths from the same trigger for a change in behaviour or workflow.
Reuse the current flow from the plan when possible. Show changed inputs,
outputs, records, and recovery branches. If the previous path is unknown,
state that in the before view. Identify the paths actually verified.
Use Mermaid when supported, or a small fenced text diagram:

```text
Before  [Trigger] → [Previous path] → [Result]
After   [Trigger] → [Implemented path] → [Result]
                        └─ [Failure or branch] → [Result]
```

Compare actual files with the task-start Git baseline, including newly
created untracked files. Use the same four columns for a single file.
Give each file an explicit status and link directly to existing files in
the File cell where links are supported. Use the literal filename or
repository-relative path as the link label and the absolute filesystem
path as the target. Wrap targets with spaces in angle brackets. Use plain
text or inline code for deleted files or unavailable links. Mark line
counts unavailable for binary files.

| File | Status | Additions / deletions | What changed |
| --- | --- | ---: | --- |
| `path/to/file` | Modified | +[n] / −[n] | [Intended change and result] |

List any pre-existing changes separately and flag same-file overlap. Call out
planned files that were missed and actual changes outside the plan. Mark
counts or attribution unavailable when they cannot be established. Report the
verification results and which paths remain unverified.

For PRD-backed work, carry the same criterion labels from the plan into the
report. In the plan, pair each label with the check you intend to run and
any dependency. In the report, give the result and evidence or blocker.

| PRD criterion | Result | Evidence or blocker |
| --- | --- | --- |
| Keep the email after a failed waitlist submission | Passed | A browser test triggered the failure and confirmed the email remained available for retry. |
| Deliver a real invitation email when a seat opens | Not verified | The local simulation has no mail service or test inbox. |

Use Failed when a check runs and the criterion is not met.

For cross-repository delivery, record the evidence separately for each
verification level. This example uses the updated frontend and API working
trees in a local environment.

| Verification | Result | Evidence or blocker |
| --- | --- | --- |
| Frontend self-check | Passed | The component rendered the estimate and the missing-field fallback from fixture responses. |
| API self-check | Passed | The response test covered an order with an estimate and one without it. |
| Frontend–API integration | Passed | The frontend client requested the order from the local HTTP server and consumed the returned estimate. |
| End-to-end order details | Not verified | A browser run from opening order details to seeing the estimate is still pending. |

End the reply with one clearly labelled **Suggested next step**, after
all other sections and any commit messages.
Recommend one concrete action and explain why it matters. For example,
“Refresh export history after a successful export so users can see the new
entry without reloading.” A targeted verification or Git action can be the
recommendation when it serves a specific goal. The user decides whether to
stage, commit, pause, or continue. If there is no concrete follow-up, say so.
Place routine reminders such as syncing edited skills in the handoff body,
and use the final line for the next substantive action.

**Example with a pre-existing local edit**

```markdown
| File | Status | Additions / deletions | What changed |
| --- | --- | ---: | --- |
| [leave.py](leave.py) | Modified | +5 / −1 | Reject blank reasons before saving a request. |
| [tests/test_leave.py](tests/test_leave.py) | Added | +12 / −0 | Cover invalid reasons and confirm that failed submissions save no record. |

Pre-existing work preserved in this example is the local edit to
[README.md](README.md).
```

**Example with staged and unstaged edits in the same file**

```markdown
| File | Status | Additions / deletions | What changed |
| --- | --- | ---: | --- |
| [settings.py](settings.py) | Modified | +3 / −1 | Reject a non-positive batch size. |

Pre-existing edits in settings.py are the staged title update and the
unstaged colour change. The index and both edits were preserved.
```

The +3 / −1 comes from comparing the final file with its saved working-tree
contents before this task. The index and HEAD each describe a different
baseline. If the comparison cannot establish what belongs to the task,
mark the affected counts or attribution as unavailable.
