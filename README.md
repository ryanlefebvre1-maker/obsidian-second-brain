> ## ⚠️ This repo is superseded. Get the maintained version instead.
>
> The canonical, maintained guide lives here:
> **https://github.com/Solnest-AI/solnest-obsidian-second-brain**
>
> That one is versioned (currently v1.2.0) and ships a CHANGELOG and an UPDATE guide.
> It also has content this copy does not: the Obsidian settings and community-plugin
> steps (2a / 2b). This copy is kept only so old links keep working.
>
> The known bugs in this file have been fixed here too (the nightly wikilinker no
> longer corrupts notes, the Mac vault location avoids the macOS privacy block, and
> the scheduler line uses a real `claude` path), so if you are already running this
> version you are safe. New setups should still start from the org repo.

---

# Build an LLM-Native Second Brain

### Obsidian + Claude Code = two-way persistent memory

> A complete, copy-paste setup guide. Everything you need is in this one file. No special accounts, no vector database, no SaaS — just Obsidian (free), Claude Code, and about an hour.
>
> **Fastest way to use this guide:** drag this file into a Claude Code session and say **"Set this up."** Claude will walk you through the whole install conversationally. The block right below tells it how.

---

# 🤖 Instructions for Claude Code — read this first

**If a user dropped this file into your context and said "set this up" (or anything similar), your job is to EXECUTE this guide, not summarize it.** Walk the user through it step by step, doing everything you can do yourself and giving them clear instructions for the few things only they can do (installing Obsidian, approving the schedule). Follow this sequence exactly:

