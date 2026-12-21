# session-start

A gate at the front of a working session. It reads and reports, and changes nothing.

**Say:** "start the session", "where were we", or let it run when you feed in a task document or come
back after an interruption.

## What it reads

One state file that [session-close](../session-close) wrote: what is open right now, as a list of rows
with an id, an owner and a next step. It is overwritten each close, so it is never stale and never long.
There is no pile of dated handoff files to read.

## The seven steps

| Step | What it checks | What goes wrong without it |
|---|---|---|
| 1. Right repo | The folder matches the project the task names, and the named files exist | An agent does careful work in the wrong project |
| 2. Read the state | The state file, `CLAUDE.md` and the last close card | You re-explain yesterday |
| 3. Reconcile carryover | Every open row from last time is done, deferred or blocked | Work is quietly dropped between sessions |
| 4. Git state | Fetches, then lists uncommitted files, unpushed commits, upstream commits and any `WIP` snapshot | Edits land on stale code, or over saved work |
| 5. Env guard | `.env` files untouched and any fail-loud guards intact, without reading their contents | A secret is exposed, or a safety check is gone |
| 6. Leftover work | Background agents or reports from an earlier session on the same job | The same work is paid for twice |
| 7. Verdict | A fixed report ending in GO or NO-GO, then a menu | You find the problem halfway through |

## What you see

Made up to show the format:

```
STATE   [execution] NO-GO. Right repo, but 3 commits behind origin and 2 files uncommitted.
FACTS   2 open items carried: O-14 done, O-15 blocked  [STATE.md]
NEXT    Pull with rebase and settle the 2 uncommitted files.
```

## The rules

It never commits, pulls, edits or deletes. If a step could not run, line one says so. A NO-GO is a
success: it says what's wrong and waits.

It pairs with [session-close](../session-close), which writes the state this one reads.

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
