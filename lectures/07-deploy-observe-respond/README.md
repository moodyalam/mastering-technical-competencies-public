# Lecture 7: The Last Mile

**Mastering Computer Science Technical Competencies** · Lecture 7: The Last Mile

---

## Welcome

**Hollowmere** is a three-day music festival in a field in Somerset: four
stages, 40,000 people and one phone app that shows the line-up and what your
wristband lets you into. Gates open on Saturday at 10:00; VIP early entry at
08:00. Tonight is your **first on-call shift** on the app's platform team.

At 02:55 on Saturday, Kofi (the platform lead) ships release **1.1**: Riya's
new VIP backstage sets (FEST-42). The pull request was reviewed and the check
was green. At 02:57 your phone buzzes:

> **📟 PAGE: FestErrorsHigh**
> More than 5% of line-up requests are failing.
>
> **@alexvibes** (02:58): *"paid for VIP and the app won't even load 💀
> 'Sorry, something went wrong. Reference: 4f2a91c0'"*
>
> **Sam** (03:01): *"is it fixed?? sponsors see this at 8"*

Kofi: *"Restore service first, ask why second. Then we write it down, and
nobody gets blamed."*

In Lecture 1 you chased a 3 AM page by hand. Since then you've had a box
(Lecture 5) and a gate (Lecture 6). Today the app tells **you** when it's in
trouble and where to look. You'll **deploy** a tagged release with its
settings outside the image, check it's **healthy**, follow one wristband
through the **logs** by its request ID, read the app's **metrics** in
**Prometheus**, watch an **alert** fire on a bad release, **roll back** in
seconds (saving the evidence first), and write a **blameless post-mortem**.

