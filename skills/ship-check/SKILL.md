---
name: ship-check
description: 12 checks before a product ships. Use before a launch or a release that adds an API route, upload, AI call, tracker or public page, and when asked to audit a live product.
---

# Ship check

Twelve checks, each **PASS**, **FAIL**, or **N/A with the reason**. A PASS cites evidence: a
`file:line`, a live response, or a measured number. "The code looks right" is not evidence for a
check that can be run.

**First launch:** all twelve. **Later release:** every check whose surface the diff touches, plus 10.

**Safety while checking production:** read-only requests and your own test records only. Load tests,
limit tests that send real traffic, and anything that spends AI credits run on a local or preview
build, or wait for the owner's OK. Never open another person's record to prove an access hole;
prove it with two records you own.

| # | Check | Passes when |
|---|---|---|
| 1 | **SEO** | Each public page has its own title, description, canonical, Open Graph image and one `<h1>` in the HTML served without JavaScript; JSON-LD parses; the sitemap lists every public page; unknown paths return 404; private routes are `noindex` |
| 2 | **Record ownership (IDOR)** | List every endpoint, database policy and storage path that takes an id. Each one verifies the caller owns the record, or the id is an unguessable key and that is written down as the design. Tested: record A's caller is refused record B |
| 3 | **Prompt injection** | List every AI call that reads user or web text. That text is passed as data, the output is validated against a shape, and the model holds no key, tool or record the user could not reach alone |
| 4 | **Rate limits** | Every public endpoint that costs money, sends email or writes data has a per-IP (or per-caller) limit enforced on the server, and the refusal was seen |
| 5 | **AI spend cap** | A hard daily or monthly ceiling that stops calls, set in code or at the provider, plus an alert that reaches an inbox someone reads. An alert alone fails |
| 6 | **Uploads** | Size, count and type limits enforced on the server, by content rather than file extension |
| 7 | **Traffic spikes** | Static assets cached at the edge; the first bottleneck under load is named (database connections, AI queue, vendor limit) with what the user sees when it is hit |
| 8 | **Empty states** | Every list, dashboard and result page has been seen with no data and with a failed request, and each tells the user the first step |
| 9 | **Lighthouse** | Mobile run on the live landing page, median of three: performance 90 or more, accessibility 95 or more; otherwise the top two fixes are named with their savings |
| 10 | **Rollback** | The previous good deployment id and the one command or click that restores it are in the repo's `RUNBOOK.md`. Database changes state how they reverse |
| 11 | **Cookie consent** | With a clean browser, list what loads and stores before any choice. Non-essential trackers and pixels wait for Accept wherever the audience's law requires it; the privacy policy names every tracker found |
| 12 | **Legal pages** | Privacy, terms and a contact route are linked from every page's footer; refunds too when money is taken. The text matches what the product does today |

## Report

1. The table: check, verdict, evidence, fix.
2. Fixes ranked by harm: people's data, then money, then broken experience, then reach. 2, 3 and 5
   outrank everything else.
3. Record the result in the product repo's `docs/TODO.md` with the date and commit checked. No new file.

Fix small failures in the same session. Payment code, scoring rules, privacy or legal wording, and new
packages follow the repo's own approval rules.
