---
name: session-close
description: End-of-session gate that fails closed. Check that the work landed and the state is sound, commit unfinished work as a WIP snapshot, turn anything carried over into a tracked open item, write the state file and a close card in the commit body, and end on a CLOSED line. Use at the end of any working session, or when the user says "wrap up", "close out" or "close".
---

# session-close

End the session so the next one starts without working anything out again. This is a gate, not a
ritual: it **verifies, and refuses to close if a check fails**. Follow the steps in order.

## Where the record lives

- **The state file** (for example `STATE.md`, or wherever `CLAUDE.md` says) is the only record of what is
  open. This close is its only writer. It is overwritten each time, never appended to, because git keeps
  the history. It holds a short current-state paragraph and an `## Open` list: one row per thing someone
  still has to do, with an id, one line, an owner and the next step.
- **The close card** is the commit body of the state file's commit. It is not a file. No session writes a
  document about itself.
- There are no dated handoff files. If the repo has an old habit of them, stop adding to it.

## Steps

1. **Verify the work landed.** `git status --short` and `git --no-pager diff --stat`. If an expected
   change is missing from disk, STOP and report. Do not commit a guess.
2. **Save unfinished work.** Anything uncommitted is committed now. Finished work goes in the usual
   granular commits (one concern each, in the repo's message style). Unfinished work goes in a
   `WIP:` snapshot commit that says what is half done. **Stage explicit paths. Never `git add -A` or
   `git add .`, never `.env*` or secrets.** A WIP snapshot is not pushed.
3. **Turn carried work into rows.** Anything the next session must do becomes an `## Open` row in the
   same commit as the state file. "A step too small to be a row is still a row." Prose such as "next
   time, remember to..." is not a record: it gets lost, and it can be lost in opposite directions, so
   one step vanishes while a follow-up you already sent still shows as owed.
4. **Run the checks** below. Defects block. Upkeep warns.
5. **Sync and push.** `git fetch`, then `git pull --rebase` (add `--autostash` if the tree is dirty), then
   push the finished commits. Never force. If pushing this branch deploys, stop and use
   [deploy-guard](../deploy-guard) first.
6. **Write the state and the card.** Update the state file, then commit it with the card as the body:

```
close: <one line of what this session did>

STATE   [execution] closed clean
FACTS   <what landed, with sources>
PENDING O-14, O-15 (open rows; the card cites ids and never introduces work)
```

7. **Report in the close format**, ending on `CLOSED`.

There is no `Carrying:` line on the card. The card may cite row ids. It never adds work that has no row.

## The checks

| Kind | Check | On failure |
|---|---|---|
| **Defect** | Nothing uncommitted is left in the tree | Block. Commit or WIP-snapshot it |
| **Defect** | The state file parses and every open row has an id, owner and next step | Block |
| **Defect** | Protected files (the ones `CLAUDE.md` or your rules name) are untouched this session | Block |
| **Defect** | The declared session mode (build the product, or build the process) matches what was done | Block |
| **Upkeep** | Old branches, orphan worktrees, decisions with no recorded outcome | Warn, list, do not block |

**A gate that always needs an override is not a gate.** If every close passes only by override, people
stop trusting the checks and the gate fails open in practice. So housekeeping warns and real defects
block, and both sides are worth a test. If you do override a defect, the instruction comes from the
founder, in words, and the card records it: what was overridden and why.

## The close format

The same five-block envelope as [session-start](../session-start): STATE, DECIDE, FACTS, NEXT, DETAIL, in
that order. STATE is one line with the session mode and the verdict. FACTS carry a source in brackets, or
`[unverified]`. A recommendation never goes in FACTS. Budget: 15 lines, not counting briefs
([decision-brief](../decision-brief), 22 lines each) or DETAIL.

One thing changes, **only when the close succeeds**:

| Open session | Closed session |
|---|---|
| `NEXT`: exactly one action owed now | `PENDING`: what waits for the next session, owed by nobody yet |
| ends on DECISIONS or DETAIL | ends on `CLOSED`, always the last line |

- `NEXT` and `PENDING` never appear together. A session has one next action or it is over.
- Open decisions stay visible, marked optional. A reply is applied at the next start.
- `CLOSED` is last, after DETAIL, with one fixed sentence: nothing further is expected, and the start
  command begins the next session. Nothing prints below it.
- A close that **fails** is not closed. It keeps `NEXT`, and the one action is clearing the blockers.

**Why:** a passing close that still ends on a live-looking NEXT reads as an open session. The last line
should settle it. And the briefs are for you to rule on, so they never block the close.

A full example is in [references/example.md](references/example.md).

## Rules

- Never merge branches, never push a branch you didn't work on, never delete anything.
- Never end a session with uncommitted work. Unfinished is committed as WIP, not left in the tree.
- If tests or a build ran this session, record their last known state. Don't re-run them just to close.
- If the session ended mid-task, the WIP commit and the open row say what is half done, what is verified
  and what is untested.
