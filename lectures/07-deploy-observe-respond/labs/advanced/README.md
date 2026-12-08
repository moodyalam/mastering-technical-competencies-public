# Lecture 7 · Advanced Lab (FEST-47): Fix Forward Before Gates Open

**Mastering Computer Science Technical Competencies** · Lecture 7: The Last Mile

**Time:** about 2 hours · **On your own laptop** · **Self-checking:** a script tells you when each part is done.

Demo 3 described the proper fix; here you do it: a test first, then 1.2 through the gate.

---

## The Scenario

Saturday, 06:40. The site is back on release 1.0 since 03:09. Nobody's line-up
is broken any more. Nobody's backstage sets are there either.

> **From:** Sam (festival director)
> **Subject:** Backstage sets
>
> VIP early entry is at 08:00. Gates open at 10:00. Our sponsors were promised
> that VIP wristbands see the backstage sets **this weekend**, and Luna Vale has
> already told 200,000 followers about them. Can we have them back, please,
> without a repeat of last night?
>
> **From:** Kofi
> **Subject:** FEST-47: fix forward, safely
>
> The post-mortem's first action is yours: **a test for every tier**. Write the
> VIP test **first** and prove it fails on 1.1; a test that passes on broken
> code protects nobody. Then fix the key, call it **1.2**, and send it through
> the same gate as everything else: a branch, a pull request into `dev`, a
> green check; then a release pull request into `production` and a tag. No
> shortcuts because it's urgent: urgent is how 1.1 went out.
>
> Then deploy it and **prove** it's healthy with numbers, not "looks fine to
> me". Sam also wants to know how much reliability we have left for the
> weekend: do the error-budget sums.
>
> Kofi

This lab gives you **goals, tools and hints, not every step**. Lecture 6's
[Demo 2](../../../06-ci-cd/demo/Lecture-6-Demo-2-A-Gate-That-Says-No.md) covers
the gate; this lecture's
[Demo 3](../../demo/self-guided/Lecture-7-Demo-3-The-Incident.md) (Goal 6.5) describes the
fix forward in words. Your answers go in `lab7/ADVANCED.md`.

---

## About This Lab

| Part | Title | You'll use | Time |
|---|---|---|---|
| 0 | Warm-up: FEST-44 (optional) | `grep` on a saved log | 10 min |
| 1 | The Test First | A branch from `dev`, pytest, Flask's test client | 25 min |
| 2 | The Fix, and a New Number | One key, `APP_VERSION` | 10 min |
| 3 | Through the Gate, Twice | Actions and a ruleset in your fork, two pull requests, a tag | 25 min |
| 4 | Deploy 1.2 | `docker build`, a new image tag, `docker compose up -d` | 15 min |
| 5 | Prove It's Quiet | PromQL: `increase`, two minutes of evidence | 15 min |
| 6 | SLOs and Error Budgets | Arithmetic, then an argument | 20 min |
| 7 | Optional, untested: the Cloud | Azure Container Apps (Azure for Students) | 30+ min |
| 8 | Check | The self-check | 5 min |

| Icon | Meaning |
|---|---|
| ✅ | **Checkpoint:** what you should see if everything worked |
| ❓ | **Check your understanding:** click *Answer* to reveal it |
| 💬 | **Discuss:** talk it through with a lab partner |
| ⚠️ | **Warning** |
| 💡 | **Tip** |

**Before you start:**

- [Demo 0](../../demo/self-guided/Lecture-7-Demo-0-Load-In.md) done: your fork of
  `hollowmere-app` with **all** its branches (`dev` **and** `production`),
  cloned with Git (not a ZIP), Docker Desktop running, uv installed.
- **Bring your fork up to date.** The self-check and the answer sheets arrived
  after you forked. On your fork's GitHub page, with **`dev`** selected, click
  **Sync fork** → **Update branch**. Then, in your clone, on `dev`:

```bash
git pull
```

