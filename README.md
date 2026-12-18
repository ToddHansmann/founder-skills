# founder-skills

Four Claude Code skills for people who build and ship alone.

| Skill | What it does | Use it when |
|---|---|---|
| **session-start** | Checks you're in the right place with the right context before any work | you're starting a session, or picking up after an interruption |
| **session-close** | Closes a working session so the next one starts where you stopped | you're done for the day, or about to lose the thread |
| **ship-check** | 12 checks before a product ships, each passed only with evidence | you're about to launch, or release something that takes input, spends money or tracks people |
| **lanes** | Runs several projects at once without the sessions colliding | you have work on two or more projects today and only one of you |

I made these while running two live products by myself. `session-close` is the one I use most. On its
first run, `ship-check` found failures in both products.

## Install

Copy the folders into your skills folder:

```bash
git clone https://github.com/ToddHansmann/founder-skills
cp -r founder-skills/skills/* ~/.claude/skills/
```

Start a new session, then ask for it: "wrap up", "run ship-check on this repo", or "I've got three
projects today, use lanes".

## session-start

**How it works.** Before any work, the agent checks it's in the right repo, reads the last handoff and
its first task, checks git, leaves your `.env` files unread, and looks for background work already
running. Then it says GO or NO-GO. It only reads and reports.

**Why it helps.** A task run in the wrong repo, or on stale code, costs far more than the check.
`session-close` writes the handoff and `session-start` reads it.

## session-close

**How it works.** Say "wrap up". The agent checks that the changes are really on disk, commits them in
sensible pieces, pulls and pushes, updates the repo's handoff or `CLAUDE.md`, and names exactly one
first task for next time. It never merges or deletes, and asks before a push that would deploy.

**Why it helps.** The expensive part of a new session is working out where you were. One written
handoff and one first task means you start on the work.

## ship-check

**How it works.** The agent goes through twelve checks, from search tags and record ownership to AI
spend caps, rollback and legal pages. Each one is PASS, FAIL, or not applicable with the reason. A
PASS has to cite a file and line, a live response or a measured number. It reads production without
changing it, and asks before anything that spends money or sends real traffic.

**Why it helps.** "It looks fine" is how a product ships with no spend limit on its AI calls. Asking
for evidence turns a feeling into a list you can fix, ranked by what would hurt people most.

**What the report looks like** (made up to show the format):

| Check | Verdict | Evidence | Fix |
|---|---|---|---|
| Record ownership | PASS | `api/orders.js:41` checks the signed-in user; account B got a 404 for account A's order | none |
| AI spend cap | FAIL | Alert email only; nothing stops the calls | Set a hard monthly limit at the provider |
| Rollback | FAIL | No previous deployment id written down | Add it to `RUNBOOK.md` |

## lanes

**How it works.** One session leads and talks to you. Each other project gets its own session with a
written brief: the goal, where to work, how it knows it's done, what it must not do, and a short
report. One writer per repo, three lanes at most, and a cheaper model for the simpler work. Everything
that needs you comes back as a single list, each item with a recommendation and the minutes it takes.

**Why it helps.** The scarce thing is your attention. Three sessions that each ask you questions are
worse than one. This keeps you to one list, and keeps two agents from editing the same files.

## Make them yours

Each skill is one short Markdown file. Change the checks, the limits and the models to fit how you
work. There are no scripts and no telemetry. They are written instructions, and the only network use
they ask for is your own: pulling and pushing your repo, and reading your own live site.

## Credits and license

MIT. `lanes` takes the shape of its brief from
[superpowers](https://github.com/obra/superpowers) (`dispatching-parallel-agents`) and its limits from
Matt Pocock's [skills](https://github.com/mattpocock/skills) (`software-factory`).

Made by [Todd Hansmann](https://www.toddhansmann.com).
