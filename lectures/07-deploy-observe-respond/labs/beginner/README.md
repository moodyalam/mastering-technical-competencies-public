# Lecture 7 · Beginner Lab: Your First Festival Shift

**Mastering Computer Science Technical Competencies** · Lecture 7: Deploy, Observe, Respond

**Time:** about 2 hours · **On your own laptop** · **Self-checking:** a script tells you when each part is done.

---

## The Scenario

In the lecture you watched Kofi run Saturday night's incident. This time,
you're on shift.

> **FEST-45: Your first festival shift** · P3 · area: platform
>
> **From:** Kofi
>
> Before anyone goes on the crew rota for real, they replay the whole night
> once on their own laptop: bring the site up, find one festival-goer's
> request by its ID, read the numbers in Prometheus, then ship 1.1 and
> **handle it**: keep the evidence, roll back, and write the post-mortem.
> Time yourself. Nobody will judge the times; they're for the post-mortem.
>
> Write your answers in `lab7/BEGINNER.md` as you go.
>
> Kofi

You can open the [demo guides](../../demo/self-guided/) (starting at [Demo 0](../../demo/self-guided/Lecture-7-Demo-0-Load-In.md)) for help, but **try each part first
with only the hints here**. That's where the learning happens.

---

## About This Lab

| Part | Title | Lecture step | You'll use | Time |
|---|---|---|---|---|
| 0 | Warm-up: FEST-44 | 3 | `grep` on a saved log | 10 min |
| 1 | What's Playing? Is It Alive? | 1, 2 | `docker compose`, `/version`, the health check | 20 min |
| 2 | What Happened to Request X? | 3 | JSON logs, `X-Request-ID` | 15 min |
| 3 | How Many, How Bad? | 4 | `/metrics`, Prometheus, the alert rule | 20 min |
| 4 | 02:55: Release 1.1 | 5 | A new tag, the alert going off | 15 min |
| 5 | Keep the Evidence, Roll Back | 5 | `incident.log`, the old tag | 15 min |
| 6 | Write It Down, Without Blame | 6 | The post-mortem template | 20 min |
| 7 | Check | | The self-check | 5 min |

| Icon | Meaning |
|---|---|
| ✅ | **Checkpoint:** what you should see if everything worked |
| ❓ | **Check your understanding:** click *Answer* to reveal it |
| 💬 | **Discuss:** talk it through with a lab partner |
| ⚠️ | **Warning** |
| 💡 | **Tip** |

> 💡 **macOS commands.** This guide shows commands for macOS (zsh). On
> **Linux** they work as written. On **Windows**, run them in **WSL 2**
> (Ubuntu) or **Git Bash**, where they work unchanged. In PowerShell, ask
> Copilot Chat *"Give me the PowerShell equivalent of: …"* and test the
> answer (and type `curl.exe`, not `curl`). Every `docker` and `git` command
> is the same everywhere.

---

## Before You Start

You need the set-up from [Demo 0](../../demo/self-guided/Lecture-7-Demo-0-Load-In.md):
your fork of `novastack-hq/hollowmere-app` cloned, **Docker Desktop running**,
uv installed, and both images pulled (`:1.0` and `:1.1`).

**Bring your fork up to date first.** The answer sheet (`lab7/`) and the
self-check (`tools/check_lab7.py`) were added after you forked.

1. On GitHub, open your fork, make sure the branch menu says **`dev`**, and
   click **Sync fork**, then **Update branch**.
2. In a terminal **in your `hollowmere-app` folder**:

```bash
git switch dev
```

- Makes sure you're on `dev`, the branch the lab uses.

```bash
git pull
```

- Downloads what you just synced on GitHub into your folder.

```bash
uv sync
```

- Sets up the project's Python environment (the self-check runs in it).

✅ **Checkpoint:** VS Code's Explorer now shows `lab7/BEGINNER.md`,
`tools/check_lab7.py`, `ops/RUNBOOK.md` and `ops/POSTMORTEM-TEMPLATE.md`.