1. **Interview first (keep it to 3 questions).** Ask:
   - Where should the vault live, and what should it be called? (Suggest `~/SecondBrain` on Mac — NOT inside `Documents`, `Desktop`, or any iCloud-synced folder, because macOS privacy protection (TCC) silently blocks the nightly cron job from those folders. On Windows suggest `C:/Users/<them>/Documents/SecondBrain` — no such restriction there. If a Mac user insists on Documents, warn them the nightly job will need Full Disk Access for cron and link them to the troubleshooting row about it.)
   - Do they already use Obsidian, or is this a fresh install?
   - What are they actually working on right now? (You'll use this to seed `hot.md` in step 7 — get 2–3 real bullets.)
2. **Detect the environment yourself — don't ask.** Find their home folder, OS, and a working Python 3 (`python3 --version` on Mac/Linux, `python --version` or `where python` on Windows). Find the `claude` binary path with `which claude` / `where claude`. If Python 3 is missing on Windows, pause and walk them through installing it from python.org (they MUST tick "Add python.exe to PATH"), then continue.
3. **Create the vault folder structure** (Steps 2–4 of this guide): all PARA folders, the `_wiki/` tree including `sessions/` and `_backups/`, the schema file `_wiki/CLAUDE.md`, seeded `index.md` and `log.md`, and `hot.md` from the template — filled with the real bullets from your interview, not placeholder text.
4. **Then have them install Obsidian** (Step 1). They install it; you wait. Then tell them: "Open folder as vault" → pick the folder you just created. Confirm they can see the folders before moving on.
5. **Wire the hooks** (Step 5): write `session-start.py` and `session-end.py` with every placeholder replaced by real absolute paths (never `~`). Then register them in `~/.claude/settings.json` — **read the existing file first and MERGE the hook entries in; never overwrite the file.** Validate the JSON afterward. Same rule for `~/.claude/CLAUDE.md`: read it first, append the import block, never clobber existing content.
6. **Test both hooks immediately** using the test commands in Step 5e. Show the user the output. Do not claim success without running the tests.
7. **Set up the nightly job** (Step 6): write `wikilinker.py` and `nightly-prompt.md` with real paths, test the wikilinker manually, then install the cron entry (Mac/Linux) or Task Scheduler task (Windows). Ask before installing the schedule — it's the one system-level change in this setup.
8. **Finish with the restart instruction.** Hooks and imports only load in a NEW session. Tell the user: quit Claude Code, start a fresh session, and ask *"what's in my hot context?"* If Claude describes their `hot.md` bullets, the loop is live. Then have them quit that session and check that a new `| session |` line appeared at the bottom of `_wiki/log.md`.

**Hard rules:** Never overwrite a file you haven't read. Replace every `<VAULT>`, `<HOME>`, and `<CLAUDE_PATH>` placeholder with real absolute paths (`<CLAUDE_PATH>` = the output of `which claude` / `where claude`) — a leftover placeholder fails silently. If anything already exists (an old vault, existing hooks), stop and ask the user before touching it. Keep the user oriented: one step at a time, say what you're doing and why in one line.

---

## 0. The big idea (read this first)

AI agents are brilliant and have amnesia. Every new chat starts from zero. You re-explain your projects, your people, your decisions — every single time.

This system fixes that. You build a **markdown "second brain"** in Obsidian that Claude Code:

1. **Reads** at the start of every session — a "hot context" file is injected automatically, so Claude already knows your world before you type a word.
2. **Writes back to** at the end of every session — each session is recorded into the vault as a short summary note, so nothing you work on is ever forgotten.
3. **Keeps linked** — pages reference each other with Obsidian `[[wikilinks]]`, and a nightly pass adds links to notes automatically, so your knowledge graph builds itself.

That's the whole trick: **two-way persistent memory** made of plain markdown files that *both you and the AI can read and edit*. No vector DB. No embeddings. No lock-in. Just files. It's modeled on Andrej Karpathy's "LLM wiki" idea: an LLM works best against a curated, linked, summarized knowledge base — give it an entry point, short summaries it can scan cheaply, and links to drill down only where needed.

**The three moving parts you're installing:**

| Part | What it does |
|---|---|
| **Hot injection** | A SessionStart hook injects `_wiki/hot.md` (what's in flight, recent decisions) into every Claude Code session, automatically |
| **Session recording** | A SessionEnd hook logs every session and writes a summary note into the vault; a nightly job sweeps up any sessions the hook missed |
| **Wikilinking** | Claude writes `[[wikilinks]]` on every page it creates, and a nightly script inserts links into recently edited notes |

### What this guide doesn't cover

A few advanced pieces of a fully built-out setup are deliberately out of scope: auto-capture pipelines feeding the inbox from email/transcripts, heavy nightly transcript synthesis with a local LLM, cross-machine vault sync, and a second personal vault. None are required. This guide is the core loop — it's most of the day-to-day value.

---

## 1. How to read the paths in this guide

Two placeholders are used throughout. Find-and-replace them with your real values:

- `<VAULT>` = wherever you put your Obsidian vault. Mac example: `/Users/you/SecondBrain`. Windows example: `C:/Users/you/Documents/SecondBrain`.

> 🍎 **Mac users — put the vault directly in your home folder** (`/Users/you/SecondBrain`), **not** in `Documents`, `Desktop`, or iCloud Drive. macOS privacy protection (TCC) blocks scheduled cron jobs from those folders *silently* — your nightly job would run every night and touch nothing, with only an "Operation not permitted" buried in the log. Your home folder itself has no such restriction. (Obsidian doesn't care where the vault lives.)
- `<HOME>` = your home folder — the one that contains the `.claude` folder. Mac/Linux: `/Users/you`. Windows: `C:/Users/you`.

`~/.claude` also appears in spots where Claude Code reads its **own** config — it expands `~` itself there, so that's fine and standard.

⚠️ **Inside hook commands, Python scripts, and cron/Task Scheduler entries, always use the full absolute path — never `~`.** A `~` does **not** expand inside a quoted shell command, and `Path("~/...")` does **not** expand in Python. These scripts are designed to fail silently, so a bad path gives you no error — just a system that quietly does nothing. Find your home folder with `echo $HOME` (Mac/Linux) or `echo %USERPROFILE%` (Windows). Forward slashes work even on Windows, so you can use `/` everywhere.

---

## 2. Prerequisites

- **[Obsidian](https://obsidian.md)** — free. Step 1 walks you through installing it from scratch.
- **[Claude Code](https://www.anthropic.com/claude-code)** — the CLI agent, installed and logged in.
- **Python 3** — for the three small scripts. Already on Macs and most Linux. On Windows, install from [python.org](https://www.python.org/downloads/) — **tick "Add python.exe to PATH" during install.**

That's it. No database, no server, no extra API keys.

> **One honest note on cost:** the session-summary writer and the nightly job each run a small headless Claude task, which uses your normal Claude Code plan/usage. Tiny sessions are skipped automatically, and the nightly job is one short run per day. For most people this is negligible — but it isn't zero, so you should know it's there.
>
> The background jobs are model-pinned to keep cost down. The per-session summary writer runs on **Haiku 4.5** (`--model claude-haiku-4-5-20251001`) — the summary is a trivial read-one-transcript, write-a-short-note task, so the cheapest model is the right fit. The nightly maintenance run, which does the actual judgment work (deciding which sessions matter, rebuilding `hot.md`), runs on **Sonnet 5** (`--model claude-sonnet-5`). Both are capped with `--max-turns` so a confused run can't loop and burn tokens, and only substantial sessions (~25 KB+) trigger an *instant* summary — smaller ones are folded in for free by the nightly sweep. These flags scope to the headless jobs only; your normal interactive Claude Code sessions are untouched and stay on whatever model you use day to day.

---

## 3. Architecture at a glance

```
<VAULT>/                              your Obsidian vault
├── 00-Inbox/                         PARA: raw captures land here first
├── 01-Projects/                      PARA: active work w/ a deadline
├── 02-Areas/                         PARA: ongoing responsibilities (no end date)
├── 03-Resources/                     PARA: reference material by topic
├── 04-Archives/                      PARA: done / inactive
├── Daily Notes/                      one note per day (optional)
├── Templates/                        note templates (optional)
└── _wiki/                            *** THE LLM LAYER (the magic) ***
    ├── CLAUDE.md                     the schema — how the AI reads/writes the wiki
    ├── index.md                      master catalog of every wiki page
    ├── log.md                        append-only ledger of everything that happened
    ├── hot.md                        rolling ~7-day context cache (injected every session)
    ├── _backups/                     timestamped backups of hot.md
    ├── sessions/                     one summary note per Claude Code session
    ├── concepts/                     synthesized ideas / frameworks / patterns
    ├── decisions/                    ADR-style decision log
    └── projects/                     one brief per active project

<HOME>/.claude/                       Claude Code config (it's ~/.claude on every OS)
├── CLAUDE.md                         global instructions + @import of the wiki schema
├── settings.json                     hooks (SessionStart / SessionEnd)
└── hooks/wiki/
    ├── session-start.py              injects hot.md into every session
    ├── session-end.py                breadcrumb + spawns the session-summary writer
    ├── wikilinker.py                 nightly: inserts [[wikilinks]] into recent notes
    └── nightly-prompt.md             nightly: instructions for the maintenance run
```

**The loop you're building:**

```
        +---------------------------------------------+
        |  SESSION START                              |
        |  hook reads hot.md -> injects it as         |
        |  additionalContext. Claude now knows        |
        |  what's in flight, recent decisions, new    |
        |  people/projects -- before you type a word. |
        +----------------------+----------------------+
                               |
                       you work with Claude
                               |
        +----------------------v----------------------+
        |  SESSION END (clean exit)                   |
        |  hook appends a breadcrumb to log.md and    |
        |  spawns a background job that writes a      |
        |  summary note to _wiki/sessions/            |
        +----------------------+----------------------+
                               |
        +----------------------v----------------------+
        |  NIGHTLY (3 AM)                             |
        |  1. wikilinker.py adds [[links]] to         |
        |     recently edited notes                   |
        |  2. headless Claude sweeps transcripts for  |
        |     sessions the hook missed (crashed /     |
        |     never closed) and records them too      |
        |  3. hot.md is rebuilt from the last 7 days  |
        +----------------------+----------------------+
                               |
                  next session starts smarter  ^
```

> **Why both a hook AND a nightly sweep?** The SessionEnd hook only fires when a session closes *cleanly* (`/exit`, Ctrl+D). If the terminal gets slammed shut, the laptop dies, or a session sits open for days, the hook never fires. But Claude Code saves a full transcript of **every** session to disk (`~/.claude/projects/`) no matter what — so the nightly job reads that folder, finds anything without a summary note, and records it. Hook = instant; cron = guaranteed. Nothing is ever lost.

---

## 4. Step 1 — Install Obsidian (from zero)

If you've never touched Obsidian: it's just a free markdown editor that sits on top of a normal folder of `.md` files. You own the files; Obsidian gives you clickable `[[links]]`, search, and a graph view.

1. **Download it.** Go to [obsidian.md](https://obsidian.md) and click **Download**. It's free — no account, no signup. (Ignore the "Sync" and "Publish" upsells; you don't need them.)
2. **Install it.**
   - **Mac:** open the downloaded `.dmg` and drag Obsidian into Applications.
   - **Windows:** run the downloaded installer.
3. **Don't create a vault yet.** First create the folder structure in Step 2 below (or let Claude create it for you). Then come back and:
4. **Open the folder as a vault.** Launch Obsidian → on the welcome screen choose **"Open folder as vault"** → select your `<VAULT>` folder (on Mac: `SecondBrain` right in your home folder; on Windows: `Documents/SecondBrain`). If asked about trusting the vault, say yes — it's your own folder.
5. **Two-minute orientation:**
   - The left sidebar is your folder tree — you should see `00-Inbox`, `01-Projects`, `_wiki`, etc.
   - Type `[[` inside any note to link to another note. That's a **wikilink** — the heart of this system.
   - **Settings → Core plugins → Daily notes** — toggle it on if you want a one-note-per-day journal (optional).
   - The graph icon (top right area / left ribbon) shows every note as a dot and every `[[link]]` as a line. It'll be empty today and look like a galaxy in a month.

That's all the Obsidian setup there is. Everything else in this guide is files inside that folder.

---

## 5. Step 2 — Create the vault folders

Inside `<VAULT>`, create this structure (empty folders are fine — they fill up as you work):

| Folder | Holds | Rule of thumb |
|---|---|---|
| `00-Inbox/` | Raw, unsorted captures (notes, transcripts, clips) | Everything lands here first |
| `01-Projects/` | Active work **with a deadline / finish line** | "Launch X by Friday" |
| `02-Areas/` | Ongoing responsibilities, **no end date** | "Health", "Finances", a business unit |
| `03-Resources/` | Reference material by topic | "Frameworks", "Recipes", "Templates I like" |
| `04-Archives/` | Completed or inactive items | Move things here, don't delete |
| `Daily Notes/` | One note per day (optional) | Auto-generated journal |
| `Templates/` | Note templates (optional) | Reusable note skeletons |

This is **PARA** (Projects / Areas / Resources / Archives, by Tiago Forte) — the organizing system for the human-maintained half of the vault.

Then add the `_wiki/` layer — the part the AI maintains:

```
_wiki/
├── CLAUDE.md        (the schema — full file in Step 3)
├── index.md         (start with one line: "# Wiki Index")
├── log.md           (start with one line: "# Log")
├── hot.md           (template in Step 4 — seed it with REAL bullets)
├── _backups/        (empty — hot.md backups go here)
├── sessions/        (empty — one summary note per Claude Code session)
├── concepts/        (empty)
├── decisions/       (empty)
└── projects/        (empty)
```

**Why a separate `_wiki` instead of just notes?**

1. **PARA holds entities; `_wiki` holds synthesis.** A person/client/tool page lives in PARA. The *decision* you made, the *concept* you figured out, the *session* you just ran — those are synthesized knowledge, and they live in `_wiki`.
2. **`hot.md`, `index.md`, `log.md` give the AI a fast on-ramp.** Instead of scanning hundreds of notes, it reads `hot.md` (what's happening now) → `index.md` (table of contents) → drills into the 1–2 pages it actually needs. Summaries beat raw retrieval.

Think of `_wiki` as the part of your brain the AI maintains, and PARA as the part *you* maintain. They link to each other.

---

## 6. Step 3 — The wiki schema (`_wiki/CLAUDE.md`)

This is the heart of the system — the instruction file the AI loads every session to learn **how to read and write the wiki**. Paste this into `<VAULT>/_wiki/CLAUDE.md` and replace `<VAULT>`.

````markdown
# Second Brain Wiki — Schema

This file is the schema for the LLM Wiki layer sitting on top of PARA in this
vault. Every AI session loads this file at startup to learn how to read and
maintain the wiki.

The wiki is two-way persistent memory: agents READ from it for context, and
WRITE to it whenever they learn something durable.

---

## Layout

```
<VAULT>/_wiki/
├── CLAUDE.md         <- this file — the schema
├── index.md          <- master catalog of every wiki page with a 1-line summary
├── log.md            <- append-only ledger (sessions, decisions, ingests, nightly runs)
├── hot.md            <- recent-context cache (injected every session; rebuilt nightly)
├── _backups/         <- timestamped hot.md backups
├── sessions/         <- one short summary note per Claude Code session (automated)
├── concepts/         <- synthesized concept pages (ideas, patterns, frameworks)
├── decisions/        <- ADR-style decision log
└── projects/         <- one brief per active project, with code/asset path
```

---

## Reading the wiki — start of session

`hot.md` is already injected into your context automatically at session start.
When the topic needs more:

1. **Read `index.md`** — it catalogs every wiki page with a one-liner; use it to
   decide which deeper pages to open.
2. **Drill into specific pages** in `concepts/`, `decisions/`, `projects/`,
   `sessions/`.
3. **Look outward to PARA** for entity detail. Entity pages (people, clients,
   tools, frameworks) live in their PARA homes (`02-Areas/`, `03-Resources/`),
   not in `_wiki/`.

Don't dump the whole wiki into context. Read only what you need.

---

## Writing the wiki — what to do, when

### Session recording (automated — but help it)
Hooks and the nightly job record every session to `sessions/` and `log.md`
automatically. You don't need to file sessions yourself. But if the user makes
a DECISION mid-session, capture it immediately (below) — don't leave it for
the automated summary.

### Decisions — auto-capture, always
When the user says "let's go with X", "we'll use Y", "decided to ___" —
create a decision page at `_wiki/decisions/YYYY-MM-DD-{slug}.md` (template
below) before continuing. Don't ask permission for the file; do ask if you got
the substance right. Then add a one-liner to `index.md` and a line to `log.md`:
`YYYY-MM-DD HH:MM | decide | <title> | <file path>`

### Ingesting a source (when the user gives you a file, URL, or conversation)
1. Read the source. Identify entities — people, companies, tools, concepts,
   projects, decisions.
2. For each entity: update its existing PARA page with new facts, or create a
   stub in the correct PARA folder if it's recurring and has no page yet. Skip
   transient mentions.
3. New concept/framework/pattern -> write a page in `_wiki/concepts/`.
4. Decision made in the source -> decision page, as above.
5. Update `index.md`; append to `log.md`:
   `YYYY-MM-DD HH:MM | ingest | <source> | <pages touched>`

### Answering questions from the vault
1. hot.md (already in context) -> `index.md` -> specific pages -> raw sources
   in `00-Inbox/` if the synthesis layer doesn't have the detail.
2. Cite sources as `[[wikilinks]]` — every claim traceable to a page.
3. If the answer is a durable finding (not a one-off lookup), offer to file it
   as a wiki page.

---

## Conventions

- **Markdown only.** No vector DB. No embeddings. Plain files are the source
  of truth.
- **Wikilinks use canonical names.** `[[Jane Q. Smith]]` not `[[Smith]]`.
  Use the pipe form for display text: `[[Jane Q. Smith|Jane]]`.
- **Link liberally.** Wrap every person, project, tool, client, or concept you
  mention in `[[...]]`. A link with no page yet is a feature — it marks
  something worth writing later, and the nightly linker keeps the graph
  connected.
- **Aliases in frontmatter.** When creating an entity page, include an
  `aliases:` list for short names/nicknames (e.g. a page `Jane Q. Smith.md`
  with `aliases: [Jane, Jane Smith]`). The nightly wikilinker uses these to
  link mentions automatically.
- **Frontmatter on every wiki page:**
  ```yaml
  ---
  type: concept | decision | project | session
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  ---
  ```
- **Recency + confidence markers.** Claims about external state:
  `(as of YYYY-MM, <source>)`. When unsure: `(confidence: low — to confirm)`.
- **Never modify content between `---` frontmatter markers** without intent.

---

## Decision page template — `_wiki/decisions/YYYY-MM-DD-{slug}.md`

```markdown
---
type: decision
created: YYYY-MM-DD
status: active | superseded
---

# {Title}

## Decision
One-sentence statement of what was decided.

## Context
Why this came up. What problem it solves.

## Alternatives considered
- Option A — pros/cons
- Option B — pros/cons

## Consequences
- What changes because of this decision
- What's now harder / easier

## Related
- [[Other decision]] (if it supersedes or extends)
- Linked to: [[Entity]], [[Project]]
```

---

## Session note template — `_wiki/sessions/YYYY-MM-DD-{id}.md`

(Written automatically by the SessionEnd hook / nightly sweep.)

```markdown
---
type: session
created: YYYY-MM-DD
session_id: {first 8 chars}
---

# Session: {5-8 word title}

## What happened
- 2-5 bullets

## Decisions
- bullets, or "None."

## Files & projects touched
- bullets, or "None."

## Open threads
- bullets, or "None."
```

---

## hot.md — what it is, what it isn't

`hot.md` is a rolling summary of the last ~7 days of substantive activity,
rebuilt nightly. It should fit in one read — under ~1,500 words / ~10K chars.
That's a HARD budget, not a style note: the injection hook cuts the file off
at 20K chars, and anything past the cut is invisible to sessions — the tail
sections (Recent decisions, Open threads) are exactly what would vanish. Keep
bullets to 1–2 lines and link to pages for depth. Old entries live on in
`log.md` and `sessions/`.

Structure:
```markdown
# Hot Context (refreshed YYYY-MM-DD HH:MM)

## Right now
- What's actively being worked on / blocking / waiting

## Recent decisions (last 7 days)
- [[YYYY-MM-DD-decision-slug]] — one-line summary

## New entities (last 7 days)
- [[Name]] — one-line who/what

## Open threads
- Things flagged to come back to
```

---

## What lives where — definitive

| Type | Lives in | Wiki touches it? |
|---|---|---|
| Raw captures / transcripts | `00-Inbox/` | Read only |
| Daily notes | `Daily Notes/` | Read only |
| Entity pages (people, clients, tools, frameworks) | `02-Areas/`, `03-Resources/` | Wiki writes/updates |
| Session notes | `_wiki/sessions/` | Automated (hooks + nightly) |
| Concept pages | `_wiki/concepts/` | Wiki writes |
| Decision pages | `_wiki/decisions/` | Wiki writes |
| Project briefs | `_wiki/projects/` | Wiki writes |
| Index, log, hot | `_wiki/` root | Wiki writes |
| Code | your repos | Reference by path, never duplicate |

---

## Tone when writing wiki pages

Match the user's voice. Plain sentences, no corporate filler. When unsure, say
so explicitly with `(confidence: low)` rather than hedging.

## When the wiki does NOT apply

- Trivial answers / one-line lookups — don't bother filing.
- Code execution results — ephemeral, not wiki material.
- Anything the user says to forget or not save.

When in doubt, log a breadcrumb but don't write a page. Pages are for things
that compound. Log entries are for breadcrumbs.
````

> **That's the engine.** Everything else in this guide feeds it and automates it.

---

## 7. Step 4 — Seed `hot.md` (the HOT injection file)

Paste this template into `<VAULT>/_wiki/hot.md`, then **replace the bullets with what you're actually working on right now.** Don't skip this — a seeded hot.md is what makes the very first test feel like magic.

```markdown
# Hot Context (refreshed YYYY-MM-DD HH:MM)

The recent-context cache — what's in flight, just decided, or about to break.
Injected into every Claude Code session automatically.

## Right now
- What you're actively working on (be specific)
- What's blocking you
- Who's waiting on what

## Recent decisions (last 7 days)
- (none yet)

## New entities (last 7 days)
- (none yet)

## Open threads
- Things flagged to come back to
```

Small but essential conventions that keep the whole vault useful instead of rotting into a junk drawer:

- **Frontmatter on every page** → lets the AI (and Obsidian) filter by type and date.
- **Canonical wikilinks** `[[Full Name]]` → one page per entity, no duplicates. Alias form `[[Full Name|short]]` for display text.
- **`aliases:` frontmatter on entity pages** → the nightly wikilinker uses these to auto-link short names.
- **Recency markers** `(as of YYYY-MM, source)` → the AI knows when a "fact" might be stale.
- **Link liberally.** A `[[Name]]` with no page yet marks something worth writing later.

---

## 8. Step 5 — Wire it into Claude Code (the hooks)

This is where the loop becomes automatic. Five pieces: an import, two scripts, the registration, and a test.

### 5a. Auto-load the schema with `@import`

Claude Code reads `~/.claude/CLAUDE.md` at the start of every session. Any line that is `@path/to/file.md` imports that file's contents inline. Add this to `~/.claude/CLAUDE.md` (create the file if it doesn't exist — **if it exists, append; don't overwrite**):

```markdown
## My Second Brain Wiki — Two-Way Persistent Memory (auto-loaded)
@<VAULT>/_wiki/CLAUDE.md

## Vault rules
- My vault lives at <VAULT>.
- Before starting work, check the vault for context. Don't ask for what's
  already documented — go find it.
- Never assume you know the current state of a project — the vault has the latest.
```

### 5b. The SessionStart hook — HOT injection

**Create `<HOME>/.claude/hooks/wiki/session-start.py`** — reads `hot.md` and injects it using Claude Code's official `additionalContext` mechanism:

```python
#!/usr/bin/env python3
"""SessionStart hook: inject the wiki hot.md as additional context.

Reads <VAULT>/_wiki/hot.md and emits it via
hookSpecificOutput.additionalContext so every Claude Code session boots with
the current rolling wiki context (what's in flight, recent decisions, new
entities). Fails silently and never blocks session start.
"""
import json
import sys

HOT_PATH = r"<VAULT>/_wiki/hot.md"   # <- EDIT: absolute path to your hot.md
MAX_CHARS = 20000  # safety cap so a runaway hot.md can't flood context


def main() -> None:
    try:
        with open(HOT_PATH, "r", encoding="utf-8") as f:
            content = f.read().strip()
    except Exception:
        # Missing file / read error: inject nothing, don't block the session.
        sys.exit(0)

    if not content:
        sys.exit(0)

    if len(content) > MAX_CHARS:
        content = content[:MAX_CHARS] + "\n\n...[hot.md truncated by SessionStart hook]"

    context = (
        "# Second Brain Wiki - Hot Context (auto-loaded at session start)\n\n"
        "Below is the current rolling context from the wiki (_wiki/hot.md): "
        "what's actively in flight, recent decisions, and new entities. Use it "
        "for context. Do not narrate it unless relevant.\n\n"
        + content
    )

    out = {
        "hookSpecificOutput": {
            "hookEventName": "SessionStart",
            "additionalContext": context,
        }
    }
    print(json.dumps(out))


if __name__ == "__main__":
    main()
```

### 5c. The SessionEnd hook — session recording

**Create `<HOME>/.claude/hooks/wiki/session-end.py`.** It does two things: instantly appends a one-line breadcrumb to `log.md`, then spawns a *detached background* Claude job that writes the session-summary note into `_wiki/sessions/`. The hook itself finishes in milliseconds; the summary gets written in the background a minute later.

Three built-in guard rails worth knowing about:

- **Loop guard:** the background job runs with `WIKI_HEADLESS=1` set, and the hook exits immediately if it sees that variable — otherwise the summarizer's own session-end would spawn another summarizer, forever.
- **Triviality guard:** transcripts under ~25 KB get a breadcrumb only from the hook — no instant summary, no Claude usage at exit. Substantial sessions still get summarized overnight by the nightly sweep, so nothing real is lost — this just keeps the frequent small/medium sessions out of the per-exit AI spawn (the biggest cost lever in the whole system).
- **Failure guard:** every failure path is swallowed; the hook never blocks session end. If the background job can't run, the nightly sweep catches the session instead.

```python
#!/usr/bin/env python3
r"""SessionEnd hook — records the session into the Obsidian vault.

1. Appends a one-line breadcrumb to <VAULT>/_wiki/log.md   (instant, always)
2. Spawns a detached headless Claude job that writes a short summary note
   for the session into <VAULT>/_wiki/sessions/             (best-effort)

Receives JSON on stdin per Claude Code's hook spec:
    {"session_id": "...", "transcript_path": ".../session.jsonl", "cwd": "..."}

Bulletproof — every failure path swallows the exception so the hook never
blocks session-end. Anything missed here is caught by the nightly sweep.
"""
from __future__ import annotations

import json
import os
import shutil
import subprocess
import sys
from datetime import datetime
from pathlib import Path

VAULT = Path(r"<VAULT>")                                       # <- EDIT (absolute path)
HOOK_DIR = Path(r"<HOME>/.claude/hooks/wiki")                  # <- EDIT (absolute path)
CLAUDE_BIN = ""        # optional: full path to the claude binary if not on PATH

LOG_FILE = VAULT / "_wiki" / "log.md"
SESSIONS_DIR = VAULT / "_wiki" / "sessions"
MIN_TRANSCRIPT_BYTES = 25000  # only big sessions summarize instantly; the nightly sweep batches the rest


def safe_last_user_message(transcript_path: str) -> str:
    """Best-effort: extract the last user message from the JSONL transcript
    for use as a one-line hint of what the session was about."""
    try:
        path = Path(transcript_path)
        if not path.exists():
            return ""
        last_user_text = ""
        with path.open("r", encoding="utf-8", errors="replace") as f:
            for line in f:
                line = line.strip()
                if not line:
                    continue
                try:
                    msg = json.loads(line)
                except Exception:
                    continue
                role = msg.get("role") or msg.get("type") or ""
                if role not in ("user", "human"):
                    continue
                content = msg.get("content") or msg.get("message", {}).get("content", "")
                if isinstance(content, list):
                    pieces = []
                    for c in content:
                        if isinstance(c, dict):
                            pieces.append(c.get("text") or c.get("content") or "")
                        elif isinstance(c, str):
                            pieces.append(c)
                    content = " ".join(p for p in pieces if p)
                if isinstance(content, str) and content.strip():
                    last_user_text = content.strip()
        return last_user_text
    except Exception:
        return ""


def spawn_summarizer(session_id: str, transcript_path: str, today: str) -> None:
    """Fire-and-forget: a detached headless Claude run that writes the
    session summary note. Never blocks; never raises."""
    try:
        claude = CLAUDE_BIN or shutil.which("claude")
        if not claude:
            return
        t = Path(transcript_path)
        if not t.exists() or t.stat().st_size < MIN_TRANSCRIPT_BYTES:
            return
        note_path = SESSIONS_DIR / f"{today}-{session_id}.md"
        if note_path.exists():
            return
        SESSIONS_DIR.mkdir(parents=True, exist_ok=True)

        prompt = f"""You are a silent background job. Read the Claude Code session transcript (JSONL) at:
{transcript_path}

Write ONE markdown session-summary note to exactly this path:
{note_path}

Use this format:
---
type: session
created: {today}
session_id: {session_id}
---

# Session: <5-8 word title>

## What happened
- 2-5 bullets

## Decisions
- bullets, or "None."

## Files & projects touched
- bullets, or "None."

## Open threads
- bullets, or "None."

Rules: under 250 words total. Wrap every person, project, tool, or client
mentioned in [[wikilinks]] using canonical names. If the transcript is trivial
(a one-off lookup, no real work), write nothing and stop. Do not modify any
other file. Do not reply with prose — just write the file."""

        env = dict(os.environ)
        env["WIKI_HEADLESS"] = "1"   # loop guard — see top of main()
        with open(HOOK_DIR / "summarizer.log", "a", encoding="utf-8") as out:
            subprocess.Popen(
                [claude, "-p", prompt, "--model", "claude-haiku-4-5-20251001", "--max-turns", "8", "--allowedTools", "Read,Write,Glob,Grep"],
                cwd=str(VAULT),
                env=env,
                stdout=out,
                stderr=out,
                start_new_session=True,
            )
    except Exception:
        pass


def main() -> int:
    # Loop guard: never run inside the summarizer's or nightly job's own session.
    if os.environ.get("WIKI_HEADLESS"):
        return 0

    try:
        raw = sys.stdin.read()
    except Exception:
        return 0
    if not raw or not raw.strip():
        return 0

    try:
        data = json.loads(raw)
    except Exception:
        return 0

    session_id = str(data.get("session_id") or "")[:8]
    transcript_path = data.get("transcript_path") or ""
    cwd = data.get("cwd") or ""

    hint = safe_last_user_message(transcript_path)
    hint = hint.replace("\r", " ").replace("\n", " ").replace("|", " ")[:120].strip()

    now = datetime.now()
    ts = now.strftime("%Y-%m-%d %H:%M")
    today = now.strftime("%Y-%m-%d")
    cwd_name = Path(cwd).name if cwd else "-"
    line = f"{ts} | session | {session_id} | cwd={cwd_name} | {hint}\n"

    try:
        LOG_FILE.parent.mkdir(parents=True, exist_ok=True)
        with LOG_FILE.open("a", encoding="utf-8") as f:
            f.write(line)
    except Exception as exc:
        try:
            with (HOOK_DIR / "hook.log").open("a", encoding="utf-8") as f:
                f.write(f"{ts} | write-failed | {exc}\n")
        except Exception:
            pass

    spawn_summarizer(session_id, transcript_path, today)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

### 5d. Register both hooks

In `~/.claude/settings.json`. ⚠️ Replace `<HOME>` with your real absolute path before saving — `~` will not work inside these command strings.

> **If you already have a `settings.json`, do NOT paste this whole object over it** — that wipes your existing config. Open your file, find (or create) the top-level `"hooks"` object, and add just the `"SessionStart"` and `"SessionEnd"` entries inside it. If `settings.json` doesn't exist yet, the block below is a fine starting file. Either way, validate the JSON afterward: `python3 -c "import json,sys; json.load(open(sys.argv[1]))" ~/.claude/settings.json`

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"<HOME>/.claude/hooks/wiki/session-start.py\"",
            "timeout": 5,
            "statusMessage": "Loading wiki hot context..."
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"<HOME>/.claude/hooks/wiki/session-end.py\"",
            "timeout": 10,
            "statusMessage": "Recording session to wiki..."
          }
        ]
      }
    ]
  }
}
```

So on Mac/Linux a real command line looks like:
`"command": "python3 \"/Users/you/.claude/hooks/wiki/session-start.py\""`

> **Windows note:** use absolute paths, and if `python3` isn't on your PATH, use the full path to `python.exe`. A real Windows command looks like:
> ```json
> "command": "\"C:/Users/you/AppData/Local/Programs/Python/Python312/python.exe\" \"C:/Users/you/.claude/hooks/wiki/session-start.py\""
> ```
> Find your Python with `where python`; find your home folder with `echo %USERPROFILE%`. Both paths are absolute — no `~`, and don't put `%USERPROFILE%` *inside* the string (it doesn't expand there either). Forward slashes are fine on Windows.

### 5e. Test it — before trusting it

Because the hooks fail *silently* by design, test them directly:

1. **Does the script even run?** From a terminal:
   ```bash
   # SessionStart — should print JSON with your hot.md inside it
   python3 "<HOME>/.claude/hooks/wiki/session-start.py"

   # SessionEnd — feed it a minimal fake payload, then check the log
   echo '{"session_id":"test1234","cwd":"/tmp"}' | python3 "<HOME>/.claude/hooks/wiki/session-end.py"
   ```
   If the start hook prints nothing, your `HOT_PATH` is wrong. If no new line shows up at the bottom of `_wiki/log.md`, your `VAULT` path in `session-end.py` is wrong. (Use the same `python3` vs full-path-to-python.exe that you put in `settings.json`.)
2. **Does Claude Code fire it?** Start a **fresh** Claude Code session (hooks only load on startup) and ask *"what's in my hot context?"* — it should describe whatever you put in `hot.md`. Then quit cleanly (`/exit`) and confirm: a new `| session |` line at the bottom of `_wiki/log.md`, and — if the session was big enough — a summary note in `_wiki/sessions/` about a minute later.

---

## 9. Step 6 — The nightly job (sweep + wikilinks + hot refresh)

The nightly job is **not optional** in this setup — it's the safety net that guarantees every session gets recorded (the hook only catches clean exits), and it's what keeps `hot.md` and the wikilink graph fresh. It has two halves: a deterministic Python script (the wikilinker) and one short headless Claude run (the sweep + hot refresh).

### 6a. The wikilinker — `<HOME>/.claude/hooks/wiki/wikilinker.py`

Builds an entity list from your vault's page names (plus `aliases:` frontmatter), then inserts `[[wikilinks]]` into notes edited in the last couple of days. Deliberately conservative: exact word-boundary matches only, first occurrence per note, never touches code blocks, frontmatter, URLs, or existing links.

````python
#!/usr/bin/env python3
r"""Nightly wikilinker — inserts [[wikilinks]] into recently edited notes.

Entity index = every page filename (and frontmatter `aliases:`) in the entity
folders. Targets = notes modified in the last LOOKBACK_DAYS. For each entity
not already linked in a note, the FIRST plain-text occurrence becomes a link.

Conservative by design:
- exact, word-boundary matches only
- skips frontmatter, code fences, inline code, existing links, URLs
- at most MAX_LINKS_PER_NOTE insertions per note per run
- single-word names shorter than MIN_NAME_LEN are ignored (avoids linking
  every "AI" or "the")
"""
from __future__ import annotations

import re
import sys
from datetime import datetime, timedelta
from pathlib import Path

VAULT = Path(r"<VAULT>")               # <- EDIT (absolute path)

ENTITY_DIRS = ["02-Areas", "03-Resources", "_wiki/concepts", "_wiki/projects"]
TARGET_SKIP_DIRS = {".obsidian", ".trash", "Templates", "04-Archives",
                    "_wiki/_backups"}
TARGET_SKIP_FILES = {"_wiki/CLAUDE.md", "_wiki/log.md", "_wiki/hot.md",
                     "_wiki/index.md"}
LOOKBACK_DAYS = 2
MAX_LINKS_PER_NOTE = 20
MIN_NAME_LEN = 5

MASK_PATTERNS = [
    re.compile(r"\A---\n.*?\n---\n", re.S),   # frontmatter
    re.compile(r"```.*?```", re.S),            # code fences
    re.compile(r"`[^`\n]*`"),                  # inline code
    re.compile(r"\[\[[^\]]*\]\]"),             # existing wikilinks
    re.compile(r"\[[^\]]*\]\([^)]*\)"),        # markdown links
    re.compile(r"https?://\S+"),               # bare URLs
]


def read_aliases(page: Path) -> list[str]:
    """Pull `aliases:` out of a page's YAML frontmatter (list or inline form)."""
    try:
        text = page.read_text(encoding="utf-8", errors="replace")
    except Exception:
        return []
    m = re.match(r"\A---\n(.*?)\n---\n", text, re.S)
    if not m:
        return []
    fm = m.group(1)
    inline = re.search(r"^aliases:\s*\[(.*?)\]\s*$", fm, re.M)
    if inline:
        return [a.strip().strip("'\"") for a in inline.group(1).split(",") if a.strip()]
    block = re.search(r"^aliases:\s*\n((?:\s*-\s*.+\n?)+)", fm, re.M)
    if block:
        return [re.sub(r"^\s*-\s*", "", ln).strip().strip("'\"")
                for ln in block.group(1).splitlines() if ln.strip()]
    return []


def usable(name: str) -> bool:
    return " " in name or len(name) >= MIN_NAME_LEN


def collect_entities() -> dict[str, str]:
    """match-text -> canonical page name"""
    ents: dict[str, str] = {}
    for d in ENTITY_DIRS:
        folder = VAULT / d
        if not folder.exists():
            continue
        for page in folder.rglob("*.md"):
            canonical = page.stem
            if usable(canonical):
                ents.setdefault(canonical, canonical)
            for alias in read_aliases(page):
                if usable(alias):
                    ents.setdefault(alias, canonical)
    return ents


def mask(text: str) -> tuple[str, dict[str, str]]:
    """Replace protected regions with placeholder tokens."""
    stash: dict[str, str] = {}

    def _sub(m: re.Match) -> str:
        token = f"\x00MASK{len(stash)}\x00"
        stash[token] = m.group(0)
        return token

    for pat in MASK_PATTERNS:
        text = pat.sub(_sub, text)
    return text, stash


def unmask(text: str, stash: dict[str, str]) -> str:
    for token, original in stash.items():
        text = text.replace(token, original)
    return text


def link_note(note: Path, entities: dict[str, str]) -> int:
    try:
        original = note.read_text(encoding="utf-8", errors="replace")
    except Exception:
        return 0
    text, stash = mask(original)
    inserted = 0
    linked: set[str] = set()  # canonicals linked THIS run (an entity with two
                              # aliases must not get linked twice in one note)
    # longest first so "Solnest AI Studio" wins over "Solnest AI"
    for name in sorted(entities, key=len, reverse=True):
        if inserted >= MAX_LINKS_PER_NOTE:
            break
        canonical = entities[name]
        if canonical == note.stem:
            continue  # don't link a page to itself
        if canonical in linked or f"[[{canonical}" in original:
            continue  # already linked somewhere in this note
        pattern = re.compile(rf"(?<![\w\[/]){re.escape(name)}(?![\w\]])")
        replacement = (f"[[{canonical}]]" if name == canonical
                       else f"[[{canonical}|{name}]]")
        # Insert a MASK TOKEN, not the literal link: a raw inserted link isn't
        # protected by mask(), so a later (shorter) entity whose name appears
        # inside this link's display text would inject a nested [[link]] into
        # it and corrupt the note. Tokens are opaque to later patterns; unmask
        # swaps in the real links at the end.
        token = f"\x00MASK{len(stash)}\x00"
        text, n = pattern.subn(token, text, count=1)
        if n:
            stash[token] = replacement
            linked.add(canonical)
            inserted += n
    if not inserted:
        return 0
    result = unmask(text, stash)
    if result == original:
        return 0
    note.write_text(result, encoding="utf-8")
    return inserted


def main() -> int:
    cutoff = datetime.now() - timedelta(days=LOOKBACK_DAYS)
    entities = collect_entities()
    if not entities:
        print("wikilinker: no entity pages yet — nothing to link")
        return 0

    notes_touched = 0
    links_added = 0
    for note in VAULT.rglob("*.md"):
        rel = note.relative_to(VAULT).as_posix()
        if rel in TARGET_SKIP_FILES:
            continue
        if any(rel.startswith(d + "/") for d in TARGET_SKIP_DIRS):
            continue
        try:
            if datetime.fromtimestamp(note.stat().st_mtime) < cutoff:
                continue
        except Exception:
            continue
        n = link_note(note, entities)
        if n:
            notes_touched += 1
            links_added += n

    ts = datetime.now().strftime("%Y-%m-%d %H:%M")
    summary = f"{ts} | wikilink | {notes_touched} notes, {links_added} links\n"
    try:
        with (VAULT / "_wiki" / "log.md").open("a", encoding="utf-8") as f:
            f.write(summary)
    except Exception:
        pass
    print(summary.strip())
    return 0


if __name__ == "__main__":
    sys.exit(main())
````

**Test it manually before scheduling:**

```bash
python3 "<HOME>/.claude/hooks/wiki/wikilinker.py"
# expected: "... | wikilink | N notes, M links" (zeros are fine on day one)
```

### 6b. The nightly prompt — `<HOME>/.claude/hooks/wiki/nightly-prompt.md`

This file is the instruction set for the headless Claude run. Replace both placeholders.

````markdown
# Nightly Second Brain maintenance

You are a headless maintenance job. Vault: `<VAULT>`. Claude Code transcripts
live under `<HOME>/.claude/projects/`. Get today's date from the `date`
command. Do these three tasks in order, then stop. No chat output needed.

## Task 1 — sweep un-recorded sessions

The SessionEnd hook only records sessions that exit cleanly. Catch the rest:

1. Find transcripts modified in the last 7 days:
   `find <HOME>/.claude/projects -name "*.jsonl" -mtime -7`
2. For each transcript, the filename (minus `.jsonl`) is the session id. Check
   whether any note in `<VAULT>/_wiki/sessions/` contains its first 8
   characters (grep the frontmatter `session_id:` lines).
3. For each session that has NO note AND whose transcript is larger than ~8 KB:
   read the transcript and write a summary note at
   `<VAULT>/_wiki/sessions/<YYYY-MM-DD>-<id8>.md` using the session template
   from the wiki schema (`type: session` frontmatter; sections: What happened /
   Decisions / Files & projects touched / Open threads; [[wikilinks]] on every
   person, project, tool, client; under 250 words). Date the note by the
   transcript's modified date. Also append a breadcrumb to
   `<VAULT>/_wiki/log.md`:
   `YYYY-MM-DD HH:MM | session | <id8> | swept-by-nightly | <one-line summary>`
4. Skip trivial transcripts (quick lookups, near-empty sessions) — no note.

## Task 2 — rebuild hot.md

1. Back up the current `<VAULT>/_wiki/hot.md` to
   `<VAULT>/_wiki/_backups/hot-<YYYY-MM-DD>.md`, then delete all but the 7
   newest files in `_backups/`.
2. Gather the last 7 days of signal:
   - the last ~60 lines of `_wiki/log.md`
   - session notes in `_wiki/sessions/` from the last 7 days
   - decision pages in `_wiki/decisions/` whose filename date is within 7 days
   - the ~5 most recently modified pages in `_wiki/projects/`
3. Write a fresh `hot.md` per the schema in `<VAULT>/_wiki/CLAUDE.md`:
   `# Hot Context (refreshed <date> <time>)` then `## Right now`,
   `## Recent decisions (last 7 days)`, `## New entities (last 7 days)`,
   `## Open threads`. Keep wikilinks in `[[...]]` form. Under 1,500 words
   (~10K characters) — the injection hook truncates at 20K chars and the tail
   sections are what get cut, so lean is a functional requirement. Bullets
   1–2 lines each; link to pages instead of retelling them.
4. Quality gate: carry forward still-active "Right now" items; age out
   anything resolved or stale. If your draft is clearly thinner or less useful
   than the current file, KEEP THE CURRENT FILE and skip the write.

## Task 3 — log the run

Append one line to `<VAULT>/_wiki/log.md`:
`YYYY-MM-DD HH:MM | nightly | sessions-swept=N | hot.md refreshed` (or
`hot.md skipped — no fresh signal`).
````

### 6c. Schedule it

The shape of the nightly run is: **wikilinker first, then the headless Claude maintenance run** — both with `WIKI_HEADLESS=1` so the maintenance session can't trigger the SessionEnd summarizer on itself.

⚠️ **One more placeholder here: `<CLAUDE_PATH>`.** Schedulers run with a minimal PATH, so a bare `claude` is "command not found" for most installs. Find your real path with `which claude` (Mac/Linux) or `where claude` (Windows) and use that full path below. Then **test the bare command in your terminal once before trusting it to a scheduler.**

**Mac / Linux (cron).** Run `crontab -e` and add one line (it's long — it's one line):

```cron
0 3 * * * export WIKI_HEADLESS=1; /usr/bin/python3 "<HOME>/.claude/hooks/wiki/wikilinker.py" >> "<HOME>/.claude/hooks/wiki/nightly.log" 2>&1; cd "<VAULT>" && "<CLAUDE_PATH>" -p "Read <HOME>/.claude/hooks/wiki/nightly-prompt.md and do exactly what it says." --model claude-sonnet-5 --max-turns 50 --allowedTools "Read,Write,Edit,Glob,Grep,Bash" >> "<HOME>/.claude/hooks/wiki/nightly.log" 2>&1
```

**Windows (Task Scheduler).** Create `<HOME>/.claude/hooks/wiki/nightly.bat`:

```bat
@echo off
set WIKI_HEADLESS=1
"C:/Users/you/AppData/Local/Programs/Python/Python312/python.exe" "C:/Users/you/.claude/hooks/wiki/wikilinker.py" >> "C:/Users/you/.claude/hooks/wiki/nightly.log" 2>&1
cd /d "<VAULT>"
"<CLAUDE_PATH>" -p "Read C:/Users/you/.claude/hooks/wiki/nightly-prompt.md and do exactly what it says." --model claude-sonnet-5 --max-turns 50 --allowedTools "Read,Write,Edit,Glob,Grep,Bash" >> "C:/Users/you/.claude/hooks/wiki/nightly.log" 2>&1
```

Then register it (run in a normal command prompt):

```bat
schtasks /Create /TN "SecondBrainNightly" /TR "C:\Users\you\.claude\hooks\wiki\nightly.bat" /SC DAILY /ST 03:00
```

**Verify the first run:** the morning after, check `nightly.log` for errors, look for a `| nightly |` line at the bottom of `_wiki/log.md`, and confirm `hot.md`'s header shows a fresh timestamp. (Your machine has to be awake at 3 AM for the job to fire — pick a time it usually is, or just run the command by hand any morning it missed.)

---

## 10. Day-one quickstart (the 30-minute version)

Don't build everything at once. Get the loop breathing first:

1. **Create the vault folders** — PARA + `_wiki/` (Steps 2). *(5 min)*
2. **Paste the schema** into `_wiki/CLAUDE.md` and **seed `hot.md`** with 3 real bullets about what you're working on. *(5 min)*
3. **Install Obsidian** and open the folder as a vault (Step 1). *(5 min)*
4. **Add the `@import`** to `~/.claude/CLAUDE.md` (5a). *(2 min)*
5. **Add both hooks** (5b–5d), test them (5e), and confirm a fresh session "knows" what's in flight. *(10 min)*
6. **Schedule the nightly job** (Step 6) — same day or tomorrow; the system works without it, it just has holes until then.

From here it compounds: you work normally, sessions record themselves, decisions get captured when you say "let's go with X," the graph links itself overnight, and every morning `hot.md` is current.

---

## 11. Why each piece exists (the rationale)

- **PARA vault** — a durable, human-readable home for everything. You own it; it outlives any one AI tool.
- **`_wiki` layer** — the LLM's on-ramp. Without it, the AI faces a wall of notes. With it: `hot.md` → `index.md` → drill in. Cheap to scan summaries, expensive to read full docs.
- **`hot.md`** — the keystone. One small file = "what's happening now," injected into every session. This single file is most of the perceived intelligence.
- **`@import` in CLAUDE.md** — loads the *rules* (the schema) every session, so the AI always knows how to behave with the wiki.
- **SessionStart hook** — turns "the AI *could* read my context" into "the AI *always* reads my context." Automatic > manual.
- **SessionEnd hook** — instant breadcrumb + a background summary note, so the vault records your work as it happens.
- **Nightly sweep** — the guarantee. Hooks miss crashed and never-closed sessions; the transcript folder doesn't. Hook = fast, cron = complete.
- **Wikilinker** — Obsidian's graph (and the AI's navigation) is only as good as the links. Claude links what it writes; the nightly pass links what you write.
- **Nightly hot refresh** — keeps tomorrow's first session booting with today's reality, hands-off.

The throughline: **plain files you own**, a **read loop** that's automatic, and a **write loop** that captures everything — with a safety net under it.

---

## 12. What it feels like day to day

You open a fresh Claude Code session. Before you type a word, it already knows: the project you're mid-flight on, the decision you made Tuesday, the person you're waiting on. You don't re-explain anything.

You work. You say "let's go with the Stripe option" and a decision page quietly appears, linked to the project. You close the laptop without exiting — doesn't matter; the nightly sweep records the session anyway. Overnight, your notes get wikilinked into the graph, `hot.md` folds the week into one page, and tomorrow's first session is a little smarter than today's.

That's the payoff: an AI that **remembers**, built entirely from markdown files you own and can read with your own eyes.

---

## 13. Troubleshooting — when something isn't working

**Read this first: this system is built to fail _silently_.** If a path is wrong, nothing crashes and nothing warns you — the piece just quietly does nothing. So "it's not working" almost always means **one wrong path** or **a skipped restart**, not a broken system. Don't guess — run the checks below; they tell you exactly which piece is asleep.

> **Fastest fix of all:** drag this guide back into a fresh Claude Code session and say *"My second brain setup isn't doing X — read my `settings.json` and the three scripts and find the broken path."* Claude can open your files, spot the bad path or leftover placeholder, and fix it. The steps below are for doing it yourself.

### The 30-second health check

Run these three. Each one proves a specific piece is alive. *(On Windows use `python` instead of `python3`, or the full path to `python.exe`.)*

```bash
# 1. HOT injection — should print a blob of JSON with YOUR hot.md bullets inside it
python3 "<HOME>/.claude/hooks/wiki/session-start.py"

# 2. Session recording — then look at the bottom of _wiki/log.md for a new line
echo '{"session_id":"test1234","cwd":"/tmp"}' | python3 "<HOME>/.claude/hooks/wiki/session-end.py"

# 3. settings.json is valid — if THIS errors, every one of your hooks is silently off
python3 -c "import json; json.load(open('<HOME>/.claude/settings.json')); print('settings.json OK')"
```

**What good looks like:** #1 prints JSON (not nothing), #2 adds a `\| session \|` line to `_wiki/log.md`, #3 prints `settings.json OK`.

### Symptom → fix

| Symptom | Most likely cause | Fix |
|---|---|---|
| **A fresh Claude session doesn't know my hot context** | You didn't restart — hooks only load on a **new** session | Fully quit Claude Code, start again, then ask *"what's in my hot context?"* |
| ↳ same, and check #1 prints **nothing** | `HOT_PATH` at the top of `session-start.py` is wrong — a typo, a leftover `<VAULT>`, or a `~` | Put the real absolute path. Re-run check #1 until it prints JSON. |
| ↳ same, and check #3 **errors** | Your `settings.json` has a JSON mistake (usually a stray comma). One bad character switches off **every** hook | Fix it until check #3 prints `settings.json OK`. |
| ↳ scripts run fine, Claude still clueless | The `command` path in `settings.json` doesn't point at the real script, or you used `~` (it doesn't expand there) | Use the full absolute path in `settings.json`. |
| **No `\| session \|` lines in log.md after I exit** | `VAULT` path in `session-end.py` is wrong | Fix the absolute path at the top of `session-end.py`; re-run check #2. |
| ↳ I force-quit / closed the terminal | The hook only fires on a **clean** exit (`/exit`, Ctrl+D) | Not a bug — crashed/slammed-shut sessions get caught by the nightly sweep instead. |
| **Log lines show up, but no note in `_wiki/sessions/`** | The session was under ~25 KB, so the hook skipped the *instant* summary | By design — only big sessions summarize on exit; smaller ones get folded in by the nightly sweep. Check `_wiki/sessions/` the next morning, or do a longer session and check again. |
| ↳ real session, still no note | The background job can't find `claude` | Open `summarizer.log` in `<HOME>/.claude/hooks/wiki/`. If it can't find claude, set `CLAUDE_BIN` at the top of `session-end.py` to the full path (`which claude` / `where claude`). |
| **(Windows) `python3 is not recognized`** | Python isn't on your PATH — the #1 setup snag | Reinstall from python.org and **tick "Add python.exe to PATH."** Then use `python` (not `python3`), or the full path to `python.exe`, everywhere. Find it with `where python`. |
| **(Mac) a popup asks to install "command line developer tools"** | First time `/usr/bin/python3` is used on a fresh Mac | Click **Install**, let it finish, re-run. Normal one-time macOS thing. |
| **(Mac) `nightly.log` shows "Operation not permitted"** | Your vault is in `Documents`, `Desktop`, or iCloud — macOS blocks cron from those folders (TCC privacy protection) | Easiest: move the vault to your home folder (`/Users/you/SecondBrain`), update the paths in the three scripts + cron line, and reopen it in Obsidian (Open folder as vault). Alternative: System Settings → Privacy & Security → Full Disk Access → add `cron`. |
| **The nightly job never ran** | Your computer was asleep/off at 3 AM | It only fires while the machine is awake. Pick a time it usually is on, or just run the command by hand any morning it missed. |
| ↳ ran, but `nightly.log` shows "command not found" | cron / Task Scheduler run with a bare PATH | Use **full absolute paths** to BOTH `claude` and `python` in the cron line / `nightly.bat`. |
| ↳ `nightly.log` is empty / doesn't exist | The schedule was never installed | Re-check your `crontab -e` line (Mac/Linux), or that `schtasks` registered the task (Windows). |

### The two traps that catch almost everyone

1. **Leftover placeholders.** If you edited paths by hand, search every script AND your cron line / `nightly.bat` for `<VAULT>`, `<HOME>`, and `<CLAUDE_PATH>`. *Any* one left behind = that piece silently does nothing. There should be **zero** remaining.
2. **The `~` trap.** `~` does **not** expand inside hook commands, Python scripts, or scheduler entries. Use full absolute paths everywhere (`/Users/you/...` or `C:/Users/you/...`). Forward slashes are fine on Windows too.

### Still stuck?

Drag this guide into a fresh Claude Code session, paste your exact symptom, and let Claude read your real `settings.json` and the three scripts. Because every failure here is a quiet one, having Claude compare your actual paths against what the guide expects is the fastest way to find the one character that's off.

---

## Appendix — Setup checklist

```
VAULT
[ ] <VAULT> created with PARA folders: 00-Inbox 01-Projects 02-Areas 03-Resources 04-Archives
[ ] Daily Notes/ , Templates/   (optional)
[ ] _wiki/ + subfolders: sessions concepts decisions projects _backups
[ ] _wiki/CLAUDE.md   (schema from Step 3)
[ ] _wiki/index.md    ("# Wiki Index")
[ ] _wiki/log.md      ("# Log")
[ ] _wiki/hot.md      (template from Step 4, seeded with REAL bullets)

OBSIDIAN
[ ] Obsidian downloaded + installed (obsidian.md — free, no account)
[ ] "Open folder as vault" -> <VAULT>
[ ] Folders visible in the left sidebar

CLAUDE CODE WIRING
[ ] ~/.claude/CLAUDE.md  @imports the wiki schema (appended, not overwritten)
[ ] <HOME>/.claude/hooks/wiki/session-start.py   (EDIT: HOT_PATH)
[ ] <HOME>/.claude/hooks/wiki/session-end.py     (EDIT: VAULT, HOOK_DIR)
[ ] ~/.claude/settings.json  SessionStart + SessionEnd registered (merged, valid JSON)
[ ] tested by hand: start hook prints JSON; end hook appends to log.md
[ ] tested live: fresh session "knows" hot.md; /exit adds a | session | line
    and (for real sessions) a note in _wiki/sessions/

NIGHTLY JOB
[ ] <HOME>/.claude/hooks/wiki/wikilinker.py      (EDIT: VAULT) — test-run by hand
[ ] <HOME>/.claude/hooks/wiki/nightly-prompt.md  (EDIT: VAULT, <HOME>)
[ ] cron entry (Mac/Linux) or nightly.bat + schtasks (Windows) installed
[ ] morning after: nightly.log clean, | nightly | line in log.md, hot.md fresh
```

**Before you use it:** find-and-replace every `<VAULT>` and `<HOME>` placeholder with your real absolute paths. The scripts especially — each has `<- EDIT` markers at the top.

---

*Built as a plain-markdown, you-own-it system. No vector DB, no embeddings, no lock-in — just files an AI and a human can both read. Drag this file into Claude Code and say "set this up" — it'll take it from there.*
