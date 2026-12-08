# Lecture 7 · Demo 3: The Incident

<!-- Lecture 7 self-guided demo guide (Lecture-7-Demo-3-The-Incident.md). -->

---

## The Scenario So Far

Friday's pre-flight checks are complete: you can verify what's live and `(healthy)`
([Demo 1](Lecture-7-Demo-1-Whats-Playing.md)), trace a wristband in JSON logs,
and read `FestErrorsHigh` in Prometheus ([Demo 2](Lecture-7-Demo-2-Logs-and-Metrics.md)).
Now it's **Saturday, 02:41** — four hours before the 06:00 change freeze, and a
new VIP feature (`FEST-42`, release `1.1`) is ready to ship.

> **Kofi:** "Restore service first, ask why second. Then we write it down, and
> nobody gets blamed."

| # | Status | Story step | Why it matters |
|---|---|---|---|
| 1–2 | ✅&nbsp;Done | Check **what's playing** (`1.0`) & `(healthy)` | Healthy only means "answers", not "everyone is fine" |
| 3–4 | ✅&nbsp;Done | **Logs** (`103`, `request_id`) & **Prometheus** (`FestErrorsHigh`) | Evidence for one person; automatic page for 40,000 |
| 5 | ▶&nbsp;**Now** | **02:55 Deploy `1.1` & detect**: `(healthy)`, VIPs fail, alert fires | Symptoms catch what health checks miss |
| 6 | ▶&nbsp;**Now** | **Stabilise & diagnose**: save `incident.log`, find Alex, roll back | Preserve evidence, restore service first, then find cause |
| 7 | ▶&nbsp;**Now** | **Spot the bug & ask AI**: verify in code, see where AI helps | Verify in code first; use AI safely, finish debrief & fix in labs |

---

## About This Demo

### What this demo teaches