💡 **Times.** The logs and Prometheus use **UTC**. In the UK in November, UTC
is the same as the clock on your laptop, so you can just read your clock.

---

## Part 0: Warm-Up: FEST-44

**Goal:** find one request in a saved log, with `grep`.

Do the [exercise](../../exercise/README.md): Luna Vale's reference, four
questions, answered with `grep`. The log is in the `exercise/` folder on
`dev`, so you can stay on `dev`. When you've finished, go back to the
repository's top folder:

```bash
cd ..
```

- Out of `exercise/`, back to the top folder.

Now write the answers on lines **E1** to **E4** of `lab7/BEGINNER.md` (the
self-check marks them, and it will tell you if you fell into the trap).

---

## Part 1: What's Playing? Is It Alive?

**Goal:** the festival site running on your laptop, and two ways to ask it how
it is.

"On site" is a **Compose stack**: the containers described in
`ops/compose.yaml`. The `app` service runs an **image with a version in its
tag** (`ghcr.io/novastack-hq/hollowmere-app:1.0`); `crowd` pretends to be
festival-goers checking the line-up (about two checks a second, including
ticket **102**, General, and ticket **103**, Luna Vale, VIP); `prometheus`
watches the app. Deploying a release means changing the tag and running
`docker compose up -d`.

1. Go into `ops/`:

```bash
cd ops
```

- The stack's files live in `ops/`. **Stay in `ops/` until Part 7.**

2. Start the site (the first run also downloads two more images, for
   `crowd` and Prometheus, so on slow wifi give it a few minutes):

```bash
docker compose up -d
```

- Starts the services in the background (`-d`, detached).

⚠️ `Bind for 0.0.0.0:8000 failed: port is already allocated`? Another stack
(Lecture 5's, perhaps) still holds the port. Stop it in its own folder with
`docker compose down`, come back to `ops/`, and try again.

3. Ask what's running:

```bash
docker compose ps
```

- One row per running service: its image (with the tag) and its status. The
  app says `(health: starting)` for a few seconds, then `(healthy)`.

```bash
curl localhost:8000/version
```

- Asks the app itself which release it is.

Write the number of services on line **B1** and what `/version` said on
**B2**.

4. Open `ops/compose.yaml` and read the `healthcheck:` block. Every 5 seconds,
   Docker runs a tiny Python command **inside** the container that asks
   `/health`. Three failures in a row and Docker marks it `unhealthy`.

```bash
docker inspect --format '{{.State.Health.Status}}' hollowmere-live-app-1
```

- Asks Docker for one field of the container's state.
  `hollowmere-live-app-1` is the container's name (`docker compose ps` shows
  it).

5. **Settings live outside the image.** In `compose.yaml`, change `FEST_NAME`
   to a festival name of your own (keep the quotes), save, then:

```bash
docker compose up -d
```

- Compose sees the setting changed and **replaces** the app container (same
  image, new setting). Reload <http://localhost:8000>: your name, still
  `v1.0` in the header.

✅ **Checkpoint:** `docker compose ps` lists the services you expected,
the app `(healthy)`; <http://localhost:8000> shows your festival name and
`v1.0`.

❓ **Check your understanding:** `/health` says `{"status":"ok"}` and the
container is `(healthy)`. Does that mean festival-goers are happy?

<details><summary>Answer</summary>

No. A **liveness** check only says the process is up and answering one cheap
page. It says nothing about `/lineup` working for every wristband. You'll see
it in Part 4: release 1.1 stays `(healthy)` the whole time it fails VIPs.
That's why we also measure what festival-goers actually get (Part 3). (A
**readiness** check, a different idea, says "send me traffic now": useful when
a service needs a database before it can answer.)
</details>

---

## Part 2: What Happened to Request X?

**Goal:** find one request among thousands, by its ID.

The app writes **one JSON line per request** to its standard output, and
Docker keeps it. Every line has the same **fields** (`time`, `level`,
`version`, `request_id`, `path`, `status`, `ms`, `ticket`, `tier` ...). The
**request ID** is the thread that ties together everything that happened for
one request; the app also sends it back in a response header, and shows it as
the *reference* on its error page, so a festival-goer can quote it.

