# decision-brief

How to ask a founder for a decision so they can answer in seconds, and so that silence means something.

**Say:** "I need you to decide", or let it run when `session-start` or `session-close` finds open
decisions. If you reply with a `DECISIONS` block, it applies it.

## What it produces

| Part | What it is | Why |
|---|---|---|
| Brief | Options, context, impact, risk, one recommendation, 22 lines at most | You can rule without opening anything else |
| Default if silent | Ends the risk line: what happens, and by when | Silence is your most common answer, so it needs a meaning |
| DECISIONS block | One line per decision, pre-filled with the recommendation | Approving is confirming, not writing |
| Applying a reply | Parse each line, record the ruling, refuse anything ambiguous | A wrong ruling is worse than an unapplied one |

## Why it is its own skill

Both session skills end in decisions, and the brief and reply block have their own rules. One skill
keeps those rules in one place, so a change does not need two edits. Full example:
[references/example.md](references/example.md).
