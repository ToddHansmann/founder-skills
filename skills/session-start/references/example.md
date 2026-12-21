# Example

Made up to show the format.

```
STATE   [execution] NO-GO. Right repo, but 3 commits behind origin and 2 files uncommitted.

DECIDE  DECISION REQUIRED
        Q-12 Raise the starter plan price
        Options    Approve / Reject / Defer
        Context    - Starter has been $19 since launch.
                   - Three of five recent trial users asked about a higher tier.
        Impact     - New customers pay $24; existing keep $19.
                   - Pricing page copy changes (about 1 hour).
        Risk       Waiting costs about $5 per new customer.
                   If silent: stays Deferred, back on 2027-01-10.
        Recommend  Approve. Small, reversible, existing customers untouched.

FACTS   last close 04-12; 2 rows carried  [git log -1 STATE.md]
        O-14 "finish the refund email": still open, today's task extends it  [STATE.md]
        O-15 "check webhook retries": done, 3 retries seen in the log  [dashboard, 04-13]
        2 files uncommitted, 3 behind origin  [git status -sb]
        env files untouched, guard intact  [git ls-files, existence only]
        no background work found  [task list]
        last test run 84/84, 2 days old  [unverified: not re-run]

NEXT    Pull with rebase and settle the 2 uncommitted files, then finish the refund email.

DECISIONS

Q-12: Approve
```

After the report, the menu:

```
Highest priority: Orders app (the refund email blocks a customer reply).

Choose today's focus:
1. Orders app (recommended)
2. Marketing site
3. Newsletter
4. Other
```

Then the agent waits. It does not pull, edit or plan until the founder answers.
