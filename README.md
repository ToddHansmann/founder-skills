# founder-skills

Six Claude Code skills for people who build and ship alone.

Working alone with an agent goes wrong in predictable ways. A session starts in the wrong place. It
ends with work that never reached the repo. A deploy lands on production by accident. A product ships because it looked fine. Three sessions ask
you questions at once. Each skill here is a fixed procedure for one of those.

| Skill | The problem | What you get |
|---|---|---|
| [**session-start**](skills/session-start) | The session starts in the wrong repo, on stale code, or repeats work already running | A seven-step gate that reads one state file and reconciles what was carried over, then a short report and a startup menu that waits for your pick |
| [**session-close**](skills/session-close) | Work is lost, and the next session spends its first hour working out where you were | A gate that fails closed: work saved (unfinished work as a WIP snapshot), carried work turned into tracked open items, a state file and a commit-body close card, and a report that ends on CLOSED |
| [**decision-brief**](skills/decision-brief) | Decisions arrive as paragraphs, and silence means nothing | A short brief with one recommendation and a default-if-silent, answered with one reply block |
| [**deploy-guard**](skills/deploy-guard) | A command lands on production, or a preview runs on live keys, and you find out afterwards | The target named before the command runs, a refusal when it is unresolved, and the commit confirmed before any paid or live action |
| [**ship-check**](skills/ship-check) | "It looks fine" reaches real users | Twelve checks, each passed only with evidence, ranked by who gets hurt |
| [**lanes**](skills/lanes) | Parallel sessions collide, and all of them wait on you | One lead, up to three briefed lanes, one list of what needs you |

I made these while running two live products by myself. `session-close` is the one I use most. On its
first run, `ship-check` found failures in both products. `deploy-guard` came from the day a throwaway
page went to the production project.

## The idea behind them

- **Gates, not habits.** A rule that matters gets checked. A checklist step nothing verifies stops
  happening.
- **Evidence, not reassurance.** "Done" means a command was run, a file was read or a page answered.
- **Your attention is the scarce part.** Each skill ends in something short: a verdict, a first task, a
  ranked table, a single list.
- **Stopping is a good result.** A NO-GO, a refused deploy or a failed check is the skill working.
- **A gate that always needs an override is not a gate.** Housekeeping warns. Real defects block.


## The output format

`session-start`, `session-close` and `decision-brief` share one report shape, because the founder's
reading time, and the tokens it burns in chat, are the cost to cut:

```
STATE    one line: what is true now, and the verdict
DECIDE   a short brief per open decision: options, context, impact, risk, one recommendation
FACTS    verified items only, each with its source, or marked [unverified]
NEXT     exactly one action
DETAIL   collapsed until asked
```

Decisions come back as one pre-filled `DECISIONS` block, and a decision nobody answers has a stated
default. A closed session swaps `NEXT` for `PENDING` and ends on a `CLOSED` line.

## Install

```bash
git clone https://github.com/ToddHansmann/founder-skills
cp -r founder-skills/skills/* ~/.claude/skills/
```

Start a new session, then ask: "start the session", "wrap up", "run ship-check on this repo", or "I've
got three projects today, use lanes". Each folder has its own page explaining every step.

## Where they come from

These six are the portable part of a larger operating system I built for my one-person studio. **The
rest is not in this repo,** because it is scripts tied to my own files. It is worth knowing what shape
it takes:

- **One state file** holds what is open. `session-start` and `session-close` use it. It is overwritten, never appended to, and git keeps the history.
- **A resume command** runs seven probes (repositories, open work, decisions waiting on me, system
  health, incoming notes and calendar, recent decisions, then ranking) and ends in one recommended action.
- **A close gate**, scripted, runs seven checks and fails closed. `session-close` is the portable form of
  it. If it fails, the session is not closed. Overriding it takes an explicit instruction, which is
  written into the record.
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
