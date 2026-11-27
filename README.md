<!--
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo.png" width="220" alt="Project Journal, the engineer with the notebook">
  </picture>
</p>
-->

<h1 align="center">Project Journal</h1>

<p align="center">
  <em>The AI built it. You have to explain it.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/YOUR_GITHUB_USERNAME/project-journal?style=flat-square&color=111111&label=stars" alt="Stars">
  <img src="https://img.shields.io/github/v/release/YOUR_GITHUB_USERNAME/project-journal?style=flat-square&color=111111&label=release" alt="Release">
  <img src="https://img.shields.io/badge/works%20with-any%20SKILL.md%20agent-111111?style=flat-square" alt="Works with any SKILL.md agent">
  <img src="https://img.shields.io/badge/output-one%20Markdown%20file-111111?style=flat-square" alt="Output: one Markdown file">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

---

An agent skill that keeps a running, interview-ready build journal while an AI agent builds your project.

While the agent builds, it keeps one file, `docs/PROJECT_JOURNAL.md`: the steps it took, why it took them, and the hard problems it had to solve. When the interviewer says "tell me about this project," you are not guessing.

## What you get

One Markdown file with four parts:

| Section | What's in it |
|---|---|
| **Snapshot** | What the project does, architecture, stack, status, known limits |
| **Timeline** | Every milestone: what was done, why, which files, how it was verified |
| **Problems & Solutions** | The hard ones: symptom, what failed, root cause, fix, lesson |
| **Interview Prep** | 30-second pitch, 2-minute walkthrough, decisions and trade-offs, likely questions |

Timeline and Problems are written as the work happens. Snapshot and Interview Prep are written at wrap-up, from what is already logged.

## Before / after

**Without it.** Three weeks later:

> **Interviewer:** What was the hardest bug?
> **You:** Uh. There was something with the deploy. I think it was config?

**With it.** Same question, you open `P-003`:

> **You:** Login worked locally but failed once deployed. The browser blocked the response. I traced it to preflight requests being rejected by the auth middleware before CORS ran. Reordering the middleware and pinning the origin fixed it. Now I test cross-origin early.

That answer was written the day it happened, by the agent that fixed it.

## A problem entry

```markdown
### P-003 · CORS blocked the frontend in production only · Medium
- **Symptom:** "No 'Access-Control-Allow-Origin' header" on /api/login, fine locally.
- **Context:** First deploy, during S-003.
- **Investigation:** Set origin to `*`: still failed with cookies. Render logs showed the
  request arrived but the response lacked the header. Preflight hit auth first.
- **Root cause:** Credentials mode forbids `*`, and auth ran before CORS.
- **Fix:** Explicit origin from an env var, CORS middleware moved above auth.
- **Why it works:** Preflight now answers before auth, with an origin the browser accepts.
- **Lesson:** Middleware order is behaviour. Test cross-origin early.
- **Say it in an interview:** (three lines, STAR)
```

Full sample: [examples/PROJECT_JOURNAL.example.md](examples/PROJECT_JOURNAL.example.md).

## How it works

```
session starts ──► read the journal, continue from the last entry
       │
milestone reached ──► add a Timeline entry (S-004)
       │
hard problem solved ──► add a Problems entry (P-002), while it's fresh
       │
"wrap up" ──► write Snapshot + Interview Prep from the log
```

**What counts as a hard problem.** One of these has to be true, or it does not get an entry:

- two or more attempts failed first
- the root cause was not what the symptom suggested
- the answer needed docs, source code, or a search
- the fix is non-obvious
- a version or environment conflict cost real time
- a design choice had real alternatives

Typos and one-shot fixes stay out. A journal full of noise hides the stories you need.

Each problem is rated **Medium** or **Hard**, so you know which to lead with.

## The rules

- **Only what actually happened.** The agent never invents attempts, errors, or outcomes. An interviewer will probe; an invented story collapses. Unsure details are marked "unverified".
- **No secrets.** API keys, tokens and passwords are described, never written.
- **Append-only history.** Old entries are corrected with a new dated note, never rewritten.
- **Written when it happens.** A journal reconstructed at the end is guesswork.

## Install

**Claude Code**, as two separate prompts:

```
/plugin marketplace add YOUR_GITHUB_USERNAME/project-journal
```
```
/plugin install project-journal@project-journal-marketplace
```

**Claude.ai:** zip the `skills/project-journal` folder and upload it under Settings, Skills.

**Claude Code, manual:** copy `skills/project-journal/` into `~/.claude/skills/` or your project's `.claude/skills/`.

**Codex, Cursor, Gemini CLI and other agents:** copy `skills/project-journal/` into your agent's skills folder, for example `~/.codex/skills/`. Check your agent's docs for the exact path. No skills support? Paste [`skills/project-journal/SKILL.md`](skills/project-journal/SKILL.md) into your `AGENTS.md` or rules file.

Want it to survive new sessions? Add one line to your `CLAUDE.md` or `AGENTS.md`:

```
Keep docs/PROJECT_JOURNAL.md updated per the project-journal skill.
```

## What to say

There are no commands to learn. It triggers on its own while you build, and on plain language:

| Say | What happens |
|---|---|
| *(just start building)* | Journal is created and kept up to date |
| "Log that problem" | A Problems entry is written now |
| "Keep a build log" / "document what you did" | Journal starts on an existing project |
| "Wrap up the journal" | Snapshot and Interview Prep are written |
| "Prepare me for an interview about this project" | Same, with questions answered from the log |
| "Explain this project to me" | Walkthrough built from the journal |

## FAQ

**Does it need a config file?**
No. It is one `SKILL.md`.

**Will it log every command?**
No. Milestones and hard problems. Everything else is in git.

**What if the journal has no answer to an interview question?**
It says so. A gap you know about beats a story you invented.

**Can I edit the journal myself?**
Please do. It's your Markdown file. The agent adds to it; it does not fight you.

**Is it only for interviews?**
No. It also gets you back into a project after a month away, and onboards the next person.

**Why does it care so much about honesty?**
He has seen what happens when the story does not match the code.

## License

[MIT](LICENSE).

## Star History

<a href="https://www.star-history.com/YOUR_GITHUB_USERNAME/project-journal#history">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=YOUR_GITHUB_USERNAME/project-journal&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=YOUR_GITHUB_USERNAME/project-journal&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=YOUR_GITHUB_USERNAME/project-journal&type=Date" />
 </picture>
</a>