- Fetches the update into your laptop's `dev`.

```bash
uv sync
```

- Installs the app's packages (Flask, pytest, ...) into `.venv`. The
  self-check needs them for its hidden tests. pip users: make a virtual
  environment and `pip install -r requirements.txt pytest`.

Also needed:

- The stack running **1.0**, as Demo 3 left it (Goal 6.6): in `ops/`,
  `docker compose ps` shows `app`, `crowd` and `prometheus`, and the app runs
  `ghcr.io/novastack-hq/hollowmere-app:1.0`.
- Optional: the GitHub CLI (`gh`, <https://cli.github.com>), logged in with
  `gh auth login`, so the self-check can see your pull requests.

✅ **Checkpoint:** `tools/check_lab7.py` and `lab7/ADVANCED.md` exist, and
the stack is running 1.0.

> 💡 **macOS commands.** This guide shows commands for macOS (zsh). On
> **Linux** they work as written. On **Windows**, run them in **WSL 2**
> (Ubuntu) or **Git Bash**, where they work unchanged. In PowerShell, ask
> Copilot Chat *"Give me the PowerShell equivalent of: …"* and test the
> answer (and type `curl.exe`, not `curl`). Every `docker` and `git` command
> is the same everywhere.

---

## Part 0: Warm-Up: FEST-44 (optional)

**Goal:** warm up on a saved log, so the rest of the lab starts from a
clear picture of the failure.

The [exercise](../../exercise/README.md): four questions about a saved log,
answered with `grep`. If you do it, write the answers on lines **E1** to **E4**
of `lab7/ADVANCED.md`. The Advanced self-check marks them but doesn't need
them.

---

## Part 1: The Test First

**Goal:** a test whose name contains `vip`, that **fails** on release 1.1's
code, for the right reason.

`dev` holds release 1.1's code: Riya's VIP backstage sets (FEST-42), with the
key bug inside. That's where the fix starts, because the backstage sets are the
feature Sam wants. Riya's tests are in `tests/test_lineup.py`: one for a
General wristband, one for "no wristband". Nobody tested a VIP.

**Your task:**

1. Make a branch for the work, from `dev`, named after the incident's ticket.
   Nobody edits `dev` or `production` directly.

```bash
git switch -c fix/FEST-43-vip-tier dev
```

- `-c fix/FEST-43-vip-tier`: creates the branch with **exactly** this name (the
  self-check looks for it) and switches to it.
- `dev`: the starting point.

2. Run the tests as they are. They should **pass**: that's exactly what CI saw
   at 02:30 on Saturday.

```bash
uv run pytest
```

- Runs every test in `tests/` (pip users: `python -m pytest` in your virtual
  environment).

3. Read Riya's two tests and the `lineup_for` function in `app.py`. Add a test
   to `tests/test_lineup.py`, in the same style, that asks for the line-up of
   wristband **103** (Luna Vale, VIP) and checks that it works **and** that it
   contains at least one set marked `"backstage"`. Its **name** must contain
   `vip`.
4. Run the tests again.

✅ **Checkpoint:** `1 failed, 12 passed`, and the failure is **your** VIP test.

Write the test's name on line **F1** (just the name, for example
`test_vip_...`) and the line pytest printed that starts with `E` on **F2**.

💡 The `KeyError: 'VIP'` itself is further up the output, under *Captured
stdout*: the app's own JSON error line. The app's error handler turned it into
a 500, so the **test** sees a status code, not an exception.

❓ **Check your understanding:** a first attempt skips the status code and goes
straight to `get_json()["sets"]`. On 1.1 it also fails, with
`E       KeyError: 'sets'`. Is that a good test?

<details><summary>Answer</summary>

It **catches** the bug, so it's better than nothing, but its failure message
sends the reader the wrong way: `KeyError: 'sets'` is raised in the **test**,
because a 500 answer is `{"error": ..., "reference": ...}` and has no `sets`.
At 3 AM it even looks like the same kind of bug as the real one. Checking
`status_code == 200` **first** makes the failure say what Luna saw
(`assert 500 == 200`). A good failing test tells the person reading CI what's
wrong without opening the code.
</details>

