# deploy-guard

Finds out where a deploy or a push will land before it runs.

**Say:** "deploy this", or let it run before any hosting-CLI command, `git push` or paid action.

## The problem

Production is wherever the command lands. A hosting CLI reads link files from parent folders, so a
throwaway page deployed from a subfolder can go to the live project, carrying env files the repo
ignores. A `git push` to a branch the host builds for production is a release. Preview builds can run
on live keys at public addresses. Each was found out afterwards.

## What it does

| Step | What it does | Why |
|---|---|---|
| 1. Name the target | Writes down the command, the folder, where it lands, what it carries and what it costs | You can't check a landing place you never named |
| 2. Decide | Production not asked for, a mismatch or an unresolved target is refused. A clean preview goes | Unresolved is not safe |

## The five rules

| Rule | Says |
|---|---|
| 1 | A push to a production branch is a deploy |
| 2 | Before a paid or live action, print the commit and the target, and get one yes for that one action |
| 3 | Previews must not hold live keys: scope secrets, turn on login protection, fail the build |
| 4 | A deploy never deletes customer data |
| 5 | Heredoc bodies are data, not commands |

## What you see

Made up to show the format:

```
STATE   [execution] Held. The command would deploy to production, and nobody asked for that.
FACTS   link file two folders up points at the production project  [.hosting/repo.json]
NEXT    Copy the page to a clean folder, link a new project, deploy there.
```

## Make it mechanical

The skill is instructions. A pre-command hook at the user level that runs the same decision, with tests
for both the refusal and the ordinary deploy, is what makes it hold on a tired day.

It pairs with [session-close](../session-close), which hands any pushing step to it, and with
[ship-check](../ship-check), which asks whether a rollback exists once you are live. Full example:
[references/example.md](references/example.md).
