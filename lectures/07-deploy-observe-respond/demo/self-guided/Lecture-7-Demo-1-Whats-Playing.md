# Lecture 7 · Demo 1: What's Playing?

<!-- Lecture 7 self-guided demo guide (Lecture-7-Demo-1-Whats-Playing.md). -->

---

## The Scenario So Far

**Friday, 18:30.** Load-in is complete ([Demo 0](Lecture-7-Demo-0-Load-In.md))
and Hollowmere `1.0` is running. VIP early entry opens tomorrow at **08:00**,
general gates at **10:00**. Before your first overnight shift begins, Kofi wants
you to run the two baseline checks on a live site: **what exactly is running**,
and **is it alive?**

**New to festivals? Four words first.**

- **Wristband:** every visitor has a **ticket number** and a **tier** — **General** (most people) or **VIP** (1 in 5).
- **Backstage sets:** extra acts only VIPs see.
- **Alex:** wristband **103**, a VIP — **Alex Vibe** (`@alexvibes`, *Self-Proclaimed VIP Influencer · 14 Followers, 12 Are Bots*).
- **Request ID:** eight characters marking one phone's one request (the reference printed on an error page).

| # | Status | Story step | Why it matters |
|---|---|---|---|
| 1 | ▶&nbsp;**Now** | Check **what's playing** (`1.0`, settings outside image) | You can only roll back to a release you can name |
| 2 | ▶&nbsp;**Now** | `docker compose ps` says **`(healthy)`** | Healthy only means "answers", not "everyone is fine" |

---

## About This Demo

**Purpose:** learn the first two checks on any shift — exactly which release is
live with which settings, and whether the app is alive.

### What this demo teaches

- What "deploy" means (**tagged image** + **settings** outside the image + **runtime**) and why we never deploy `:latest`.
- Reading `ops/compose.yaml`, checking what's live with `docker compose ps`, and asking the app itself (`/version`).
- Keeping secrets outside Git and images, and changing a setting without rebuilding (`docker compose up -d`).
- Liveness vs readiness checks, Compose's `healthcheck`, `restart: unless-stopped`, and why `(healthy)` doesn't prove users are happy.

### Why this matters

