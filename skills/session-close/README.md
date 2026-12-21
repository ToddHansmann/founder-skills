# session-close

Ends a session so the next one can start without working anything out again. It is a gate: if a check
fails, the session is not closed.

**Say:** "wrap up", "close out" or "close".

## What it writes

- **A state file** holding what is open right now, as a list of rows with an id, an owner and a next
  step. It is overwritten each close. Git keeps the history.
- **A close card** as the commit body of that file. Not a separate document.

There are no dated handoff files. [session-start](../session-start) reads the state file back.

## The seven steps

| Step | What it does | Why |
|---|---|---|
| 1. Verify work landed | Checks git status and the diff. If expected changes are missing, it stops and commits nothing | An agent can report a change that never reached disk |
| 2. Save unfinished work | Commits finished work granularly. Commits half-done work as a `WIP:` snapshot, explicit paths only, not pushed | Nothing is ever left only in a working tree |
| 3. Carried work becomes rows | Anything the next session must do becomes an open row in the state file | Notes get lost. Rows get tracked |
| 4. Run the checks | Real defects block the close. Housekeeping only warns | A gate that always needs an override is not a gate |
| 5. Sync and push | Fetch, pull with rebase, push the finished commits. Never forces. Hands deploying pushes to [deploy-guard](../deploy-guard) | Other people and tools commit too |
| 6. Write state and card | Updates the state file and commits it with the card as the body | The record is in git, next to the work |
| 7. Close | Reports in five blocks and ends on `CLOSED` | You can read it on your way out |

## The rules

- It never merges branches, pushes a branch you didn't work on, or deletes anything.
- Never `git add -A`. Explicit paths only.
- The card has no "carrying" line. The card may cite open rows. It never adds work that has no row.
- If you override a failed check, you say so in words and the card records it.

## What you see

Made up to show the format:

```
STATE   [execution] Closed clean. 2 commits pushed, 1 WIP snapshot kept local.
FACTS   refund email half done: template written, not sent in test  [WIP commit a1b2c3d]
PENDING O-14 send one test refund email and read it
CLOSED  Session closed. Nothing further is expected. Run the start command to begin the next one.
```

## The close format

The close report uses the same five-block envelope as [session-start](../session-start), in 15 lines.
The one difference is how it ends. On a successful close, `NEXT` becomes `PENDING` (what waits for next
time, owed by nobody yet) and the last line is always `CLOSED`. A session has one next action or it is
over, never both. Open decisions stay visible and optional. A failed close keeps `NEXT` and is not
closed. Full example: [references/example.md](references/example.md).
