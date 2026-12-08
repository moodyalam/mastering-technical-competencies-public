# Lecture 7 · Exercise: FEST-44

**Mastering Computer Science Technical Competencies** · Lecture 7: The Last Mile

**Time:** 10 minutes · **In pairs:** one **driver** (types), one **navigator**
(reads this sheet, suggests, checks the answers). **Swap at the 5-minute mark.**

💡 This exercise is **Part 0 of each lab** (the warm-up). It practises exactly
what Step 3 of the lecture showed: finding one request in a pile of log lines.
**No Docker needed:** it works on any laptop with a terminal.

---

## The Ticket

> **FEST-44: Support has a reference** · P2 · area: platform
>
> Luna Vale (VIP wristband 103) posted a screenshot at 02:58 on Saturday:
> *"Sorry, something went wrong. Reference: 4f2a91c0."* Before rolling back,
> the on-call engineer saved the app's logs: `exercise/incident-FEST-43.log`
> (355 lines, one JSON object per line).
>
> Answer four questions **with `grep`**, not by
> scrolling.

| About this exercise | |
|---|---|
| **You need** | Your `hollowmere-app` fork, up to date (below), and a terminal |
| **You'll use** | `grep`, `grep -c`, `head`, a pipe (`\|`) |
| **You'll practise** | Finding one request by its reference; searching a **field**, not just text |

> 💡 **macOS commands.** This guide shows commands for macOS (zsh). On **Linux**
> they work as written. On **Windows**, run them in **WSL 2** (Ubuntu) or **Git
> Bash**, where they work unchanged. In PowerShell, ask Copilot Chat *"Give me
> the PowerShell equivalent of: …"* and test the answer (and type `curl.exe`,
> not `curl`). Every `docker` and `git` command is the same everywhere.

Get the saved log. On your fork's GitHub page, on branch `dev`, click
**Sync fork** → **Update branch**. Then, in the repository's top folder:

```bash
git switch dev
```

- Makes sure you're on `dev`, where the `exercise/` folder now is.

```bash
git pull
```

- Downloads what you just synced on GitHub to your laptop.

```bash
cd exercise
```

- Every command below runs in the `exercise/` folder.

---

## Two ideas first

- **A log line here is a small JSON object:** `{"time": ..., "level": ...,
  "version": ..., "request_id": ..., "status": ...}`. Each piece is a **field**
  with a name. Because every line has the same fields, a machine (or `grep`)
  can search them.
- **The request ID is the thread.** The reference on Luna's screen *is* the
  request ID. Every line written while answering that request carries it, so
  one search finds the whole story of one request.

---

## Steps

| Minutes | Do this | ✅ You're done when |
|---|---|---|
| **0–3** | Find Luna's request. Which **version** served it, and what **error** did it hit? | You have a version number and an error, word for word |
| **3–5** | When was the **first** error of the night? | You have a time to the second |
| **5–10** | How many requests **failed**? Try the obvious search first, then the careful one. **Do they agree?** If not, find out why. | You can explain the difference |

Write your four answers on lines **E1** to **E4** of your lab's answer sheet.

### Questions 1 and 2: Luna's request

```bash
grep 4f2a91c0 incident-FEST-43.log
```

- `grep` prints every line that **contains** the text `4f2a91c0`.
- Two lines come back: an `ERROR` line (with a long `traceback`) and the
  `request` line with its `status`. Read the `version` and `error` fields.

💡 The lines are long. In VS Code you can also open the file and press
`Ctrl+F` · `Cmd+F`, but the point today is a search you could run on a server
with no editor.

### Question 3: the first error

```bash
grep '"level": "ERROR"' incident-FEST-43.log | head -1
```

- `'"level": "ERROR"'` searches for the **field**, quotes and all. The single
  quotes stop the shell from eating the double quotes.
- `|` (a pipe) sends the matching lines to the next command.
- `head -1` keeps only the first line. Read its `time` field (UTC).

### Question 4: how many failed?

The obvious search first.

```bash
grep -c 500 incident-FEST-43.log
```

- `-c` **counts** the matching lines instead of printing them.

Now the careful search.

```bash
grep -c '"status": 500' incident-FEST-43.log
```

- This time you search for the **status field** being 500, not the text "500"
  anywhere in the line.

⚠️ **The two counts are different.** Before you open the answer, find the
lines that one search counts and the other doesn't.

```bash
grep 500 incident-FEST-43.log | grep -v '"status": 500'
```

- `grep -v` keeps the lines that **don't** match: here, lines containing
  "500" whose status isn't 500.

---

## Check Your Understanding

❓ Your two counts were 70 and 68. Which is right, and what does the
extra line teach you?

<details><summary>Answer</summary>

**68** is right. The two extra lines are requests that **succeeded**:
their request IDs, `a500e1b2` and `45001be6`, happen to contain the text "500". `grep 500`
searches the **text**; `grep '"status": 500'` searches the **field**. That's
why we write logs as fields with names (structured logs): so a search can ask
the precise question. At 3 AM, "70 requests failed" in a status update
would be wrong, and nobody would know why.
</details>

**The one sentence you should be able to say:** *"With a request ID and
structured logs I can find one person's request among hundreds, and I search
the field, not the text."*

---

## Finished Early?

- Who was affected? The failed `request` lines have a `tier` field. In Bash:
  `grep '"status": 500' incident-FEST-43.log | grep -o '"tier": "[A-Za-z]*"' | sort | uniq -c`.
- How many **different** wristbands failed? Try the same with the `ticket`
  field.
- How long did the slowest request take? The `ms` field is in milliseconds.
  Can you find it with `grep` alone? (Not easily: that's what metrics are for,
  Step 4.)
- Python's standard library reads JSON: write a five-line script that prints
  the `time` of every line whose `status` is 500.

<details><summary>Answers (for after the exercise)</summary>

| Line | Question | Answer |
|---|---|---|
| E1 | Version that served `4f2a91c0` | `1.1` |
| E2 | The error | `KeyError: 'VIP'` |
| E3 | Time of the first error | `2026-11-21T02:55:01` (02:55:01 UTC) |
| E4 | Requests that failed | **68** (not 70) |

Stretch answers: every failed request has `"tier": "VIP"` (68 times, from
4 different wristbands, Luna's 103 among them); General wristbands
never failed. The bug hits VIPs and nobody else. For the script:

```python
import json

for line in open("incident-FEST-43.log", encoding="utf-8"):
    entry = json.loads(line)
    if entry.get("status") == 500:
        print(entry["time"])
```

</details>
