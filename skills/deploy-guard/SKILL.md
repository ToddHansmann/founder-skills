---
name: deploy-guard
description: Find out where a deploy, a hosting CLI command or a git push will land before it runs. Use before any deploy, any hosting-CLI call (vercel, netlify, fly and similar), any git push, and before any paid or live action such as a real charge, a customer email or a data migration.
---

# deploy-guard

Production is wherever the command lands, not wherever you meant it to land. This skill makes you
resolve the landing place **before** the command runs, and refuse when you can't.

It exists because of two incidents on one day. A throwaway page was deployed from a subfolder of a
larger project. The hosting CLI walked up the tree, found the parent's link file, and put the page on
the **production** project. The upload also carried files the repo ignores: the env file, local
settings and photos. Hours later, a `git push` meant only to save a log file went to a branch the host
builds for production, and it released to production under a task that said not to deploy. In both
cases the target was found out afterwards.

## Step 1. Name the target before you act

Write down, in one line each, before running anything:

- **What runs:** the exact command.
- **Where it runs from:** the working directory. Folders inside a repo inherit the repo's link.
- **Where it lands:** the project, environment and branch. Production, preview, or a new project.
- **What it carries:** a CLI upload sends the folder, and it ignores `.gitignore`.
- **What it costs or touches:** money, customers, data.

Resolve the target from facts, not from the command's intent: environment variables, flags such as
`--cwd` and `--project`, the link files the CLI reads (walk up from the working directory, parent
folders count), the git remote and upstream, and the branch. If a value comes from a variable, a
subshell or a `cd` you can't follow, you have not resolved it.

## Step 2. Decide

| What you found | Do |
|---|---|
| Lands on production, and the person asked for exactly that | Ask once, naming the target and the commit. Run only on a yes |
| Lands on production, and nobody asked | **Refuse.** Say where it would land |
| The person said "production" but it resolves elsewhere, or the reverse | **Refuse.** The mismatch is the finding |
| You cannot resolve the target | **Refuse.** Unresolved is not safe |
| An upload root contains a secrets file or private data | **Refuse.** Move the deploy to a clean folder |
| Lands on a preview or a brand-new project, nothing sensitive in the upload | Go |

Fail closed. A guess that happens to be right is still a guess.

## Rule 1. A push to a production branch is a deploy

If the host builds a branch for production on push, `git push` to that branch is a production deploy.
Resolve the remote, the refspec and the upstream first. `git push --all`, a bare `git push` with an
upstream set, and `git -C <other folder> push` all count. Commits are never the risk. Pushes are. Tags
alone and `--dry-run` are not deploys.

## Rule 2. Confirm the commit and the target before a paid or live action

Before anything that spends money, emails a customer, charges a card or changes live data:

1. Print the commit SHA that is deployed or about to be, and the target it runs against.
2. Confirm they are the ones you mean. A job that runs on the wrong build costs real money and cannot
   be undone.
3. State the maximum cost, or the exact recipient and message. One approval covers one action, never a
   follow-on.

## Rule 3. Preview builds must not hold live keys

A preview deployment is often public by default, at a guessable address, and it runs your code. If it
was built with production keys, anyone who finds it can create real charges and write to your
production data. One project had dozens of such previews running on live payment, email, AI and
database keys. Its health check answered 200 with every credential present, which looked healthy and
was the problem.

- Scope production secrets to the Production environment only.
- Turn on the host's login protection for previews.
- Add a **build check** that fails a preview or development build when it finds a live-mode key: a
  payment key not in test mode, a service-role database key, a production storage token, or a key for a
  vendor that has no test mode. Print variable names, never values. A build with no declared
  environment fails closed.
- A check protects only builds that contain it. Older branches and already-deployed previews depend on
  the host settings.

## Rule 4. A deploy never deletes customer data

Deleting customer data sits behind its own explicit switch, set on purpose, never as a side effect of
shipping. "A deploy alone deletes no existing customer data" should be true and tested.

## Rule 5. Heredoc bodies are data

If you write a hook or script that reads commands, text inside a heredoc or a quoted log line is not a
command. A guard that parses the word "deploy" inside a log message blocks the wrong thing and trains
people to bypass it.

## Make it mechanical

Instructions get skipped on a tired day. Where your tool supports hooks, register a pre-command hook at
the **user level**, so it covers every checkout, that runs this decision and blocks on a refusal. Give
it tests for both sides: it must refuse the bad deploy and allow the ordinary one. A guard that cries
wolf gets removed.

## Rules

- A refusal is a successful outcome. Say where the command would have landed, and wait.
- Never read or print secret values. Check names and the environment they are scoped to.
- Never override a refusal on your own. Only the person who owns the project can.
- If a deploy already landed in the wrong place, say so first, then contain it: take it down, rotate
  anything the upload carried, and check that nothing was charged.

A worked example is in [references/example.md](references/example.md).