[Prometheus](https://prometheus.io/docs/introduction/overview/) is a free,
open-source monitoring tool. Every few seconds it collects numbers from your
services (how many requests, how many failed, how long they took), keeps them
over time so you can ask questions about them, and raises an alert when a rule
you wrote stays true. You use it, or a tool built on the same ideas, whenever
a service runs without someone watching it, which is always.

And tonight you're not just watching: if you bring a phone, **you are the
festival**. Scan a QR code, get a random wristband, and your phone becomes one
of the festival-goers on the graphs. No names, no sign-up, and it's optional.

Why this matters: the skills framework UK employers use (SFIA 9) expects
someone at entry level to *assist in rolling back deployments* and to give
*updates on incident status*. Google's SRE book puts the first move in one
line: *stop the bleeding, restore service, and preserve the evidence*. In a
study of 152 serious incidents in Microsoft Teams, **rolling back** was the
most common fix (22.4%), and nearly 80% were fixed without changing any code
(Ghosh et al., 2022). Tools come and go; these habits don't.

All names, artists and people are made up. Hollowmere is not a real festival.

---

## What You'll Learn

By the end of this lecture, you'll be able to:

- **Deploy** a tagged image, with its **settings and secrets outside the image**.
- Check a service is **alive** with a **health check**, and explain the difference between *alive* and *ready*.
- **Follow one request** through structured (JSON) logs by its **request ID**.
- Read **how many, how fast, how bad** from metrics, say why a **percentile** beats an average, and explain an **alert on a symptom** (*pending* and *firing*).
- **Roll back first**, after **saving the evidence**, then find the cause.
- Use an **AI to read** an error line, and **check** its answer against the code.
- Write a short **blameless post-mortem**, and measure the night the way DORA does.

---

## Before the Lecture

**Please do this before the lecture.** Allow about 20 minutes, most of it
Docker downloading. Full step-by-step instructions:
**[Demo 0: Load-In](demo/self-guided/Lecture-7-Demo-0-Load-In.md)**.

1. **Fork** [`novastack-hq/hollowmere-app`](https://github.com/novastack-hq/hollowmere-app), with **all** branches (untick *Copy the `dev` branch only*), and clone your fork.
2. **Stop** anything else using port 8000 or 9090 (for example Lecture 5's menu).
3. **Get both releases**: pull `ghcr.io/novastack-hq/hollowmere-app:1.0` and `:1.1` (or build them from the tags `v1.0` and `v1.1`, as Demo 0 shows).
4. **Start the site:** `cd ops`, then `docker compose up -d`.
5. ✅ **Checkpoint:** `docker compose ps` shows `app` as `(healthy)`, <http://localhost:8000> gives you a wristband and shows **v1.0**, and <http://localhost:9090> opens Prometheus.

Bring a charged phone if you have one (optional: a laptop browser works too).

---

## How This Lecture Works

One Saturday night, in six short **Steps**:

| Step | Story | Topic | Demo |
|---|---|---|---|
| 1 | "What's playing?" | Deploy a tagged image; settings outside the image; `/version` | [Demo 1](demo/self-guided/Lecture-7-Demo-1-Whats-Playing.md) |
| 2 | "Is it alive?" | The health check and `(healthy)`; alive versus ready | [Demo 1](demo/self-guided/Lecture-7-Demo-1-Whats-Playing.md) |
| 3 | "What happened to tonight's Alex?" | JSON logs, the request ID, `grep` | [Demo 2](demo/self-guided/Lecture-7-Demo-2-Logs-and-Metrics.md) |
| 4 | "How many, how fast, how bad?" | `/metrics`, Prometheus, requests per second, one alert on a symptom | [Demo 2](demo/self-guided/Lecture-7-Demo-2-Logs-and-Metrics.md) |
| 5 | "02:55: the VIP update" | Deploy 1.1, the alert fires, save the logs, roll back. AI as **reader** | [Demo 3](demo/self-guided/Lecture-7-Demo-3-The-Incident.md) |
| 6 | "Write it down, without blame" | A blameless post-mortem; two DORA numbers | [Demo 3](demo/self-guided/Lecture-7-Demo-3-The-Incident.md) |

You don't need to type along: watch, ask, discuss, and keep your phone open on
the line-up. Every demo is written up step by step so you can repeat it in the
labs.

### How to read the guides

| Icon | Meaning |
|---|---|
| ✅ | **Checkpoint:** what you should see if everything worked |
| ❓ | **Check your understanding:** a quick question. Click *Answer* to reveal it. |
| 💬 | **Discuss:** a question to talk through with the class or your lab partner |
| ⚠️ | **Warning:** something that can go wrong or cause damage |
| 💡 | **Tip:** a useful extra |

The demos, exercise and labs show commands for **macOS** (zsh). On **Linux** they work as
written. On **Windows**, run them in **WSL 2** (Ubuntu) or **Git Bash**, where
they work unchanged; in PowerShell, ask Copilot Chat *"Give me the PowerShell
equivalent of: …"* and test the answer. Every `git` and `docker` command is the
same everywhere.

---

## Exercise and Labs

| Activity | Description | Time |
|---|---|---|
| [Exercise: FEST-44](exercise/README.md) | Support has a reference and a log file from Saturday night: answer four questions with `grep`, and find out why the obvious count is wrong. No Docker needed (in pairs; **Part 0 of each lab**) | 10 min |
| [Beginner lab, FEST-45: Your First Festival Shift](labs/beginner/README.md) | **Do the lecture yourself.** Start the site, follow a wristband, query Prometheus, deploy 1.1, roll back and time it, write your own post-mortem | ~2 h |
| [Intermediate lab, FEST-46: The Crew Dashboard](labs/intermediate/README.md) | **Fewer hints.** A Grafana dashboard (rate, errors, p95) and a second alert, on latency, for the headliner reveal | ~2 h |
| [Advanced lab, FEST-47: Fix Forward Before Gates Open](labs/advanced/README.md) | **Ship the fix.** A VIP test that fails on 1.1, the fix, release 1.2 through the gate in your fork, plus SLOs and error budgets | ~2 h |

Each lab has an answer sheet in `lab7/` and a **self-check**:

```bash
uv run tools/check_lab7.py beginner
```

- `uv run` runs the script with the project's Python.
- `tools/check_lab7.py` is the self-check; it prints **PASS**, **FAIL** or **SKIP** for each part, with a hint when something isn't done yet.
- `beginner` is the level: use `intermediate` or `advanced` for the others.

---

## Your Set-Up at a Glance

| Tool | Why |
|---|---|
| **Docker** and **Docker Compose** | Run the app, the pretend crowd and Prometheus |
| **`hollowmere-app`**, your fork | The app, both releases (tags `v1.0` and `v1.1`), the `ops/` stack, the exercise log, the lab answer sheets and the self-check |
| **A browser** | The app (port 8000) and Prometheus (port 9090) |
| **A phone** (optional) | Join the festival in the lecture and be part of the graphs |
| **uv** (or `python` and pip) | Runs the tests and the self-check |
| **VS Code** + **Copilot Chat** | Reading an error with AI help, as in Lectures 3 to 6 |

The slides are in [slides/](slides/README.md).

---

## What's Real, and What We Simplified

Hollowmere runs on one laptop, so some things are smaller than in a real
company. The ideas are the same; only the size and the tools change.

| Real production | Hollowmere in this lecture | Why |
|---|---|---|
| Many copies of the app behind a load balancer | One container | Same ideas; free; runs on any laptop |
| Managed logs (for example Cloud Logging, Loki) | `docker compose logs` and `grep` | One new tool per lecture |
| A pager app wakes a person up | Prometheus's alert page | Same *pending* and *firing* states |
| Ticketing as its own service | A two-line dictionary in `app.py` | The bug fits in five lines |
| Canary or blue/green releases; Kubernetes probes | Changing a tag; one `healthcheck` | Named on the slides |
| Signed session tokens | An unsigned wristband cookie | Deliberate: a later lecture comes back to it |

💡 Cloud platforms (Kubernetes, Azure Container Apps, Cloud Run) do the
"keep it running" part for you: health probes, a new revision for each
deploy, and rolling back by choosing the old revision. What you practise
here (tags, health checks, logs, metrics, alerts, rollback) carries over.

---

## Next

Monday. Riya adds a VIP test (it fails on 1.1), fixes the key, and release
**1.2** goes out through the gate. The post-mortem's action, *test every
tier*, is done. Kofi: *"First full night's sleep since load-in."*

Then Sam, reading the logs: *"Why do **300** people have VIP wristbands when
we sold **40**?"*
