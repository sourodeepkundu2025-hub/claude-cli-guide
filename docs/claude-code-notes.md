# Claude Code (Bedrock) — Full Reference & Token-Optimization Notes

**Setup:** Developer workstation, AWS profile `<your-aws-sso-profile>`,
Claude Code v2.1.172, model `application-inference-profile/<your-inference-profile-id>` (Sonnet 4.6) on Amazon Bedrock, eu-west-1.

---

## 1. Daily startup routine

Every time you open a new terminal, do this **in order**:

```powershell
aws sso login --profile <your-aws-sso-profile>
$env:AWS_PROFILE = "<your-aws-sso-profile>"
cd C:\path\to\your\project   # e.g. QML-AURA, backend services, CLI tools repo
claude
```

Why `cd` first matters: Claude Code loads project context (CLAUDE.md, `.claude/` config,
git status) from your **current working directory**. Launching from your home folder
means none of that loads, and you waste tokens re-explaining your project every session.

SSO sessions on AWS typically last several hours — you usually don't need to re-login
for every terminal, just every few hours or after a reboot.

---

## 2. Token limits on Bedrock (your actual numbers)

| Model | Bedrock Model ID | Context Window | Max Output |
|---|---|---|---|
| Claude Opus 4.8 | `anthropic.claude-opus-4-8` | 1M tokens | 128K tokens |
| Claude Opus 4.7 | `anthropic.claude-opus-4-7` | 1M tokens | 128K tokens |
| Claude Opus 4.6 | `anthropic.claude-opus-4-6` | 1M tokens | 128K tokens |
| **Claude Sonnet 4.6** (yours) | `anthropic.claude-sonnet-4-6` | 1M tokens | 64K tokens |
| Claude Haiku 4.5 | `anthropic.claude-haiku-4-5-20251001` | 200K tokens | 64K tokens |

Notes specific to Bedrock:
- The 1M context window is enabled automatically when a 1M-capable model variant is selected — you don't need to do anything extra for your large LaTeX files.
- Anthropic-hosted server tools (web search, code execution) are **not** available on Bedrock — only local tool use via Claude Code's own tools (Read/Write/Bash/etc.).
- Managed Agent Teams aren't supported on Bedrock; stick to subagents (still fully supported).

---

## 3. Essential commands cheat sheet

These are the ~10 you'll use 90% of the time:

| Command | What it does | When to use it |
|---|---|---|
| `/clear` (alias `/new`) | Wipes conversation history, frees context | Switching between unrelated tasks (e.g., done with paper edits, starting backend code) |
| `/compact [instructions]` | Summarizes the conversation so far instead of wiping it | Long session getting heavy but you want to keep working on the *same* task |
| `/context` | Visual breakdown of what's eating your context window | Run this when things feel sluggish or before a big task |
| `/cost` | Shows token usage / $ cost for this session | Check periodically to track spend |
| `/model` | Switch model (Sonnet ↔ Opus ↔ Haiku) or adjust effort | Drop to Haiku for trivial tasks, Opus for hard architecture/proof work |
| `/effort [low\|medium\|high\|max]` | Adjust reasoning depth | `low`/`medium` for routine edits, `high`/`max` for hard derivations (e.g. QAOA proofs) |
| `/init` | Generates a `CLAUDE.md` for the current project by scanning it | Run **once** per project, first thing |
| `/memory` | View/edit CLAUDE.md and auto-memory entries | Periodically clean up accumulated memory |
| `/agents` | Manage subagents | Set up a "latex-editor" or "literature-search" subagent |
| `/rewind` (alias `/checkpoint`) | Roll back conversation + files to an earlier point | Claude went down a wrong path — undo instead of arguing |
| `/plan` or Shift+Tab | Enter plan mode (Claude proposes approach before touching files) | Any non-trivial multi-file task |
| `/resume` (alias `/continue`) | Reopen a previous session | Come back to yesterday's manuscript editing session |
| `/rename [name]` | Name the current session | Do this before `/clear` so you can find it again later |
| `/usage` | Plan/rate-limit status | If you start hitting throttling |
| `/doctor` | Diagnose install/config issues | If something breaks again like today |

Type `/` alone in Claude Code to see the **full live list** — it varies slightly by version/plugins.

---

## 4. Token-maxxing & cost-saving strategy (the important part)

### 4.1 The single biggest win: `/clear` between unrelated tasks
Every message in a session re-sends the *entire* conversation history. If you spend the
morning on LaTeX paper edits then switch to backend Python code without clearing, every
backend message is dragging along your entire LaTeX conversation — burning tokens on
every single turn for no benefit.

**Rule of thumb:** `/rename` → `/clear` whenever you switch projects/topics, even within the same terminal session.

### 4.2 Use `/compact` mid-task, not `/clear`
If you're 2 hours into editing the same research paper and context is getting full,
`/compact Focus on the current LaTeX structure, figures, and remaining edit list`
keeps the important state (what's been changed, what's left) while dropping the
blow-by-blow history.

### 4.3 Set up a CLAUDE.md per project (do this NOW, run `/init`)
This is loaded once at session start instead of you re-explaining your project every time.
Keep it under ~200 lines — long instructions belong in **skills**, not CLAUDE.md, since
skills only load when actually invoked.

A good CLAUDE.md for your LaTeX paper repo might look like:

