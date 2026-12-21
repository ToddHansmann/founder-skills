---
name: session-start
description: Start-of-session gate. Confirm the right repo for the task, read the state file and its open items, account for everything carried over, verify git sync and env guard, check for leftover background work, then report in a fixed short format and wait for the founder to pick the day's focus. Use at the start of a working session, when resuming after an interruption, or when asked "where were we".
---

# session-start

Verify the session is starting in the right place with accurate context. A cheap gate: run it before any
real work. If a check fails, STOP and report. Do not start the task.

## What it reads

One **state file** (for example `STATE.md` at the repo root, or wherever the repo's `CLAUDE.md` says). It
holds what is open right now and nothing else: a short current-state paragraph and an `## Open` list,
one row per thing someone still has to do, each with an id, a one-line description, an owner and the
next step. [session-close](../session-close) is the only thing that writes it. It is overwritten, never
appended to, because git already keeps the history.

If the repo has none, say so in FACTS and offer to create one at the next close. Do not invent one now.
If the repo still keeps dated handoff files, read the latest as background, treat any `## Open` row as
the owner of its work, and do not write a new handoff.

## Steps

1. **Right repo?** Compare the working directory with the repo or project the task names. If they don't
   match, or the named files don't exist here, STOP: "This task targets <X>, but we're in <Y>."
2. **Read the state.** Read the state file and `CLAUDE.md`. Note the last close's commit body (the close
   card) with `git log -1 --format=%B -- <state file>`.
3. **Reconcile every carried item.** Each `## Open` row left by the last session is accounted for before
   new work opens: **done** (with the evidence), **deferred** (with a reason and a date) or **blocked**
   (with what it waits on). A row nobody can classify is a finding, not something to skip.
4. **Git state.** `git fetch`, then `git status -sb`. Report dirty files, unpushed commits and commits
   upstream you don't have. A leading `WIP` commit is unfinished work the last close saved: say so, and
   do not pull over it. Fetch before allocating any id, so two branches don't hand out the same one.
5. **Env guard.** Confirm `.env*` files are untouched and any fail-loud guards are intact. Never read
   their contents. Check existence and tracked status only.
6. **Leftover background work.** Look for still-running or finished background agents, tasks or reports
   from an earlier session on the same scope, especially after a usage-limit stop or a restart. Reuse
   them. Do not start a duplicate scan.
7. **Report in the format below, then show the startup menu and wait.**

If one of the steps could not run (no network, no state file, a tool missing), say so on the first line.
A resume that quietly skipped a check reads as a clean one.

## The report format

A fixed envelope: the same five blocks in the same order every time, so you know where to look and can
stop reading early.

| Block | What goes in it | Budget |
|---|---|---|
| STATE | One line: what is true now, the session mode (`execution` or `architecture`), and GO or NO-GO | 1 line |
| DECIDE | One [decision brief](../decision-brief) per open decision. Empty if none | 22 lines each, not counted in the total |
| FACTS | Verified items only, each with its source in brackets (file, command, commit, date). No source: prefix `[unverified]` | as needed |
| NEXT | Exactly one recommended action. Never zero, never two. Rank internally and show the winner | 1 to 2 lines |
| DETAIL | Reasoning and working, collapsed. Shown only when asked | hidden |

- The whole report fits 25 lines, not counting briefs or DETAIL. Over budget is a defect.
- No narration of what you ran, no restating the request.
- A recommendation never goes in FACTS. Facts are what you checked.
- The first time a code or id appears, say in plain words what it is.
- If any decision is open, end with the DECISIONS reply block from `decision-brief`.

**Why:** you read what is true, what needs you, and the one next move, in that order. Someone who stops
after NEXT has lost nothing they had to see, and the chat stays short and cheap.

## The startup menu

After the report, do not start work. Name the highest-priority project with one reason, list your
projects as a numbered menu plus "Other", and **wait for the pick**. Rank revenue work first, then
commitments with dates, then unblocking, then housekeeping. Your ranking is a recommendation, not the
agenda. If something critical is on fire (an outage, a hard deadline, a security issue), put it above
the menu with two choices: deal with it, or continue anyway.

**Why:** an agent that picks the day's work has made the day's biggest decision without asking.

A full example is in [references/example.md](references/example.md).

## Rules

- This skill reads and reports only. It never commits, pulls, edits or deletes anything.
- Every carried `## Open` row is done, deferred or blocked before new work opens.
- A NO-GO is a successful outcome. Say what's wrong and wait.
