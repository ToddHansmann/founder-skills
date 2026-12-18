---
name: session-close
description: End-of-session ritual. Verify work landed on disk, commit granularly, rebase-pull and push, update the repo's handoff or memory doc, and state exactly one first task for next session. Use at the end of any working session, or when the user says "wrap up", "close out", or "create a handoff".
---

# session-close

End the working session so the next one resumes with zero re-derivation. Follow the steps in order; do
not skip the verification steps.

## Steps

1. **Verify work landed.** Run `git status --short` and `git --no-pager diff --stat`. If expected changes
   are missing from disk, STOP and report. Do not commit.
2. **Commit granularly.** Stage related changes together, one concern per commit, with descriptive
   messages following the repo's convention (`Fix <component>: <cause>` / `Add <feature>: <detail>`).
   Never stage `.env*` or secrets. Never commit to a protected path without explicit instruction this
   session.
3. **Sync and push.** `git pull --rebase` (add `--autostash` if the tree is dirty), then push.
   Fetch-first rejections are normal when something else commits to the same branch: rebase, don't
   force. If pushing this branch deploys to production, ask first.
4. **Update the repo's memory doc:**
   - **Dated-handoff repos:** create `docs/handoffs/HANDOFF-YY.MM.DD.md` following the existing handoff
     structure (current state, work completed, prompts issued, observations, debugging notes, next
     priorities, tool notes). Repeat the repo's standing guardrails verbatim.
   - **Living-doc repos:** update the current-state and changelog sections of `CLAUDE.md`, check off
     completed `TODO.md` items, and add newly discovered tasks.
5. **One first task.** End the doc with exactly ONE explicit "first task for next session": a single
   action, not a list.
6. **Close.** Report to the user: commits pushed (count and subjects), doc updated (path), and the first
   task, in five lines or fewer.

## Rules

- Never merge branches, never push to a branch you didn't work on, never delete anything.
- If tests or a build ran this session, record their last known state in the doc. Don't re-run them just
  for the handoff.
- If the session ended mid-task, say so explicitly in the doc: what's half-done, what's verified, what's
  untested.
