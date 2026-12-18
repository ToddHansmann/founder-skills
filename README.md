# founder-skills

Four Claude Code skills for people who build and ship alone.

Working alone with an agent goes wrong in predictable ways. A session starts in the wrong place. It
ends with work that never reached the repo. A product ships because it looked fine. Three sessions ask
you questions at once. Each skill here is a fixed procedure for one of those.

| Skill | The problem | What you get |
|---|---|---|
| [**session-start**](skills/session-start) | The session starts in the wrong repo, on stale code, or repeats work already running | A six-step gate that ends in GO or NO-GO before anything is touched |
| [**session-close**](skills/session-close) | Work is lost, and the next session spends its first hour working out where you were | Verified, committed, pushed work, a written handoff, and exactly one first task |
| [**ship-check**](skills/ship-check) | "It looks fine" reaches real users | Twelve checks, each passed only with evidence, ranked by who gets hurt |
| [**lanes**](skills/lanes) | Parallel sessions collide, and all of them wait on you | One lead, up to three briefed lanes, one list of what needs you |

I made these while running two live products by myself. `session-close` is the one I use most. On its
first run, `ship-check` found failures in both products.

## The idea behind them

- **Gates, not habits.** A rule that matters gets checked. A checklist step nothing verifies stops
  happening.
- **Evidence, not reassurance.** "Done" means a command was run, a file was read or a page answered.
- **Your attention is the scarce part.** Each skill ends in something short: a verdict, a first task, a
  ranked table, a single list.
- **Stopping is a good result.** A NO-GO or a failed check is the skill working.

## Install

```bash
git clone https://github.com/ToddHansmann/founder-skills
cp -r founder-skills/skills/* ~/.claude/skills/
```

Start a new session, then ask: "start the session", "wrap up", "run ship-check on this repo", or "I've
got three projects today, use lanes". Each folder has its own page explaining every step.

## Where they come from

These four are the portable part of a larger operating system I built for my one-person studio. **The
rest is not in this repo,** because it is scripts tied to my own files. It is worth knowing what shape
it takes:

- **One state file** holds what is open. It is overwritten, never appended to, and git keeps the history.
- **A resume command** runs seven probes (repositories, open work, decisions waiting on me, system
  health, incoming notes and calendar, recent decisions, then ranking) and ends in one recommended action.
- **A close gate** runs seven checks and fails closed. If it fails, the session is not closed. Overriding
  it takes an explicit instruction, which is written into the record.
- **Seven commands** run the whole thing:

| Command | What it does |
|---|---|
| `resume` | Rebuilds context, ranks the work and declares what kind of session this is |
| `report` | Shows the current state without moving any work forward |
| `approve <id>` | Rules on an open decision and records the ruling |
| `reject <id>` | Rules against it and records why |
| `execute <id>` | Runs a named work item to its definition of done, within what it may do alone |
| `pause` | Saves work in progress and leaves it resumable, without the gate |
| `close` | Runs the close gate and ends the session |

Plain English works too. The commands are shortcuts.

## Make them yours

Each skill is one Markdown file, `SKILL.md`. Change the checks, the limits and the models to fit how you
work. There are no scripts and no telemetry. The only network use they ask for is your own: pulling and
pushing your repo, and reading your own live site.

## Credits and license

MIT. `lanes` takes the shape of its brief from
[superpowers](https://github.com/obra/superpowers) (`dispatching-parallel-agents`) and its limits from
Matt Pocock's [skills](https://github.com/mattpocock/skills) (`software-factory`).

Made by [Todd Hansmann](https://www.toddhansmann.com).
