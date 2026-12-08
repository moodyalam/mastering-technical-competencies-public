# Lecture 7 · Intermediate Lab: The Crew Dashboard

**Mastering Computer Science Technical Competencies** · Lecture 7: The Last Mile

**Time:** about 2 hours · **On your own laptop** · **Self-checking:** a script tells you when each part is done.

---

## The Ticket

The rollback on Saturday night worked. On Sunday morning Kofi reads the
post-mortem over a bacon roll, and opens a new ticket.

> **FEST-46: The crew dashboard** · P2 · area: platform
>
> `FestErrorsHigh` caught Saturday's problem because 1.1 broke **loudly**:
> VIP phones got an error page. But if 1.1 had made the line-up **slow**
> instead, nothing would have paged anyone. Tonight at 21:00 Sam reveals the
> secret headliner and forty thousand phones ask for the line-up in the
> same second. If it takes four seconds to load, people give up, and we only
> hear about it on social media. Also: at 03:07 someone had to type PromQL
> into a blank page, half asleep. Never again.
>
> Two things, please:
>
> 1. A **crew dashboard** anyone can open: line-up requests per second, the
>    share that fail, and how long the slowest requests take. Grafana, pinned
>    to a version, with the data source and the dashboard **as files in
>    Git**, so every laptop gets exactly the same one. No clicking it
>    together by hand.
> 2. A **second alert**, on slowness, with its own runbook entry. Prove it
>    works before tonight: release **1.0.1** has a setting, `SLOW_MS`, that
>    makes the line-up slow on purpose. Stage a fake headliner reveal and
>    watch the alert fire.
>
> AI can draft the JSON and the PromQL. You must be able to say why each line
> is there.
>
> Kofi

All names, artists and people are made up. Hollowmere is not a real festival.

This lab gives you **goals, files and hints**, not every click. The demo
guides cover the ideas, especially
[Demo 2](../../demo/self-guided/Lecture-7-Demo-2-Logs-and-Metrics.md) (`/metrics`,
`rate()`, the error share and p95). Your answers go in
`lab7/INTERMEDIATE.md`.

---

## About This Lab

| Part | Title | You'll use | Time |
|---|---|---|---|
| 0 | Warm-up: FEST-44 (optional) | `grep` on a saved log | 10 min |
| 1 | A Fourth Service: Grafana | `compose.yaml`, a pinned image | 15 min |
| 2 | The Data Source and the Dashboard, as Files | Grafana provisioning, dashboard JSON, `histogram_quantile` | 35 min |
| 3 | A Second Alert: Slowness | `alerts.yml`, `promtool check rules` | 20 min |
| 4 | A Runbook Entry | `ops/RUNBOOK.md` | 10 min |
| 5 | The Headliner Reveal, Slowed Down on Purpose | release 1.0.1, the `SLOW_MS` setting | 25 min |
| 6 | Say Why, Then Check | The answer sheet, the self-check | 10 min |

| Icon | Meaning |
|---|---|
| ✅ | **Checkpoint:** what you should see if everything worked |
| ❓ | **Check your understanding:** click *Answer* to reveal it |
| 💬 | **Discuss:** talk it through with a lab partner |
| ⚠️ | **Warning** |
| 💡 | **Tip** |

---

## Before You Start

You need the set-up from
[Demo 0](../../demo/self-guided/Lecture-7-Demo-0-Load-In.md): your fork of
`hollowmere-app` cloned on your laptop, **Docker Desktop running**, uv
installed. Doing the Beginner lab first is not required, but you should be
able to start the stack and run a query in Prometheus (Demo 2).

