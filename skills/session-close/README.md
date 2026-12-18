# session-close

Ends a session so the next one can start without working anything out again.

**Say:** "wrap up", "close out" or "create a handoff".

## The six steps

| Step | What it does | Why |
|---|---|---|
| 1. Verify work landed | Checks git status and the diff. If expected changes are missing, it stops and commits nothing | An agent can report a change that never reached disk |
| 2. Commit granularly | One concern per commit, in your repo's message style. Never `.env` files or secrets | You can undo one thing without undoing everything |
| 3. Sync and push | Pull with rebase, then push. Never forces. Asks first if the push would deploy | Other people and tools commit too |
| 4. Update the memory | A dated handoff, or your `CLAUDE.md` and `TODO.md`, in whichever style the repo already uses | The next session reads this, not your chat history |
| 5. One first task | Exactly one action for next time, never a list | A list is a decision you have to make again |
| 6. Close | Commits, document and first task in five lines or fewer | You can read it on your way out |

## The rules

- It never merges branches, pushes to a branch you didn't work on, or deletes anything.
- If tests or a build ran, their last state goes in the handoff. They aren't re-run just to write it.
- A session that ends mid-task says so: what's half done, what's verified and what's untested.

## What you see

Made up to show the format:

```
Pushed 3 commits: fix refund email date, add retry to webhook, update handoff
Handoff: docs/handoffs/HANDOFF-27.04.12.md
Tests 84/84 at last run. Refund email is half done: template written, not sent in test.
First task next session: send one test refund email and read it.
```

It pairs with [session-start](../session-start), which reads what this writes.
