# Example

Made up to show the format.

A refusal:

```
STATE   [execution] Held. The command would deploy to production, and nobody asked for that.

FACTS   command: hosting-cli deploy  [proposed]
        run from: /work/shop/review-page  [pwd]
        link file two folders up, in the repo root, points at the production project  [.hosting/repo.json]
        upload root holds .env.local and 4 photos, none of them in the repo  [ls -a]
        task says "preview only"  [task text]

NEXT    Copy review-page to a clean folder, link it to a new project, then deploy there.
```

A live action that passes:

```
STATE   [execution] Go, after one yes.

FACTS   target: production project "shop", commit 9f3e2d1  [git rev-parse HEAD, host dashboard]
        deployed commit equals the one tested  [9f3e2d1 = 9f3e2d1]
        action: 1 test order, up to $19, to the owner's own address  [task]

NEXT    Approve this one order?
```