**[Prometheus](https://prometheus.io/docs/introduction/overview/)**, as a
reminder, is the monitoring tool already in your stack: every few seconds it
reads the app's `/metrics` page, stores the numbers over time, and checks
alert rules against them. Today you add **Grafana** to draw those numbers.

### Bring your fork up to date

The self-check script (`tools/check_lab7.py`) and the answer sheets (`lab7/`)
were added to the team's repository after you forked it. On GitHub, open
**your fork**, make sure the branch is `dev`, click **Sync fork**, then
**Update branch**. Then, in the repository folder on your laptop:

```bash
git switch dev
```

- Makes sure you're on `dev`, the branch the lab works on.

```bash
git pull
```

- Downloads what you just synced on GitHub: `tools/check_lab7.py`,
  `lab7/INTERMEDIATE.md`, and `ops/RUNBOOK.md` if you don't have it yet.

```bash
uv sync
```

- Sets up the project's Python environment, so `uv run` works.

### Start the site on release 1.0

```bash
cd ops
```

- Every `docker compose` command in this lab runs in `ops/`.

```bash
docker compose up -d
```

- Starts (or keeps running) the app, the pretend crowd and Prometheus.
  `ops/compose.yaml` should say `image: ghcr.io/novastack-hq/hollowmere-app:1.0`.

✅ **Checkpoint:** `docker compose ps` lists `app` (healthy), `crowd` and
`prometheus`; <http://localhost:9090/alerts> shows `FestErrorsHigh` as
*inactive*.

💡 **Two terminals.** Keep one terminal in `ops/` for Docker, and open a
second one in the **repository root** (the folder with `app.py`) for the
self-check, which must run from there:

```bash
uv run tools/check_lab7.py intermediate
```

- Reads your answer sheet and your files in `ops/`, then asks the running
  stack (app, Prometheus, Grafana) what it has loaded. FAIL lines come with a
  hint. Run it after **every** Part: the IDs to look at are listed there.
- `python tools/check_lab7.py intermediate` works too (standard library only;
  `python3` on macOS and Linux).

> 💡 **macOS commands.** This guide shows commands for macOS (zsh). On
> **Linux** they work as written. On **Windows**, run them in **WSL 2**
> (Ubuntu) or **Git Bash**, where they work unchanged. In PowerShell, ask
> Copilot Chat *"Give me the PowerShell equivalent of: …"* and test the
> answer (and type `curl.exe`, not `curl`). Every `docker` and `git` command
> is the same everywhere.

---

## Part 0: Warm-Up: FEST-44 (optional)

The [exercise](../../exercise/README.md): four questions about the saved
log of Saturday's incident, answered with `grep`. The log is in the
`exercise/` folder on `dev`, so you stay on `dev`; when you've finished,
`cd ..` back to the repository's top folder.

Put the answers on lines **E1** to **E4** of `lab7/INTERMEDIATE.md`. If you
skip Part 0, the self-check says SKIP for them: that's fine.

---

## Part 1: A Fourth Service: Grafana

**Goal:** Grafana running next to Prometheus at <http://localhost:3000>, on
a version **you** chose, and nobody has to log in to look.

**Prometheus** stores the numbers and checks the alert rules. **Grafana**
draws them: it sends a **data source** (here, Prometheus) a PromQL query and
shows the answer as a graph. It stores no measurements itself.
([Grafana's documentation](https://grafana.com/docs/grafana/latest/).)

### Goal 1.1: Add the service

Open `ops/compose.yaml`. Add this block **after the `prometheus` service**
and before the `tunnel` comments, so it sits at the same depth as `app:` and
`prometheus:`:

```yaml
  grafana:
    image: grafana/grafana:13.3.1
    ports:
      - "3000:3000"
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: "Viewer"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    depends_on:
      - prometheus
```

- `image: grafana/grafana:13.3.1`: an **exact** version, three numbers.
  Never `latest`: a release you didn't choose could change your dashboard
  overnight (Lecture 5's lesson about pinning). 13.3.1 is the version we
  tested; a newer **stable** one from
  [Docker Hub](https://hub.docker.com/r/grafana/grafana/tags) is fine too.
- `ports`: Grafana's web page, on your laptop's port 3000.
- `GF_AUTH_ANONYMOUS_ENABLED`: visitors who haven't logged in are let in.
  `GF_AUTH_ANONYMOUS_ORG_ROLE: "Viewer"`: they can look, not change anything.
  Fine on your laptop; never on a server anyone can reach.
- `volumes`: two folders you'll fill in Part 2, lent to the container
  read-only (`:ro`), the same way `prometheus` borrows its two files.
  `provisioning/` holds "where is Prometheus" and "where are the dashboards";
  `dashboards/` holds the dashboard itself.
- `depends_on: prometheus`: Compose starts Prometheus first.

⚠️ Indentation is meaning in YAML. `grafana:` has **two** spaces in front,
like `prometheus:`; its keys have four. VS Code shows a red squiggle if the
file stops being valid YAML.

### Goal 1.2: Start it

First make the two folders Grafana will mount, in `ops/`. On Linux, if they
don't exist yet, Docker creates them owned by root and you can't write in
them later:

```bash
mkdir -p grafana/provisioning grafana/dashboards
```

```bash
docker compose up -d
```

- Compose sees one new service and starts it; the other three keep running
  untouched. The first time, Docker downloads the Grafana image (a few
  hundred MB).

```bash
docker compose ps
```

- Four services now.

```bash
curl localhost:3000/api/health
```

- Grafana's own health check. It answers with a little JSON that includes
  its `version`. Write that version on line **G1**.

✅ **Checkpoint:** <http://localhost:3000> opens without a login page.
There's no dashboard yet: Grafana has empty folders to read.

⚠️ `Bind for 0.0.0.0:3000 failed: port is already allocated`? Something
else on your laptop uses port 3000 (often a JavaScript dev server). Stop it,
or map `"3001:3000"`, open port 3001, and tell the self-check where Grafana
is before you run it:

```bash
export LAB7_GRAFANA_URL=http://localhost:3001
```

- Sets a variable for this terminal only.

**Self-check:** I01, I11 and I12 should PASS.

---

## Part 2: The Data Source and the Dashboard, as Files

**Goal:** a dashboard with three panels (requests per second, errors,
p95 latency) that appears on **any** laptop that runs
`docker compose up -d`, without a single click.

Grafana can be set up by **provisioning**: when it starts, it reads YAML and
JSON files from `/etc/grafana/provisioning` and sets itself up from them
([Grafana's provisioning docs](https://grafana.com/docs/grafana/latest/administration/provisioning/)).
You'll create three files in `ops/grafana/`:

| File in `ops/grafana/` | What it is | Inside the container |
|---|---|---|
| `provisioning/datasources/prometheus.yml` | Where Prometheus is | `/etc/grafana/provisioning/datasources/` |
| `provisioning/dashboards/hollowmere.yml` | "Load every dashboard file from a folder" | `/etc/grafana/provisioning/dashboards/` |
| `dashboards/crew.json` | The dashboard itself | `/var/lib/grafana/dashboards/` |

💡 **Creating the folders.** In VS Code's Explorer, right-click `ops`,
choose **New File...** and type the whole path, for example
`grafana/provisioning/datasources/prometheus.yml`: VS Code makes the folders
for you. Or, in `ops/` (macOS and Linux):

```bash
mkdir -p grafana/provisioning/datasources \
  grafana/provisioning/dashboards
```

- `mkdir -p` makes each folder, and any missing folders above it
  (`grafana/dashboards` already exists from Goal 1.2).

### Goal 2.1: Where is Prometheus?

Create `ops/grafana/provisioning/datasources/prometheus.yml`:

```yaml
# Where Grafana finds Prometheus. Read once, when Grafana starts.
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus           # panels find their data source by this uid
    type: prometheus
    access: proxy             # Grafana's server asks, not your browser
    url: ____
    isDefault: true
```

- `uid: prometheus`: a fixed name for this data source. Every panel in the
  dashboard says `"uid": "prometheus"`: that's how it finds this file.
- `type: prometheus`: which kind of data source (Grafana knows dozens).
- `access: proxy`: the Grafana **server** sends the queries, so the address
  must work from inside Grafana's container, not from your browser.
- `url: ____`: **your task.** Fill in Prometheus's address, as Grafana sees
  it.

💡 Grafana runs in **its own container**, so `localhost` inside it means
Grafana itself, not your laptop. Look at how `ops/prometheus.yml` reaches the
app (`targets: ["app:8000"]`): Compose gives every service a name on the
stack's network.

<details><summary>Answer</summary>

```yaml
    url: http://prometheus:9090
```

`prometheus` is the service's name in `compose.yaml`; `9090` is the port
Prometheus listens on **inside** its container. Write it on line **U1**.
</details>

### Goal 2.2: Where are the dashboards?

Create `ops/grafana/provisioning/dashboards/hollowmere.yml`:

```yaml
# Load every dashboard file (*.json) from one folder.
apiVersion: 1
providers:
  - name: hollowmere
    folder: Hollowmere        # the folder you'll see under Dashboards
    type: file
    allowUiUpdates: false     # the file in Git wins, not mouse clicks
    options:
      path: /var/lib/grafana/dashboards
```

- `type: file` and `path`: read every `.json` file in that folder **inside
  the container**, which is your `ops/grafana/dashboards/` (the second volume
  in Part 1).
- `folder: Hollowmere`: where the dashboard appears in Grafana's menu.
- `allowUiUpdates: false`: nobody can save changes over it in the browser.
  To change the dashboard, you change the file, in a pull request.

### Goal 2.3: The dashboard

A Grafana dashboard **is** a JSON file: a `uid`, a `title`, and a list of
`panels`. Each panel has a `type` (a time-series graph here), a `title`, a
`gridPos` (where it sits: the page is 24 columns wide, so three panels 8
wide sit side by side), a `datasource`, and `targets`, each with a PromQL
`expr`.

Create `ops/grafana/dashboards/crew.json`. The PromQL lines are long
because a JSON string can't be split across lines: copy them whole.

```json
{
  "uid": "hollowmere-crew",
  "title": "Hollowmere crew",
  "tags": ["hollowmere", "FEST-46"],
  "refresh": "10s",
  "time": { "from": "now-30m", "to": "now" },
  "panels": [
    {
      "id": 1,
      "type": "timeseries",
      "title": "Line-up requests per second, by status",
      "gridPos": { "x": 0, "y": 0, "w": 8, "h": 9 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "reqps" }, "overrides": [] },
      "targets": [
        {
          "refId": "A",
          "datasource": { "type": "prometheus", "uid": "prometheus" },
          "expr": "sum by (status) (rate(fest_requests_total{path=\"/lineup\"}[1m]))",
          "legendFormat": "{{status}}"
        }
      ]
    },
    {
      "id": 2,
      "type": "timeseries",
      "title": "Line-up errors (% of requests)",
      "gridPos": { "x": 8, "y": 0, "w": 8, "h": 9 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "percent" }, "overrides": [] },
      "targets": [
        {
          "refId": "A",
          "datasource": { "type": "prometheus", "uid": "prometheus" },
          "expr": "100 * (sum(rate(fest_requests_total{path=\"/lineup\", status=~\"5..\"}[1m])) or vector(0)) / sum(rate(fest_requests_total{path=\"/lineup\"}[1m]))",
          "legendFormat": "errors %"
        }
      ]
    },
    {
      "id": 3,
      "type": "timeseries",
      "title": "Line-up p95 latency",
      "gridPos": { "x": 16, "y": 0, "w": 8, "h": 9 },
      "datasource": { "type": "prometheus", "uid": "prometheus" },
      "fieldConfig": { "defaults": { "unit": "s" }, "overrides": [] },
      "targets": [
        {
          "refId": "A",
          "datasource": { "type": "prometheus", "uid": "prometheus" },
          "expr": "____",
          "legendFormat": "p95"
        }
      ]
    }
  ]
}
```

What the parts mean:

- Panel 1, `sum by (status) (rate(fest_requests_total{path="/lineup"}[1m]))`:
  line-up answers per second over the last minute, one line per status code
  (`200`, and `500` if things go wrong). `legendFormat` names each line after
  its status. The unit `reqps` makes Grafana write "req/s".
- Panel 2, the **error share** from `FestErrorsHigh` (Demo 2), times 100.
  `status=~"5.."` means "any status starting with 5". Inside JSON every `"`
  in the query becomes `\"`.
- `or vector(0)`: while nothing fails, the 5xx part has **no data at all**,
  and the panel would say *No data*, which looks like a fault at 3 AM. With
  `or vector(0)` it says 0 % instead.
- Panel 3, `"expr": "____"`: **your task.** The p95 latency of `/lineup`.
  The unit `s` (seconds) lets Grafana show small values as milliseconds.

Demo 2 only named p95. Why not just the average? The average hides exactly
the people you care about: Google's SRE book gives a service averaging
100 ms where 1% of requests still take 5 seconds. **p95** is the time that
95% of requests beat. Prometheus works it out from the app's histogram:

```text
histogram_quantile(0.95,
  sum by (le) (
    rate(fest_request_duration_seconds_bucket{path="/lineup"}[1m])
  )
)
```

Its parts, from the inside out:

- `fest_request_duration_seconds_bucket`: the app's timer is a
  **histogram**. For each **bucket** (`le`, "less than or equal to": 0.005 s,
  0.01 s, ..., 0.5 s, 0.75 s, 1 s, ...) it counts how many requests took
  that long or less. Open <http://localhost:8000/metrics> and find the
  `_bucket` lines.
- `rate(...[1m])`: per second, over the last minute, for each bucket.
- `sum by (le)`: add up matching buckets, keeping one answer per `le`.
- `histogram_quantile(0.95, ...)`: from the buckets, estimate the time that
  95 % of requests stayed under: the **95th percentile**, or **p95**.

💡 Try your query in Prometheus first (<http://localhost:9090/query>). When
it gives a number, put it in the JSON on **one line**, with each `"` written
as `\"`.

<details><summary>Answer: panel 3's expr</summary>

```json
"expr": "histogram_quantile(0.95, sum by (le) (rate(fest_request_duration_seconds_bucket{path=\"/lineup\"}[1m])))",
```

The same query as the alert you'll write in Part 3, without the `> 0.5`.
</details>

💡 AI can draft a panel well: give Copilot Chat panel 1 and ask for "the same
panel, showing the 95th percentile of `fest_request_duration_seconds` for
`/lineup`". Then check every line against the list above. Is the `uid`
still `prometheus`? Did it use `_bucket` and `sum by (le)`? Is the JSON still
valid (VS Code underlines errors in red)?

### Goal 2.4: Load it

Grafana reads provisioning files **when it starts**:

```bash
docker compose restart grafana
```

- Stops and starts the Grafana container; it reads all three files again.

```bash
docker compose logs grafana | grep -i error
```

- Grafana's log, only the lines that mention errors. A typo in a YAML or
  JSON file shows up here. (Some harmless errors about plugins are normal.)

✅ **Checkpoint:** in Grafana, **Dashboards** lists a folder **Hollowmere**
with **Hollowmere crew**: three panels side by side. Requests per second
shows a `200` line from the pretend crowd; errors sit at 0 %; p95 is a few
milliseconds. Under **Connections**, **Data sources**, **Prometheus**, the
URL is yours and the **Test** button says it works.

Hover over the p95 line and read the value. Write it **in milliseconds** on
line **P1** (0.0042 seconds is 4.2 ms).

❓ **Check your understanding:** a teammate says "I'd have built that in
Grafana in five minutes with the mouse". Why does the dashboard live in a
file instead?

<details><summary>Answer</summary>

A dashboard built by hand lives in **one** Grafana's database: if the
container is replaced, it's gone, and nobody can see what changed or when. A
file in Git is **reviewed** in a pull request, has a **history**, and comes
back exactly the same on every laptop and every server. Try it:
`docker compose rm -sf grafana`, then `docker compose up -d`. A brand-new
Grafana, and the dashboard is back. It's the same idea as Lecture 5's
Dockerfile and Lecture 6's workflow: if it matters, it's code.
</details>

**Self-check:** I03, I04, I15, I16 and I17 should PASS (I18 too, once P1
is filled in).

---

## Part 3: A Second Alert: Slowness

**Goal:** a rule that fires when the line-up is **slow** for festival-goers,
checked by a tool before Prometheus ever loads it.

### Goal 3.1: Write the rule

**Your task:** add a second rule to the `rules:` list in `ops/alerts.yml`,
below `FestErrorsHigh`, with:

- a name of your own in the same style, for example `FestSlow`;
- an `expr` that is your p95 query, then `> 0.5` (half a second);
- `for: 1m`, so a single slow moment doesn't wake anyone;
- `labels` with `severity: page`;
- `annotations` with a `summary` (for a person) and a `runbook` line that
  points at the entry you'll write in Part 4.

⚠️ The new rule is one more item in the same list: it starts with
`- alert:` at the **same** indentation as `- alert: FestErrorsHigh` (six
spaces). In YAML, `expr: |` starts a block of text; everything indented
below it is the query, so you can spread it over several lines.

<details><summary>Answer: one way to write it</summary>

```yaml
      - alert: FestSlow
        # The slowest 5% of /lineup answers: slower than half a second?
        expr: |
          histogram_quantile(0.95,
            sum by (le) (
              rate(fest_request_duration_seconds_bucket{path="/lineup"}[1m])
            )
          ) > 0.5
        for: 1m
        labels:
          severity: page
        annotations:
          summary: "The slowest 5% of line-up requests take over 0.5 s"
          runbook: "ops/RUNBOOK.md, section FestSlow"
```

In YAML the query needs no `\"`: only JSON does.
</details>

### Goal 3.2: Check it with promtool

**`promtool`** is Prometheus's own checker. It's inside the Prometheus
image, so there's nothing to install. In `ops/` (macOS and Linux):

```bash
docker run --rm --entrypoint promtool \
  -v "$PWD/alerts.yml:/alerts.yml:ro" \
  prom/prometheus:v3.16.0 check rules /alerts.yml
```

- `docker run --rm`: start a container, and delete it when it finishes.
- `--entrypoint promtool`: run `promtool`, not the Prometheus server.
- `-v "$PWD/alerts.yml:/alerts.yml:ro"`: lend it your file, read-only.
  `$PWD` is the folder you're in.
- `prom/prometheus:v3.16.0`: the same image, and version, as your stack.
- `check rules /alerts.yml`: check the file's YAML and every PromQL `expr`.
- The `\` at the end of a line means "the command carries on".

✅ **Checkpoint:** `SUCCESS: 2 rules found`.

### Goal 3.3: Load it

```bash
docker compose restart prometheus
```

- Prometheus reads `alerts.yml` again when it starts. A restart keeps the
  numbers it has stored so far.

✅ **Checkpoint:** <http://localhost:9090/alerts> shows two rules, both
*inactive*.

💡 Still one rule after the restart? Some editors save a file by writing a
new one in its place, and the container keeps seeing the old one. Recreate
the container: `docker compose up -d --force-recreate prometheus`. Do it
**now**, before Part 5, never after it.

❓ **Check your understanding:** what does `promtool` catch that
"Prometheus restarted without an error" does not?

<details><summary>Answer</summary>

If `alerts.yml` is invalid, Prometheus **keeps running** and writes an
error in a log nobody reads: you'd have **no** alerts and believe you had
two. `promtool` fails loudly, before the file reaches production, and it can
run in CI (the self-check runs it as a hidden check). Try it: change
`for: 1m` to `for: 1 minute`, run `promtool` again, then change it back.
</details>

**Self-check:** I05, I06 (hidden: it runs `promtool` itself), I09 and I10
should PASS.

---

## Part 4: A Runbook Entry

**Goal:** whoever your alert pages at 3 AM knows what to do first.

Open `ops/RUNBOOK.md`. It has one entry, `# Runbook: FestErrorsHigh`: what
it means, then numbered steps, restore first.

**Your task:** add an entry for your new alert at the **end** of the file:

- a heading with the alert's **exact name**, at the same level as the first
  one (for example `# Runbook: FestSlow`);
- **What it means**, in one or two sentences, for a person, not a machine;
- **at least three numbered steps** (`1.`, `2.`, `3.` ...), in the order
  you'd do them half asleep.

⚠️ Inside your entry, use **bold** text, not `#` or `##` headings: a new
heading of that level starts a new entry, and the self-check would stop
counting your steps there.

💡 Think about what's **different** from errors. A slow line-up can come
from a release, but also from a **setting** in `compose.yaml`, or from
something the app waits for (a ticketing system, a database). Which step
tells you which? What would you look at first on the crew dashboard? Is
`/health` any help, if it answers quickly while `/lineup` is slow?

<details><summary>Answer: one possible entry</summary>

```markdown
# Runbook: FestSlow

**What it means.** For a whole minute, the slowest 5% of `/lineup`
answers took more than half a second. Festival-goers stare at a spinner.

1. **Say you're on it** in the crew channel, with the time.
2. **Look at the crew dashboard.** Is it all requests or a spike? Are
   errors up too (then `FestErrorsHigh` is the bigger fire)?
3. **What changed?** `curl localhost:8000/version`, `docker compose ps`,
   and `git log -p ops/compose.yaml`: a new release, or a new setting?
4. **Undo the change:** the previous tag, or the previous setting, then
   `docker compose up -d`. Watch p95 fall on the dashboard.
5. **Check it worked:** the alert goes back to *inactive*.
6. **Then find the cause**, and write the post-mortem.
```
</details>

✅ **Checkpoint:** the `runbook:` annotation of your rule points at a
heading that exists.

**Self-check:** I07 should PASS.

---

## Part 5: The Headliner Reveal, Slowed Down on Purpose

**Goal:** prove the alert works, the same way the lecture proved
`FestErrorsHigh`: a planted problem, a deploy, the system telling you, and
a recovery.

In the lecture, a few dozen phones tapping **Reveal the headliner** at once
barely moved p95: one quick app on one laptop has room to spare. Real
reveals are forty thousand phones, and real apps wait for databases. So
the team made release **1.0.1**: exactly 1.0, plus one **setting**,
`SLOW_MS`. With `SLOW_MS: "800"`, every `/lineup` answer waits 0.8 seconds
first; with `"0"` (the default) nothing changes. It's a test fire alarm,
not a real release.

The setting lives in `compose.yaml`, outside the image, like `FEST_NAME`.
The same image can be fast or slow, and **you** decide which, without a
rebuild.

⚠️ **Prometheus must keep its memory.** The self-check looks back over the
last **two hours** of Prometheus's history for your slow test (I13, I14).
In this Part use `docker compose up -d` only. **Never `docker compose
down`**: it deletes the Prometheus container and everything it remembered,
and you'd have to do the test again. Run the self-check within two hours of
the test.

### Goal 5.1: Get release 1.0.1

```bash
docker pull ghcr.io/novastack-hq/hollowmere-app:1.0.1
```

- Downloads release 1.0.1, published by CI from the tag `v1.0.1`, like 1.0
  and 1.1 in Demo 0.

<details><summary>⚠️ The pull fails? Build 1.0.1 yourself from the tag</summary>

Docker can build straight from a tag in a Git repository, without touching
your own working folder (your Grafana files stay where they are):

```bash
docker build -t ghcr.io/novastack-hq/hollowmere-app:1.0.1 \
  "https://github.com/novastack-hq/hollowmere-app.git#v1.0.1"
```

- `docker build` with a Git URL: Docker fetches the repository itself.
- `#v1.0.1`: build the files exactly as they are at the tag `v1.0.1`.
- `-t ...:1.0.1`: give the image the same name and tag as the published one,
  so `compose.yaml` doesn't need to change.

✅ It ends with `naming to ghcr.io/novastack-hq/hollowmere-app:1.0.1`.
</details>

### Goal 5.2: Deploy 1.0.1, still fast

In `ops/compose.yaml`, change the app's image tag to `1.0.1`, and add the
setting under the app's `environment:`, switched **off**:

```yaml
    image: ghcr.io/novastack-hq/hollowmere-app:1.0.1
```

```yaml
    environment:
      FEST_NAME: "Hollowmere Festival"
      LOG_LEVEL: "INFO"
      SLOW_MS: "0"
```

- `SLOW_MS` sits next to the other two settings, six spaces in.
- Quotes: settings are text. `"0"` means "don't wait".

```bash
docker compose up -d
```

- Compose replaces only the app container; the crowd, Prometheus and
  Grafana keep running, and Prometheus keeps its history.

```bash
curl localhost:8000/version
```

- Should say `1.0.1`.

✅ **Checkpoint:** after a minute, the dashboard looks just as before: p95
still a few milliseconds. A new image with the setting **off** behaves like
1.0. That's the point of a setting.

### Goal 5.3: The reveal

Get your dashboard and <http://localhost:9090/alerts> side by side. Then
note the time:

```bash
date +%T
```

- Prints the time as `hh:mm:ss`.

Change the setting to `SLOW_MS: "800"` and:

```bash
docker compose up -d
```

- Compose notices the changed setting and replaces the app container with
  the same image, now slow. Nothing was rebuilt.

Now be the crowd: open <http://localhost:8000/join>, get a wristband, and
tap **Reveal the headliner** a few times. Feel the wait.

✅ **Checkpoint:** within a minute the p95 panel climbs steeply, far above
half a second. Your rule goes *pending*, and a minute later *firing*.
`FestErrorsHigh` stays *inactive* (nothing **failed**), and
`docker compose ps` still says `(healthy)`: `/health` is fast, only the
line-up is slow.

Write on your answer sheet:

- **A1:** seconds from your `up -d` to your alert **firing** (read the time
  when the Alerts page says *firing*, then subtract);
- **P2:** the p95 your panel shows while it's slow, in milliseconds.

❓ **Check your understanding:** every `/lineup` request waits 800 ms (plus
under a millisecond of work), yet the p95 panel shows quite a bit more than
800 ms. Is Grafana wrong?

<details><summary>Answer</summary>

No, but it is **estimating**. A histogram only knows how many requests
landed in each bucket: here, all of them between 0.75 s and 1 s.
`histogram_quantile` assumes they're spread evenly across that bucket, so
the 95th percentile comes out 95 % of the way from 0.75 to 1: about
0.9875 s, so about **987 ms**, which is what we measured. A percentile from
a histogram is only as precise as its buckets. For an alert at 0.5 s that's
good enough; to tell 800 ms from 850 ms you'd need buckets around those
values, chosen in the code.
</details>

💬 **Discuss:** your rule fires at 0.5 s. Who should choose that number: you,
the developers, or Sam? What would you ask them?

### Goal 5.4: Recover

Switch the alarm off: set `SLOW_MS: "0"` again (or put the image back to
`:1.0`), then:

```bash
docker compose up -d
```

- Replaces the app container once more, fast this time.

✅ **Checkpoint:** within a minute or two, p95 is back to a few milliseconds
and your rule is *inactive* again.

**Self-check:** I02, I10, I13, I14, I19 and I20 should PASS.

---

## Part 6: Say Why, Then Check

Fill in **W1** to **W3** in `lab7/INTERMEDIATE.md`, one or two sentences
each, in your own words (AI may draft; you must be able to defend every
word):

- **W1:** why the 95th percentile, not the average?
- **W2:** why alert on slowness festival-goers feel, not on CPU?
- **W3:** why are the dashboard and the data source files in Git, not clicks?

Check that `ops/compose.yaml` runs the app fast again (`SLOW_MS` is `"0"`,
or the image is `:1.0`) and the stack is up. Then, in the **repository
root**:

```bash
uv run tools/check_lab7.py intermediate
```

- Reads your answer sheet and your files in `ops/`, and asks the app,
  Prometheus and Grafana what they have loaded. Check **I21** reads your
  W1-W3 answers: each needs real words, not a blank.
- **Hidden check:** it runs `promtool check rules` on your `alerts.yml`
  itself, in a throw-away container, and wants two rules.
- It asks **Grafana's API** for your dashboard, so the panels must be in
  the dashboard Grafana loaded, not only in the file:
  `docker compose restart grafana` after every change to the JSON.
- It asks **Prometheus** whether p95 went above 0.25 s and your alert fired
  in the last two hours: that's your Part 5.

✅ **Checkpoint:** no FAIL lines. (SKIP lines are fine.)

💡 **Make it real.** The ticket asked for files in Git. Make a branch
(`git switch -c feature/FEST-46-crew-dashboard`), commit `ops/grafana/`,
`ops/alerts.yml`, `ops/RUNBOOK.md` and the Grafana service in
`ops/compose.yaml`, push, and open a pull request into `dev` **on your
fork**. Read your own diff as a reviewer would.

<details><summary>Answers (after you've tried)</summary>

- E1-E4: see the answers in the [exercise](../../exercise/README.md).
- G1: the version you pinned, for example `13.3.1`.
- U1: `http://prometheus:9090` (the service's name and port).
- Panel 3 and the rule: see the answers in Parts 2 and 3.
- P1: a few milliseconds (we measured about 4.7). Every `/lineup` request
  takes well under a millisecond, so they all land in the first bucket
  (up to 0.005 s), and the estimate can't be finer than that.
- P2: about 987 (see the ❓ in Part 5). A1: we measured 69 and 75 seconds;
  60 to 120 is normal (*pending* after one or two scrapes, then `for: 1m`).
- W1: the average hides the slow few; p95 is what one festival-goer in
  twenty waits, and they're the ones who give up and complain.
- W2: festival-goers feel slowness, not CPU. A busy CPU with fast answers
  needs no page; a slow line-up with an idle CPU (waiting for a database,
  or a setting like `SLOW_MS`) does.
- W3: files are reviewed, have a history, and come back the same on every
  laptop and server; clicks are lost when the container is replaced, and
  nobody can see who changed what.
</details>

---

## Finished Early?

- Do the [Advanced lab](../advanced/README.md).
- Try `SLOW_MS: "300"`. Does your alert fire? What p95 does the panel show,
  and why that number? (Hint: which bucket?) Remember to set it back to
  `"0"` and use `up -d`.
- Add a fourth panel: requests per second **by path**
  (`sum by (path) (rate(fest_requests_total[1m]))`). Does it match what
  `tools/traffic.py` asks for?
- Read Google's SRE book on the **four golden signals** (latency, traffic,
  errors, saturation):
  <https://sre.google/sre-book/monitoring-distributed-systems/>. Your
  dashboard has three. What would saturation be for the Hollowmere app?
- When you've finished **and passed the self-check**: `docker compose down`
  in `ops/` stops everything.