1. Look at the last few lines:

```bash
docker compose logs --tail 5 app
```

- Shows the app's last five log lines. Each starts with `app-1  | `, the
  container's name.

```bash
docker compose logs -f app
```

- `-f` (follow) keeps printing new lines as the crowd checks the line-up.
  Watch a few, then stop it with `Ctrl+C`.

2. See the request ID come back:

```bash
curl -i localhost:8000/version
```

- `-i` prints the response **headers** before the body. Find the header that
  holds the request ID (eight hexadecimal characters, different every time).
  Write the header's **name** on line **B3**.

3. Now choose the ID yourself, and find it:

```bash
curl -H "X-Request-ID: mine1234" localhost:8000/version
```

- `-H` sends a header. The app keeps the caller's ID instead of making one
  up: handy when another service calls yours.

```bash
docker compose logs app | grep mine1234
```

- Searches every log line for your ID: exactly one line, yours.

4. Find Luna's requests by searching the **field**, not just the number:

```bash
docker compose logs --no-log-prefix app | grep '"ticket": "103"'
```

- `--no-log-prefix` leaves out `app-1  | `, so every line is pure JSON.
- `'"ticket": "103"'` matches the ticket field only. A bare `grep 103` would
  also match any request ID that happens to contain `103` (the exercise's
  trap, again).

✅ **Checkpoint:** you found your own request's line, with `"status": 200`,
and Luna's lines say `"tier": "VIP"` and `"status": 200` (it's still 1.0).

💡 Health checks arrive every 5 seconds, yet you don't see them in the logs.
`/health` lines are written at **DEBUG** level, and `LOG_LEVEL: "INFO"` in
`compose.yaml` hides them. Try `"DEBUG"`, `docker compose up -d`, and follow
the logs (then set it back). The level is a **setting**, not code.

---

## Part 3: How Many, How Bad?

**Goal:** read numbers instead of lines, and meet the alert.

