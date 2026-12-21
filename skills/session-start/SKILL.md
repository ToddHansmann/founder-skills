---
name: session-start
description: Start-of-session gate. Confirm the right repo for the task, load the last handoff or CLAUDE.md, verify env guard and git sync state, and check for leftover background work, then report in a fixed short format and wait for the founder to pick the day's focus. Use at the start of a working session, especially when a prompt doc is being fed in or resuming after an interruption.
---

# session-start

Verify the session is starting in the right place with accurate context. A cheap checklist: run it before
any real work. If any check fails, STOP and report. Do not start the task.

## Steps

1. **Right repo?** Compare the current working directory against the repo or project named in the task or
   prompt doc. If they don't match, or the task names files that don't exist here, STOP: "This prompt
   targets <X>, but we're in <Y>." Catching it here costs seconds.
2. **Load context.** Read the most recent handoff (`docs/handoffs/`) or `CLAUDE.md` plus `TODO.md`. State
   the recorded FIRST TASK from last session and whether today's task matches, extends, or replaces it.
3. **Git state.** `git status --short` and `git fetch && git status -sb`: report dirty files, unpushed
   commits, and commits upstream not yet pulled. Pull with rebase before editing shared files.
4. **Env guard.** Confirm `.env*` files are untouched and any fail-loud guards are intact. Never read env
   contents. Check existence and tracked status only.
5. **Leftover background work.** Check for still-running or recently completed background agents or tasks
   from a prior session, especially after a usage-limit interruption or restart. If prior work on the same
   scope exists (a saved report, a live agent), resume or reuse it. Do not start duplicate scans.
6. **Report in the format below, then show the startup menu and wait.**

## The report format

A fixed envelope: the same five blocks in the same order every time, so the founder knows where to look
and can stop reading early.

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

**Why:** the founder reads what is true, what needs them, and the one next move, in that order. Someone
who stops after NEXT has lost nothing they had to see, and the chat stays short and cheap.

## The startup menu

After the report, do not start work. Name the highest-priority project with one reason, list the
founder's projects as a numbered menu plus "Other", and **wait for the pick**. Your ranking is a
recommendation, not the agenda. If something critical is on fire (an outage, a hard deadline, a
security issue), put it above the menu with two choices: deal with it, or continue anyway.

**Why:** an agent that picks the day's work has made the day's biggest decision without asking.

A full example is in [references/example.md](references/example.md).

## Rules

- This skill reads and reports only. It never commits, pulls, edits, or deletes anything.
- Account for each carryover item from the last handoff (done, deferred or blocked) before new work opens.
- A NO-GO is a successful outcome. Say what's wrong and wait.