- **Deploy by changing an image tag** (`1.0` → `1.1`), and see why `(healthy)` doesn't mean users are fine.
- **Watch a symptom alert** (`FestErrorsHigh`) move from **PENDING** to **FIRING**.
- **Save evidence before rolling back** (`incident.log`), then restore service in seconds by rolling back to `1.0`.
- **Find the root cause in one command** (`git show v1.1:app.py | grep -n -i '"vip"'`) rather than guessing.
- **See where AI helps (and where it doesn't)** — using Copilot safely after an incident before writing your blameless post-mortem in Lab FEST-45.

### Why this matters

- **Stop the bleeding first.** [Google's SRE book](https://sre.google/sre-book/table-of-contents/) on [managing incidents](https://sre.google/sre-book/managing-incidents/) puts restoring service ahead of root cause; in 152 Microsoft Teams outages, rollback was the single most common mitigation (22.4%, [Ghosh et al., SoCC 2022](https://doi.org/10.1145/3542929.3563482)).
- **Early-career industry skills.** [SFIA 9 Incident management (USUP)](https://sfia-online.org/en/sfia-9/skills/incident-management#:~:text=Level%202) prioritises service continuity first; [Deployment (DEPL)](https://sfia-online.org/en/sfia-9/skills/deployment#:~:text=Level%202) expects clean rollbacks; [Problem management (PBMG)](https://sfia-online.org/en/sfia-9/skills/problem-management#:~:text=Level%202) handles root cause afterwards.
- **AI assists, you verify.** On [OpenRCA](https://proceedings.iclr.cc/paper_files/paper/2025/file/d29b8d53678015079e1d245c023e49d2-Paper-Conference.pdf) (335 real incidents), the best model solved only **11.34%** — use AI to read and draft, then check every fact yourself (and finish the [blameless post-mortem](https://sre.google/sre-book/postmortem-culture/) in Lab FEST-45).

| Step | Title | You'll use |
|---|---|---|
| 5 | 02:55: The VIP Update | Release `1.1`, `docker compose up -d`, `FestErrorsHigh`, `incident.log`, rollback to `1.0`, `git show` |
| 6 | Now Let's See How AI Can Help | Copilot Chat (**Ask** mode), OpenRCA limits, labs handover (`FEST-45`, `FEST-47`) |

**Prereq:** `hollowmere-live` running on `1.0` with `1.1` pulled ([Demo 0](Lecture-7-Demo-0-Load-In.md)). Stay in `ops/` throughout (`cd ops`), with <http://localhost:9090/alerts> open.


---

## Step 5: 02:55 — The VIP Update

*Friday night became Saturday morning. The crowd is asleep — except the VIP campsite.*

### Goal 5.1: 02:41 — What's going out

- **Why:** every incident has a sensible reason someone shipped when they did.
- **What:** read the 02:41 `#fest-ops` Slack chat and the two lines added in release `1.1`.
- **Outcome:** you can explain why 02:55 felt reasonable — and why glancing at a diff isn't enough.

<img src="../images/crew-slack-0241.svg" alt="Slack #fest-ops crew chat on Saturday at 02:41. Riya: VIP backstage sets done — PR merged, CI is green (PASS). Kofi: Freeze is at 06:00 and VIP gates open at 08:00. Shipping now while it's quiet. Sam Panic: legends — sponsors will love it." width="450">

- Change freeze starts at **06:00**, sponsors were promised VIP backstage sets for **08:00**, CI was **green**, and 03:00 is normally quiet.

Release `1.1` (tagged `v1.1` on `production`) adds two snippets to `app.py`:

```text
+EXTRA_SETS = {"General": [], "vip": BACKSTAGE}
```

```text
+    if tier is None:
+        return LINEUP
+    return LINEUP + EXTRA_SETS[tier]
```

<details><summary>Optional: view the full diff from <code>ops/</code></summary>

```bash
git -C .. --no-pager diff v1.0 v1.1 -- app.py
```
</details>

### Goal 5.2: 02:55 — Deploy `1.1` and watch the incident unfold

- **Why:** see a deploy pass `/health` while breaking 20% of real users, and watch the symptom alert catch it.
- **What:** deploy `:1.1`, test wristband `103`, and watch `FestErrorsHigh` go `PENDING` → `FIRING`.
- **Outcome:** you confirm `app` stays `(healthy)` while VIPs get `500` + a reference and `FestErrorsHigh` fires.

In `ops/compose.yaml`, change the `app` image tag to `1.1`, save, and deploy:

```yaml
    image: ghcr.io/novastack-hq/hollowmere-app:1.1
```

```bash
docker compose up -d
curl --retry 15 --retry-all-errors --retry-delay 1 -fsS localhost:8000/version
docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
```

✅ **Checkpoint:** `curl` prints `{"version":"1.1"}` and `app` runs `:1.1`. If `ps` still shows `(health: starting)`, rerun it after the next health check — it reports **`(healthy)`** even though VIPs are breaking.


Now query the app as Alex (`103`, VIP):

```bash
curl "localhost:8000/lineup?ticket=103"
```

✅ **Checkpoint:** `{"error":"Sorry, something went wrong.","reference":"08c92ab5"}` (your reference differs; `?ticket=102`, General, still returns the line-up).

Switch to <http://localhost:9090/alerts> and reload every ~10&nbsp;s.

✅ **Checkpoint:** `FestErrorsHigh` turns **PENDING** (~15–35&nbsp;s after deploy), then **FIRING** (~60&nbsp;s later after `for: 1m`).

<img src="../images/prom-alert-pending.png" alt="Prometheus Alerts page with FestErrorsHigh orange and labelled PENDING (1)." width="560">

<img src="../images/prom-alert-firing.png" alt="Prometheus Alerts page a minute later: FestErrorsHigh has a red FIRING (1) badge." width="560">

At **02:57**, the night wakes up in four minutes flat (**FEST-43 · Highest · On call: you**):

<img src="../images/pager-alert-0257.svg" alt="Phone pager notification at Saturday 02:57: FIRING P1, FestErrorsHigh — More than 5% of line-up requests are failing. Runbook: Roll back first, then find the cause." width="450">

<img src="../images/alex-post-0258.svg" alt="Social media post from Alex Vibe (@alexvibes, Self-Proclaimed VIP Influencer, 14 Followers, 12 Are Bots) at 02:58 saying paid for VIP and the app won't even load 😤 Worst Festival ever 💀, with an embedded Hollowmere dark-mode app screenshot showing wristband 103 VIP and red error box: Sorry, something went wrong. Reference: 4f2a91c0." width="450">

<img src="../images/support-slack-0259.svg" alt="Slack #fest-ops message from Festival Support at Saturday 02:59: 🚨 Alex Vibe (wristband 103, VIP) just posted Sorry, something went wrong. Reference: 4f2a91c0. Where do I even type that?! 😰" width="450">

<img src="../images/sam-panic-text-0301.svg" alt="SMS text message from Sam Panic (Festival Director, Chief Is It Fixed Yet Officer) at 03:01: IS IT FIXED YET?!?! 😱🔥 SPONSORS SEE THIS AT 8!! CALL ME!! 🚨" width="450">

❓ **Check your understanding (while waiting for `FIRING`):** the alert fires 2 minutes after deploying `1.1`, Alex is posting about it, and Sam Panic is texting. What do you do first?

1. Find the bug and patch `1.1`
2. Restart the container
3. Roll back to `1.0`, then find the cause
4. Add more logging to `1.1`

<details><summary>Answer</summary>

**3. Roll back to `1.0`, then find the cause** — after saving the logs (Goal 5.3). A rushed 3 AM fix skips CI and risks a second outage; restarting runs the same broken code. *(And `for: 1m` prevents paging on a 1-second blip — avoiding alert fatigue.)*
</details>

### Goal 5.3: Save logs, find Alex, and roll back

- **Why:** replacing a container wipes its logs, so preserve evidence first and restore service immediately.
- **What:** follow `ops/RUNBOOK.md`: save `incident.log`, find Alex's error, and roll back to `1.0`.
- **Outcome:** you match Alex's `request_id` in `incident.log` and restore `/version` to `"1.0"` within seconds.

`ops/RUNBOOK.md` in one line: **acknowledge → check what changed → save logs → roll back → verify → tell the channel → find the cause.**

Keep the `reference` returned by your `curl` command in Goal 5.2.

⚠️ **Logs disappear when Compose replaces the container.** Save them *before* rolling back:

```bash
docker compose logs --no-log-prefix app > incident.log
```

Replace `PASTE_REFERENCE_HERE` with the value you kept, then search for that exact request:

```bash
grep -F '"request_id": "PASTE_REFERENCE_HERE"' incident.log
```


✅ **Checkpoint:** two lines for wristband `103`. The `ERROR` line says `"error": "KeyError: 'VIP'"` and the request line says `"status": 500`. Both carry the reference you captured (sample trimmed here):

```text
{"time": "2026-11-18T16:56:02", "level": "ERROR", "event": "unhandled error",
 "version": "1.1", "request_id": "1abb1b36", "path": "/lineup", "ticket": "103",
 "tier": "VIP", "error": "KeyError: 'VIP'", "traceback": "...app.py, line 197..."}
{"time": "2026-11-18T16:56:02", "level": "INFO", "event": "request",
 "version": "1.1", "request_id": "1abb1b36", "method": "GET", "path": "/lineup",
 "status": 500, "ms": 1.2, "ticket": "103", "tier": "VIP"}
```

Now **roll back** — change `ops/compose.yaml` back to `:1.0`, save, and apply:

```yaml
    image: ghcr.io/novastack-hq/hollowmere-app:1.0
```

```bash
docker compose up -d
curl --retry 15 --retry-all-errors --retry-delay 1 -fsS localhost:8000/version
```

✅ **Checkpoint:** `{"version":"1.0"}` in ~4 seconds. Service restored!


Prometheus clears `FestErrorsHigh` back to **INACTIVE** ~40–60&nbsp;s later because `rate(...[1m])` looks back over the last minute (so always verify recovery with `/version` first):

<img src="../images/prom-query-graph-1-1-then-rollback.png" alt="Prometheus Graph over 10 minutes: green status 200 line stays near 2.4 req/s while teal status 500 line spikes when 1.1 deploys and fades away ~1 minute after rolling back to 1.0." width="560">

### Goal 5.4: Verify the evidence and find the bug (in 30 seconds)

- **Why:** prove why saving `incident.log` mattered, then pinpoint the bug directly in release `1.1`'s code.
- **What:** confirm the rolled-back container has zero errors, then grep `v1.1:app.py` for `"vip"`.
- **Outcome:** you prove `incident.log` preserved the only evidence and spot the `"VIP"` vs `"vip"` bug in one command.

1. Ask the **rolled-back** container for error lines:

```bash
docker compose logs --no-log-prefix app | grep -c '"level": "ERROR"'
```

✅ **Checkpoint:** `0`. Without `incident.log`, every trace of the 1.1 failure would be gone.

2. Find the bug in `v1.1:app.py` with one command:

```bash
git show v1.1:app.py | grep -n -i '"vip"'
```

✅ **Checkpoint:** four lines — compare line **41** with line **190**:

```text
41:TICKETS = {"102": "General", "103": "VIP"}
159:        tier = "VIP" if _joined % 5 == 0 else "General"
190:EXTRA_SETS = {"General": [], "vip": BACKSTAGE}
248:    vips = sorted(t for t, tier in online.items() if tier == "VIP")
```

Everything that assigns a tier uses uppercase `"VIP"`, but `EXTRA_SETS` uses lowercase `"vip"` — Python dictionary keys are case-sensitive (`KeyError: 'VIP'`), and Riya's tests never checked a VIP wristband.

❓ **Check your understanding:** the fix is three capital letters. Why not edit `"vip"` → `"VIP"` inside the running container right now?

<details><summary>Answer</summary>

Service is already restored, so there is no rush. Hand-editing production skips
tests, code review, CI, and reproducible images — and the next deploy would
silently overwrite it.
</details>

---

## Step 6: Now Let's See How AI Can Help

*Service is back on `1.0` and we already confirmed the bug in code. Where can AI actually save time on call — and where should you not trust it?*

### Goal 6.1: Using AI as a reader and drafter (not the decision-maker)

- **Why:** AI reads error snippets and drafts incident write-ups fast, but real-world outages trip it up if you hand over the wheel.
- **What:** see two safe Copilot Chat prompts (error reading + post-mortem drafting) and the real-world benchmark limit.
- **Outcome:** you know two practical ways to use AI after an incident, what never to paste, and why you always verify.

**First, the reality check:** on [OpenRCA](https://proceedings.iclr.cc/paper_files/paper/2025/file/d29b8d53678015079e1d245c023e49d2-Paper-Conference.pdf) (ICLR 2025, 335 real root-cause incidents), the best model solved only **11.34%**. Our bug was one planted line; at 3 AM in production, treat AI as a **fast reader that suggests where to look** — then verify against logs and code yourself.

**Two ways AI genuinely helps** (Copilot Chat · **Ask** mode):

1. **Read an error + code snippet:** paste **one** `ERROR` line from `incident.log` (skip the long `traceback`) plus `EXTRA_SETS` and `lineup_for` from `v1.1:app.py`:

```text
Here is an error line from our service's logs and the function it points to.
What is the most likely cause, and what is the smallest fix? Say how sure you are.
```

2. **Draft a blameless post-mortem from your notes (for Lab FEST-45):** paste `ops/POSTMORTEM-TEMPLATE.md`, your timestamps, the `ERROR` line, and the `v1.0..v1.1` diff:

```text
Fill in this blameless post-mortem template using ONLY the facts in my notes.
If anything is missing, write "TODO: ask the team" instead of guessing.
Name roles (not people), and give every action a role owner and a ticket.
```

**Three rules before you hit Send:**

- ⚠️ **Never paste real customer data or secrets** (wristband `103` is synthetic; real user IDs, emails, and keys stay out of AI tools).
- **Predict first, verify after:** check every claim, timestamp, and line number against `incident.log` and `git show`.
- **You own the output:** resolve every `TODO` and make sure nothing blames a person before sharing.

### Goal 6.2: Post-mortem, fix forward (in the labs) & leave on `1.0`

- **Why:** rolling back stopped the bleeding, but the team still needs a blameless write-up and a proper CI fix (`1.2`).
- **What:** see how the post-mortem and fix-forward move into your labs, and confirm your stack stays cleanly on `:1.0`.
- **Outcome:** you know what each lab builds on and your stack is verified on `:1.0`.

The morning-after work happens hands-on in the labs:

- **Blameless post-mortem → [Beginner lab (FEST-45)](../../labs/beginner/README.md#part-6-write-it-down-without-blame):** replay the incident timed, count failed requests in `incident.log`, and write a blameless post-mortem in `ops/POSTMORTEM-TEMPLATE.md` (*fix the process, not a person* — use the AI drafting prompt above if helpful, then verify every line).
- **Fix forward through CI → [Advanced lab (FEST-47)](../../labs/advanced/README.md):** write a failing VIP test first (`fix/FEST-43-vip-tier`) → fix `"vip"` → `"VIP"` and bump `APP_VERSION = "1.2"` → pass Lecture 6's CI gate (`dev` → `production` → tag `v1.2`) → deploy in daylight.

Finally, verify your stack is left cleanly on `1.0` (where the labs start):

```bash
docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
```

✅ **Checkpoint:** `app` runs `:1.0` `(healthy)` and `ops/compose.yaml` says `:1.0`.
See [What's real and what we simplified](../../README.md#whats-real-and-what-we-simplified) for how this maps to production stacks.

---

## Practice & Next

- **Back:** [Demo 2: Logs and Metrics](Lecture-7-Demo-2-Logs-and-Metrics.md).
- **In-class exercise:** [Exercise FEST-44](../../exercise/README.md) (10&nbsp;min, in pairs — `grep` Saturday's log, no Docker needed).
- **Labs (~2 hours each, self-checking):**
  - **[Beginner (FEST-45)](../../labs/beginner/README.md):** run the full incident timed and write your own post-mortem.
  - **[Intermediate (FEST-46)](../../labs/intermediate/README.md):** build a Grafana dashboard (rate, errors, p95) and add a latency alert.
  - **[Advanced (FEST-47)](../../labs/advanced/README.md):** execute Goal 6.2's fix-forward to `v1.2` through CI, plus SLOs and error budgets.
