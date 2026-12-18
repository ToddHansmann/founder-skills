---
name: session-start
description: Start-of-session gate. Confirm the right repo for the task, load the last handoff or CLAUDE.md, verify env guard and git sync state, and check for leftover background work before anything runs. Use at the start of a working session, especially when a prompt doc is being fed in or resuming after an interruption.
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
6. **Ready state.** Report in six lines or fewer: repo ✓/✗, context loaded (first task), git state, env
   guard ✓/✗, background work none or found, GO or NO-GO.

## Rules

- This skill reads and reports only. It never commits, pulls, edits, or deletes anything.
- A NO-GO is a successful outcome. Say what's wrong and wait.