Logs say **what happened** to one request. **Metrics** say **how much**: the
app counts every request by route and status (`fest_requests_total`) and
times them (`fest_request_duration_seconds`), and shows the totals on
`/metrics`.
[**Prometheus**](https://prometheus.io/docs/introduction/overview/) is a free,
open-source monitoring tool: every 5 seconds here it reads that page, keeps
the history, and checks alert rules against it. Teams use it once a service
runs for real users and nobody can sit watching logs: it answers "how many,
how fast, how bad, right now?" and raises the alarm only when it matters.

1. Open <http://localhost:8000/metrics> in your browser. Use `Ctrl+F` ·
   `Cmd+F` to find `fest_requests_total`. Each line is one counter: a route,
   a status, and how many so far.
2. Open Prometheus at <http://localhost:9090>. Click **Status**, then
   **Target health**: the target `hollowmere` should be `UP`.
3. Go to the **Query** page, paste this, click **Execute**, then the
   **Graph** tab:

```text
sum by (status) (rate(fest_requests_total{path="/lineup"}[1m]))
```

- `fest_requests_total{path="/lineup"}`: the counters for `/lineup` only.
- `rate(...[1m])`: how fast each counter grew over the last minute, per
  second.
- `sum by (status)`: add them up, one line per status code. Today: one line,
  `200`, at about 2 requests a second (the crowd).

4. Now the question the **alert** asks: what share of `/lineup` requests
   failed?

```text
sum(rate(fest_requests_total{path="/lineup", status=~"5.."}[1m]))
  /
sum(rate(fest_requests_total{path="/lineup"}[1m]))
```

- The top: the rate of answers whose status matches `5..` (500 to 599,
  server errors). The bottom: the rate of all answers.
- Today the result is **empty**: there are no 5xx answers yet, so there's
  nothing to divide. Keep this tab open: you'll run it again in Part 4.

5. Open `ops/alerts.yml` and read the rule `FestErrorsHigh`: the same
   expression, then `> 0.05` (more than 5%) and `for: 1m` (for a whole
   minute).
6. Open <http://localhost:9090/alerts>. Write the state of `FestErrorsHigh`
   on line **B4** (one word).

✅ **Checkpoint:** the target is `UP`, the graph shows one line for `200`,
and you've written the alert's state down.

❓ **Check your understanding:** why does the rule alert on the **share of
failed requests**, not on "the container restarted" or "CPU above 80%"?

<details><summary>Answer</summary>

Because failed requests are a **symptom** festival-goers feel. A restart or
a busy CPU is a possible **cause**, and often harmless: page someone at 3 AM
only when people are hurt. (Google's SRE book calls this alerting on
symptoms, not causes.) `for: 1m` stops one unlucky second from waking
anybody.
</details>

---

## Part 4: 02:55: Release 1.1

**Goal:** deploy a release the way the lecture did, and watch the system tell
you.

⚠️ This release is **planted**: it has a bug, on purpose. Nobody's at fault;
the process let it through. Keep two windows side by side: your terminal and
<http://localhost:9090/alerts>.

1. Have a way to read the time to the second:

```bash
date +%T
```

- Prints the time now, as `hh:mm:ss`.

2. **Deploy.** In `ops/compose.yaml`, change the app's tag from `:1.0` to
   `:1.1` (the line becomes
   `image: ghcr.io/novastack-hq/hollowmere-app:1.1`), save, then:

```bash
docker compose up -d
```

- Compose replaces the app container with one from the new image. Run the
  time command again and write the time on line **T1** straight away.

```bash
curl localhost:8000/version
```

- The deploy worked if it names the new release.

3. Watch the alerts page (it refreshes itself; or press `F5` · `Cmd+R`).
   `FestErrorsHigh` goes **pending** within about half a minute (the share is
   above 5%, but the minute hasn't passed), then **firing** about a minute
   after that. Run the time command again the moment it turns firing and
   write the time on **T2**.
4. Once `FestErrorsHigh` is pending or firing, run Part 3's second query
   again in the **Query** page (the **Table** tab shows one number; expect
   about 0.15 to 0.2). Write the number (a share, such as `0.16`) on line
   **B5**. Read it too early and it can be below the checker's 0.05 floor.
5. Be Luna Vale (wristband 103, VIP):

```bash
curl "localhost:8000/lineup?ticket=103"
```

- The quotes stop the shell treating `?` as special. The answer is
  `{"error":"Sorry, something went wrong.","reference":"..."}`: the
  reference is this request's ID, the one Luna would screenshot.

```bash
curl "localhost:8000/lineup?ticket=102"
```

- A General wristband. Compare the two answers.

6. Look at the `crowd` service: it prints every check that wasn't a 200.

```bash
docker compose logs --tail 5 crowd
```

- Lines like `/lineup?ticket=103 -> 500`. Who fails, and who doesn't?

✅ **Checkpoint:** `/version` says `1.1`, the alert is **firing**, and
ticket 103 gets an error with a reference. And `docker compose ps` still
says `(healthy)`.

💬 **Discuss:** the alert fired well over a minute after the deploy. What
would you do **first**, right now, and what would you **not** do?

<details><summary>Answer</summary>

**Restore service first** (roll back to 1.0), then find the cause. Don't
start debugging 1.1 while VIPs are failing, don't restart the container
(1.1 would still be 1.1), and don't add logging to 1.1 (that's a new release
at 3 AM). Ghosh et al. (2022) found that most incidents at Microsoft Teams
were mitigated **without** a code fix, and rollback was the most common move.
</details>

---

## Part 5: Keep the Evidence, Roll Back

**Goal:** the runbook, in order: evidence first, then the rollback.

1. Open `ops/RUNBOOK.md` and read its seven steps. You've done step 2 (what
   changed?). Now step 3: **keep the evidence**. The logs belong to the
   container, and the rollback **replaces** the container.

```bash
docker compose logs --no-log-prefix app > incident.log
```

