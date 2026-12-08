# Lecture 7 · Demo 2: Logs and Metrics

<!-- Lecture 7 self-guided demo guide (Lecture-7-Demo-2-Logs-and-Metrics.md). -->

---

## The Scenario So Far

**Friday, 19:15.** [Demo 1](Lecture-7-Demo-1-Whats-Playing.md) confirmed release
`1.0` is live and `(healthy)` — and ended with a warning: a container can stay
`(healthy)` while festival-goers get errors. Before Saturday gets busy, we
practise the two tools that show what users actually experience: **logs** and
**metrics**.

> **Kofi:** "Two things get us out of bed on call: a reference from someone like
> Alex, and an alert. Learn to read both **before** we need them."

| What you need to know | The tool | Step |
|---|---|---|
| **What happened** to one wristband or request? | **Logs** (one JSON line per event) | Step&nbsp;3 |
| **How many**, **how fast**, **how bad**, for all? | **Metrics** (numbers over time) | Step&nbsp;4 |
| **When** should a person look? | An **alert** on those numbers | Step&nbsp;4 |

| # | Status | Story step | Why it matters |
|---|---|---|---|
| 1 | ✅&nbsp;Done | Check **what's playing** (`1.0`, settings outside image) | You can only roll back to a release you can name |
| 2 | ✅&nbsp;Done | `docker compose ps` says **`(healthy)`** | Healthy only means "answers", not "everyone is fine" |
| 3 | ▶&nbsp;**Now** | **Logs**: find one wristband (`103`) and one `request_id` | Turn a support reference into exact evidence |
| 4 | ▶&nbsp;**Now** | **Metrics & alert**: Prometheus watches `/lineup` errors | A person is paged before customers complain |

---

## About This Demo

### What this demo teaches

