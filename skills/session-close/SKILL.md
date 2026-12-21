---
name: session-close
description: End-of-session ritual. Verify work landed on disk, commit granularly, rebase-pull and push, update the repo's handoff or memory doc, and state exactly one first task for next session, then report in a fixed short format that ends on a CLOSED line. Use at the end of any working session, or when the user says "wrap up", "close out", or "create a handoff".
---

# session-close

End the working session so the next one resumes with zero re-derivation. Follow the steps in order; do
not skip the verification steps.

## Steps

1. **Verify work landed.** Run `git status --short` and `git --no-pager diff --stat`. If expected changes
   are missing from disk, STOP and report. Do not commit.
2. **Commit granularly.** Stage related changes together, one concern per commit, with descriptive
   messages following the repo's convention (`Fix <component>: <cause>` / `Add <feature>: <detail>`).
   Never stage `.env*` or secrets. Never commit to a protected path without explicit instruction this
   session.
3. **Sync and push.** `git pull --rebase` (add `--autostash` if the tree is dirty), then push.
   Fetch-first rejections are normal when something else commits to the same branch: rebase, don't
   force. If pushing this branch deploys to production, ask first.
4. **Update the repo's memory doc:**
   - **Dated-handoff repos:** create `docs/handoffs/HANDOFF-YY.MM.DD.md` following the existing handoff
     structure (current state, work completed, prompts issued, observations, debugging notes, next
     priorities, tool notes). Repeat the repo's standing guardrails verbatim.
   - **Living-doc repos:** update the current-state and changelog sections of `CLAUDE.md`, check off
     completed `TODO.md` items, and add newly discovered tasks.
5. **One first task.** End the doc with exactly ONE explicit "first task for next session": a single
   action, not a list.
6. **Close.** Report in the format below.

## The close format

Use the same five-block envelope as `session-start`: STATE, DECIDE, FACTS, NEXT, DETAIL, in that order.
STATE is one line with the session mode and the verdict. FACTS carry a source in brackets, or
`[unverified]`. A recommendation never goes in FACTS. Budget: 15 lines, not counting briefs
([decision-brief](../decision-brief), 22 lines each) or DETAIL.

Then one thing changes, **only when the close succeeds**:

| Open session | Closed session |
|---|---|
| `NEXT`: exactly one action owed now | `PENDING`: what waits for next session, owed by nobody yet |
| ends on DECISIONS or DETAIL | ends on `CLOSED`, always the last line |

- `NEXT` and `PENDING` never appear together. A session has one next action or it is over.
- Open decisions stay visible, reframed as input for next time. The DECISIONS block still prints, marked
  optional. A reply to it is applied at the next start.
- `CLOSED` is last, after DETAIL, with one fixed sentence: nothing further is expected, and the start
  command begins the next session. Nothing prints below it.
- A close that **fails** is not closed. It keeps `NEXT`, and the one action is clearing the blockers.

**Why:** a passing close that still ends on a live-looking NEXT reads as an open session. The last line
should settle it. And the briefs are for you to rule on, so they are not allowed to block the close.

A full example is in [references/example.md](references/example.md).

## Rules

- Never merge branches, never push to a branch you didn't work on, never delete anything.
- If tests or a build ran this session, record their last known state in the doc. Don't re-run them just
  for the handoff.
- If the session ended mid-task, say so explicitly in the doc: what's half-done, what's verified, what's
  untested.
