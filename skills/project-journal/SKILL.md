---
name: project-journal
description: Keeps a running, interview-ready build journal (one Markdown file) while an AI agent builds a project - records the steps taken, the decisions and why, and especially the hard problems (what failed, root cause, fix, lesson). Use this whenever you start or continue building, scaffolding, refactoring or debugging a project, and whenever the user mentions a project journal, build log, dev log, changelog of decisions, "document what you did", "explain this project to me", portfolio, resume project, or preparing for an interview about a project - even if they never name this skill. Works in Claude Code, Codex, Cursor, Gemini CLI and any agent that can read and write files.
---

# Project Journal

Maintain one file, `docs/PROJECT_JOURNAL.md`, that lets the user understand the project they just built and explain it confidently in an interview. The user may not have written most of the code, so this file is their memory of *what was done, why, and what was hard*.

Two things matter most: a clean timeline of steps, and an honest record of the hard problems. Everything else serves those two.

## Rules that keep the journal trustworthy

- **Only record what actually happened.** Never invent attempts, errors or outcomes. An interviewer will probe, and an invented story collapses. If you are unsure of a detail, write "unverified".
- **Never write secrets.** No API keys, tokens, passwords or private URLs. Describe them ("the Stripe secret key") instead.
- **Append-only for Timeline and Problems.** Never rewrite or reorder old entries; correct one with a new dated note under it. Only the Snapshot and Interview Prep sections are rewritten.
- **Plain language, short entries.** Write so someone who skipped the build can follow. No filler.
- **Write when it happens**, not at the end. Context is lost between sessions; a journal reconstructed later is guesswork.

## Workflow

1. **Start of every session:** if `docs/PROJECT_JOURNAL.md` exists, read it and continue from the last entry (and pick up the next S-/P- number). If not, create it from the template below, filling the project name and one-line goal from the user's request. Do not ask questions first; infer and fix later.
2. **While building:** add a Timeline entry after each meaningful milestone (a feature working, a dependency or architecture decision, a config or deploy step, a refactor). Not every command or file edit.
3. **When a hard problem is solved:** add a Problems entry immediately, while the details are fresh. See "What counts as a hard problem".
4. **Wrap-up** (user says done / "wrap up" / asks for interview prep, or the main goal is reached): rewrite Snapshot and Interview Prep from the journal. Ground every answer in entries already logged.
5. **Persistence across agents:** if the repo has `CLAUDE.md`, `AGENTS.md` or similar and lacks a journal line, offer to add: `Keep docs/PROJECT_JOURNAL.md updated per the project-journal skill.` Do not edit those files unasked.

## What counts as a hard problem

Log it if at least one is true; skip typos and one-shot fixes, since padding buries the real stories.

- Two or more attempts failed before it worked
- The root cause was not what the symptom suggested
- You had to read docs, source code, or search to find the answer
- The fix is non-obvious or counterintuitive
- A version, environment or dependency conflict cost real time
- A design choice had real alternatives with real trade-offs

Rate each one **Medium** or **Hard** so the user knows which to lead with in an interview.

## Template

Create the file with exactly this structure:

```markdown
# Project Journal: <project name>

> Goal: <one line>
> Started: <YYYY-MM-DD> · Agent(s): <e.g. Claude Code> · Stack: <filled as it becomes known>

## Snapshot
_Rewritten at wrap-up. While building: one or two lines on current state._

## Timeline
<!-- append-only -->

### S-001 · <YYYY-MM-DD> · <short title>
- **What:** <what was done, concretely>
- **Why:** <the reason; name the alternative rejected, if any>
- **Files/commands:** <key paths or commands>
- **Verified by:** <test, run, or observation that showed it worked>

## Problems & Solutions
<!-- append-only -->

### P-001 · <short title> · Medium|Hard
- **Symptom:** <the exact error or behaviour>
- **Context:** <where it appeared; related steps, e.g. S-004>
- **Investigation:** <what was tried, in order, including what failed and why>
- **Root cause:** <the real reason>
- **Fix:** <what changed>
- **Why it works:** <one or two sentences of understanding>
- **Lesson:** <how to avoid or spot it next time>
- **Say it in an interview:** <STAR in 3 lines: situation, what I did, result>

## Interview Prep
_Written at wrap-up._
```

## Wrap-up content

When rewriting Snapshot and Interview Prep, include:

- **Snapshot:** what the project does, architecture in a few lines, tech stack, current status, known limitations
- **30-second pitch** and **2-minute walkthrough** (problem, approach, result)
- **Key decisions table:** choice | why | alternative | trade-off, drawn from Timeline
- **Top 3 to 5 problem stories**, ranked by difficulty, each condensed from its P- entry
- **What I'd do differently / what's unfinished:** honest gaps, so the user is not caught off guard
- **Likely questions and answers:** 8 to 10 (why this stack, hardest bug, how it scales, how it is tested, what you would change), each answered from logged facts only and referencing S-/P- ids

If the journal lacks material for a question, say so in the answer instead of filling the gap.

## Example problem entry

```markdown
### P-003 · CORS blocked the frontend in production only · Medium
- **Symptom:** Browser console: "No 'Access-Control-Allow-Origin' header" on /api/login, but fine locally.
- **Context:** First deploy, after S-007 (Vercel + Render split).
- **Investigation:** Added `*` origin (still failed with cookies). Checked Render logs: request arrived, response lacked header. Found the proxy stripped it on 401 preflight.
- **Root cause:** Credentials mode forbids `*`, and preflight OPTIONS hit auth middleware before the CORS middleware.
- **Fix:** Explicit origin from env var, CORS middleware moved above auth.
- **Why it works:** Preflight now answers before auth runs, with an origin the browser accepts alongside cookies.
- **Lesson:** Middleware order is behaviour; test cross-origin early, not at deploy.
- **Say it in an interview:** Login worked locally but failed once deployed. I traced it to preflight requests being rejected by auth middleware before CORS ran. Reordering middleware and pinning the origin fixed it, and I now test cross-origin in staging.
```