- `--no-log-prefix` leaves out `app-1  | `, so every line is pure JSON.
- `>` writes the output to the file `incident.log` (in `ops/`).

2. Check you have the evidence:

```bash
grep '"level": "ERROR"' incident.log | head -1
```

- The first error line of this run. Copy its `error` field to line **B6**.

3. **Roll back.** In `compose.yaml`, put the tag back to `:1.0`
   (`image: ghcr.io/novastack-hq/hollowmere-app:1.0`), save, then:

```bash
docker compose up -d
```

- Compose replaces the 1.1 container with a 1.0 one. It takes a few seconds.

```bash
curl localhost:8000/version
```

- Service restored when it names 1.0 again. Run the time command again and
  write the time on line **T3**.

4. Watch the alerts page: `FestErrorsHigh` goes back to **inactive** within
   about a minute (the last minute's share has to fall below 5% first).
5. Work out the minutes from deploy (T1) to firing (T2) and write them on
   **B7** (a decimal, such as `2.5`). On **B8**, in your own words: why save
   the logs **before** rolling back?
6. **Optional, AI as reader.** Copy **one** `ERROR` line from `incident.log`
   (not the whole file, and leave out the long `traceback`) and the
   `lineup_for` function from release 1.1's code into Copilot Chat (Ask
   mode). To see that code without leaving `dev`, run `git show v1.1:app.py`
   (it works from `ops/` too). If git says the tag is unknown, your fork
   lacks it: run
   `git fetch https://github.com/novastack-hq/hollowmere-app.git tag v1.1`.
   Ask: *"Here is an error line from our service's logs and the function it
   points to. What is the most likely cause, and what is the smallest fix?
   Say how sure you are."* **Before you read its answer**, write your own
   guess. Then check its answer against the code: which line, which key?

⚠️ Never paste real people's data into an AI tool. Wristband 103 is made up,
so it's fine here; at work, check your company's rules first.

✅ **Checkpoint:** `/version` says `1.0`, `incident.log` has error lines with
`"version": "1.1"`, and the alert is **inactive** again.

❓ **Check your understanding:** after the rollback, run
`docker compose logs app | grep ERROR`. Where did the errors go?

<details><summary>Answer</summary>

Nowhere you can reach: `docker compose logs` shows the **new** container's
lines only, and the 1.1 container is gone. Without `incident.log` you'd be
writing the post-mortem from memory. (Real platforms ship logs to a separate
store for exactly this reason; on your laptop, you save them.)
</details>

---

## Part 6: Write It Down, Without Blame

**Goal:** a blameless post-mortem with a real timeline and an action that
stops it happening again.

A post-mortem describes **what the system and the process allowed**, not who
slipped. People who fear blame hide mistakes; a team that learns from them
fixes the process. "Riya forgot the VIP test" makes the next person hide;
"the release had no test for VIP wristbands" leads to a test.

1. Make your copy (still in `ops/`):

```bash
cp POSTMORTEM-TEMPLATE.md incident-FEST-43.md
```

- Copies the template to `incident-FEST-43.md` (FEST-43 is the incident's
  ticket). Keep its six `##` headings.

2. Fill it in, from **your** run (your T1 to T3) and the story (Luna's
   screenshot):
   - **Title:** replace `<one-line title>` with your own.
   - **Summary:** two or three sentences of your own: what broke, for whom,
     for how long, how it was fixed. Delete the template's guidance line.
   - **Impact:** who, how many requests failed (count them in `incident.log`
     with the exercise's careful search, `'"status": 500'`:
     `grep -c '"status": 500' incident.log`), how many minutes.
   - **Timeline:** at least **four** real times; replace every `hh:mm`:
     deploy, first error (from `incident.log`), alert firing, rollback, and
     when you found the cause.
   - **Contributing factors:** usually more than one. What let a wrong key
     reach festival-goers? Look at what Riya's tests check, and what they
     don't: `git show v1.1:tests/test_lineup.py` (works from `ops/` too).
   - **What went well, and what was lucky.**
   - **Actions:** at least one row, with an owner that is a **role** ("app
     developers", "platform team") and a ticket number.
3. Work out two of DORA's measures from your timeline (no need to write them
   down; you'll use them in the ❓ below): **change fail rate** (of the
   deploys you did today, how many needed fixing?) and **failed deployment
   recovery time** (T3 minus T1).

