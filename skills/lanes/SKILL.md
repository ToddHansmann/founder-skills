---
name: lanes
description: Run several projects at once. Use when the user names work on two or more projects for the same day, asks to work in parallel, delegate or orchestrate, or asks which model should do a piece of work.
---

# Lanes

One **lead** session talks to the user. Each other project gets a **lane**: its own session, its
own brief, one result. The scarce resource is the user's attention, then the plan's usage limit;
agent time is last.

## 1. Cut the lanes

- **One writer per repo.** Two tasks in one repo are one lane, in order. A repo where most changes
  meet in one large file is always one lane.
- **Only the lead writes shared notes.** A lane never edits the shared status or to-do file; it
  reports lines for the lead to record. A research lane may create the one file its brief names,
  uncommitted.
- **Three lanes at most**, plus the lead. Check usage first; past 60% of the limit, start no new
  lane and say so.
- A read, a lookup or one edit is not a lane. Keep it in the lead, or use a subagent when the reading
  is wide and only the conclusion matters.
- Work that waits on the user is not a lane either. It goes on the user's list (section 4).

## 2. Pick the model

| Work | Model |
|---|---|
| Lead; ambiguous judgment; payment, scoring, security design; strategy | Opus |
| A lane with a clear brief: audits, site copy and layout, tests, documents | Sonnet |
| Lists, formatting, mechanical file changes | Haiku |

A lane that fails the same step twice stops and reports. The lead then takes the step or moves it up
one model. It does not retry a third time.

## 3. Brief

Every lane starts fresh, so the brief carries everything:

1. **Goal**, and the user's own words for anything customer-facing.
2. **Where:** repo path, base branch, worktree or not, files to read first (a path and section, not
   "read the docs").
3. **Done when:** checks the lane can run itself.
4. **Stops at:** what needs approval. Always: deploying, spending credits, contacting anyone,
   privacy or legal wording, payment code, new packages.
5. **Report:** at most 15 lines. What changed (branch, commit), evidence, decisions needed, lines for the shared notes.

## 4. One list for the user

Collect what every lane needs from the user into one numbered list, ordered by deadline, each item
with a recommendation and the minutes it takes. Present it once per round, not per lane. Prepare each
item until only the user's part is left: the message drafted, the page open, the value ready to paste.

## 5. Close the round

Check each lane's claim against its diff, branch or live page before repeating it. Then update
the shared notes once, and give the user a single summary.
