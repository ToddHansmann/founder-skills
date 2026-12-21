# Example

Made up to show the format.

A successful close:

```
STATE   [execution] Closed clean. 2 commits pushed, 1 WIP snapshot kept local.

FACTS   pushed: fix refund email date, add retry to webhook  [git log origin/main]
        WIP snapshot: refund email template written, not yet sent in test  [git log -1, a1b2c3d]
        tests 84/84 at last run  [unverified: not re-run for the close]
        state file written, 2 open rows  [STATE.md]
        upkeep: 3 merged branches not deleted  [git branch --merged]  (warning only)

PENDING O-14 send one test refund email and read it. O-15 pricing question Q-12 waits until 2027-01-10;
        it does not block this close.

DECISIONS
(optional, applied at the next start)

Q-12: Defer

CLOSED  Session closed. Nothing further is expected. Run the start command to begin the next one.
```

The commit body of the state file's commit is the card:

```
close: refund email retry, half-done template saved

STATE   [execution] closed clean
FACTS   2 commits pushed; WIP a1b2c3d kept local
PENDING O-14, O-15
```

A close that fails keeps NEXT and is not closed:

```
STATE   [execution] Not closed. 1 blocker.

FACTS   open row O-16 has no owner  [STATE.md]
        2 warnings, not blocking: 3 merged branches, 1 orphan worktree  [git branch, git worktree list]

NEXT    Give O-16 an owner and a next step, then close again.
```