✅ **Checkpoint:** six headings, real times, at least one action. Read it
once more and look for any sentence with a person's name and a judgement.

❓ **Check your understanding:** you deployed three times today (1.0 at the
start, 1.1, and 1.0 again). What's your change fail rate, and your recovery
time?

<details><summary>Answer</summary>

One of three deploys failed (1.1), so the change fail rate is about **33%**
(the rollback counts as a deploy too; some teams count only releases, which
gives 1 of 2). Recovery time is **T3 minus T1**: a few minutes in this lab,
depending on how fast you work. DORA measures both because failures **will**
happen: the question is how often, and how fast you recover.
</details>

---

## Part 7: Check

Go back to the top folder (the self-check runs from there):

```bash
cd ..
```

- Back to the folder that holds `app.py`, `lab7/` and `ops/`.

```bash
uv run tools/check_lab7.py beginner
```

- Reads your answer sheet, `ops/compose.yaml`, `ops/incident.log` and
  `ops/incident-FEST-43.md`, and asks the running stack (app, Prometheus,
  Docker) how it is now.
- `python3 tools/check_lab7.py beginner` works too (standard library only).
- **Hidden check:** it reads your post-mortem for **blame**: a person's name
  (Kofi, Riya, Sam, Luna or Vale) in the same sentence as phrases such as
  *should have*, *forgot*, *fault*, *careless*, *blame*, *without checking*,
  *didn't check* or *didn't test*.
- If the stack is down, the live checks say SKIP: start it (`cd ops`,
  `docker compose up -d`) and run the check again.
- Leave the stack running on `:1.0` until the check passes: it looks for the
  app back on 1.0, healthy, and the alert inactive.

✅ **Checkpoint:** no FAIL lines. (SKIP lines are fine.)

<details><summary>Answers (after you've tried)</summary>

- E1 to E4: see the [exercise](../../exercise/README.md)'s answers.
- B1 `3` (`app`, `crowd`, `prometheus`). B2 `1.0` (`{"version":"1.0"}`).
  B3 `X-Request-ID`. B4 `inactive`.
- B5: about `0.16`. One check in seven by the crowd is Luna's, and six in
  seven go to `/lineup`, so about one `/lineup` request in six fails
  (yours depends on the random traffic). B6 `KeyError: 'VIP'`.
- T2 is usually 80 to 100 seconds after T1, so B7 is about `1.5`: about
  20 to 35 seconds to go pending, then `for: 1m`. The rollback (T3) takes a
  few seconds; the alert clears about a minute later.
- B8: the logs live with the container; `docker compose up -d` replaces it,
  and its logs go with it.
- A good contributing factor: "The release's tests covered General
  wristbands and no wristband, but not VIP, so CI was green." Another: the
  code wrote the tier as `"vip"` while tickets say `"VIP"`, and nothing
  compared the two. A good action: "Add a test for every wristband tier"
  (owner: app developers), which the Advanced lab does.
</details>

---

## Finished Early?

- Do the [Intermediate lab](../intermediate/README.md).
- Kill the app on purpose: `docker compose kill app`. Watch
  `docker compose ps` for 20 seconds. Did it come back? (Read `restart:` in
  `compose.yaml`; `kill` counts as the process dying.) What would happen to
  festival-goers meanwhile? Run `docker compose up -d` afterwards.
- In Prometheus, graph `sum by (path) (rate(fest_requests_total[1m]))`.
  Which page does the crowd visit most, and does it match `tools/traffic.py`?
- Write the status update you'd post in the crew channel at T2 and at T3
  (the runbook's steps 1 and 6). Two sentences each, no blame, with times.
