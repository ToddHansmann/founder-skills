---
name: decision-brief
description: Put a decision in front of the founder as a short brief with a recommendation and a default-if-silent, and collect the answer in one reply block. Use when work needs a founder ruling (approve, reject, defer, pick an option), when a report has open decisions, or when the founder replies with a DECISIONS block.
---

# decision-brief

A decision is the most expensive thing you can ask a founder for. Make it answerable in seconds, and
give silence a defined meaning. Used on its own, or from `session-start` and `session-close`.

## The brief

One brief per open decision, at most 22 lines each. Every field is required. If you cannot fill one,
write `[missing]` there. Do not drop it.

```
DECISION REQUIRED
<id> <plain title>

Options    Approve / Reject / Defer, or Option A / B / C when the choices are named
Context    2 to 4 bullets: what this is about, enough that nobody has to look up the id
Impact     2 to 4 bullets: what changes if approved
Risk       One statement: what happens if this waits, or if it is chosen wrong.
           Ends with "If silent: <what will happen by <date>>".
Recommend  One option, with the reason in a sentence. Labelled as a recommendation.
```

Rules:

- **Never make the founder infer context from an identifier.** `D-17` is a filing label. Say what it is.
- **One recommendation, not a survey.** Rank the options yourself. Three balanced options hand the
  decision back.
- **Default-if-silent is mandatory.** Silence is the founder's most common reply. Say what it means
  (the item stays deferred, the deadline passes, the default option runs) and by when.
- **Keep the recommendation out of facts.** A preference stated as a finding is a lie by format.

## The DECISIONS block

When a report holds any brief, end it with one reply block. Pre-fill each line with your
recommendation, so approving is confirming rather than writing:

```
DECISIONS

<id>: Approve
<id>: Defer
<id>: Option B
```

If you have no recommendation for a row, pre-fill `Defer`, never `Approve`.

## Applying a reply

The founder edits the wrong lines and sends the block back. Then:

1. Read each line as one id and one answer. Ignore the prose around the block.
2. Apply what parses: record the ruling verbatim and the date, remove the row from the open list.
3. **Refuse what is ambiguous** ("sure, probably B?", an unknown id, two answers on one line). Name the
   line you refused and ask once. A wrong ruling is worse than an unapplied one.
4. A `Defer` keeps the row open and keeps its decide-by date.
5. Confirm in two lines: what was applied, what was refused.

## Why

The founder's attention is the scarce part. A brief that is complete can be ruled on without opening
anything else, and a pre-filled reply block turns a paragraph of typing into an edit. See
[references/example.md](references/example.md).