💡 **Why first?** If you fix the key first and then write the test, you never
see it fail, so you don't know it **can** fail. The self-check proves it for you
anyway: a hidden check puts 1.1's `app.py` back and runs your VIP test.

---

## Part 2: The Fix, and a New Number

**Goal:** VIP wristbands see the backstage sets, and the release can be told
apart from 1.1.

**Your task:** in `app.py`, fix the cause the post-mortem found (a key in
`EXTRA_SETS` has to match how `TICKETS` and `deal_ticket` spell the tier) and
set `APP_VERSION` to `"1.2"`. A new release always gets a new number, so
`/version`, the logs and the metrics can tell it apart.

⚠️ **Fix forward, don't delete.** Removing the `BACKSTAGE` sets would also stop
the 500s, and it would also be the wrong answer: that's a rollback wearing a
disguise. The self-check looks for `BACKSTAGE` on `production`.

```bash
uv run pytest
```

- All the tests again.

```bash
uv run ruff check .
```

- The linter CI runs too. Cheaper to hear it here than in a red check.

✅ **Checkpoint:** `13 passed` and `All checks passed!`.

```bash
uv run flask --app app run --port 5001
```

- Optional: runs your fixed app on port 5001 (not 8000: the stack is using
  it). In a second terminal, run the command below: it lists ten sets, two
  of them on the `Backstage Bar` stage. `Ctrl+C` stops the app.

```bash
curl "localhost:5001/lineup?ticket=103"
```

❓ **Check your understanding:** the self-check's hidden tests also ask for the
line-up of a phone whose **cookie** says `tier=VIP`, not just for 103. Why?

<details><summary>Answer</summary>

Because most VIPs aren't 103. `who_is_asking` takes the tier from `TICKETS`
for the two known wristbands, and from the cookie for every phone that scanned
the QR code. A "fix" that special-cased Luna's number would pass a 103-only
test and still fail every other VIP on the field. Test the **rule**, not the
one person who complained.
</details>

💬 **Discuss:** Riya's two tests passed, CI was green, the pull request was
merged. Is "add the VIP test" enough? What would stop the **next** tier (Crew?
Press? Accessible camping?) going the same way? Think about where the list of
tiers lives, and whether one test could loop over it.

---

## Part 3: Through the Gate, Twice

**Goal:** the fix reaches `dev` the way every change does (a pull request, a
green check, a merge), then reaches `production` in a **release** pull request,
and `production` gets the tag `v1.2`.

### Goal 3.1: Switch the gate on in your fork

A fork copies the code, the branches, the tags and `.github/workflows/ci.yml`.
It does **not** copy the upstream repository's rulesets, and GitHub switches
**Actions off** in a new fork. So, in your fork on GitHub:

1. **Actions** tab → **I understand my workflows, go ahead and enable them**.
2. The ruleset comes in Goal 3.2, once the `test` check has run once (GitHub
   only offers checks it has seen).

### Goal 3.2: Into `dev`

**Your task:** commit (one commit is fine: the test and the fix belong
together), push the branch to `origin`, open a pull request **into `dev`**, and
wait for the `CI / test` check.

⚠️ **Check the base repository.** GitHub offers to open a fork's pull request
against the **upstream** repository. Make it read
`base repository: <your-username>/hollowmere-app`, `base: dev`, **not**
`novastack-hq/hollowmere-app`.

💡 With `gh`, the website works just as well:

```bash
gh pr create --repo <your-username>/hollowmere-app --base dev --fill
```

```bash
gh pr checks --watch
```

- The first opens the pull request into your fork's `dev`; the second
  follows the checks until they finish.

