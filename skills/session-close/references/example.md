# Example

Made up to show the format.

A successful close:

```
STATE   [execution] Closed clean. 3 commits pushed, handoff written.

FACTS   pushed: fix refund email date, add retry to webhook, update handoff  [git log origin/main]
        handoff written  [docs/handoffs/HANDOFF-27.04.12.md]
        tests 84/84 at last run  [unverified: not re-run for the handoff]
        refund email half done: template written, not yet sent in test  [handoff]

PENDING Send one test refund email and read it. Pricing question Q-12 is open until 2027-01-10;
        it does not block this close.

DECISIONS
(optional, applied at the next start)

Q-12: Defer

CLOSED  Session closed. Nothing further is expected. Run the start command to begin the next one.
```

A close that fails keeps NEXT and is not closed:

```
STATE   [execution] Not closed. 1 blocker.

FACTS   2 files uncommitted in the pricing page  [git status --short]

NEXT    Commit or discard the 2 pricing page files, then close again.
```
