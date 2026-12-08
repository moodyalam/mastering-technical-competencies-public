# Lecture 7 · Demo 0: Load-In

<!-- Lecture 7 self-guided demo guide (Lecture-7-Demo-0-Load-In.md). -->

---

## The Scenario

**Hollowmere** is a three-day music festival in a field in Somerset: 40,000
people, four stages, one phone app. The app shows the line-up and what your
wristband lets you into. Gates open on **Saturday at 10:00**; VIP early entry
at **08:00**.

It's **Friday evening (18:05)**. The crew is arriving on site and the bands are
still on the motorway. Tonight is your **first on-call shift** on the app's
platform team.

> **Kofi** (platform lead, 18:05): "Welcome to the crew 👋 Before anything
> else: get the app running on your laptop exactly as it runs on site, so you
> can practise on it. Production is set up **before** the event, never during
> it."

All names, artists and people are made up. Hollowmere is not a real festival.

---

## About This Guide

**Start here first** (before the lecture, or before Demos 1–3 when working at
your own pace). It takes about 20 minutes, most of it Docker downloading. At
the end, the Hollowmere app is running on your laptop: the app, a pretend crowd
checking the line-up, and monitoring watching them.

### What this demo teaches

- Forking and cloning a team's repository, keeping all its branches (`dev`, `production`, feature branches) and release **tags**.
- Deploying a **published, tagged image** (`docker pull`), not whatever is on your laptop.
- Starting and stopping a multi-container site with `ops/compose.yaml` and [Docker Compose](https://docs.docker.com/compose/) (`docker compose up -d`).
- Four quick checks that a site is up: containers, version, page, and [Prometheus](https://prometheus.io/docs/introduction/overview/) monitoring.

| Step | Title | Time |
|---|---|---|
| 1 | Fork and clone the app | 4&nbsp;min |
| 2 | Clear ports 8000 and 9090 | 2&nbsp;min |
| 3 | Get both releases: `1.0` and `1.1` | 4&nbsp;min |
| 4 | Start the site | 3&nbsp;min |
| 5 | Four checks | 3&nbsp;min |
| 6 | Stop and restart the site | 1&nbsp;min |
| 7 | If something goes wrong | as&nbsp;needed |

You need **Docker Desktop** (or Docker Engine on Linux) running, as in Lecture 5,
plus **Git**, **VS Code** and a free **GitHub** account. `uv` is optional.

> 💡 **macOS commands.** This guide (and Demos 1–3) shows commands for macOS (zsh). On **Linux** they work as written. On **Windows**, run them in **WSL 2** (Ubuntu) or **Git Bash**, where they work unchanged. In PowerShell, ask Copilot Chat *"Give me the PowerShell equivalent of: …"* and test the answer (and type `curl.exe`, not `curl`). Every `docker` and `git` command is the same everywhere.

---

## Step 1: Fork and Clone the App

The app lives in **`novastack-hq/hollowmere-app`**.

### Goal 1.1: Fork it

1. Go to **[github.com/novastack-hq/hollowmere-app](https://github.com/novastack-hq/hollowmere-app)**
   and click **Fork**.
2. **Untick** *Copy the `dev` branch only*: you want the `production` branch
   too.
3. Click **Create fork**.

✅ **Checkpoint:** your fork says *forked from novastack-hq/hollowmere-app*,
and the branch menu lists **`dev`**, **`production`** and feature branches such
as **`feature/FEST-42-vip-backstage`**.

### Goal 1.2: Clone your fork

```bash
git clone https://github.com/<your-username>/hollowmere-app.git
cd hollowmere-app
code .
```

- Replace `<your-username>` with your GitHub username.

✅ **Checkpoint:** VS Code's Explorer shows `app.py`, `lineup.json`, `ops/` and
`tools/`, and the status bar (bottom left) says you're on **`dev`**.

---

## Step 2: Clear Ports 8000 and 9090

### Goal 2.1: Find and stop anything using ports 8000 or 9090

Only one program can use a port at a time. Check running containers:

```bash
docker ps
```

If any line shows `0.0.0.0:8000->...` or `0.0.0.0:9090->...` (for example
Lecture 5's menu), stop it by the name in its last column:

```bash
docker stop <name>
```

💡 Running Lecture 5's or 6's menu without Docker in another terminal? Press `Ctrl+C` there.

---

## Step 3: Get Both Releases: 1.0 and 1.1

### Goal 3.1: Go into `ops/`

CI built both releases when their tags were pushed and published them to
GitHub's container registry ([ghcr.io](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)).
Deploying means **running a published image**, never "whatever is on my laptop".
A **tag** (`v1.0`) names one commit for good.

```bash
cd ops
```

- Every `docker compose` command runs in `ops/`, where `compose.yaml` lives.
- `compose.yaml` describes the whole site in one file (images, tags, settings,
  ports, health checks); you'll read it closely in Demo 1.

### Goal 3.2: Pull both releases

```bash
docker pull ghcr.io/novastack-hq/hollowmere-app:1.0
docker pull ghcr.io/novastack-hq/hollowmere-app:1.1
```

- `docker pull` downloads an image without running it (`1.0` and `1.1` are the
  release tags).

✅ **Checkpoint:** both end with `Status: Downloaded newer image for ...` (or
`Image is up to date`). The images support both Intel/AMD and Apple Silicon
automatically.

❓ **Check your understanding:** why download `1.1` now, before anything has gone
wrong?

<details><summary>Answer</summary>

Because in Demo 3 we deploy `1.1`, watch the alarm go off, and roll back to
`1.0`. A rollback is only quick if the previous release's image is **already
there**.
</details>

<details><summary>⚠️ Pull from ghcr.io fails? Build both releases yourself (needs Docker Hub and PyPI)</summary>

Run from the repository root (`cd ..` out of `ops/`):

```bash
cd ..
git switch --detach v1.0
docker build -t ghcr.io/novastack-hq/hollowmere-app:1.0 .
git switch --detach v1.1
docker build -t ghcr.io/novastack-hq/hollowmere-app:1.1 .
git switch dev
cd ops
```

These source tags predate the projector page's rename. With locally built
images, use <http://localhost:8000/crew> for the projector page. Published
images use `/screen`.
</details>

---

## Step 4: Start the Site

### Goal 4.1: Start all three services

"On site" tonight is three containers defined in `ops/compose.yaml`:

| Service | What it runs |
|---|---|
| `app` | Hollowmere app (`ghcr.io/novastack-hq/hollowmere-app:1.0`) |
| `crowd` | Pretend crowd (`tools/traffic.py`): ~2 req/s, incl. General **`102`** and VIP **`103`** (Alex Vibe) |
| `prometheus` | Monitoring that scrapes `/metrics` every 5&nbsp;s and checks alerts (Demo 2) |

```bash
docker compose up -d
```

- `-d` (**d**etached) runs all three services in the background. First run
  downloads the Prometheus image — do this on good Wi-Fi before the lecture.

✅ **Checkpoint:** Compose lists `app`, `crowd` and `prometheus` with no
`Error` lines (project name: `hollowmere-live`).

💡 `compose.yaml` also defines an optional `tunnel` service (under `profiles`)
that we use in class so students' phones can reach the live stack. You don't
need it on your own laptop.

---

## Step 5: Four Checks

### Goal 5.1: Containers up

```bash
docker compose ps
```

✅ **Checkpoint:** three lines, and `app` ends with `(healthy)` (wait a few
seconds if it says `(health: starting)`).

### Goal 5.2: Release 1.0 answering

```bash
curl localhost:8000/version
```

✅ **Checkpoint:** `{"version":"1.0"}`

### Goal 5.3: Get a wristband

Open <http://localhost:8000> and tap **Get my wristband**.

- **First visit** (no `ticket` cookie yet) shows the welcome screen with the **Get my wristband** button.
- **Return visits** (cookie lasts 48&nbsp;h) redirect straight to your wristband at `/lineup` — open a private window or clear cookies if you want to see the welcome screen again.
- The **QR code** is strictly on `/screen` (<http://localhost:8000/screen> locally).

✅ **Checkpoint:** a three-digit wristband number, **General** (teal) or
**VIP** (gold), Saturday's line-up, and a **v1.0** badge. The page refreshes
itself about every 10 seconds.

### Goal 5.4: Monitoring reachable

Open <http://localhost:9090>.

✅ **Checkpoint:** the Prometheus page opens (we'll use it in Demo 2).

---

## Step 6: How to Stop It (and Start It Again)

In `ops/`:

```bash
docker compose down    # stops and removes containers (images stay)
docker compose up -d   # starts all three services again in seconds
```

💡 **Leave the stack running** (or start it a couple of minutes before Demo 1)
so monitoring has a minute or two of data.

---

## Step 7: If Something Goes Wrong

| What you see | Cause & fix |
|---|---|
| `Cannot connect to the Docker daemon` | Docker isn't running — start Docker Desktop and retry |
| `port is already allocated` | Port 8000 or 9090 is busy — run Step 2, then `docker compose up -d` |
| `manifest unknown` or `denied` | Typo or offline — re-copy command or use the *build both releases* box in Step 3 |
| `failed to read dockerfile` | Ran `docker build` inside `ops/` — run `cd ..` first |
| `no configuration file provided` | Not inside `ops/` — run `cd ops` from repo root |
| `app` stays `(health: starting)` > 30&nbsp;s | Run `docker compose logs app` and bring the last lines to class |
| Fork shows only `dev` | Left *Copy `dev` branch only* ticked — fine today, re-fork before labs |

---

## 📱 In the Lecture: Your Phone (Optional)

- You don't need your phone for this guide. In class you may scan a QR code on `/screen` (or use a laptop) to join the live stack — or watch the demo phones on screen if the network is down.
- No names or sign-up: wristband numbers are random and no IP addresses are logged.

---
## Before the Lecture: Checklist

- [ ] Fork of `hollowmere-app` (with `dev` and `production`) cloned locally.
- [ ] `docker image ls ghcr.io/novastack-hq/hollowmere-app` shows `1.0` and `1.1`.
- [ ] `docker compose ps` (in `ops/`) shows three services and `app` is `(healthy)`.
- [ ] <http://localhost:8000> gives a wristband and shows `v1.0`.
- [ ] <http://localhost:9090> opens.
- [ ] Phone charged and online (optional; laptop works too).

---

## Next

[Demo 1: What's Playing?](Lecture-7-Demo-1-Whats-Playing.md): check which
release is live, change a setting without a rebuild, and ask whether the app is
alive.