While the check runs, lock the door, as in Lecture 6 Demo 2 (Goal 5.5), on
**your fork**: **Settings** → **Rulesets** → **New branch ruleset**:

| Setting | Value |
|---|---|
| Ruleset name | `protect-dev-and-production` |
| Enforcement status | **Active** |
| Target branches | **Add target** → **Include by pattern**: `dev`, then again for `production` |
| Rules | **Require a pull request before merging** (0 approvals: nobody else can approve on your fork), **Require status checks to pass** → **Add checks** → `test` |
| Bypass list | Empty |

When the check is green, merge with **Create a merge commit** (not squash: the
merge message records the branch name).

✅ **Checkpoint:** the pull request says **Merged**, with a green check, and
**Rulesets** lists yours as **Active**.

💡 **Want to see the gate earn its keep?** Push the test **before** the fix (two
commits). The first run goes red, and with the ruleset active GitHub won't let
you merge. Then push the fix and watch it turn green. That red run is the proof
that your test protects `dev`.

### Goal 3.3: The release: `dev` into `production`

**Your task:** open a second pull request, **base `production`**, **compare
`dev`** (in your fork). Read its file list first: it's everything that goes
live, the fix plus whatever else reached `dev` since 1.1 (the runbook, the
post-mortem template, this lab's files). Wait for the check, merge with a
merge commit.

Then tag the release. A tag goes on `production`, on the commit that is live:

```bash
git switch production
```

- Your local `production` branch (Git makes it from `origin/production` if you
  haven't got one yet).

```bash
git pull
```

- Fetches the release merge you just made on GitHub.

```bash
git tag -a v1.2 -m "Release 1.2: VIP backstage sets (FEST-43 fixed)"
```

- `-a`: an **annotated** tag, with a message, a date and who made it, like
  `v1.0` and `v1.1`.

```bash
git push origin v1.2
```

- Tags don't travel with `git push` on their own: push the tag by name.

✅ **Checkpoint:** `git show v1.2:app.py` shows `APP_VERSION = "1.2"` (add
`| grep "APP_VERSION ="` to filter), and your fork's **Actions** tab shows a
run for `v1.2`.

💡 That run's `publish` job builds the image and pushes it to **your** registry,
`ghcr.io/<your-username>/hollowmere-app:1.2`. That's the box Part 4 can use.

❓ **Check your understanding:** it's 03:10, service is restored on 1.0, and
someone says "the fix is one word, just push it to `production` and deploy".
Why not?

<details><summary>Answer</summary>

Because that's the same shortcut, under the same pressure, that let 1.1 out.
The rollback already bought time: everyone is fine on 1.0, so there's no reason
to skip the test, the check or the review. The gate costs minutes; another bad
release on the night costs another incident. (And with the ruleset, GitHub
wouldn't let you push to `production` anyway, which is the point of having
one.)
</details>

---

## Part 4: Deploy 1.2

**Goal:** "on site" runs `hollowmere-app:1.2`, built from the tag **`v1.2`**,
not from whatever is in your working folder.

**Your task:** build the image `hollowmere-app:1.2` from the tag `v1.2` (Demo 0,
Step 3, *build both releases yourself*, shows how to check out a tag and
build), go back to `dev`, then deploy it the way the lecture did: change the
`app` service's `image:` in `ops/compose.yaml` and run `docker compose up -d`
in `ops/`.

💡 **Or use the box CI built.** Pull `ghcr.io/<your-username>/hollowmere-app:1.2`
and put that name in `compose.yaml`. That's closer to real life: production
runs the exact box the gate tested. A new package on ghcr.io is **private**;
if the pull says `denied`, make it public (your GitHub profile → **Packages** →
`hollowmere-app` → **Package settings** → **Change visibility**) or
`docker login ghcr.io` first.

Then check it the way Kofi does:

```bash
curl localhost:8000/version
```

- `{"version":"1.2"}`.

```bash
curl "localhost:8000/lineup?ticket=103"
```

- Luna's line-up: JSON with `"tier": "VIP"` and the sets, two of them on the
  `Backstage Bar`. No `reference`.

✅ **Checkpoint:** `/version` says `1.2`, Luna gets a line-up, and
`docker compose ps` shows the `app` as `(healthy)`.

⚠️ Leave the stack on **1.2** until you've run the self-check (Part 8). The
Beginner and Intermediate checks expect 1.0: switch back afterwards if you do
those.

---

## Part 5: Prove It's Quiet

**Goal:** evidence, in numbers, that 1.2 is healthy: **no** server errors on
`/lineup` for at least two minutes, **while people are using it**.

"Looks fine" is not evidence: at 03:00 on Saturday, `/health` said
`{"status":"ok"}` while every VIP got a 500.
[Prometheus](https://prometheus.io/docs/introduction/overview/) is the
monitoring tool in the stack: every few seconds it reads the app's numbers
from `/metrics`, keeps them over time and answers questions about them in its
query language, PromQL. Teams use it so that "is it working?" has an answer
in numbers. Open <http://localhost:9090> and run this query:

```text
sum(increase(fest_requests_total{path="/lineup",status=~"5.."}[2m]))
```

- `increase(...[2m])`: how much each counter **grew** over the last two
  minutes.
- `status=~"5.."`: only server errors (500 to 599).
- `sum(...)`: all of them added together.

**Your task:** write the query that counts **all** `/lineup` requests over the
same two minutes (you need it: zero errors out of zero requests proves
nothing), and run both. Then wait until 1.2 has been up for two full minutes
and run them again.

💡 The errors query may come back **empty** rather than `0`: no 5xx counter
exists yet in the 1.2 container. Empty is good news; `or vector(0)` at the end
makes it say so.

✅ **Checkpoint:** after two minutes on 1.2: errors **0** (or empty), all
`/lineup` requests more than zero (the `crowd` service checks about twice a
second), and `FestErrorsHigh` *inactive* on the **Alerts** page.

❓ **Check your understanding:** why two minutes, and why does the self-check
also ask how long the app has been running?

<details><summary>Answer</summary>

`[2m]` looks back two minutes. If 1.2 has only been up for 30 seconds, the
window still holds 90 seconds of **1.0** (or worse, 1.1): the numbers wouldn't
be about your release. So the check waits until the process is at least 120
seconds old (`time() - process_start_time_seconds`), then asks the question.
Real deploy tools do the same: a **canary** or **bake time** watches the new
release for a fixed period before calling it done.
</details>

---

## Part 6: SLOs and Error Budgets

**Goal:** turn "how reliable should the festival app be?" into a number, and
use it to argue.

A **service level objective (SLO)** is a target for what users get, for
example *"99% of `/lineup` requests succeed, measured over the festival"*. The
**error budget** is what's left: the 1% you're **allowed** to fail. Spend it on
shipping new things; when it runs out, slow down and fix reliability. The SRE
book ("Embracing risk", <https://sre.google/sre-book/embracing-risk/>) argues
that a budget turns "is it safe to ship?" from an argument into arithmetic.

Hollowmere's SLO window is the festival: **3 days**, Friday to Sunday.

**Your task:** answer on your sheet, in minutes, with one or two decimals:

- **S1:** a 99% SLO over 3 days. If the app failed **every** request, how many
  minutes of total outage would use up the budget?
- **S2:** the same at 99.9%.
- **S3:** Saturday's incident. From the post-mortem's timeline, 1.1 ran from
  **02:55** to **03:09** (14 minutes), and about **20%** of `/lineup` requests
  failed. Counted by requests, how many minutes of budget did it cost?
- **S4:** how many minutes of the 99% budget are left for the rest of the
  festival?

💡 An outage that fails a share of requests for some minutes costs the same as
a **total** outage for (share × minutes).

Then, in your own words (eight words or more each; AI may help you think, but
the reasoning must be yours):

- **W1:** an error budget (say 99%), or "the app must never fail": which would
  you pick for the festival app, and why?
- **W2:** why roll back first at 03:09, and when would fixing forward be the
  better move?
- **W3:** one more thing you'd add to the gate or the alerts after this
  incident, and why.

💬 **Discuss:** Sam asks for 99.99%. What would the team have to stop doing
(or start paying for) to promise it? Is a line-up page worth it? Would the
gate scanners that let 40,000 people in be?

---

## Part 7: Optional, Untested: the Cloud

**Goal:** the same image, the same deploy, on a real cloud, then **delete it**.

⚠️ **This part is optional, is not marked, and we have not tested it with a
student account.** It needs an **Azure for Students** account (free, no card,
with your university email: <https://azure.microsoft.com/free/students/>).
If anything asks for a card, **stop**. Whatever you create, delete it the same
day (the last step).

**Your task**, with Microsoft's quickstart
(<https://learn.microsoft.com/azure/container-apps/get-started>) and the Azure
CLI (`az`, then `az login`):

1. Create a **resource group** of your own (for example `hollowmere-lab7`, in
   `uksouth`). Everything goes in it, so one command deletes everything.
2. Deploy a **public** image as a **Container App** with external ingress on
   **target port 8000** (`az containerapp up` does it in one go): your own
   `ghcr.io/<your-username>/hollowmere-app:1.2` once it's public (Part 4), or
   `ghcr.io/novastack-hq/hollowmere-app:1.0`. Open the URL it prints:
   `/version` should answer.
3. Set `FEST_NAME` as an **environment variable** on the app. A new
   **revision** appears: list them with `az containerapp revision list`.
4. **Roll back** by deploying the previous image tag again, and look at the
   revisions: the cloud keeps the history that your laptop's `compose.yaml`
   and Git keep for you.
5. **Delete everything:**

```bash
az group delete --name hollowmere-lab7 --yes
```

- Deletes the resource group and everything in it. Check the portal
  afterwards: nothing left means nothing billed.

Write `CLOUD: yes` on your sheet if you did it. The self-check doesn't look at
your cloud (A24 says SKIP either way).

💬 **Discuss:** which of tonight's jobs did the cloud do for you (health checks,
restarts, logs, rollback), and which were still yours?

---

## Part 8: Check

**Goal:** run the self-check and fix every FAIL line.

From the root of your `hollowmere-app` folder (the one with `app.py` and
`ops/`, not `ops/` itself):

```bash
uv run tools/check_lab7.py advanced
```

- Reads your answer sheet and `ops/compose.yaml`, reads **`production`** and
  the tag `v1.2` in your Git history (never your working folder, and it never
  changes anything), asks the stack and Prometheus how 1.2 is doing, and, with
  `gh`, asks GitHub about your fork's pull requests.
  `python tools/check_lab7.py advanced` works too.
- **Hidden checks** run on a temporary copy of `production`: all the tests must
  pass; your VIP test must **fail** with release 1.1's `app.py` put back; and
  the checker's own tests (103 and a VIP phone see backstage sets, 102
  doesn't, no wristband sees the public line-up, `/version` is `1.2`) must pass
  on your code.
- Without `gh`, the GitHub checks (A22, A23) say SKIP: look at your pull
  requests on GitHub yourself. `--offline` skips them on purpose.

✅ **Checkpoint:** no FAIL lines. (SKIP lines are fine.)

| If the self-check says | Do this |
|---|---|
| A01 or A03 can't see 1.2 | You merged on GitHub but didn't fetch: run `git fetch origin --tags` |
| A05 or A06 fail | Your answer sheet lines F1 (test name) and F2 (the failing line) are missing or don't match your test and its output |
| A09 SKIP: no tag `v1.1` | Your clone lost the tag: run `git fetch https://github.com/novastack-hq/hollowmere-app.git tag v1.1` |
| A11 fails | `ops/compose.yaml` must run the app as `hollowmere-app:1.2` (Part 4) |
| A12 SKIP or FAIL | The stack is down: `docker compose up -d` in `ops/` |
| A15 fails: up for less than 120 s | Wait, then run it again. Don't restart the app in between |
| A16 fails: 0 requests | Is `crowd` running? `docker compose ps` in `ops/` |
| A22 fails: no green check | Actions aren't enabled, or the pull request went to `novastack-hq` instead of your fork |
| A08/A09/A10 SKIP: run `uv sync` | Run `uv sync` in the repository root, then check again |

<details><summary>Answers (after you've tried)</summary>

- E1-E4: see the [exercise](../../exercise/README.md)'s answers.
- F1, for example `test_vip_wristband_sees_the_backstage_sets`, added to
  `tests/test_lineup.py`:

  ```python
  def test_vip_wristband_sees_the_backstage_sets():
      response = client().get("/lineup?ticket=103")
      assert response.status_code == 200
      sets = response.get_json()["sets"]
      assert any(s.get("backstage") for s in sets)
  ```

- F2: `E       assert 500 == 200` (and the run ends `1 failed, 12 passed`).
- The fix: `EXTRA_SETS = {"General": [], "VIP": BACKSTAGE}` and
  `APP_VERSION = "1.2"`; then `13 passed`.
- Part 4, from the repository root, one command at a time:

  ```bash
  git switch --detach v1.2
  ```

  ```bash
  docker build -t hollowmere-app:1.2 .
  ```

  ```bash
  git switch dev
  ```

  Then set `image: hollowmere-app:1.2` in `ops/compose.yaml` and run
  `docker compose up -d` in `ops/`.
- The total-requests query:
  `sum(increase(fest_requests_total{path="/lineup"}[2m]))`.
- S1: 3 × 24 × 60 × 0.01 = **43.2**. S2: **4.32**. S3: 0.20 × 14 =
  **2.8** minutes. S4: 43.2 − 2.8 = **40.4**. One bad night shift spent about
  6% of the weekend's 99% budget; against a 99.9% budget it would have spent
  about two thirds.
- W1: for a line-up page, an error budget: nobody is harmed by a rare failed
  refresh, and "never fail" would mean never shipping. The gate scanners or
  payments might choose much higher targets, and pay for them.
- W2: rollback is fast, known to work, and needs no new code at 3 AM; fix
  forward when a rollback is impossible or worse (a release that changed the
  data, or a security fix you can't undo), and when there's daylight and a
  second pair of eyes.
- W3, for example: a test that loops over **every** tier the app can deal, so
  a new tier can't be missed; or an alert per tier, so 100% of VIPs failing
  isn't averaged away into 20% of everyone.
</details>

---

## Finished Early?

- Write the **parametrised** version of the tier test: one test, with
  `@pytest.mark.parametrize` over every tier (`"General"`, `"VIP"`) and
  whether it should see backstage sets. Add a made-up `"Crew"` tier to
  `TICKETS` without an `EXTRA_SETS` entry and watch it fail. Is a 500 the
  right behaviour, or should an unknown tier see the public line-up? Who
  decides? (`EXTRA_SETS.get(tier, [])` is one answer. Is it a good one?)
- Catch the **class** of bug, not just this one: write a test that every tier
  in `TICKETS` has a key in `EXTRA_SETS` (a test can import both). Would it
  have turned Riya's pull request red?
- Write a **burn-rate** alert: fire when `/lineup` is spending its 3-day
  budget ten times faster than allowed, over the last hour (the SRE Workbook,
  "Alerting on SLOs": <https://sre.google/workbook/alerting-on-slos/>). Check
  it with `promtool` (the Intermediate lab shows how).
- Leave the stack the way you found it: `image:
  ghcr.io/novastack-hq/hollowmere-app:1.0` in `ops/compose.yaml` and
  `docker compose up -d`, or `docker compose down` to stop everything.
