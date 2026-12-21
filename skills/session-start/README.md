# session-start

A gate at the front of a working session. It reads and reports, and changes nothing.

**Say:** "start the session", or let it run when you feed in a task document or come back after an
interruption.

## The six steps

| Step | What it checks | What goes wrong without it |
|---|---|---|
| 1. Right repo | The folder matches the project the task names, and the named files exist | An agent does careful work in the wrong project |
| 2. Load context | Reads the last handoff, or `CLAUDE.md` and `TODO.md`, and states the recorded first task | You re-explain yesterday, or quietly drop it |
| 3. Git state | Uncommitted files, unpushed commits, commits upstream you don't have | Edits land on stale code |
| 4. Env guard | `.env` files untouched and any fail-loud guards intact, without reading their contents | A secret is exposed, or a safety check is gone |
| 5. Leftover work | Background agents or reports from an earlier session on the same job | The same work is paid for twice |
| 6. Verdict | Six lines at most, ending in GO or NO-GO | You find the problem halfway through |

## What you see

Made up to show the format:

```
repo ✓ (orders-app)
context: handoff 04-12 loaded. First task: finish the refund email. Today's task extends it.
git: 2 files uncommitted, 3 commits behind origin
env guard ✓
background work: none
NO-GO: pull and settle the 2 files first.
```

## The rules

It never commits, pulls, edits or deletes. A NO-GO is a success: it says what's wrong and waits.

It pairs with [session-close](../session-close), which writes the handoff this one reads.

## The executive format

The report is not free prose. It is a fixed envelope, so you read less and the chat costs fewer tokens:

| Block | For | Budget |
|---|---|---|
| STATE | What is true now, the session mode, GO or NO-GO | 1 line |
| DECIDE | One [decision brief](../decision-brief) per open decision | 22 lines each |
| FACTS | Verified items, each with its source, or marked `[unverified]` | as needed |
| NEXT | Exactly one recommended action | 1 to 2 lines |
| DETAIL | Reasoning, collapsed until you ask | hidden |

The whole report fits 25 lines. Then it shows a startup menu and **waits for your pick**. Its ranking is a
recommendation, not the agenda. Full example: [references/example.md](references/example.md).