- **Logs, metrics, and alerts** answer different questions: one request, all requests, and "should a person look now?".
- Reading a **JSON log line**, searching by **field** (`"ticket": "103"`), and tracing a **request ID**.
- **`/metrics` and [Prometheus](https://prometheus.io/docs/introduction/overview/):** Prometheus is an open-source monitoring tool that pulls numbers from apps on a schedule, stores them over time for [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) queries (`rate()`), and fires alerts (`FestErrorsHigh`) when thresholds break.

### Why this matters

- **Structured logs speed up diagnosis.** [ACM/IEEE CS2023 (SE-Construction)](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#:~:text=SE-Construction) puts logging in core Software Construction; searchable fields let you pinpoint one failing request in seconds.
- **Measure what users feel.** [Google's SRE book](https://sre.google/sre-book/table-of-contents/) recommends the [four golden signals](https://sre.google/sre-book/monitoring-distributed-systems/#the-four-golden-signals) (latency, traffic, errors, saturation) — and [SFIA 9 Deployment (DEPL)](https://sfia-online.org/en/sfia-9/skills/deployment#:~:text=Level%202) expects entry-level engineers to monitor deployed services and report issues.

| Step | Title | You'll use |
|---|---|---|
| 3 | What Happened to Wristband 103? | `docker compose logs`, `grep` on a **field**, `request_id` |
| 4 | How Many, How Fast, How Bad? | `/metrics`, Prometheus, `rate()`, `FestErrorsHigh` |

**Prereq:** `hollowmere-live` running on `1.0` ([Demo 0](Lecture-7-Demo-0-Load-In.md)). Run all commands from `ops/`: `cd ops`.


---

## Step 3: What Happened to Wristband 103?

<img src="../images/support-slack-1915.svg" alt="Slack #fest-ops dry-run message from Festival Support on Friday at 19:15: Pre-gates dry-run: VIP wristband 103 (Alex Vibe) just checked the line-up. Can on-call spot them in the logs while 1.0 is green? If someone hits an error later, all we get is a wristband and reference ID." width="450">

Support never hands you a stack trace — they hand you a wristband number and a
reference. Step 3 practises turning those into evidence while `1.0` is calm.

### Goal 3.1: One line of JSON

- **Why:** know where the logs live and what one line looks like before 3 AM.
- **What:** print the last 3 JSON log lines from `app`.
- **Outcome:** you can read the four fields needed to trace a user's request.

The app writes one JSON line per event to standard output; Docker collects them:

```bash
docker compose logs --no-log-prefix --tail 3 app
```

- `--no-log-prefix` strips `app-1  |`; `--tail 3` shows only the latest 3 lines.

✅ **Checkpoint:** three JSON lines (wrapped here to fit):

```text
{"time": "2026-11-18T16:39:59", "level": "INFO", "event": "request",
 "version": "1.0", "request_id": "34018548", "method": "GET",
 "path": "/lineup", "status": 200, "ms": 0.2, "ticket": "676",
 "tier": "General"}
```

Four fields to spot immediately:
- **`status`**: `200` = ok, `500` = server error.
- **`path`**: which endpoint was hit (`/lineup`).
- **`ticket` / `tier`**: who made the request (`"103"` / `"VIP"`).
- **`request_id`**: eight-character ID tying one request to an error reference.


💡 **Privacy by design:** logs store a random wristband number — never names, passwords, API keys, or phone IP addresses.

### Goal 3.2: Find one wristband

- **Why:** support gives you a wristband number, not a stack trace.
- **What:** filter the logs for wristband `103` (Alex Vibe).
- **Outcome:** you find Alex's latest line, showing `"tier": "VIP"` and `"status": 200`.

```bash
docker compose logs --no-log-prefix app | grep '"ticket": "103"' | tail -1
```

- `grep '"ticket": "103"'` searches the **`ticket` field** (not a bare number);
  `tail -1` keeps only the newest line.

✅ **Checkpoint:** one line ending `"ticket": "103", "tier": "VIP"}` with
`"status": 200`. On `1.0`, Alex is fine.


⚠️ **Search the field, not the bare number.** Bare `grep 103` also matches
request IDs like `a103f0c1` or durations like `103.0` ms (false alarms).

### Goal 3.3: The request ID

- **Why:** a wristband finds a person; a request ID finds one exact request.
- **What:** see how `request_id` links a user's screen to a single log line.
- **Outcome:** you can trace a support reference straight to one log entry.

Every request gets an 8-character `request_id` added to its log lines, its
`X-Request-ID` header, and any error page (**Reference: `4f2a91c0`**).

❓ **Check your understanding:** why is reference `4f2a91c0` better than "the app
broke at about 3 AM"?

<details><summary>Answer</summary>

"About 3 AM" matches thousands of lines across hundreds of phones. The reference
pinpoints **one request**: its exact time, path, wristband, tier, release, and
error.
</details>

---

## Step 4: How Many, How Fast, How Bad?

*Kofi: "Logs tell you about one wristband. At 3 AM I need to know about all
40,000 — let the numbers watch for us."*

### Goal 4.1: Metrics, and what to measure

- **Why:** nobody can read logs all night for 40,000 people.
- **What:** learn the RED metrics that summarise user experience cheaply.
- **Outcome:** you can name the three numbers we watch.

A **metric** is a number measured over time. The
[RED method](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/)
captures what users feel:

| RED | Hollowmere |
|---|---|
| **R**ate | Line-up checks per second |
| **E**rrors | Share of checks failing (`5xx`) |
| **D**uration | How long checks take |

### Goal 4.2: The app's numbers, and Prometheus

- **Why:** Prometheus can only watch numbers the app exposes.
- **What:** inspect `/metrics` to see the app's raw counters and how Prometheus reads them.
- **Outcome:** you can read `fest_requests_total` and explain its `200` and `302` rows.

[Prometheus](https://prometheus.io/docs/introduction/overview/) is an
open-source monitoring tool that pulls numbers from apps on a schedule, stores
them over time, and fires alerts when thresholds break.

```bash
curl -s localhost:8000/metrics | grep '^fest_requests_total'
```

✅ **Checkpoint:** counters split by `path` and `status` (numbers keep climbing;
the `302` lines appear once a browser visits the site):

```text
fest_requests_total{path="/",status="302"} 2.0
fest_requests_total{path="/health",status="200"} 16.0
fest_requests_total{path="/join",status="302"} 1.0
fest_requests_total{path="/lineup",status="200"} 470.0
fest_requests_total{path="/lineup",status="302"} 1.0
fest_requests_total{path="/version",status="200"} 32.0
```

**Reading the name:** `fest_` is our app prefix, `requests` is what is counted,
`_total` is Prometheus's naming convention for a monotonic **counter** (only
ever goes up), and `{path, status}` are its **labels**.

| Row | What generated it |
|---|---|
| `/lineup` `200` | Pretend crowd, phones, and browsers loading the line-up |
| `/version` `200` | Version checks (`curl localhost:8000/version`) |
| `/health` `200` | Docker's 5&nbsp;s liveness probe |
| `/`, `/join`, `/lineup` `302` | Browser redirects during the wristband cookie flow (first visit & return redirect) |

- A `500` on `/lineup` gets its own labelled counter line.
- Because a counter only goes up, **Prometheus** scrapes `/metrics` every 5&nbsp;s
  (`ops/prometheus.yml`) so we can query the **rate of change**.

💡 If graphs stay empty in Goal 4.3, check <http://localhost:9090/targets> (`hollowmere` should be **UP**).
⚠️ **Don't click `http://app:8000/metrics` on the Targets page** — `app` only resolves inside Docker (and Chrome may upgrade it to `https://` → `DNS_PROBE_POSSIBLE`). Open <http://localhost:8000/metrics> from your laptop instead.

### Goal 4.3: How many per second?

- **Why:** a running total never drops, so you need a rate to spot change.
- **What:** query `/lineup` requests per second by status in Prometheus.
- **Outcome:** you confirm `1.0` shows one steady `200` line and no `500` line.

Open <http://localhost:9090>, paste this [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/) query, click **Execute**, and switch to the **Graph** tab:

```promql
sum by (status) (rate(fest_requests_total{path="/lineup"}[1m]))
```

Read from the inside out: take `/lineup` counters → compute per-second `rate()`
over the last `1m` → `sum by (status)`.

✅ **Checkpoint:** a steady `{status="200"}` line (~2 req/s from the built-in crowd,
~5.5 req/s with 40 phones) and **no `500` line**. A browser redirect can add a
`302` line. In Demo 3, look for the new `500` line.

<img src="../images/prom-query-graph-1-0.png" alt="Prometheus Graph tab for sum by status of rate of fest_requests_total for /lineup over 10 minutes. One green line, status 200, climbs to about 2.4 requests per second and stays flat; there is no 500 line." width="560">


### Goal 4.4: The alert: a question asked every 5 seconds

- **Why:** a human shouldn't stare at graphs all night.
- **What:** read `ops/alerts.yml` and check `FestErrorsHigh` in Prometheus.
- **Outcome:** you confirm `FestErrorsHigh` is listed and **INACTIVE**.

Open `ops/alerts.yml`:

```yaml
groups:
  - name: hollowmere
    rules:
      - alert: FestErrorsHigh
        expr: |
          sum(rate(fest_requests_total{path="/lineup", status=~"5.."}[1m]))
            /
          sum(rate(fest_requests_total{path="/lineup"}[1m]))
            > 0.05
        for: 1m
        labels:
          severity: page
        annotations:
          summary: "More than 5% of line-up requests are failing"
          runbook: "Roll back first, then find the cause."
```

- **Expression:** failing `/lineup` rate (`5xx`) ÷ total `/lineup` rate > `0.05` (5%).
  On `1.0` no `5xx` counter exists yet, so the result is **empty** ("all is well").
- **`for: 1m`:** must stay true for a full minute before paging anyone.

Open <http://localhost:9090/alerts>.

✅ **Checkpoint:** `FestErrorsHigh` is green and **INACTIVE**.

<img src="../images/prom-alerts-inactive.png" alt="Prometheus Alerts page: rule group hollowmere with a green INACTIVE (1) badge, and one rule, FestErrorsHigh, with a green bar on its left." width="560">

| State | Means |
|---|---|
| **INACTIVE** | Expression is empty — all is well |
| **PENDING** | True right now, waiting to hit `for: 1m` |
| **FIRING** | True for at least `1m` — page on-call |

### Goal 4.5: Alert on symptoms, not causes

- **Why:** alerting on causes (CPU, RAM) pages you when nobody is hurt and misses silent failures.
- **What:** connect `FestErrorsHigh` to user-visible symptoms.
- **Outcome:** you can explain why we page on symptoms and debug causes with logs and metrics.

Page on what users feel (failing or slow requests), not internal causes like 90%
CPU while requests are still fast. Keep alerts few and high-signal; use logs and
dashboards to find the cause once awake
([Prometheus alerting practices](https://prometheus.io/docs/practices/alerting/)).

---

## Practice & Next

- **Next:** [Demo 3: The Incident](Lecture-7-Demo-3-The-Incident.md) — Saturday 02:41 arrives: deploy `1.1`, watch `FestErrorsHigh` fire, save `incident.log`, find Alex, roll back to `1.0`, spot the bug, and see how AI can help.
- **Back:** [Demo 1: What's Playing?](Lecture-7-Demo-1-Whats-Playing.md).
- **Try it yourself after class:** [Exercise FEST-44](../../exercise/README.md) (`grep` on Saturday's log) and the labs ([Beginner FEST-45](../../labs/beginner/README.md), [Intermediate FEST-46](../../labs/intermediate/README.md), [Advanced FEST-47](../../labs/advanced/README.md)).