- **Deploying and rolling back are named skills.** [SFIA 9 Deployment (DEPL)](https://sfia-online.org/en/sfia-9/skills/deployment#:~:text=Level%202) expects assisting with and performing rollbacks — which requires knowing the exact release tag.
- **Settings and secrets belong outside the code.** [The Twelve-Factor App](https://12factor.net/config) puts environment-specific config and secrets in environment variables, not in code or images.
- **Health checks let platforms look after your service.** [Kubernetes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) and [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/health-probes) probe liveness and readiness and act on the answers.

| Step | Title | You'll use |
|---|---|---|
| 1 | What's Playing? | Tagged image, `ops/compose.yaml`, `docker compose ps`, `/version`, `FEST_NAME` |
| 2 | Is It Alive? | `healthcheck`, `(healthy)`, liveness & readiness, `restart: unless-stopped` |

**Prereq:** [Demo 0](Lecture-7-Demo-0-Load-In.md) running on `1.0` (`(healthy)`). Run all commands from `ops/`: `cd ops`.


---

## Step 1: What's Playing?

*Kofi: "First thing on any shift: which version is live, and with what
settings? Not what you think is live. What is."*

### Goal 1.1: What "deploy" means tonight

- **Why:** you can't judge or roll back a release without knowing what a deploy puts where.
- **What:** name the three parts of a deploy and why tags are pinned.
- **Outcome:** you can name the three parts of tonight's deploy and identify the exact running tag.

To **deploy** is to put a release where people use it:

| Part | Where | Tonight |
|---|---|---|
| **The release** | Image with a **tag** | [`ghcr.io`](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)`/novastack-hq/hollowmere-app:1.0` (built from `v1.0`) |
| **The settings** | Env vars at start-up | `FEST_NAME`, `LOG_LEVEL` in `ops/compose.yaml` |
| **The run** | Container runtime | [Docker Compose](https://docs.docker.com/compose/): `docker compose up -d` |

A **tag** like `1.0` names one exact build. Deploying means changing the tag;
**rolling back** means changing it back.

❓ **Check your understanding:** why do production teams avoid deploying the `:latest` tag?

<details><summary>Answer</summary>

`:latest` is a **moving pointer**, not a fixed release. If yesterday's `latest`
worked and today's breaks, you cannot say what was running — and "roll back to
`latest`" means nothing. Pinning an immutable tag like `:1.0` guarantees every
container starts the exact same build and makes rollback one tag edit.
</details>

💡 Cloud platforms ([Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview), [Google Cloud Run](https://cloud.google.com/run/docs/overview/what-is-cloud-run), [Kubernetes](https://kubernetes.io/docs/concepts/overview/)) run containers for you using the same three inputs: image + tag, settings, and replica count.

### Goal 1.2: Read the site's set-up

- **Why:** the site's config is a file, so you read what is live instead of guessing.
- **What:** inspect the `app` service in `ops/compose.yaml`.
- **Outcome:** you can point at the image tag, port mapping, and runtime settings in `compose.yaml`.

Open `ops/compose.yaml` in VS Code and find `app`:

```yaml
  app:
    image: ghcr.io/novastack-hq/hollowmere-app:1.0
    ports:
      - "8000:8000"
    environment:
      FEST_NAME: "Hollowmere Festival"
      LOG_LEVEL: "INFO"
```

| Line | Means |
|---|---|
| `app:` | Service name (other containers reach it at `http://app:8000`) |
| `image: ...:1.0` | **Which release** runs — deploying means changing this tag |
| `ports: - "8000:8000"` | Laptop port `8000` forwards to container port `8000` |
| `environment:` | **Settings** read via `os.environ.get(...)` (`FEST_NAME`, `LOG_LEVEL`) |

### Goal 1.3: Which containers, which images?

- **Why:** at 3 AM the first question is which release is running.
- **What:** list the running containers and their image tags.
- **Outcome:** you confirm `app` is running `:1.0` and `(healthy)`.

```bash
docker compose ps
```

If the output wraps, show only the three columns we care about:

```bash
docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
```

✅ **Checkpoint:** three services, with `app` running `:1.0` and `(healthy)`:

```text
SERVICE     IMAGE                                     STATUS
app         ghcr.io/novastack-hq/hollowmere-app:1.0   Up 2 minutes (healthy)
crowd       python:3.12-slim                          Up 7 minutes
prometheus  prom/prometheus:v3.16.0                   Up 7 minutes
```

### Goal 1.4: Ask the app itself

- **Why:** Docker only reports the tag it started; only the app can say what code it is.
- **What:** call `/version` on the running app.
- **Outcome:** you confirm `/version` returns `"1.0"`.

```bash
curl localhost:8000/version
```

✅ **Checkpoint:** `{"version":"1.0"}`


❓ **Check your understanding:** `docker compose ps` already says `1.0`. Why also ask `/version`?

<details><summary>Answer</summary>

A Docker tag is only a **label** applied at build time. If someone tagged the
wrong build as `1.0`, `ps` still prints `1.0`. `/version` is answered by the
**running code** itself (`APP_VERSION` in `app.py`), so a wrong label can't fool
it.
</details>

### Goal 1.5: Where do secrets live?

- **Why:** a secret baked into code or an image leaks to everyone who pulls it.
- **What:** decide where a secret (like an API key or tunnel token) belongs.
- **Outcome:** you can explain how Hollowmere separates public settings from secrets.

The app will soon need a **ticketing API key**. `FEST_NAME` is safe for anyone
to see; an API key is not.

- **It happens constantly:** GitGuardian's [State of Secrets Sprawl](https://www.gitguardian.com/state-of-secrets-sprawl-report) detected **28.65 million** new hardcoded secrets pushed to public GitHub commits in 2025 (up 34% in a single year).
- **Real-world slip:** a Toyota subcontractor accidentally pushed a T-Connect database access key to a public GitHub repo where it sat for **5 years**, exposing **296,019** customers ([BleepingComputer](https://www.bleepingcomputer.com/news/security/toyota-discloses-data-leak-after-access-key-exposed-on-github/)).
- **Automated bots don't wait:** scanners watch public GitHub commits in real time and can hijack leaked cloud keys to spin up crypto-miners within **seconds**.

❓ **Check your understanding:** where should the API key live?

1. In `app.py`, versioned with the code
2. Outside the image, injected when the container starts
3. In the `Dockerfile` as an `ENV` line
4. In `lineup.json` with the other data

<details><summary>Answer</summary>

**2. Outside the image, injected when the container starts.** Non-secret
settings like `FEST_NAME` and `LOG_LEVEL` sit safely in `ops/compose.yaml` in
Git. Real secrets — a ticketing API key, or this demo's own Cloudflare
`TUNNEL_TOKEN` in git-ignored `ops/.env` — are passed into the container at
start-up so they never enter Git history or the public
`ghcr.io/novastack-hq/hollowmere-app` image. The same image can then run with
test credentials locally and real secrets from a platform's secret store in
production.
</details>

### Goal 1.6: Change a setting, not the code

- **Why:** on-call you change settings, not code, so a rename doesn't need a rebuild.
- **What:** edit `FEST_NAME` in `ops/compose.yaml` and run `docker compose up -d`.
- **Outcome:** every phone updates to the new heading while staying on `v1.0`.

In `ops/compose.yaml`, change `FEST_NAME` and save:

```yaml
      FEST_NAME: "Hollowmere: Night Shift"
```

```bash
docker compose up -d
```

- Compose sees the setting changed and **replaces** only the `app` container
  from the **same image** (`1.0`).

Reload <http://localhost:8000> (with a wristband).

✅ **Checkpoint:** heading says **Hollowmere: Night Shift**, badge still says
**v1.0**, and your wristband stays intact (~4&nbsp;s, no rebuild).


⚠️ **Replacing a container is not free:** for a moment nothing answers, and the
old container's logs disappear with it. Remember that for Demo 3.

---

## Step 2: Is It Alive?

*Kofi: "I want to know the moment the app dies. Not when Sam Panic rings me."*

### Goal 2.1: Liveness and readiness

- **Why:** a running container can still be stuck, and nobody notices until phones fail.
- **What:** distinguish liveness checks from readiness checks.
- **Outcome:** you can choose the right probe for a failure.

Platforms don't just check that a process exists — they **ask** it every few
seconds:

| Kind | Question | If it fails | Hollowmere |
|---|---|---|---|
| **Liveness** | "Are you alive and answering?" | **Restart** the container | `/health` returns `{"status":"ok"}` |
| **Readiness** | "Can you serve traffic **right now**?" | **Stop sending traffic** (no restart) | Not yet (would test ticketing) |

❓ **Check your understanding:** the ticketing system goes down for a minute.
Should **liveness** or **readiness** fail?

<details><summary>Answer</summary>

**Readiness.** The app itself is healthy; restarting it won't fix ticketing and
could restart every replica at once. Liveness should fail only when restarting
would help.
</details>

### Goal 2.2: Read the health check

- **Why:** a health check is only as good as the question it asks.
- **What:** read `healthcheck` and `restart` under `app` in `ops/compose.yaml`.
- **Outcome:** you can explain how often Docker checks `/health` and when it marks `unhealthy`.

```yaml
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; ..."]
      interval: 5s
      timeout: 3s
      retries: 3
    restart: unless-stopped
```

- Every **5&nbsp;s** Docker queries `/health` inside the container; **3** failures in
  a row mark it `(unhealthy)`.
- `restart: unless-stopped` only restarts a process that **exits**.

### Goal 2.3: See the health

- **Why:** verify what healthy looks like before you rely on it.
- **What:** inspect the `STATUS` column in `docker compose ps`.
- **Outcome:** you verify `app` reports `(healthy)`.

```bash
docker compose ps
```

Or compact:

```bash
docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
```

✅ **Checkpoint:** `app` shows `Up ... (healthy)` (briefly `(health: starting)`
right after start-up).

### Goal 2.4: What `restart` does and doesn't do

- **Why:** people assume `(unhealthy)` auto-heals everywhere.
- **What:** note the gap between Compose and cloud orchestrators, and what `/health` misses.
- **Outcome:** you can explain why `(healthy)` isn't enough to prove users are fine.

⚠️ **Compose shows `(unhealthy)` but does not restart a stuck process** —
`restart: unless-stopped` only acts on an exit. Platforms like Kubernetes and
Azure Container Apps do restart failed liveness probes and divert traffic on
failed readiness probes.

❓ **Check your understanding:** `/health` returns `{"status":"ok"}` without
checking `/lineup`. Could the app be `(healthy)` while festival-goers get
errors?

<details><summary>Answer</summary>

**Yes.** `/health` only proves the process answers. If `/lineup` breaks for some
wristbands, `/health` still says `ok` and `ps` still says `(healthy)`. To see
what users actually experience, we need **logs and metrics** (Demo 2). Hold on
to this answer for Demo 3.
</details>

💬 **Discuss:** should `/health` check every downstream service? *(Usually no —
otherwise a downstream blip restarts a healthy app. Keep liveness simple; watch
user impact with metrics.)*

---

## Practice & Next

- **Next:** [Demo 2: Logs and Metrics](Lecture-7-Demo-2-Logs-and-Metrics.md) — follow one request in the logs, watch all requests in Prometheus, and read the alert watching `/lineup`.
- **Try it yourself after class:** [Exercise FEST-44](../../exercise/README.md) and the labs ([Beginner FEST-45](../../labs/beginner/README.md), [Intermediate FEST-46](../../labs/intermediate/README.md), [Advanced FEST-47](../../labs/advanced/README.md)).
