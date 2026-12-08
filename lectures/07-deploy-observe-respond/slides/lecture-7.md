---
marp: true
theme: default
paginate: true
size: 16:9
lang: en-GB
title: "Lecture 7: The Last Mile (Hollowmere)"
description: "The Last Mile: deploy, monitor, detect, roll back and fix live production. Run it in production, at a made-up music festival: deploy a tagged image with settings outside it, health checks, structured logs with a request ID, metrics and one alert on a symptom, an incident with a rollback while the students' phones watch, an AI that reads the error line, and a blameless post-mortem"
author: Mastering CS Technical Competencies
footer: "Lecture 7 · The Last Mile · Working with a Live Production System"
style: |
  /* Accessibility: every text/background pair below meets WCAG 2.2 AA
     (4.5:1 for normal text, 3:1 for large text). The body palette is the
     Lecture 4 deck's, checked with instructor/check_contrast.py; the
     festival accent (night and dusk backgrounds, gold) was checked with
     the same formula (see the speaker notes on the title slide).
     Smallest text on a slide is 24px of 1280. */
  :root {
    --navy: #14213d;
    --teal: #0b6668;
    --amber: #f2a541;
    --red: #b3261e;
    --paper: #fbfaf7;
    --ink: #1f2933;
    --muted: #4a5563;
    --night: #1b1033;
    --dusk: #3b1f6b;
    --gold: #f2c14e;
  }
  section {
    background: var(--paper);
    color: var(--ink);
    font-family: "Atkinson Hyperlegible", "Inter", "Segoe UI", "Helvetica Neue", Arial, sans-serif;
    font-size: 30px;
    line-height: 1.4;
    letter-spacing: 0.01em;
    text-align: left;
    padding: 52px 64px;
  }
  h1 { color: var(--navy); font-size: 1.5em; margin-bottom: 0.3em; }
  h2 { color: var(--teal); font-size: 1.05em; margin-top: 0; }
  strong { color: var(--navy); }
  em { font-style: normal; text-decoration: underline; text-decoration-thickness: 2px; }
  a { color: var(--teal); text-decoration: underline; }
  code { background: #e9edf1; color: var(--navy); border-radius: 4px; padding: 0 0.2em; }
  table code, .small code, .label code { font-size: 1em; }
  pre { background: #1e2633; border-radius: 8px; font-size: 0.8em; line-height: 1.35; }
  pre code { background: transparent; color: #f0f4f8; }
  pre .hljs-string { color: #f6c177; }
  pre .hljs-comment { color: #b4bfcc; font-style: normal; }
  pre .hljs-built_in, pre .hljs-keyword { color: #8fdcf0; }
  pre .hljs-number, pre .hljs-literal { color: #c3e88d; }
  pre .hljs-title, pre .hljs-function { color: #ffd59e; }
  pre .hljs-meta, pre .hljs-params, pre .hljs-variable, pre .hljs-attr { color: #f0f4f8; }
  pre .hljs-variable.language_, pre .hljs-type { color: #ffb4a8; }
  pre .hljs-bullet, pre .hljs-punctuation, pre .hljs-subst, pre .hljs-section { color: #f0f4f8; }
  pre .hljs-name, pre .hljs-selector-tag, pre .hljs-symbol { color: #8fdcf0; }
  table { font-size: 0.82em; border-collapse: collapse; }
  th { background: var(--navy); color: #ffffff; text-align: center; vertical-align: middle; }
  td, th { padding: 6px 14px; border: 1px solid #c9d1da; }
  tr:nth-child(even) td { background: #f1f3f5; }
  blockquote {
    border-left: 8px solid var(--amber);
    background: #fff4de;
    padding: 0.45em 1em;
    margin: 0.5em 0;
    font-style: normal;
    color: var(--ink);
  }
  footer { color: var(--muted); font-size: 0.8em; }
  section::after { color: var(--muted); font-size: 0.8em; }
  /* Festival accent: title, act and countdown slides only. Body text keeps
     the AA-checked palette above. The gold stripe is decoration only. */
  section.lead { background: var(--night); color: #ffffff; justify-content: center; border-top: 14px solid var(--gold); }
  section.lead h1 { color: #ffffff; font-size: 2em; }
  section.lead h2 { color: var(--gold); }
  section.lead strong { color: var(--gold); }
  section.lead code { background: #33245a; color: #ffe3b0; }
  section.lead footer, section.lead::after, section.lead .small { color: #cfc6e6; }
  section.act { background: var(--dusk); color: #ffffff; justify-content: center; border-top: 14px solid var(--gold); }
  section.act h1 { color: #ffffff; font-size: 1.9em; }
  section.act h2 { color: #ffe3b0; }
  section.act strong { color: #ffe3b0; }
  section.act footer, section.act::after { color: #e9e3f5; }
  section.demo { background: #eaf4f4; }
  .label { display: inline-block; font-size: 0.8em; font-weight: 700; color: #ffffff; background: var(--navy); border-radius: 6px; padding: 0.05em 0.5em; margin-bottom: 0.3em; }
  .small { font-size: 0.8em; color: var(--muted); }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 1.5em; }
  .count { font-size: 3.4em; font-weight: 700; color: var(--gold); letter-spacing: 0.08em; margin: 0.1em 0; }
  section img[alt*="diagram"] { display: block; margin: 0 auto; }
---

<!-- _class: lead -->
<!-- _paginate: false -->

# Lecture 7:<br>The Last Mile: Working with a Live Production System

## Deploying, Monitoring, Detecting, Rolling Back

<!--
Before the lecture (demo VM): Demo 0 done. At least 15 minutes before, from instructor/vm: `./demo-vm.sh go`. It does everything and checks it: VM and stack with the named tunnel, auto power-off, stops laptop containers that would block ports 8000/9090 or run a second named tunnel, SSH tunnel to localhost:8000 and :9090, checks the live screen QR opens fest.moodyalam.me/join, warns if the live version isn't 1.0, opens VS Code on the VM with ops/compose.yaml, and opens the tabs https://fest.moodyalam.me/screen (slide 3; never via localhost, or the QR points at localhost), localhost:9090/query (Step 4) and localhost:9090/alerts (Step 5). Also start the two on-screen demo phones on your laptop (`python3 instructor/demo_phones.py` -> http://127.0.0.1:8643, General 102 + VIP 103 Alex Vibe). It must end "Ready for the demo." with every line PASS; on "WARN live version", set :1.0 and docker compose --profile named up -d. "LAPTOP:" in these notes means the VS Code terminal on the VM (bottom-left: SSH: hollowmere-vm), so every command is the same as in the guides. Scan the QR yourself: you should get a wristband and "Live · updated". On the VM, expect slower swaps than the rehearsal values on the slides: rollback about 13 s, not 4 s (e2-micro, 19 Nov), and 1 to 4 s of public 502s per container swap. If phones can't reach it for 2 minutes: the VM's tunnel doesn't use eduroam, so check `./demo-vm.sh status` first. In the lecture, use the simulated crowd from the laptop through the SSH tunnel (instructor/phones_sim.py http://localhost:8000 40 5400; "the phones are off tonight; the crowd is pretend"); see INSTRUCTOR-NOTES.md section 6. After the lecture: `./demo-vm.sh down`. Nothing else in the lecture changes.
0:00. Welcome to the final lecture. Deploying, monitoring, detecting, rolling back: the Steps of the hour. In Lecture 1 the 3 AM page was a mystery we solved by hand with grep. Since then: a box (Lecture 5) and a gate (Lecture 6). Tonight the system pages us, and tells us where to look. And tonight you're not watching: you're the festival.
Accessibility: the festival colours (night #1b1033, dusk #3b1f6b, gold #f2c14e) are on title, act and countdown slides only; checked with the formula in instructor/check_contrast.py (all pairs 10.5:1 or better). These slides are also on Moodle/GitHub as HTML and PDF.
-->

---

<style scoped>
section { justify-content: flex-start; padding: 22px 22px 44px; }
h1 { font-size: 1.3em; margin: 0 0 0.25em; }
table { font-size: 24px; line-height: 1.12; table-layout: fixed; width: 100%; }
td, th { padding: 3px 7px; }
th:nth-child(1) { width: 240px; }
th:nth-child(2) { width: 160px; }
th:nth-child(3) { width: 190px; }
th:nth-child(4) { width: 250px; }
th:nth-child(5) { width: 62px; }
</style>

# Mastering CS Technical Competencies: a step back

| Lecture | Competency area | Topics | SFIA 9 skill | Level | SFIA level means |
|---|---|---|---|---|---|
| **1** Introduction to the Programme | Foundational (CLI) | Linux CLI; AI agents | [Infrastructure operations](https://sfia-online.org/en/sfia-9/skills/infrastructure-operations#skill_level_section_1) | L1 | Supervised routine tasks |
| **2** The Command Line in Practice | Foundational (CLI) | Troubleshooting from logs | [Incident management](https://sfia-online.org/en/sfia-9/skills/incident-management#skill_level_section_2) | L2 | First-line investigation |
| **3** Working with Large Code Bases | IDEs · Versioning | IDE set-up and refactoring | [Programming/software development](https://sfia-online.org/en/sfia-9/skills/programming-software-development#skill_level_section_2) | L2 | Amends and refactors code |
| **4** AI Coding & Debugging | IDEs · Versioning | AI assistants; debugging | [Programming/software development](https://sfia-online.org/en/sfia-9/skills/programming-software-development#skill_level_section_2) | L2 | Tests and reviews own work |
| **5** Packaging & Deploying Apps | Versioning · Cloud | Docker containers | [Systems integration and build](https://sfia-online.org/en/sfia-9/skills/systems-integration-and-build#skill_level_section_2) | L2 | Builds with automation tools |
| **6** Automating Tests & Deployment | Versioning · Agile teams | Testing, code review, CI/CD | [Functional testing](https://sfia-online.org/en/sfia-9/skills/functional-testing#skill_level_section_2) | L2 | Runs and records tests |
| **7** DevOps: Running a Live System | Cloud · Versioning | Deploy, monitor, roll back | [Deployment](https://sfia-online.org/en/sfia-9/skills/deployment#skill_level_section_2) | L2 | Monitors; helps roll back |

<span class="small">SFIA level = what your labs practised. **L1 Follow**, **L2 Assist:** "works under routine supervision". Not a grade.</span>

<!--
0:01 (90 s). One sentence per row, as a story: "In October you investigated (1-2), then joined a team and changed its code safely (3-4); in November you packaged it (5) and put a gate in front of it (6). Tonight it goes live, it breaks, and you get it back (7)." The NovaStack team (Jordan, Tom, Mei, Priya, Dan) ran Lectures 1 to 6; tonight is a new company with the same habits.
Competency areas are the programme plan's: Foundational IDEs & Code Editors, Versioning & Maintenance, Cloud Computing, Agile Team Working. Planned but not delivered: AWS (Cloud Infrastructure 1 and 2), Kubernetes, MLOps, a lecture on agentic AI (AI agents ran through Lectures 1 and 3 to 7 instead), High-Performance Teams.
SFIA 9 is the skills framework UK employers and the BCS use for job descriptions. Point at Level 2's word: Assist. Nobody expects a graduate to work alone; they expect you to do these things with someone checking. The last column paraphrases SFIA 9 (sfia-online.org, 7 Dec 2026); each skill link opens that level. Lecture 7 also fits Incident management Level 2: "Communicates with users and stakeholders to provide updates on incident status." Level 3 (Apply) is not claimed anywhere.
Dates: Lectures 4 to 7 are from the lecture folders; Lectures 1 to 3 (6, 13, 20 Oct) are inferred from git history (weekly Tuesdays), not written anywhere: confirm before the lecture.
-->
---

<style scoped>
table { line-height: 1.22; }
td, th { padding: 3px 10px; }
h1 { margin-bottom: 0.2em; }
td:nth-child(3) { white-space: nowrap; }
section { padding-top: 34px; }
</style>

# What you practised: CS2023 knowledge units

| # | CS2023 unit | Core · level | CS2023's words |
|---|---|---|---|
| 1 | [FPL-Scripting](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703824) | CS Core · Develop | "System commands", "Environment variables", "Programs and processes" |
| 2 | [FPL-Scripting](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703824) | CS Core · Develop | "Solve various text processing problems through scripting." |
| 3 | [SE-Tools](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703979) | KA Core · Explain | "Use of modern IDE facilities – debugging, refactoring, searching/indexing, ML-powered code assistants" |
| 4 | [SDF-Practices](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703966) | CS Core · Apply | "Build, execute, and debug programs using a modern IDE…" |
| 5 | [OS-Virtualization](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703933) | KA Core · Explain | "Containers and their comparison to virtual machines." |
| 6 | [SE-Construction](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703982) | CS Core · Apply | "Write appropriate unit tests for a small component" |
| 7 | [SE-Construction](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703982) | KA Core · Apply | "Logging" (plus [SE-Reliability](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703985): "monitoring and alerting") |

<span class="small">**CS Core:** every CS graduate. **KA Core:** degrees that cover that area.</span>

<!--
0:03 (45 s). CS2023 is the ACM/IEEE-CS/AAAI curriculum guideline for computer science degrees. "Level" is CS2023's skill level for that knowledge unit (Explain < Apply < Evaluate < Develop). Lectures 1, 2, 4 and 6 are CS Core: every CS graduate. Quotes copied from the CS2023 report HTML on 7 Dec 2026; links open the knowledge unit (CS2023 has no per-outcome anchors). Lecture 7: Logging is SE-Construction topic 6 (KA Core); "Measurement-based analysis of software reliability – telemetry, monitoring and alerting, dashboards" is SE-Reliability, non-core (no skill level). Lectures 1 and 2 are a partial fit: CS2023's outcomes are about scripts; you mostly ran pipelines.
-->

---

<style scoped>
  h1 img { height: 1.15em; vertical-align: -0.25em; margin-right: 0.3em; }
  .perks { display: grid; grid-template-columns: 1fr 1.2fr; gap: 1.2em; align-items: start; font-size: 0.85em; }
  .perks p { margin: 0 0 0.55em; }
  .perks table { font-size: 0.94em; line-height: 1.2; width: 100%; }
  .perks td, .perks th { padding: 4px 10px; }
  .perks .vol-title { margin: 0; background: var(--navy); color: #ffffff; font-weight: 700; text-align: center; padding: 4px 10px; }
</style>

# <img src="img/google-cloud.svg" alt="Google Cloud logo"> Your perk: US$50 of Google Cloud credit

<div class="perks">
<div>

Back in Lecture 1 we said that attending this programme and volunteering *might* come with perks. Here is one.

**One voucher each** to try the cloud yourself, for example the Advanced lab's optional cloud deploy.

| Priority | Who gets one |
|---|---|
| **First** | Our **volunteers** |
| **Second** | Students **here today** who fill in **today's attendance form** (last QR code) |

The coupon link is **emailed to you after the lecture**.

</div>
<div>

<p class="vol-title">Our 21 volunteers: thank you!</p>


</div>
</div>

<!--
0:04 (30 s). Moody's rule (7 Dec): volunteers first, then students in the room who complete today's attendance form. The attendance form is the third survey at the end, so say "stay for the last QR code".
8 Dec: the right-hand table names all 21 volunteers (alphabetical by first name, row by row); a quick round of applause for them works well here. The names table is private to the instructor deck: the Publish to students workflow deletes it before building, so students see the slide without the names. The logo is the official Google Cloud mark (img/google-cloud.svg, from the Wikimedia Commons copy of the logo).
-->

---

<style scoped>
  section { justify-content: flex-start; padding: 24px 34px 44px; }
  h1 { font-size: 1.32em; margin: 0 0 0.28em; }
  table { font-size: 24px; line-height: 1.2; width: 100%; }
  td, th { padding: 6px 10px; }
  th { text-align: center; vertical-align: middle; }
  td { vertical-align: top; }
  th:nth-child(1) { width: 22%; }
  th:nth-child(2) { width: 21%; }
  th:nth-child(3) { width: 21%; }
  th:nth-child(4) { width: 36%; }
  blockquote { font-size: 24px; line-height: 1.24; margin-top: 0.45em; padding: 0.36em 0.85em; }
</style>

# Other free Google offers: terms and limits

| Offer | What you get (UK) | Card & billing | Key limits (checked 8 Dec 2026) |
|---|---|---|---|
| **Programme voucher**<br>(emailed after class) | **US$50** GCP credit until **23 Nov 2027** | **No card** · stops at $50 | Redeem by **23 Mar 2027** (`@bath.ac.uk`). Non-transferable once redeemed. |
| [**Google Cloud Free Trial**](https://cloud.google.com/free) | **US$300** GCP credit (**90 days**) + Free Tier | **Card needed** · **no auto-charge** | New GCP users only; **no Gemini/Vertex AI** (since 16 Nov 2026), AI Studio, GPUs or Windows VMs; max 8 vCPUs. Don't click **Activate** unless paying. |
| [**Google AI Student Offer**](https://gemini.google/students) | **Google AI Plus** free **12 months** (400 GB + Gemini) | **Card needed** · **auto-renews** (£4.49/mo) | Redeem by **31 Dec 2026**; 18+, **SheerID**; **personal `@gmail.com` only** (no family group); consumer AI, **not** cloud hosting. |

> ⚠️ **Important:** If you haven't claimed these Google offers yet and plan to use them, **claim them first, then redeem the $50 voucher** (before 23 Mar 2027). Google states only your **first** Cloud Billing account qualifies for the $300 trial, so redeeming the $50 voucher first may forfeit it on that Google account. (Google AI Plus is separate.)

<!--
0:04:30 (75 s). Checked directly against Google's live UK pages on 8 Dec 2026 so nobody gets caught out:
1. Recommended order if you want all three on one Google account: claim Google AI Plus first (deadline 31 Dec 2026; completely separate from GCP). If you also want the US$300 GCP Free Trial (and are happy adding a card for a 90-day project), start the Free Trial BEFORE redeeming our $50 voucher — Google's live Free Trial docs state "If you create multiple Cloud Billing accounts, only the first account created is eligible for the [$300] credit", whereas an education coupon creates a separate Education billing account and still works after a trial. If you don't want to enter a card at all, skip the $300 trial and go straight to our $50 voucher.
2. Programme US$50 voucher: NO credit card needed (if Google asks for a card, stop — you clicked the $300 trial by mistake). Redeem by 23 March 2027; valid until 23 November 2027. Non-transferable once redeemed.
3. Google Cloud Free Trial (docs.cloud.google.com/free/docs/free-cloud-features; T&Cs cloud.google.com/terms/free-trial, updated 4 Dec 2026): US$300 for 90 days (3 months) for new GCP customers. Needs a card for ID check ($0-$1 temporary hold); does NOT auto-charge — services stop at 90 days/$300 with a 30-day grace period before deletion. Trap 1: clicking Activate/Upgrade turns on pay-as-you-go billing on your card. Trap 2: since 16 Nov 2026, the $300 credit CANNOT pay for Gemini platform / Vertex AI, Gemini API in AI Studio, or partner GenAI models; also no GPUs, max 8 concurrent vCPUs, no Windows Server VMs, no Marketplace, no quota increases.
4. Google AI Student Offer (gemini.google/students; offer terms one.google.com/offer/studentoffer8, updated 19 Aug 2026): in the UK this is Google AI Plus — 12 months free (400 GB storage, 2x limits, Gemini Omni, unlimited Study Notebook/Visuals/Live uploads). Must be 18+, verified via SheerID, personal @gmail.com (not Bath Workspace), not in a Google One family group or existing Google One plan. Redeem by 31 December 2026. DOES auto-renew at £4.49/month after 12 months unless cancelled (if over 15 GB storage on cancel, you must free space or pay).
-->

---

<style scoped>
  .journey { display: grid; grid-template-columns: 1fr 1.25fr; gap: 1.2em; align-items: start; font-size: 0.85em; }
  .journey p, .journey ul { margin: 0 0 0.5em; }
  .journey img { width: 100%; border: 1px solid #c9d1da; border-radius: 8px; }
</style>

# Coming soon: a report on your journey

<div class="journey">
<div>

After the unit, **each of you gets your own report**, built from your weekly Attendance & Survey answers and your Moodle activity:

- your confidence **before and after** every lecture
- skills that came back in later lectures
- what you told us about each lecture

It is **yours to keep**: see how your confidence grew over the programme.

[Open the sample report](https://github.com/moodyalam/mastering-technical-competencies-public/blob/main/lectures/07-deploy-observe-respond/slides/journey-report/sample-student-report.pdf) (made-up student)

</div>
<div>

<img src="img/journey-report-sample.png" alt="Top of the sample report for a made-up student, Alex Example: four summary tiles (6 of 7 surveys completed, 21 skills rated, plus 1.3 average rise in confidence, 9 of 21 skills comfortable by the end) and a before-and-after confidence chart for Lecture 1">

</div>
</div>

<!--
8 Dec (Moody): the end-of-unit "learning trajectory" report. Sample = journey-report/sample-student-report.pdf (fictional student "Alex Example"). The slide link points to the durable public repo URL (so exported student PDFs work once Lecture 7 is released from .student-publish); during today's lecture before release, open the local copy slides/journey-report/sample-student-report.pdf instead.
-->

---

# Today

**In one line:** you can't prevent every failure, so make failures **visible** and recovery **fast**.

| Time | What | Where to find it |
|---|---|---|
| 8 min | The programme, your credits, the evidence, your wristbands | |
| 30 min | **Act 1** run it and check it's alive · **Act 2** logs, metrics, one alert · **Act 3** the incident: roll back, ask an AI, write it down | Demo guides 1 to 3 |
| 2 min | Before the labs, thank you | |
| 10 min | **Three surveys:** this lecture, the whole programme, attendance | QR codes at the end |

<span class="small">Commands are for macOS; on Windows use WSL 2 or Git Bash.</span>

<!--
0:04. Summary of the hour. Everything I type is in the demo guides; some of their Goals are on a slide tonight instead of typed live (they're for home). The exercise is Part 0 of each lab, not in the lecture. Nothing today needs a cloud account for you: "on site" is the same Compose stack as yours, running on a small Linux server I rent (so your phones can reach it); yours runs on your laptop in the labs.
Timing (7 Dec restructure): the opening is now longer (programme, SFIA/CS2023, credits, the seven-lecture recap) and there are no separate question minutes; the speaker-note cues on later slides were not re-timed. Start the surveys by 0:40 whatever happens.
-->

---

# By the end you'll be able to…

1. **Deploy** a tagged image, with settings and secrets **outside** it
2. Check a service is **alive** with a health check
3. **Follow one request** through structured logs by its ID
4. Read **how many, how fast, how bad** from metrics, and write an **alert on a symptom**
5. **Roll back first**, keeping the evidence, then find the cause
6. Use an **AI to read** an error line, and check it against the code
7. Write a **blameless post-mortem**, and measure it the way DORA does

<!--
0:04. Seven outcomes, the same as the README. Prometheus is the vehicle, not the point: the ideas move with you to Datadog, Azure Monitor, Grafana Cloud or whatever your employer pays for.
-->

---

# Why bother? The evidence

| Source | Finding |
|---|---|
| [Google SRE book, *Managing Incidents*](https://sre.google/sre-book/managing-incidents/) | "Stop the bleeding, restore service, and preserve the evidence for root-causing." |
| [Ghosh et al., SoCC 2022](https://www.microsoft.com/en-us/research/wp-content/uploads/2022/09/3542929.3563482.pdf) (152 Microsoft Teams incidents) | **Rollback** was the most common mitigation (**22.4%**); nearly **80%** were mitigated without a code or config fix |
| [Yuan et al., ICSE 2012](https://doi.org/10.1109/ICSE.2012.6227202) | Failures reported with logs were resolved **2.2x** faster. A replication ([Chen and Jiang, 2016](https://www.eecs.yorku.ca/~zmjiang/publications/emse2016_chen.pdf)) found **no** speed-up |
| [IT Jobs Watch](https://www.itjobswatch.co.uk/jobs/uk/observability.do), UK adverts, 6 months to 7 Dec 2026 | "Observability" **1,519** (2025: **574**, 2024: **376**); "[Prometheus](https://www.itjobswatch.co.uk/jobs/uk/prometheus.do)" only **288** |

The **ideas** are in demand; any one tool much less so.

<!--
0:05. All four rows re-checked at source on 7 Dec 2026. SRE book: last section "In Summary", box "Best Practices for Incident Management", bullet "Prioritize." Ghosh et al. (doi 10.1145/3542929.3563482): Figure 2 "Breakdown of categories for mitigation steps" (Rollback 22.4%, Infra Change 21.1%: only just ahead), and Finding 2 ("nearly 80% of incidents were mitigated without a code or configuration fix"); one company, one service. Yuan et al.: Finding 2, "on average 2.2X speedup" in median resolution time, 250 user-reported failures in Apache, Squid and PostgreSQL; a correlation, not an experiment. Chen and Jiang (Empirical Software Engineering, doi 10.1007/s10664-016-9429-5), abstract: reports with logs "take a longer time to resolve" (median 17 vs 14 days, negligible effect): say out loud that the replication disagreed. IT Jobs Watch: UK permanent vacancies, read 7 Dec 2026; Prometheus's share of all jobs fell (0.43% to 0.23%). No study of teaching this to undergraduates exists: we follow what worked in Lectures 5 and 6.
-->

---

# Where this work sits in CS2023 and SFIA 9

| Programme task | Standard |
|---|---|
| Shell pipeline on NovaStack logs *(L2)* | [CS2023 FPL-Scripting](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703824) *(CS Core)* |
| Build and publish an image via CI *(L6)* | [SFIA 9 SINT, Level 2](https://sfia-online.org/en/sfia-9/skills/systems-integration-and-build#skill_level_section_2) |
| Trace a VIP 500 in logs, help roll back *(L7)* | [CS2023 SE-Construction](https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm#_Toc166703982), logging *(KA Core)* |

**SFIA levels describe responsibility at work, not grades.** At Level 2 (*Assist*), your work is **regularly reviewed**: nobody expects a junior to work alone.

<!--
0:06 (45 s). Say: "Links for Lectures 1–4 were added for this recap." CS Core = all CS graduates; KA Core = recommended for software engineering. Monitoring is non-core in CS2023. SFIA DEPL Level 3 ("performs rollback") applies only to students who complete FEST-45 on their own. No impostor-syndrome statistic.
Links checked 7 Dec 2026: the CS2023 anchors are FPL-Scripting and SE-Construction; the SFIA link opens SINT Level 2.
-->

---

# The picture: five things around one app

![w:1000 diagram: the Hollowmere line-up app in the middle; health check, logs, metrics, alert, rollback and post-mortem around it, each labelled with its Step](img/hollowmere-signals.svg)

**Logs** say what happened, **metrics** how much, **alerts** when to look, **rollback** stops the harm, the **post-mortem** stops it happening again.

<!--
0:05. One picture for the hour. Clockwise from the top: Step 2 health, Step 3 logs, Step 4 metrics and the alert, Step 5 rollback, Step 6 post-mortem. Step 1 is the box in the middle. Every box has a word and a Step number, so colour carries no meaning on its own.
-->

---

# Seven lectures in one workflow

<div class="cols">
<div>

<span class="label">Investigate and change (NovaStack)</span>

1. **CLI:** read an AI's plan → *approved after reading*
2. **Linux:** a log pipeline → *`sort | uniq -c` counts*
3. **IDE:** renamed in 5 files → *smoke tests passed*
4. **Debugging:** ORD-317 breakpoint → *failing check passed*

</div>
<div>

<span class="label">Package, ship, operate (→ Hollowmere)</span>

5. **Docker:** fixed an image → *`docker logs`, page answers*
6. **CI/CD:** tested, reviewed → *green CI, a tag*
7. **Deploy:** rolled back → *`/version` 1.0, VIP works*

</div>
</div>

> **Loop back:** *test every tier* goes into Lecture 6's CI gate.

<!--
0:07 (60 s). One line per lecture: what happened → the check that proved it. In the room you saw these; in the labs you do them yourself. Extensions (profiling, merge conflicts, Grafana, fix forward) live in the repo guides.
TODO(Moody): check each lecture's example and check against the real L1–L6 material.
-->

---

# Saturday, 02:57: your phone buzzes

<div class="cols">
<div>

<img src="../demo/images/pager-alert-0257.svg" alt="Phone pager notification at Saturday 02:57: FIRING P1, FestErrorsHigh — More than 5% of line-up requests are failing. Runbook: Roll back first, then find the cause." width="540">

<img src="../demo/images/sam-panic-text-0301.svg" alt="SMS text message from Sam Panic (Festival Director, Chief Is It Fixed Yet Officer) at 03:01: IS IT FIXED YET?!?! 😱🔥 SPONSORS SEE THIS AT 8!! CALL ME!! 🚨" width="540">

</div>
<div>

<img src="../demo/images/alex-post-0258.svg" alt="Social media post from Alex Vibe (@alexvibes, Self-Proclaimed VIP Influencer, 14 Followers, 12 Are Bots) at 02:58 saying paid for VIP and the app won't even load 😤 Worst Festival ever 💀, with an embedded Hollowmere dark-mode app screenshot showing wristband 103 VIP and red error box: Sorry, something went wrong. Reference: 4f2a91c0." width="540">

</div>
</div>

**Kofi:** "Restore service first, ask why second. Then we write it down, and nobody gets blamed."

<!--
0:08. The hook (images are the demo guide's originals, demo/images/) (plan 0.3). Cast: Kofi is the platform lead and deploys; Riya wrote the VIP feature (FEST-42) and is never blamed; Sam Panic is the festival director (Chief "Is It Fixed Yet?" Officer); Alex Vibe (@alexvibes, they/them) is a self-proclaimed VIP influencer (14 followers, 12 are bots) with VIP wristband 103. You (the students) are on call: your first shift. Gates open 10:00; VIP early entry 08:00. We'll replay the night chronologically from Friday evening to Saturday 02:55, and you'll be in it.
-->

---

<!-- _class: demo -->

# Get your wristband

<span class="label">Lecturer: switch to the live screen now (`/screen`)</span>

The QR code is on the **live screen**. Scan it, or open **fest.moodyalam.me** on a laptop.

- You get a **random three-digit wristband**: mostly **General**, **one in five VIP**
- Your phone checks the line-up **by itself** every 10 to 13 seconds: every graph tonight includes **you**
- **Optional.** A laptop works; sharing with a neighbour is fine
- **No names, no sign-up.** The app logs no IP addresses. The free tunnel provider (Cloudflare) does see them; our app and saved incident logs are deleted after the lecture

<!--
0:01. LAPTOP: switch to the browser tab https://fest.moodyalam.me/screen (not localhost:8000/screen: the QR is drawn from the address in the browser). Leave it up for about 90 seconds while the "Phones online" counter climbs. PHONES: scan, tap "Get my wristband", see a wristband, Saturday's line-up and a v1.0 badge. Then: "VIPs, look at your phone: gold band? Hands up." Roughly one in five hands (exactly every fifth wristband is VIP, by design; with 60 pretend phones we got exactly 12 VIPs).
Privacy (UK GDPR): the wristband number is random and tied to nobody; the app keeps no IP addresses (Werkzeug's access log is off); Cloudflare sees them on the tunnel. Our app and saved incident logs are deleted afterwards. Expect CS students to hammer it with refresh loops: "that's what an attack looks like"; no rate limiter (eduroam puts the whole room behind one address).
-->

---

# Tonight's Alex

The live screen lists every **VIP wristband** online, as gold chips (and our two demo phones show **General `102`** + **VIP `103` Alex Vibe** side by side).

<span class="label">Lecturer: pick one VIP number from the live screen and write it on the board</span>

- That person is **tonight's Alex**: keep your phone **open**, on the line-up
- **Keep the line-up open.** You don't need to type anything during the demo.
- In **Step 3** we find your requests in the logs, by your wristband number
- In **Step 5**… you'll see

<!--
0:03. LAPTOP: still on /screen (plus demo phones at http://127.0.0.1:8643). Point at one gold chip: "Number ___, you're Alex tonight. Keep your phone open." Write the number on the board; you'll grep for it in Step 3 and Step 5 alongside VIP demo phone 103. If that person leaves or their phone dies, pick another chip (or fall back to demo phone 103). In rehearsal the chosen VIP was 237 for Steps 3 and 4 and 346 for Step 5 (VERIFIED-VALUES.md); the Step 3 slide shows 237 as the example. Then go back to the slides.
-->

---

<!-- _class: act -->

# Act 1
## "What's playing? Is it alive?"
Steps 1 and 2: the festival's app on a laptop, and a box that says how it feels

<!--
0:05. Repository: novastack-hq/hollowmere-app, forked and cloned in Demo 0. The stack is in ops/compose.yaml: project hollowmere-live. Its branches and tags (dev, production, v1.0, v1.1) come in Act 3, next to the crew chat, as in Demo 3.
-->

---

<!-- _class: demo -->

# Step 1: three services, one command

```bash
docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
```

```text
SERVICE      IMAGE                                     STATUS
app          ghcr.io/novastack-hq/hollowmere-app:1.0   Up 2 min (healthy)
crowd        python:3.12-slim                          Up 7 min
prometheus   prom/prometheus:v3.16.0                   Up 7 min
```

- **app**: the line-up app, a **tagged** image (`1.0`, never `latest`)
- **crowd**: pretend festival-goers, about two checks a second (plus your phones)
- **prometheus**: reads the numbers, checks the alert

<!--
0:05. Demo 1, Step 1, Goal 1.3. LAPTOP: in ops/, run the --format version of docker compose ps exactly as on the slide (plain docker compose ps wraps on the projector; "minutes" is shortened on the slide to fit). Then curl localhost:8000/version gives {"version":"1.0"} (VERIFIED-VALUES.md). PHONES: "Look at the badge top right: v1.0. Same answer, from the same app." Kofi: "First thing on any shift: which version is live, and with what settings?" A tag you can name is a version you can go back to: hold that thought until Step 5.
-->

---

<!-- _class: demo -->

# Step 1: settings live outside the image

In `ops/compose.yaml`:

```yaml
  app:
    image: ghcr.io/novastack-hq/hollowmere-app:1.0
    environment:
      FEST_NAME: "Hollowmere Festival"
      LOG_LEVEL: "INFO"
```

Change `FEST_NAME` to `"Hollowmere: Night Shift"`, run `docker compose up -d`: **same image, new setting**. Took **~4 s** locally (~14 s on the demo VM).

📱 **Hands off your phones.** Within about 25 seconds every phone shows the new name by itself.

<!--
0:07. Demo 1, Step 1, Goal 1.6. LAPTOP: edit FEST_NAME, save, docker compose up -d. PHONES: nobody touches anything; the name changes on its own within one refresh (10 s plus up to 3 s of jitter). Ask: "Who saw Reconnecting…?" Probably nobody: in rehearsal 60 pretend phones made 411 requests through the tunnel with the change in the middle, all 200 (median 109 ms, p95 150 ms). /health answered straight away. Twelve-Factor App, III Config. Leave "Hollowmere: Night Shift" on for the rest of the lecture: no revert live (it fits the 3 AM story). Put it back to "Hollowmere Festival" after the lecture (INSTRUCTOR-NOTES.md, "Reset between rehearsals" and "After the lecture"). Introduce the API key as an example of a secret supplied at runtime.
-->

---

# Supply secrets at runtime

| Option | Why |
|---|---|
| In `app.py` | Every clone, fork and AI chat that sees the code **sees the key** |
| `ENV` in the Dockerfile | Baked into **every copy of the image** (public on ghcr.io), and its history |
| **Outside the image, at start** | **Compose `environment:`, a secret store, or the platform's settings. Change it without rebuilding** |
| In `lineup.json` | Data ships with the image: same leak as the Dockerfile |

> Lecture 5's leak: without `.dockerignore`, `COPY . .` put **`.env`** in the image.

<!--
0:09. The festival's name is a setting anyone can see; an API key is a setting nobody should see. Same image runs on a laptop with a test key and on site with the real one. Real systems: GitHub secrets (Lecture 6), Azure Key Vault, Kubernetes Secrets; Compose has a secrets: section that mounts a file (environment variables show in docker inspect).
-->

---

<!-- _class: demo -->

# Step 2: alive is not the same as ready

```bash
docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}"
```

`app` ends **`(healthy)`**: every **5 s** Docker asks the app's `/health`; **3** misses in a row means `unhealthy`.

| Question | Name | If the answer is "no" |
|---|---|---|
| Is the process stuck? | **Liveness** | **Restart** the container |
| Can it do its job yet (reach ticketing)? | **Readiness** | **Send no visitors** to it yet |

Our `/health` answers liveness: `ok` **without looking at the line-up**. Could the app be `(healthy)` while festival-goers get errors?

<!--
0:10. Demo 1, Step 2, one slide, about a minute. Kofi: "Gates open in seven hours. I want to know the moment the app dies. Not when Sam Panic rings me." LAPTOP: run the --format docker compose ps again (FEST_NAME stays "Hollowmere: Night Shift": no revert) and point at (healthy) in app's STATUS. Not live tonight (the guide has them for home): docker inspect, curl /health, docker compose restart app, and the healthcheck block itself (ops/compose.yaml: interval 5s, timeout 3s, retries 3; the test is a one-line Python urllib call, as the slim image has no curl). If asked: restart: unless-stopped acts only when the process exits; on a laptop, unhealthy restarts nothing. Concept: the Kubernetes and Azure Container Apps docs define the same probes, plus a third, startup ("has it finished starting?"; checked 18 Nov). Joke: liveness is "are you breathing?"; readiness is "are you ready for a 9 AM lecture?". Leave the question hanging (the answer is yes; Step 5 pays it off). "Alex, keep watching your phone."
-->

---

<!-- _class: act -->

# Act 2
## "What happened, and how much?"
Steps 3 and 4: logs for one request, metrics for all of them, an alert for when to look

<!--
0:11. Lecture 1's 3 AM page was grep over plain text. Tonight the app writes lines a machine can read, and your phones are writing them.
-->

---

<!-- _class: demo -->

# Step 3: what happened to tonight's Alex?

```bash
docker compose logs --no-log-prefix app | grep '"ticket": "237"'
```

One line in reality, spread out here so you can read it:

```json
{"time": "2026-11-18T16:39:56", "level": "INFO",
 "event": "request", "version": "1.0",
 "request_id": "4462e5da", "method": "GET",
 "path": "/lineup", "status": 200, "ms": 0.4,
 "ticket": "237", "tier": "VIP"}
```

Written to **stdout**: Docker keeps it. Every fact has a **name** (next slide).

<!--
0:11. Demo 2, Step 3, Goals 3.1 and 3.2. LAPTOP: replace 237 with tonight's Alex's number from the board (or 103 on the VIP demo phone). Line from VERIFIED-VALUES.md (rehearsal's chosen VIP was 237). PHONES: Alex sees their own refreshes scroll past, about every 10 to 13 seconds. No jq tonight: the field table is on the next slide. Why the field and not just 237: in rehearsal a bare grep for 702 found 18 lines, the field 14; one false match was "request_id": "2b702150". Real: support never hands you a stack trace, only a wristband or a reference a user typed. Twelve-Factor XI: logs are a stream to stdout. /health and /screen/stats lines are at DEBUG, so they don't drown the log at LOG_LEVEL INFO. Optional, if on time: docker compose logs -f --tail 0 --no-log-prefix app follows live (Ctrl+C to stop): the whole room's phones scrolling past.
-->

---

# Step 3: every fact has a name

| Field | Tells you |
|---|---|
| `time`, `level` | When, and how serious: `INFO`, `ERROR` |
| `version` | Which **release** wrote the line |
| `request_id` | Which **request** (next slide) |
| `path`, `status`, `ms` | What was asked, how it went (`500` = server error), how long |
| `ticket`, `tier` | Which **wristband**, General or VIP |

A tool can search a **field** (`"ticket": "237"`) instead of guessing. Never log **secrets** or personal data you don't need.

<!--
0:12. Demo 2, Goal 3.1: this table replaces the guide's longer walk through the fields; no jq live. The wristband number is a compromise: support can look the person up, but the log alone doesn't say who they are. The app leaves out IP addresses on purpose. How much gets logged is a setting too: LOG_LEVEL in ops/compose.yaml ("INFO" tonight).
-->

---

<!-- _class: demo -->

# Step 3: one ID per request

- A wristband finds a **person**; a **request ID** finds **one request**
- 8 random characters, in **every** log line about that request, and in the answer's `X-Request-ID` header
- When the app fails, the error page shows the same ID as the **Reference**: Alex's `4f2a91c0`
- In **Step 5**, Alex Vibe's VIP demo phone (`103`) shows a live reference, and we find it in the saved logs

<!--
0:13. Demo 2, Goal 3.3. The payoff is in Demo 3, Goal 5.3: capture Alex Vibe's reference and search incident.log for that exact request ID. Students can send their own ID at home (curl -i -H "X-Request-ID: demo1234"). In a bigger system the ID is passed on to every service the request touches (that's tracing: appendix). LOG_LEVEL is a setting: DEBUG shows the health checks too.
-->

---

<!-- _class: demo -->

# Step 4: the app counts for itself

Open **localhost:8000/metrics** and find:

```text
fest_requests_total{path="/health",status="200"} 16.0
fest_requests_total{path="/lineup",status="200"} 470.0
fest_requests_total{path="/version",status="200"} 32.0
fest_request_duration_seconds_count{path="/lineup"} 470.0
```

- A **counter** only goes up: requests answered, by **path** and **status**
- A **histogram** (`fest_request_duration_seconds`) sorts times into buckets
- **Prometheus** reads this page every **5 s** and remembers every number

<!--
0:14. Demo 2, Step 4, Goal 4.2. Kofi: "Nobody can watch logs all night; let the numbers watch for us." Skip Prometheus's Targets page tonight (Status, Target health: the guide has it for home); go straight from /metrics to the query. Excerpt from VERIFIED-VALUES.md (40 pretend phones plus the crowd, after about 75 s); tonight's numbers will be bigger. Its /join 302 line (40) is left out: tonight there's none, or a small one, because Demo 1 replaced the container and a new container's counters start from zero (only phones that scanned since add to it). For a headcount use Phones online on /screen. Scroll past the python_ and process_ lines. The label is the route ("/lineup"), not the URL: one label per page, not per wristband (otherwise the numbers explode). Joke: logs are the app's diary; metrics are its bathroom scales.
-->

---

<!-- _class: demo -->

# Step 4: how many, how fast, how bad?

At **localhost:9090**, the request rate by status:

```text
sum by (status) (rate(fest_requests_total{path="/lineup"}[1m]))
```

| Golden signal (SRE book) | Our question | In rehearsal |
|---|---|---|
| **Traffic** | How many a second? | About **5.4** on `/lineup` |
| **Errors** | What **share** failed? | None: no 5xx line at all |
| **Latency** | How slow for the **slowest**? | p95, **not the mean**: Intermediate lab |
| **Saturation** | How full is the box? | Labs and the platform |

<!--
0:15. Demo 2, Step 4, Goal 4.3. LAPTOP: Graph tab, run the query. PHONES: "That line is you." Rehearsal values (VERIFIED-VALUES.md run 2: 40 pretend phones plus the crowd; the crowd alone is about 1.9 a second); tonight's will differ with the room's size. rate(...[1m]) = per-second increase over the last minute. Why not the mean: SRE book, "Monitoring Distributed Systems": at 100 ms average, 1% of requests can easily take 5 seconds. RED method (Rate, Errors, Duration). p95 with histogram_quantile is in the Intermediate lab with Grafana.
-->

---

<!-- _class: lead -->

# Step 4: headliner reveal in 3, 2, 1

<p class="count">3 · 2 · 1 · TAP</p>

You are the traffic: a reveal sends everyone to one page in the same second.

**Don't tap until "tap".** Then everyone presses **Reveal headliner** at once.
Watch the Graph: a small bump in the `200` line, no `500` line.

<span class="small">Honestly: in our test the spike was small. 40 phones tapping at once took the rate from about 5.4 to about 6.0 a second, and p95 stayed at about 5 ms. One container copes.</span>

<!--
0:16. PURPOSE: the room plays a synchronised spike (ticket drops, reveals). Say first: "Don't tap yet, wait for 3, 2, 1." LAPTOP: keep the Prometheus graph on the second screen, or flick to it straight after; count down out loud. Point at the bump in the 200 line, a few seconds after the taps; no 500 line. PHONES: everyone taps Reveal headliner on "tap": one immediate fetch each. Rehearsal (run 2, 40 pretend phones): rate about 5.4 to about 6.0 a second; p95 unchanged at about 5 ms. With a full room the jump is bigger, but expect p95 to stay flat: say so. Never fake it (the slow release is the Intermediate lab's scenario, not tonight's). Optional point: without the 0 to 3 s of random jitter in each phone's refresh, phones that tapped together would stay in step and hit together every 10 s (a thundering herd). Real: ticket drops and line-up reveals cause real spikes.
-->

---

# Step 4: alert on a symptom, not a cause

```yaml
- alert: FestErrorsHigh
  expr: |
    sum(rate(fest_requests_total{path="/lineup", status=~"5.."}[1m]))
      / sum(rate(fest_requests_total{path="/lineup"}[1m]))
      > 0.05
  for: 1m
```

- **Symptom:** page on what people **feel** (errors), not on CPU or memory, which may hurt nobody
- **`> 0.05`:** more than 5% of `/lineup` requests failed in the last minute
- **`for: 1m`:** only if it **lasts a minute**, so one blip doesn't wake Kofi

At **localhost:9090/alerts**: `FestErrorsHigh` is **inactive**. For now.

<!--
0:17. Demo 2, Goals 4.4 and 4.5. ops/alerts.yml, with the division on one line and the labels and annotations dropped to fit. Goal 4.5 (symptoms, not causes) is the first bullet, one sentence: no separate discussion tonight. The annotation says "Roll back first, then find the cause." Prometheus docs: "alert on symptoms" and "aim to have as few alerts as possible". The Grafana 2026 survey (vendor, self-selected) found alert fatigue the biggest single obstacle to faster incident response (30%). LAPTOP: open localhost:9090/alerts and leave it in a tab for Step 5.
-->

---

<!-- _class: act -->

# Act 3
## "02:55: the VIP update"
Steps 5 and 6: the incident, live on your phones, and what we write the next morning

<!--
0:18. Now we play Saturday night. Say up front: the bug is planted, and it's in release 1.1 (git show v1.1:app.py). You'll see it in a few minutes. Don't look yet.
-->

---

# 02:41, crew chat

<img src="../demo/images/crew-slack-0241.svg" alt="Slack #fest-ops crew chat on Saturday at 02:41. Riya: VIP backstage sets done — PR merged, CI is green (PASS). Kofi: Freeze is at 06:00 and VIP gates open at 08:00. Shipping now while it's quiet. Sam Panic: legends — sponsors will love it." width="820">

**02:55:** Kofi changes the tag to `1.1` and runs `docker compose up -d`. Would you have done the same?

<!--
0:18. Demo 3, Goal 5.1. Plan 0.6. Four reasons a real engineer would accept: (1) change freeze from 06:00 until Monday: tonight is the last chance; (2) VIP early entry at 08:00 and Sam promised the sponsors; Sam asked on Friday afternoon and Riya finished at 02:30; (3) CI is green and the gate passed: Lecture 6's "merged means deployable"; (4) 03:00 is the quietest hour, but the VIP campsite is still partying, and VIPs are exactly the people awake and checking for backstage sets. Students should think "I'd have done the same". That is what makes the post-mortem blameless. Don't take answers; move on.
-->

---

# Where releases come from: branches and tags

| Branch or tag | What it is | Tonight |
|---|---|---|
| `feature/FEST-42-vip-backstage` | One piece of work, named after its ticket | Riya's VIP backstage sets |
| `dev` (default) | Finished and tested, waiting for a release | FEST-42 merged at **02:30**, check green |
| `production` | What is **live** at the festival | Kofi's release merge at **02:41** |
| `v1.0`, `v1.1` | **Tags**: fixed, named points on `production` | `v1.1` tagged at **02:41** |

For every tag, **CI publishes an image**: `v1.1` → `hollowmere-app:1.1` on ghcr.io. Branches move; **tags don't**: you roll back **to** a tag.

<!--
0:19. Demo 3, next to the crew chat (Goals 5.1 and 5.2); the branches are no longer in Demo 0, which only forks with both branches. "Riya's PR merged" means into dev; "shipping it" means Kofi merges dev into production and tags v1.1. Real teams keep what's being worked on (dev) apart from what's live (production); when something goes live is a decision. The rulesets protect dev and production: pull request plus the check "test". Lecture 6 put everything into main; this is the next step up. Deploy itself is at 02:55.
-->

---

# Step 5: what's going out in 1.1?

Before a deploy, know **what** you deploy. `git diff v1.0 v1.1 -- app.py`, the new `+` lines:

```text
+EXTRA_SETS = {"General": [], "vip": BACKSTAGE}
```

```text
+    if tier is None:
+        return LINEUP
+    return LINEUP + EXTRA_SETS[tier]
```

**It's 02:41. Would you have spotted a problem?** Most people don't. Reading a diff is a weak check; a **test** for every kind of wristband is a strong one.

<!--
0:19. Demo 3, Goal 5.2: not run live (the guide has it for home: cd .. to the top of the repository, then git diff v1.0 v1.1 -- app.py). The two snippets are the guide's checkpoint. Ask the question, take one guess at most, don't give the answer: it comes at "Step 5: check the AI against the code". Joke: "If you spotted it, you're hired. Kofi didn't."
-->

---

<!-- _class: demo -->

# Step 5: deploying is changing one line

In `ops/compose.yaml`, the tag `1.0` becomes:

```yaml
    image: ghcr.io/novastack-hq/hollowmere-app:1.1
```

```bash
docker compose up -d
curl --retry 15 --retry-all-errors --retry-delay 1 \
  -fsS localhost:8000/version
```

`{"version":"1.1"}`, answering in seconds (**~4 s** locally; ~14 s on the demo VM). VIP wristbands now see the secret backstage sets. **Or do they?**

📱 **VIPs, hands up.** What does your phone say?

<!--
0:20. Demo 3, Goal 5.2. LAPTOP: edit the tag, save, up -d, curl /version (4 s in rehearsal, VERIFIED-VALUES.md run 2; docker compose ps --format "table {{.Service}}\t{{.Image}}\t{{.Status}}" shows (health: starting), then (healthy)). Then switch to localhost:9090/alerts and keep the two demo phones (http://127.0.0.1:8643) visible. PHONES: within ~4 s on the demo phones (and ~25 s on student phones), General flips to v1.1 and keeps working; Alex Vibe (103) and student VIP phones flip to "Sorry, something went wrong. Reference: …", and gold chips vanish from /screen. "VIPs, hands up!" Alex is now posting. In run 2, 3 of 1,159 pretend-phone requests got no answer during the two container swaps: a phone may show Reconnecting… for one refresh. On the demo VM each swap gave 1 to 4 s of Cloudflare 502s: same effect.
-->

---

<!-- _class: demo -->

# Step 5: healthy, and still failing

```bash
curl localhost:8000/health
curl "localhost:8000/lineup?ticket=103"
curl "localhost:8000/lineup?ticket=102"
```

| Who asks | Answer |
|---|---|
| Docker's health check | `{"status":"ok"}`, container `(healthy)` |
| Alex Vibe, wristband **103** (VIP) | `{"error":"Sorry, something went wrong.","reference":"08c92ab5"}` |
| A regular, wristband **102** (General) | 200, the line-up |

Step 2's question: **yes**. Health is green while VIPs fail.

<!--
0:21. Demo 3, Goal 5.2. Outputs from VERIFIED-VALUES.md run 2 (docker compose ps said Up About a minute (healthy)); the reference is random each time. The quotes matter: zsh treats ? as a wildcard. Also: docker compose logs crowd prints "/lineup?ticket=103 -> 500" again and again. Then switch to localhost:9090/alerts. Alex's lines come after the logs are saved (Goal 5.3, on incident.log). Only a slice of users fails: typical of real outages.
-->

---

# Step 5: inactive, pending, firing

![w:1100 diagram: a timeline of the alert; deploy 1.1, inactive; after about 20 seconds pending; after about 81 seconds firing; roll back; about 51 seconds later inactive again](img/hollowmere-alert-states.svg)

**Pending:** "over the line, but has it lasted a minute?" **Firing:** it has; the page goes out. In rehearsal the error share was **5.5%** at pending and **19.2%** at firing.

<!--
0:21 to 0:23. Talk over the minute of pending: that's for: 1m. Timings from VERIFIED-VALUES.md run 2 (40 pretend phones with 8 VIPs plus the crowd, 18 Nov): pending +20 s, firing +81 s; after the rollback, inactive +51 s, because the rate looks back a whole minute. (Run 1, crowd only: +35 s, +96 s, +47 s.) On the demo VM (crowd only, 23 Nov): pending +21 s, back to inactive, pending again, firing +107 s; inactive +66 s after the rollback. If it drops back: the share is near the threshold, and the 1-minute for: clock restarts. With phones the share depends on how many VIPs are online (one in five). If the alert is slow on the day, show the saved alert screenshot in the Demo 3 guide and continue to evidence capture and rollback. After the rollback we don't wait for inactive: a screenshot slide shows it. When it fires: Sam Panic texts "IS IT FIXED YET?!?! SPONSORS SEE THIS AT 8!! CALL ME!!".
-->

---

# Preserve the logs and restore service

| Option | Why |
|---|---|
| Fix it in 1.1 | VIPs keep failing **while you debug**, at 3 AM, with Sam Panic texting |
| Restart the container | Same code, same bug: VIPs fail again a second later |
| **Save logs, restore 1.0, verify the VIP path** | **1.0 worked an hour ago. Diagnose the cause after restoring service.** |
| More logging | A new release, while the old one burns |

> SRE book: **stop the bleeding**, restore service, preserve the evidence. A recent release is the first suspect.

<!--
0:23. Ghosh et al. 2022: rollback was the largest single mitigation in 152 Microsoft Teams incidents, and nearly 80% were mitigated without a code fix. Outside pressure (Alex's post, Sam Panic's sponsors) pushes people to hotfix: that's why "roll back first" is a rule written down in advance (ops/RUNBOOK.md). DORA's change fail rate counts deployments "likely resulting in a rollback".
-->

---

<!-- _class: demo -->

# Step 5: save the logs first

```bash
docker compose logs --no-log-prefix app > incident.log
grep -F '"request_id": "PASTE_REFERENCE_HERE"' incident.log
```

- `> incident.log`: keep a copy **outside** the container. Ours: **570** lines, **89** errors
- Copy Alex Vibe's **Reference** before saving. The search finds two lines for that request, the **500** and the **`KeyError: 'VIP'`**
- ⚠️ **The logs go with the container.** Watch what's left after the rollback

<!--
0:24. Demo 3, Goal 5.3. On the VIP demo phone at http://127.0.0.1:8643 click Copy ref BEFORE saving incident.log (it changes every 4 s on retry). Save the logs, replace PASTE_REFERENCE_HERE with the copied value, and show the two matching lines for wristband 103. Instant fallback if grep -F returns nothing: grep '"ticket": "103"' incident.log | tail -2. Rehearsal figures are in VERIFIED-VALUES.md, run 2. In a real platform logs go to a store such as Loki or Cloud Logging and survive container replacement.
-->

---

<!-- _class: demo -->

# Step 5: roll back, then check

![w:950 diagram: hollowmere-app 1.0 healthy, deploy to 1.1 failing for VIPs, save the logs to a file, roll back to 1.0 healthy](img/hollowmere-rollback.svg)

Tag back to `1.0`, `up -d`: **`1.0` back in seconds** (~4 s locally; ~14 s on the VM). Errors in the **new** container?

```bash
docker compose logs --no-log-prefix app | grep -c '"level": "ERROR"'
```

**`0`**: the logs went with 1.1. Only `incident.log` remembers.

<!--
0:25. Demo 3, Goals 5.3 and 5.4. LAPTOP: edit the tag back to 1.0, save, docker compose up -d, then curl --retry 15 --retry-all-errors --retry-delay 1 -fsS localhost:8000/version, time it out loud. PHONES: Alex Vibe's demo phone recovers in ~4 s, and student VIP phones recover to v1.0 within ~25 s by themselves (expect a cheer), while gold chips reappear on /screen. Then run the Goal 5.4 commands: grep -c prints 0, and git show v1.1:app.py | grep -n -i '"vip"' spots the bug in 30 seconds. Runbook steps 5 and 6: check it worked (version, the crowd's 500 lines stop, the alert clears), then tell the channel: "Service restored at (time) by rolling back to 1.0." Rehearsal values (VERIFIED-VALUES.md run 2, laptop): 1.0 answering after 4 s (on the demo VM expect about 13 s: say "a bit slower on a small server"); deploy to restore 88 s, scripted, no talking (tonight it will be several minutes: note the real times for the post-mortem). Rollback works because 1.0 still exists, with a name (tag v1.0). Don't wait for the alert to clear: it's two slides on.
-->

---

# Step 6: how AI can help (and its limits)

Copilot Chat (**Ask** mode) gets Alex's `ERROR` line and `lineup_for` (or drafts your Lab FEST-45 post-mortem from your notes). **Predict first; never paste real user data.**

<span class="label">OpenRCA (ICLR 2025): best model solved only 11.34% of 335 real incidents</span>

> **Likely cause (fairly sure):** the tier arrives as `"VIP"`, but the `EXTRA_SETS` key is `"vip"`, and Python keys are case-sensitive.
> **Smallest fix:** `"vip"` → `"VIP"`, plus a test for a VIP wristband.

**Check it in code**, don't trust it (30 s):

```bash
git show v1.1:app.py | grep -n -i '"vip"'
```

<!--
0:26. Demo 3, Goal 5.4 + Step 6 (visible AI section). Both Ask-mode prompts (error reader + Lab FEST-45 post-mortem drafter) and the 3 safety rules are visible in Demo 3 Step 6. Run the 30-second git show check live (or git -C ~/hollowmere-git show ... on laptop/simulated) so students see lines 41 and 190 directly. Honesty: the quoted answer is a typical Copilot Ask-mode reply, not a recorded transcript; students try both prompts in Lab FEST-45. Privacy: wristband 103 is synthetic, so pasting it is fine; never paste real users' IDs or secrets into a prompt.
-->

---

# Step 5: check the AI against the code

What that finds in release 1.1, **planted on purpose**:

```python
TICKETS = {"102": "General", "103": "VIP"}  # ticketing says "VIP"
EXTRA_SETS = {"General": [], "vip": BACKSTAGE}  # the key is "vip"
...
    return LINEUP + EXTRA_SETS[tier]  # KeyError: 'VIP'
```

The answer holds: **the tier is `"VIP"`, the key is `"vip"`**; fix the key and **add a VIP test**. Riya's tests checked General and "no wristband": **12 passed**, so CI was green.

> Three lower-case letters. Woke the on-call phone, Kofi, Sam Panic, and Alex Vibe's 14 followers (12 of them bots).

<!--
0:27. The planted fault (plan 0.4; code in app-repo/overlays/1.1/app.py; the slide shows the matching lines plus the one that fails, with comments added). 12 passed is from VERIFIED-VALUES.md. Phone wristbands not in TICKETS get their tier from the cookie, so every VIP phone hits the same line. Green CI is not correct: the tests held the author's assumption about tier names; a data mismatch between two systems is a classic integration bug. OpenRCA (ICLR 2025): the best model solved only 11.34% of 335 real root-cause cases. Easy cases like this, AI reads well; hard ones, it guesses confidently. The fix goes forward through the gate (Lecture 6), with a test, not onto the server at 3 AM and not as a hand-built image: the Advanced lab does it.
-->

---

# Step 5: all clear, FestErrorsHigh is inactive

<div style="display:flex; gap:24px; align-items:center;">
<div style="width:822px; height:184px; overflow:hidden; border-radius:8px;"><img src="img/prom-alerts-inactive.png" alt="Prometheus Alerts page, zoomed: the hollowmere rule group and its one rule, FestErrorsHigh" style="width:2048px; max-width:none; margin:-224px 0 0 -26px; display:block;"></div>
<div style="width:254px; height:65px; overflow:hidden; border-radius:8px;"><img src="img/prom-alerts-inactive.png" alt="The same page's green badge, zoomed: INACTIVE (1)" style="width:3072px; max-width:none; margin:-370px 0 0 -2750px; display:block;"></div>
</div>

**Inactive** again, about **50 to 70 s** after the rollback: the alert looks back over a whole minute of requests, and 1.1's failures are still in it for a while.

**Service first, alert second:** `/version` said `1.0` long before the alert agreed.

<!--
0:27. Demo 3, Goal 5.7's last checkpoint. Don't wait for the live tab: if localhost:9090/alerts is already inactive, flick to it; otherwise this screenshot (rehearsals: +51 s laptop, +53 s re-walk, +66 s VM). Then straight on to Step 6.
-->

---

# Step 6: write it down, without blame

`ops/POSTMORTEM-TEMPLATE.md`: Summary · Impact · Timeline · Contributing factors · What went well, and what was lucky · Actions

| Contributing factor | Action |
|---|---|
| A feature was requested hours before the freeze | New features merged by 18:00 the day before a freeze |
| The tests didn't cover the VIP tier | A test for every tier ticketing sends |
| A solo deploy in the middle of the night | No deploys 00:00 to 07:00 without a second person awake |
| "Quiet hour" assumed the same users everywhere | Before a deploy, ask who uses the feature, and are they awake? |

<!--
0:28. Demo 3 -> Lab FEST-45 Part 6 (blameless post-mortem moved to the Beginner lab so students write it hands-on). Story: 08:00, bacon rolls in the Portakabin, two hours before gates open. Sam Panic wants to know what happened and that it can't happen again. Copy the template to incident-FEST-43.md in Lab FEST-45. Timeline from tonight's real times (deploy, alert, rollback, cleared). Impact: ask the VIPs how it felt. Factors and actions from plan 0.7, each one of the four reasons on the crew-chat slide. SRE book, Postmortem Culture: "You can't 'fix' people, but you can fix systems and processes". The template (on GitHub as pull request #2 into dev) says: write "the release had no test for VIP wristbands", never "Riya forgot". Fix forward is done in the Advanced lab (FEST-47).
-->

---

# Explain what allowed the failure

| Sentence | Why |
|---|---|
| "Riya should have…" | Names a person. Next time, people **hide** mistakes |
| "Kofi deployed without checking." | Same. And the gate told Kofi it was green |
| "Nobody to blame, so no actions." | Blameless is **not** actionless |
| **"The release had no test for VIP wristbands."** | **Says what allowed it. Leads to an action: test every tier** |

> Try it: swap "**who** should have" for "**what** allowed".

<!--
0:31. The Beginner lab's checker flags blame phrases (Kofi's or Riya's name with "should have", "forgot", "fault", "careless", "blame"). Blameless doesn't mean nobody is accountable; it means we fix the system so the next person can't make the same slip. SFIA 9 Incident management level 2 includes maintaining records: a junior writes this.
-->

---

# Epilogue: first full night's sleep since load-in

> **Monday.** Riya adds the VIP test (it fails on 1.1), fixes the key, and release **1.2** goes out through the gate. The action *test every tier* is done.
>
> **Kofi:** "First full night's sleep since load-in."
>
> **Sam Panic**, reading the logs: "Why do **300** people have VIP wristbands when we sold **40**?"

<!--
0:34. Plan 0.12. Measured (VERIFIED-VALUES.md): with a VIP test added, 1.1 gives 1 failed, 12 passed; after the fix ("VIP": BACKSTAGE), 13 passed. The wristband cookie was never signed: anyone can make themselves VIP (document.cookie = "tier=VIP"). Some of you may already have. The hook for a later lecture on building it securely: don't give it a number.
-->

---

# Before the labs

- **Exercise FEST-44** (10 min, pairs): Part 0 of each lab, optional in Intermediate and Advanced. Four support questions, answered with `grep`. No Docker
- **Beginner (FEST-45):** *Your First Festival Shift* · **Intermediate (FEST-46):** *The Crew Dashboard* (Grafana) · **Advanced (FEST-47):** *Fix Forward Before Gates Open*
- Start with **Demo 0, Load-In**: fork `hollowmere-app` with **both** branches, get releases `1.0` and `1.1`, start the stack
- Check your work: `uv run tools/check_lab7.py beginner` (or `intermediate`, `advanced`)
- Port 8000 busy, logs gone? Demo 0, Step 7: *If Something Goes Wrong*

<!--
0:35. The exercise log is exercise/incident-FEST-43.log (regenerated from a real 1.1 run). Keep the trap quiet: grep -c 500 also counts a request ID like a500e1b2; they find it in the exercise. Beginner: redo tonight yourself and time your rollback. Intermediate: Grafana dashboard with p95 latency and a second alert; the slow scenario is the headliner reveal. Advanced: the VIP test, 1.2 through the gate, zero 5xx for two minutes, the 43.2-minute question; optional cloud deploy.
Checked 7 Dec 2026: tools/check_lab7.py is in novastack-hq/hollowmere-app; Part 0 is optional in the Intermediate and Advanced labs; Demo 0 Step 7 is "If Something Goes Wrong".
Then the thank-you slide and the three surveys. Whatever happens, start the surveys by 0:40.
-->

---

<!-- _class: lead -->
<!-- _paginate: false -->

# Thank you

## Seven Tuesdays, two companies, one very unhappy VIP

You can now **investigate** from a terminal, **change** a big code base safely, **debug** with evidence, **ship** a box, **guard** it with CI and **run** it live.

That is the everyday work of a junior engineer. **You've done all of it.**

<span class="small">You can't stop every failure. You can see it in a minute, undo it in seconds, and write it down so it doesn't happen twice. Thank you for coming, and for every question. Three short surveys next.</span>

<!--
0:39. Say it plainly: thank you for turning up on Tuesday evenings. Phones can close the festival page now. If anyone kept their wristband open: thanks, you were the festival. Then straight into the three surveys.
-->

---

# Survey 1 of 3: feedback on this lecture only

<div class="cols">
<div>

<span class="label">Lecture 7 only</span>

About **today**: the demos, the slides, the pace.

**Anonymous:** no names recorded.

About **2 minutes**. Open until **18 Dec, 17:45**.

</div>
<div>

![w:340 QR code to open the Lecture 7 anonymous feedback form](img/qr-feedback.svg)

</div>
</div>

<span class="small">Voluntary, not graded. Every question has **N/A**. Link also on Moodle.</span>

<!--
0:40. Form: "Lecture 7: Anonymous Feedback Survey: Mastering Computer Science Technical Competencies" (SURVEY-QUESTIONS.md). Make clear it's tonight only; the next slide is the whole programme.
After the lecture (LAPTOP): INSTRUCTOR-NOTES.md "After the lecture": put FEST_NAME back to "Hollowmere Festival", remove ops/incident.log (`rm -f -- incident.log`), run `docker compose --profile named down` on the VM (deletes the app and saved incident logs: the privacy promise on the wristband slide), then `./demo-vm.sh down`. Post all three survey links on Moodle.
-->

---

# Survey 2 of 3: feedback on the whole programme

<div class="cols">
<div>

<span class="label">All seven lectures</span>

About the **programme as a whole**: what helped, what to keep, what to change for next year's students.

**Anonymous:** no names recorded.

About **3 minutes**. Open until **18 Dec, 17:45**.

</div>
<div>

![w:340 QR code to open the end-of-programme feedback form](img/qr-programme.svg)

</div>
</div>

<span class="small">Voluntary, not graded. Link also on Moodle.</span>

<!--
0:42. Form: "Mastering CS Technical Competencies: End-of-Programme Feedback" (Microsoft Forms, id ...NEtHTFNDNU1NRlVZNEc0T0RYVUZUMFFVTC4u). QR made 7 Dec 2026 with segno from https://forms.office.com/Pages/ResponsePage.aspx?id=Ij1-N6FOLUKwrY_MiUBrnvrExefITO5BmDDU2VCs4TNUNEtHTFNDNU1NRlVZNEc0T0RYVUZUMFFVTC4u (decoded back: matches). CHECK before the lecture: the form is open, set to not record names (planned as a copy of the Lecture 7 anonymous form), and its close date; add the close date to this slide.
-->

---

# Survey 3 of 3: attendance and lecture survey

<div class="cols">
<div>

<span class="label">Attendance + lecture survey</span>

Records that you were **here today**, and asks a few questions about **this lecture**.

**Your name is recorded.** Q11 (next lecture)? Choose **N/A**.

About **5 minutes**. **Today only.**

</div>
<div>

![w:340 QR code to open the Lecture 7 attendance and survey form](img/qr-attendance.svg)

</div>
</div>

<span class="small">Needed for the second-priority cloud credit. Voluntary, not graded.</span>

<!--
0:45 (hard stop 0:48). Form: "Lecture 7 - Attendance & Survey - Mastering CS Technical Competencies". Open 8 Dec 17:30 to 18:15 per SURVEY-QUESTIONS.md (check the room slot: 17:15 or 17:30). Never cut the forms.
-->

---

# Appendix: measure it the way DORA does

| DORA metric | Means | Tonight |
|---|---|---|
| **Change fail rate** | Deployments that needed a rollback or hotfix, ÷ all deployments | 1.0 fine, **1.1** rolled back: **1 of 2 = 50%** |
| **Failed deployment recovery time** | From the bad deploy to service restored | Story: 02:55 to 03:09 = **14 min**. Scripted: **88 s** |

Lecture 6 made changes **safer**; tonight shows why DORA also measures **recovery**. Failures will happen; the question is **how long**.

<!--
0:31. DORA (dora.dev, checked 18 Nov) now uses five metrics: change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate; failed deployment recovery time replaced MTTR. DORA groups them as throughput (lead time, deployment frequency, recovery time) and instability (change fail rate, rework rate), so the table header says just "DORA metric" (dora.dev/guides/dora-metrics, checked 19 Nov). 50% from two deployments is not a fair picture: DORA means these as trends over many deployments (Demo 3 Goal 6.4). Read tonight's real times off the board or Prometheus. In the Beginner lab students time their own deploy-to-restored.
-->

---

# Appendix: SLOs and error budgets

**SLO** (service level objective): *"99% of line-up loads succeed over the festival weekend."*

**Error budget:** the 1% you may fail. 3 days × 24 h × 60 min × 1% = **43.2 minutes**.

| Budget left | The team… |
|---|---|
| **Plenty** | Ships features, takes risks |
| **Spent** | Stops shipping features, fixes reliability |

**100% is the wrong target:** each extra nine costs far more, and users rarely notice the difference (SRE book, "Embracing risk").

<!--
0:32. CS2023 (SE-Reliability, KA Core) asks students to compare the error-budget approach with the error-free approach: this is that comparison. SRE book, Embracing Risk: the budget "removes the politics" between developers and operations. The Advanced lab asks the 43.2-minute question.
-->

---

# Appendix: shipping to fewer people first

| Strategy | Idea | If it goes wrong |
|---|---|---|
| **Blue/green** | Run 1.0 and 1.1 side by side; switch traffic at once | Switch back: seconds |
| **Canary** | Send **5%** of traffic to 1.1; watch the alert; then more | Only 5% saw it |
| **Feature flag** | Ship the code **switched off**; turn it on per tier | Turn the flag off, no deploy |

Tonight, a canary sending 5% of phones to 1.1 would have shown VIP errors to **about one phone in a hundred** (our arithmetic: 5% × 1 in 5), not one in five.

<!--
0:33. Vocabulary only. No independent adoption figures exist for these (negative finding, evidence file 2.7). OpenFeature, a vendor-neutral feature-flag API, is a CNCF incubating project (since Nov 2023).
-->

---

# Appendix: what's real, and what we simplified

| Real production | Hollowmere tonight | Why |
|---|---|---|
| Many copies behind a load balancer | One container | Same ideas; free; runs anywhere |
| Managed logs (Cloud Logging, Loki) | `docker compose logs` and `grep` | One new tool per lecture |
| A pager app wakes a human | Prometheus's alert page | Same pending and firing states |
| Ticketing as its own service | A two-line dictionary | The bug fits in five lines |
| Canary, blue/green; Kubernetes probes | Changing a tag; one `healthcheck` | Named on the slides |
| Signed session tokens | An unsigned cookie | Deliberate. Remember this |

<!--
0:34. Plan 0.13. Platforms (Kubernetes, Azure Container Apps, Cloud Run) do the "run" part for you: liveness, readiness and startup probes; a new revision per deploy, roll back by choosing the old one. OpenTelemetry is the open standard for sending logs, metrics and traces, so you can change tools without rewriting the code (appendix). "Remember this" about the cookie: it's the epilogue's hook.
-->

---

# Appendix: not today, but you will meet them

| Name | One line |
|---|---|
| **Grafana** | Dashboards over Prometheus and others: the Intermediate lab |
| **Loki**, **Elasticsearch** | Log stores: keep logs after the container goes, search across services |
| **Tracing** (Jaeger, Tempo) | Follows one request ID through **every** service it touches |
| **OpenTelemetry** | One open standard for sending logs, metrics and traces |
| **Alertmanager**, **PagerDuty** | Turn a firing alert into a phone call, with a rota and escalation |
| **Burn-rate alerts** | Alert when the error budget is being spent too fast (SRE Workbook) |

<!--
Appendix: not shown in the 50 minutes unless someone asks. Grafana Labs' 2026 survey (vendor, self-selected, more than 1,300 practitioners): 77% say open source or open standards matter. OpenTelemetry: 84 UK adverts name it (IT Jobs Watch, carried from 11 Nov). Stack Overflow 2025: Prometheus 11.8%, Datadog 8.9% of respondents worked with them. Tonight's alerts page is what Alertmanager would forward to Kofi's phone.
-->
