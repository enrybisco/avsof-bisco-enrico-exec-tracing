<p align="center"><img src="avsof.png" width="82" height="82" alt="AVSOF"></p>

# AVSOF Bisco Enrico Exec Trace

**Find the first decision that turned a valid input into a wrong result.** This debugging skill guides a coding assistant through one failing case and asks it to show the evidence at each step.

> “I type `STAR`. Why does the app show **Home** instead of **Favorites**? The SQL query succeeds.”

## Free professional use

Use the skill free of charge for personal projects, paid work and internal company projects. You may share your findings with clients. The [AVSOF license](LICENSE) reserves resale of the package to the rights holder.

## Install the debugging skill

Trace a bug, find a missing value or compare two execution paths in Codex or Claude Code. Review [the instructions](SKILL.md) first. With Node.js and the Skills CLI, run this from your project:

```sh
npx skills add enrybisco/avsof-bisco-enrico-exec-tracing --skill avsof-bisco-enrico-exec-tracing -a codex
```

For Claude Code, replace `codex` with `claude-code`, or use the repository marketplace instead:

```text
/plugin marketplace add enrybisco/avsof-bisco-enrico-exec-tracing
/plugin install avsof-bisco-enrico-exec-tracing@avsof-exec-trace
```

Try “Show me the first branch where this request loses its value.” In italiano, “Fammi vedere in quale funzione si perde il dato e cosa riceve quella successiva”.

## Follow one value across four transformations

The app replaces a word with a number, maps that number to a symbol, chooses an image and looks up the image's label in SQLite. Here is a small example you can run in Python 3.

| Step | Expected | Observed |
| --- | --- | --- |
| 1. Text to number | `STAR` becomes `0` | The lookup returns `0`, then `or 1` replaces it with `1`. |
| 2. Number to symbol | `0` selects ★ | `1` selects ⌂ |
| 3. Symbol to image | ★ selects `star.png` | ⌂ selects `home.png` |
| 4. Image to database label | `star.png` returns **Favorites** | `home.png` returns **Home** |

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE icons (image TEXT PRIMARY KEY, label TEXT)")
db.executemany("INSERT INTO icons VALUES (?, ?)", [
    ("star.png", "Favorites"), ("home.png", "Home")
])

def label_for(text):
    codes = {"STAR": 0, "HOME": 1}
    code = codes.get(text) or 1
    symbol = {0: "★", 1: "⌂"}[code]
    image = {"★": "star.png", "⌂": "home.png"}[symbol]
    row = db.execute("SELECT label FROM icons WHERE image = ?", (image,)).fetchone()
    return code, symbol, image, row[0]

print(label_for("STAR"))
```

**First divergence, step 1.** Python treats zero as false in `or 1`. The app silently switches to the home icon before it builds the query. The database returns the right label for the wrong image.

**One-line fix.** Use `code = codes.get(text, 1)`. The default now applies only to a missing key. Run the same case again. `STAR` should return `(0, '★', 'star.png', 'Favorites')`. Both `HOME` and an unknown word should still return **Home**.

## Get started

[Read the skill](SKILL.md) · [Download the packaged plugin, version 1.0.4](https://github.com/enrybisco/avsof-bisco-enrico-exec-tracing/releases/download/v1.0.4/avsof-bisco-enrico-exec-tracing-1.0.4.zip) · [Skills.sh](https://www.skills.sh/enrybisco/avsof-bisco-enrico-exec-tracing/avsof-bisco-enrico-exec-tracing) · [AgentSkill.sh](https://agentskill.sh/@enrybisco/avsof-bisco-enrico-exec-tracing)

For a project-local installation, review [SKILL.md](SKILL.md) and save it as `.agents/skills/avsof-bisco-enrico-exec-tracing/SKILL.md` in a project you control. Alternatively, extract the ZIP and copy its `skills/avsof-bisco-enrico-exec-tracing` folder into your project's `.agents/skills/` directory. In a session with access to that project, ask:

```text
$avsof-bisco-enrico-exec-tracing Trace this request from the API to the screen.
Show the first branch that changes the result. Explain only, without modifying code.
```

You can ask in your own language. For example, “Fammi vedere in quale funzione si perde il dato e perché.” Follow up with a step number to inspect a particular decision.

## What you need

Provide a reproducible case, its expected outcome and whatever source or sanitized logs you can share. A code-only walkthrough identifies likely branches. A runtime trace also needs evidence of the execution. The skill distinguishes these cases and flags unverified steps.

The ZIP contains the skill, its display settings, the AVSOF icon and a Codex manifest at `.codex-plugin/plugin.json`. It adds no background process, remote server or analytics collector. The host application's permissions and data handling still apply.

## Feedback

For a reproducible issue, include the expected result, the observed result and a minimal sanitized example. Do not post credentials, private logs, customer records or proprietary source.

Created by **Enrico Bisco** · [AVSOF](https://avsof.com/)

## Privacy and security

The standalone plugin provides debugging instructions. It may read the relevant example you supply, including identifiers in diagnostic output. Use synthetic data and redact secrets and personal details. It has no server, tracking or automatic transfer to AVSOF. AVSOF receives and retains no diagnostic data from this plugin. Your assistant and any separately authorized tools handle data under their own settings and policies. For assistance or a security report, contact info@avsof.com with a minimal, redacted example. Do not send access credentials.

## Try three cases

- Trace a text replacement from STAR to 1 to a star icon. The database shows Home. Where does the result first diverge?
- Compare a request that returns two rows with one that returns zero. Which filter drops the second row?
- A quantity is 8 at input and 0 in the invoice preview. Show the last verified value and the first unknown step.