```markdown
# Research Manuscript

## Context
IEEE dual-column LaTeX paper on hybrid quantum-classical scheduling
(QUBO, QAOA, quantum annealing, VQC, ReAct multi-agent coordination on NISQ hardware).

## Conventions
- Preserve all figures, equations (eq:*), and algorithm environments exactly — only
  edit prose around them.
- Target tone: humanized, no em-dashes, no "delve"/"leverage"/AI-sounding phrasing.
- Citation style: IEEEtran, numeric.

## Current focus
Rewriting prose sections to be shorter and more natural while keeping all
technical content (TikZ diagrams, 35+ citations, algorithm blocks) intact.

## Compact instructions
When compacting, preserve: list of sections already rewritten, list of sections
remaining, and any open TODOs. Don't preserve full diff history.
```

For Backend & CLI Python Services (code projects), a CLAUDE.md should instead cover: build/test
commands, directory layout, coding conventions, and anything Claude would otherwise
spend tokens discovering by exploring the repo.

### 4.4 Choose the right model for the task (`/model`)
- **Haiku 4.5** — quick mechanical tasks: formatting fixes, simple find/replace across
  many files, generating boilerplate README sections.
- **Sonnet 4.6** (your default) — everything day-to-day: LaTeX rewriting, code edits,
  README generation, most paper work.
- **Opus 4.6/4.7/4.8** — reserve for genuinely hard reasoning: deriving new QAOA proofs,
  architecting a new system specification, debugging a gnarly multi-file issue.

Switching is instant: `/model opus` or just `/model` to pick interactively.

### 4.5 Adjust `/effort` for the task
Extended thinking is on by default and its tokens count as **output tokens** (which on
Sonnet 4.6 caps at 64K). For routine LaTeX prose edits, `/effort medium` or even `low`
saves a meaningful chunk of tokens with no quality loss. Save `high`/`max` for things
like working through complex mathematical derivations.

### 4.6 Delegate noisy work to subagents
If you ask Claude to "search the literature for domain benchmark papers" or "run
the full test suite and report results," that verbose output (search results, full test
logs) goes into a **subagent's** context, not your main conversation — only a summary
comes back. Use `/agents` to set up a couple of standing subagents:
- `lit-search` — literature/reference gathering for papers
- `latex-build` — compiling the LaTeX and reporting only errors/warnings

### 4.7 Plan mode for anything multi-step
Press **Shift+Tab** (or `/plan <description>`) before letting Claude touch files on a
non-trivial task (e.g., "restructure the technical specification to match the reference template").
Claude explores and proposes a plan first — you approve before any edits happen,
preventing expensive wrong-direction rework.

### 4.8 Be specific in prompts
"Improve this section" → broad scanning, lots of file reads.
"Rewrite section 3.2 (Hybrid QAOA Scheduler) to be ~30% shorter, keep Algorithm 2 and
Figure 4 untouched, remove em-dashes" → minimal exploration, direct edit.

### 4.9 Background bash + status line
For long LaTeX compile loops, run `pdflatex` etc. with the `!` shell-mode prefix or as a
background task (`/tasks` to check on it) instead of waiting in the foreground — this
doesn't directly save tokens but keeps your session responsive.

You can also add a status line (`/statusline`) showing live context-window usage so you
always know when you're approaching the point where you should `/compact` or `/clear`.

---

## 5. Recommended workflow for your specific projects

**Academic LaTeX Manuscripts (LaTeX papers):**
1. `cd` into the repo, `claude`, `/init` once if no CLAUDE.md exists yet.
2. `/plan` → describe the section/edit pass you want.
3. Work section-by-section; after each major section, `/compact` with focused
   instructions rather than letting context balloon.
4. `/rename` the session (e.g. "manuscript-sec3-rewrite") before `/clear`-ing for the day,
   so you can `/resume` it tomorrow.

**Technical specification drafting:**
- Keep the reference patent template as a file in the project; reference it explicitly
  ("match formatting in `reference_template.tex`") rather than describing it from memory —
  cheaper and more accurate.
- Use `/effort high` for the technical claims sections (core algorithmic sections),
  `/effort medium` for boilerplate legal sections.

**Backend & CLI Python Services (code):**
- A CLAUDE.md with build/run/test commands pays for itself almost immediately.
- Use a subagent for "run tests and summarize failures" so test output noise doesn't
  pollute your main coding context.

---

## 6. Bedrock-specific gotchas (for next time something breaks)

- `/login` and `/logout` are **disabled** on Bedrock — auth is entirely via AWS
  credentials/SSO. If you see auth errors, it's an AWS SSO problem, not a Claude Code one.
- If you ever get "on-demand throughput isn't supported," it means you're pointing at a
  raw foundation model ID instead of the inference profile ARN — your current setup
  already uses the correct `application-inference-profile` ARN, so this shouldn't hit you.
- If browser tabs for AWS login start spawning repeatedly/looping, **don't** keep
  re-running things — manually run `aws sso login --profile <name>` once and that's it
  (this matches the loop you hit earlier today).
- `claude --version` to check version; `/release-notes` inside Claude Code to see what's
  new.
- `/doctor` diagnoses install/config issues if `claude` ever stops launching again.

---

## 7. Quick "if X then Y" troubleshooting

| Symptom | Fix |
|---|---|
| `claude` not found | New PowerShell window needed after npm install (PATH refresh) |
| AWS session expired mid-task | `/exit`, then `aws sso login --profile ...`, relaunch `claude` |
| Context feels sluggish / huge | `/context` to inspect, then `/compact` or `/clear` |
| Claude went down wrong path | `/rewind` to restore an earlier checkpoint |
| Want to check spend | `/cost` (session) or `/usage` (plan-level) |
| Switching projects mid-session | `/rename` → `/clear` |
