# ship-check

Twelve checks before a product reaches people. Each is **PASS**, **FAIL**, or **not applicable with the
reason**.

**Say:** "run ship-check on this repo".

## The rule that makes it work

A PASS cites evidence: a file and line, a live response or a measured number. "The code looks right"
doesn't count for anything that can be run.

## The twelve

| # | Check | The question |
|---|---|---|
| 1 | SEO | Can search engines read each public page, and do unknown addresses return "not found"? |
| 2 | Record ownership | Is one customer refused another customer's record? |
| 3 | Prompt injection | Is every piece of user or web text passed to the AI as data? |
| 4 | Rate limits | Does every endpoint that costs money, sends mail or writes data refuse a flood? |
| 5 | AI spend cap | Is there a hard ceiling that stops calls, plus an alert somebody reads? |
| 6 | Uploads | Are size, count and type enforced on the server, by content? |
| 7 | Traffic spikes | What breaks first under load, and what does the visitor see? |
| 8 | Empty states | Has every screen been seen with no data and with a failed request? |
| 9 | Lighthouse | Mobile speed 90 or more and accessibility 95 or more, or the top two fixes named |
| 10 | Rollback | Is the previous good version, and the command to restore it, written down? |
| 11 | Cookie consent | What is stored before anyone agrees, and does your privacy page name it? |
| 12 | Legal pages | Are privacy, terms and contact on every page, and true? |

## How it behaves

- A first launch runs all twelve. A later release runs what the change touches, plus rollback.
- On production it only reads. Load tests and anything that spends money run locally or wait for you.
- It never opens a stranger's record to prove a hole. It proves it with two records you own.
- Fixes are ranked by harm: people's data, then money, then a broken experience, then reach.
- Small failures get fixed in the same session. Payments, scoring rules, legal wording and new packages
  wait for your approval.

## What you see

Made up to show the format:

| Check | Verdict | Evidence | Fix |
|---|---|---|---|
| Record ownership | PASS | `api/orders.js:41` checks the signed-in user; account B got a 404 for account A's order | none |
| AI spend cap | FAIL | Alert email only; nothing stops the calls | Set a hard monthly limit at the provider |
| Rollback | FAIL | No previous deployment id written down | Add it to `RUNBOOK.md` |
