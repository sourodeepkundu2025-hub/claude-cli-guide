# Efficient Claude Code Usage Guide

A general-purpose guide to using Claude Code well — written with your current main
projects in mind (the BTP-1000M **Monitor App** and **Config App**, both multi-module
Gradle/Android repos), but applicable to anything: LaTeX papers, AgentForge, ZioGap, etc.

Setup recap: Claude Code v2.1.172 on Amazon Bedrock, AWS profile
`ClaudeCode-hsp-aws-953734003896-mo-cc-ds`, model = Sonnet 4.6 (1M context / 64K output).

---

## 1. The mental model — read this first

Claude Code runs an **agentic loop**: it reads files, runs commands, writes/edits code,
checks results, and repeats — all within a single **context window** (your conversation
+ everything it's read so far). Two things follow from this:

- **Everything Claude reads costs tokens, every turn.** A 2,000-line file Claude reads
  once stays "in memory" for the rest of the session — re-sent on every subsequent
  message until you `/compact` or `/clear`.
- **Where you start `claude` matters.** It determines what loads automatically
  (CLAUDE.md files, git status) and what Claude can read/write without extra permission
  prompts.

Everything below is really just consequences of these two facts.

---

## 2. Daily startup routine (Bedrock)

```powershell
aws sso login --profile ClaudeCode-hsp-aws-953734003896-mo-cc-ds
$env:AWS_PROFILE = "ClaudeCode-hsp-aws-953734003896-mo-cc-ds"
cd C:\path\to\your\project
claude
```

SSO sessions last several hours, so you typically don't need to re-login every terminal —
just every few hours or after a reboot. **Always `cd` into the actual project (or
module) before launching `claude`** — this is the #1 thing that determines how
efficient your session will be.

---

## 3. Setting up your projects properly (do this once each)

### 3.1 For multi-module repos like Monitor App / Config App

Your repos look like this:

```
amd-C6-BTP-1000M-Monitor-App-master/
  Monitor/        # main app module
  UI/              # shared UI components
  Database/        # OrmLite data layer
  Utils/           # shared utilities
  EcgAnalysis/      # ECG signal processing
  XmpStingray/      # device communication

amd-C6-BTP-1000M-Config-App-master/
  Config/          # main app module
  UI/
  Utils/
  Mdm/             # Samsung Knox MDM
```

This is exactly the "monorepo with packages" pattern Claude Code is designed for — and
the per-module setup pays off heavily here:

**Root `CLAUDE.md`** (one per repo, at the top level) — orient Claude to the repo:

```markdown
# BTP-1000M Monitor App

Multi-module Gradle/Android (Java) project for the BTP-1000M MCOT device.

Modules:
- Monitor: main application module, entry point and Activities/Services
- UI: shared UI components used across modules
- Database: OrmLite-based persistence layer
- Utils: shared utility classes
- EcgAnalysis: ECG signal processing algorithms
- XmpStingray: device communication (AIDL/IPC with hardware)

Build: Gradle. Run from repo root: `./gradlew assembleDebug`
Each module has its own build.gradle and src/main, src/test trees.

## Conventions
- Java, follows existing patterns (Singleton/Factory/Repository/State as already
  used in the codebase — see Utils and Database for examples)
- AIDL interfaces live in XmpStingray; don't modify generated AIDL stubs directly
- GreenRobot EventBus is used for cross-module messaging
```

**Per-module `CLAUDE.md`** (e.g. `EcgAnalysis/CLAUDE.md`):

```markdown
# EcgAnalysis module

Signal processing for ECG data from the MCOT device.

- Tests: src/test (JUnit)
- Run module tests: `./gradlew :EcgAnalysis:test`
- Key classes: [fill in once you know them]
- Don't touch: anything under build/ (generated)
```

Once these exist, run `/init` from the repo root to let Claude generate/refine them
automatically by scanning the actual code — much faster than writing from scratch.

### 3.2 Block Claude from reading build artifacts

Both repos have `build/`, `.gradle/`, `.settings/` directories full of generated junk
that would otherwise burn context if Claude ever globs into them. Add to
`.claude/settings.json` at each repo root:

```json
{
  "permissions": {
    "deny": [
      "Read(./**/build/**)",
      "Read(./**/.gradle/**)",
      "Read(./**/.settings/**)"
    ]
  }
}
```

### 3.3 Working across the two repos (Monitor + Config)

If a task ever spans both repos (e.g. a shared `Utils` change that needs to land in
both), grant access to the sibling repo without leaving your session:

```bash
claude --add-dir ../amd-C6-BTP-1000M-Config-App-master
```

or set it permanently in `.claude/settings.json` via `additionalDirectories`. Otherwise,
treat them as separate sessions — don't load both into context for unrelated work.

### 3.4 For LaTeX / paper projects (QML-AURA, HQFL-QNet, patent draft)

Same idea, simpler: one `CLAUDE.md` per paper repo describing structure, conventions
("preserve all figures/equations/algorithms, no em-dashes, IEEE style"), and current
focus. Keep it under ~200 lines.

---

## 4. Essential commands cheat sheet

| Command | What it does | When to use it |
|---|---|---|
| `/clear` (alias `/new`) | Wipes conversation, frees context | Switching projects/modules entirely |
| `/compact [instructions]` | Summarizes history, keeps task state | Long session on the *same* task getting heavy |
| `/context` | Visual breakdown of context usage | Check before a big task or when things feel slow |
| `/cost` | Token usage / $ for this session | Periodic spend check |
| `/model` | Switch model / effort | Haiku for trivial, Opus for hard reasoning |
| `/effort [low\|medium\|high\|max]` | Adjust reasoning depth | Low/medium for routine edits, high/max for hard debugging |
| `/init` | Generate/update CLAUDE.md by scanning project | Once per repo (re-run after big structural changes) |
| `/memory` | View/edit CLAUDE.md + auto-memory | Periodic cleanup |
| `/agents` | Manage subagents | Set up "test-runner", "build-checker" subagents |
| `/rewind` (alias `/checkpoint`) | Roll back conversation + files | Claude went down a wrong path |
| `/plan` or **Shift+Tab** | Plan mode — propose before editing | Any non-trivial multi-file change |
| `--add-dir <path>` | Grant access to another directory this session | Cross-module/cross-repo work |
| `--worktree <name>` | Start an isolated parallel session on its own branch | Working on two things at once |
| `/resume` (alias `/continue`) | Reopen a previous session | Continue yesterday's work on EcgAnalysis |
| `/rename [name]` | Name current session | Before `/clear`, so `/resume` can find it |
| `/usage` | Plan/rate-limit status | If hitting throttling |
| `/doctor` | Diagnose install/config issues | If `claude` breaks again |

Type `/` alone to see the full live list (varies by version/plugins).

---

## 5. Effective prompting patterns

### Exploring an unfamiliar module
```
give me an overview of the EcgAnalysis module
explain how XmpStingray communicates with the hardware over AIDL
trace how ECG data flows from XmpStingray through EcgAnalysis to the UI
```
Start broad, then narrow. Use real names from the codebase (module names, class names)
— this is "domain language" and helps Claude search precisely instead of broadly.

### Fixing a bug
```
I'm seeing [paste the actual error/stack trace] when running [the command that triggers it]
suggest a few ways to fix this in [file]
update [file] to add the fix you suggested
```
Always give Claude the actual error text and the reproduction command — this avoids a
round of "let me search for what might be wrong."

### Referencing files directly with @
```
Explain the logic in @Monitor/src/main/java/.../SomeService.java
What's the structure of @EcgAnalysis/src/main
```
`@file` includes the full file content immediately (and pulls in that directory's
CLAUDE.md) — faster and more precise than "go find the file that does X."

### Refactoring — small, testable increments
```
find deprecated API usage in the Database module
refactor [class] to use [pattern], keep behavior identical
run the module's tests and fix any failures
```

### Working with screenshots/diagrams
Drag-and-drop or `Ctrl+V` an image (e.g. a UI mockup, an error dialog screenshot, an
architecture diagram) directly into the prompt. Useful for "why does this Activity look
wrong" or "implement this UI from this mockup."

---

## 6. Token-maxxing & cost-saving strategy

### 6.1 `/clear` between unrelated tasks — the biggest single win
Every message resends the whole conversation. Working on EcgAnalysis in the morning and
switching to the Config app's Mdm module in the afternoon without `/clear` means every
Mdm message drags along the entire EcgAnalysis conversation.

**Rule of thumb:** `/rename` → `/clear` whenever you switch module/repo/topic.

### 6.2 `/compact` mid-task, not `/clear`
Deep in a debugging session on the same module and context is filling up?
`/compact Focus on what's been changed so far and what's still failing` keeps the
useful state while dropping the verbose back-and-forth.

### 6.3 Choose the right model (`/model`)
- **Haiku 4.5** — mechanical tasks: renaming, formatting, simple find/replace across files
- **Sonnet 4.6** (default) — day-to-day: feature work, bug fixes, most LaTeX/paper editing
- **Opus 4.6/4.7/4.8** — hard reasoning: tricky AIDL/IPC bugs, architecture decisions,
  QLSTM/QGAS math for the patent

### 6.4 `/effort` — match reasoning depth to the task
Extended thinking tokens count toward your 64K output cap on Sonnet 4.6.
`/effort low` or `medium` for routine edits; `/effort high`/`max` for genuinely hard
debugging (e.g. an intermittent EventBus race condition) or math-heavy writing.

### 6.5 Delegate noisy work to subagents
"Run the full Gradle build and report only errors" or "search the codebase for all
usages of `OrmLiteSqliteOpenHelper`" — delegate these to a subagent so the verbose
build log / search results stay out of your main context, and only the summary returns.
Set up standing subagents with `/agents`:
- `build-checker` — runs `./gradlew build`/tests, reports only failures
- `code-search` — broad codebase searches, reports only relevant findings/locations

### 6.6 Plan mode for non-trivial changes
**Shift+Tab** before letting Claude touch files for anything multi-file — e.g. "add a
new config option that needs changes in Config, UI, and Database." Claude proposes an
approach first; you approve before any edits happen.

### 6.7 Block reads of build artifacts (see §3.2)
Generated `build/`, `.gradle/`, `.settings/` content is pure waste if Claude ever reads
into it — block it once per repo and forget about it.

### 6.8 Be specific
"Fix the database module" → broad scanning.
"In `Database/src/main/.../PatientDao.java`, the `getRecentReadings()` query returns
duplicates when the device reconnects — fix the query" → minimal exploration, direct fix.

---

## 7. Working on two things at once (worktrees)

If you need to fix a bug in Monitor while also doing exploratory work in EcgAnalysis,
run two isolated sessions on separate branches so the edits don't collide:

```bash
claude --worktree fix-monitor-crash
# in another terminal
claude --worktree ecg-algorithm-tuning
```

---

## 8. Quick "if X then Y" troubleshooting

| Symptom | Fix |
|---|---|
| `claude` not found after install | Open a **new** PowerShell window (PATH refresh) |
| AWS session expired mid-task | `/exit`, `aws sso login --profile ...`, relaunch `claude` |
| Context feels sluggish / huge | `/context` to inspect, then `/compact` or `/clear` |
| Claude went down the wrong path | `/rewind` to restore an earlier checkpoint |
| Want to check spend | `/cost` (session) or `/usage` (plan-level) |
| Switching modules/repos mid-session | `/rename` → `/clear` |
| AWS login browser tab loops repeatedly | Don't keep retrying — run `aws sso login --profile ...` manually once, then relaunch |
| Claude reading `build/`/`.gradle/` junk | Add `Read` deny rules per §3.2 |

---

## 9. Suggested first session

1. `cd` into `amd-C6-BTP-1000M-Monitor-App-master` (or Config-App).
2. Run `/init` — let Claude scan and draft a root `CLAUDE.md`.
3. Review/edit that CLAUDE.md, add the module breakdown and conventions from §3.1.
4. Add the build-artifact deny rules from §3.2.
5. Ask: `give me an overview of this codebase and how the modules fit together` —
   this both orients you and gives Claude a chance to validate/refine the CLAUDE.md.
6. `/rename` the session before you `/clear` for the day.

Repeat the same for the Config App repo separately.
