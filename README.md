# vibe-break

**An Agent Skill that keeps AI coding sessions grounded.** It stops hallucination cascades, blocks blind copy-pastes between agents, locks the agent onto your real tech stack, routes library questions to live docs, and calls a timeout when you're stuck in a debugging loop.

Written for any [Agent Skills](https://agentskills.io)-compatible tool (Claude Code, Codex, Cursor, OpenCode, Hermes Agent, OpenClaw and others). **Tested so far:** Claude Code (every release, Opus and Sonnet in real headless sessions) and Codex (real-project use). Other tools read the same `SKILL.md` format but haven't been tested yet; reports are welcome.

## Install

**This project only** (run inside the project folder):

```bash
npx skills add martincasthn/vibe-break
```

**All your projects** (global, user-level):

```bash
npx skills add martincasthn/vibe-break -g
```

Short form: `npx skills i martincasthn/vibe-break`. To uninstall: `npx skills remove vibe-break` (add `-g` for a global install).

**After upgrading, start a new session.** A session that is already running keeps the skill text it loaded when it started, so new rules only apply in new sessions. Existing decision logs are upgraded automatically the next time the agent appends to them.

### Project modes

A global install doesn't force software rules onto every project. On the first run the agent picks a mode:

- **Full mode:** software projects (apps, services, scripts, infrastructure). Every rule applies.
- **Light mode:** video, writing, design, research and other non-software work. Only the human rules apply: no fluff, loop and burnout care, the copy-paste guard, verify before "done" (for example, actually checking the render), options mean stop, and clean git.

To override it for one project, add a line to that project's `AGENTS.md` or `CLAUDE.md`:

```text
vibe-break: light
vibe-break: off
```

**Manual install:** copy `skills/vibe-break/` into your agent's skills folder.

| Tool | Global path |
|------|-------------|
| Claude Code | `~/.claude/skills/vibe-break/` |
| Cursor | `~/.cursor/skills/vibe-break/` |
| Shared (`.agents`): Codex, OpenClaw and others | `~/.agents/skills/vibe-break/` |
| OpenClaw (its own folder) | `~/.openclaw/skills/vibe-break/` |
| Hermes Agent | `~/.hermes/skills/<category>/vibe-break/` |

For a single project, use `.claude/skills/vibe-break/` (or your tool's equivalent) inside the repo instead.

**One copy for several tools:** OpenClaw reads `~/.agents/skills/` by default. Hermes Agent can read it too if you add it to its config (`skills:` → `external_dirs:` → `- ~/.agents/skills`). Paths come from each tool's docs ([Hermes](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills), [OpenClaw](https://docs.openclaw.ai/tools/skills)); neither has been tested with vibe-break yet.

**Autonomous and unattended agents** (Hermes, OpenClaw, scheduled or CI runs): there is often nobody to answer "proceed?". vibe-break never treats silence as a yes. It holds destructive steps, finishes the safe part, and ends with a list of what it held for a person to approve.

## The problem → the fix

| Problem | What vibe-break does |
|---------|----------------------|
| **Hallucination cascades.** One agent invents an API, the next builds on it, and three files later nothing runs. | Checks every pasted path, function and API against the actual codebase before using it. |
| **Blind cross-agent copy-paste.** You paste a wall of output from another AI and the agent applies it as-is. | Stops with *"No — let's pause on this paste,"* flags conflicts with your stack, and asks what you were actually trying to do. |
| **Stack drift.** You ask for a fix in your Python app and get a React + TypeScript rewrite. | Reads your manifests and `AGENTS.md`, then only suggests tools the project already uses unless you ask. |
| **Stale library syntax.** The agent writes code against an API that changed two versions ago. | Pulls current docs first (Context7 or another docs skill) and tells you in one line which check ran. |
| **Lost "why".** Git shows what changed, not why you reverted the auth refactor at 2 a.m. | Keeps a short `DECISION_LOG.md` with the human context behind each change. |
| **Debugging loops and burnout.** The same bug gets "fixed" five times in an hour. | After 3 attempts it stops coding and asks diagnostic questions. After 4+, it suggests a break, a fresh chat, or one tiny isolated step. |
| **"I'm fried, but I can't stop."** It's 9 a.m. and your shift ends at 5 p.m., so "take a break" doesn't help. | A Recovery Protocol: restate the goal, check git history, check the docs, audit any pasted output, verify against live docs and the web, then take one small verified step. |
| **"I'm done. Do whatever you want."** A frustrated one-liner that an agent reads as permission to rewrite everything. | It stops, rebuilds the state itself from git and the log (what changed, what was tested, what failed), asks at most two yes/no questions, and offers one small safe step. Users who always write briefly are not treated as being in crisis. |
| **Not knowing what's already installed.** Useful skills and tools sit unused, and every scan burns the expensive model. | The first-run audit lists the skills and tools that matter, suggests at most two, and can suggest a cheaper model for read-only work if your setup has one. |
| **The forgotten first bug.** You report bug A, then bug B, and the fix covers only B. A quietly disappears. | Every reported issue is tracked as A, B, C… and the list is restated when a new one arrives. Each fix says which items it covers, and the work isn't "done" until every item is closed. |
| **Onboarding that eats your context.** The "quick look" reads every script, reads some twice, and searches your whole drive. | The audit has a budget: skim only, stay in the project, never re-read. Big projects go to a scout subagent (on a cheaper model if you use one), and its summary is spot-checked before anyone acts on it. |
| **"Done!" that was never checked.** The agent says "production ready" while core flows still fail. | Every change is reported as *written*, *verified* (with the real check output) or *live*. Exit code 0 isn't proof, and the agent checks before asking you to test. |
| **Agents acting before you decide.** It lists three options, then applies option 1. It force-pushes or drops a database as a "routine step." | Options mean stop. Destructive steps (data, git history, `.env`, volumes) need your explicit yes, after a plain-language list of what will be lost. |
| **Status docs that contradict each other.** Five files list different versions, and nobody knows which one is current. | One live status file, dated docs with "superseded by" notes, and code plus the newest log win over stale docs. |
| **Secrets leaking into notes.** Tokens and passwords get pasted into session summaries. | Docs name the environment variable, never the value. Secrets it finds are flagged for rotation. |
| **Debugging a server that isn't running.** Stale caches, old IPs, the wrong build. | Checks the process, host, build, cache and env file first, and hits the endpoint itself. |
| **Big-bang sessions.** Six objectives at once, and a middleware file that was never wired in. | One change, one check, then the next. New modules must actually be imported and used. Handoffs say what's done, half-done and untouched. |
| **DevOps scripts that "succeed" but didn't.** A Paramiko command exit code nobody read, a CRLF bash script that dies with `bad interpreter`, a missing `rsync` slash, a password hard-coded into `deploy.ps1`. | Real exit codes are checked (`recv_exit_status()`, `$LASTEXITCODE`, `set -euo pipefail`), line endings are fixed per script type, and keys are referenced by path. If a prompt blocks the agent, it writes a local script that reads secrets from environment variables, never values. |
| **Surprise "rotate everything."** One change suddenly means new keys, tokens and passwords everywhere. | The agent names exactly which credentials are affected, says it doesn't have to happen right now, and walks you through one credential at a time when you're ready. |
| **Windows encoding accidents.** A shell rewrite breaks UTF-8, or a 4,000-line phantom line-ending diff appears. | Edits go through the editor tool, diff size is checked, and `.gitattributes` / `.editorconfig` are suggested. |
| **AI co-authors in your history.** Agents add `Co-Authored-By` trailers and "Generated with" footers to your commits. | Keeps git metadata clean: no AI trailers or footers, and no changes to your `user.name` / `user.email` unless you ask. |
| **Filler and fake apologies.** "Certainly! I'm so sorry for the confusion…" | No fluff. It confirms a 2–3 bullet plan before writing code. |

## How it works

0. **Every session:** the first reply starts with one status line, such as `vibe-break: full mode · log: .vibe-break/DECISION_LOG.md`, so you can see the skill is active.
1. **First run:** no `DECISION_LOG.md` yet, so the agent audits the workspace and reports a 5-line status: project type and mode (with the detected stack), docs/PRD, structure, useful skills and tools, and what you want to do. If your first message is already a task, the status shrinks to two or three lines and the agent gets on with the task. After the first finished change, it creates `.vibe-break/DECISION_LOG.md` automatically and tells you in one line. It never creates `AGENTS.md` without asking.
2. **Returning sessions:** the agent finds the existing log and only ever appends to it. It reads `AGENTS.md`, the log's **Current state** block and recent entries, and the latest changelog entry or git history to restore context, spot loops and pick up open items. Ask "why did we decide X?" and it searches the log and answers with the entry's date.
3. **During work:** the copy-paste guard, docs routing and loop detection run as needed. Detailed checklists in `references/` (environment check, remote commands and scripts, docs hygiene, slices and handoff, Windows edits, log format) load only when the situation calls for them, which keeps the always-loaded core small and cheap on tokens.
4. **After each change:** the agent appends a short log entry and keeps a small **Current state** block at the top up to date. A log looks like this:

```markdown
# Decision Log

<!-- vibe-break log rules (keep this comment)
- Before adding an entry, re-read this comment and Current state.
- Add entries at the END. Never rewrite, reorder or delete older entries.
- ...
-->

## Current state
- **Key decisions:** Vite + React, SQLite for storage, guest play first
- **Project rules:** no commit without OK
- **Open items:** confirm rounding rule with accounting
- **Updated:** 2026-11-24 15:40

## [2026-11-24 15:40] - Fix invoice PDF totals
- **Area / Tag:** billing-pdf
- **Change:** Rounded line totals before summing instead of after.
- **Why / Context:** Third attempt today; user tired and on a deadline. The earlier fix came from another agent's paste that assumed a different currency library.
- **Status:** verified (unit tests 18/18), not deployed
- **Open Questions / Next:** Confirm rounding rule with accounting.
```

The short rules comment at the top is there on purpose. In long sessions, agents forget instructions from the start of the chat, but they always read the log before adding to it, so the format survives without you having to start a new chat. Commits get their own entry with the hash, and when you say you're tired or taking a break, you get a short handoff: done, half-done, log, git.

Three unresolved entries with the same tag tell the agent it's in a loop. When the log gets long, ask the agent to "archive the decision log": older entries move to `.vibe-break/archive/`, the last 10 stay, and nothing is deleted.

Trivial edits (a typo, a rename, formatting) skip the plan-and-confirm step, so the skill stays out of your way on small things. To turn it off for the rest of a session, say "vibe-break off".

## Keeping context cheap

vibe-break itself is small: about 3K tokens of core rules, with checklists loaded only when needed. Onboarding is where context usually goes, so the audit has a budget:

- **It skims.** A top-level listing, manifests and the main docs. No source files, no searching outside the project, and no reading the same file twice.
- **Scouts for big projects.** When subagents are available, a scout subagent does the scan (on a cheaper model if your setup has one) and returns a summary with file paths. The main agent spot-checks the claims that matter before acting, because small or older models summarize loosely.
- **Model roles are yours:** vibe-break doesn't require any split or any vendor. Set roles in `AGENTS.md` or `CLAUDE.md` and it follows them for the whole session: a cheap model scouts, a mid-tier one edits and the top one plans; one model for everything; or a mix of vendors (Anthropic, OpenAI, open-weight models and others). With no roles set, it works with whatever model you run and doesn't invent a setup.

Much of each session's cost isn't vibe-break at all. It's everything installed in your agent. In Claude Code, for example:

- Every installed skill puts its description in context in **every** session, global and project skills alike. The full skill loads only when used.
- Every enabled plugin and MCP server adds its tools and instructions too.
- To keep a plugin out of one project, set it to `false` under `enabledPlugins` in that project's `.claude/settings.local.json`, or use `claude plugin disable`. Skills you only run by hand can use `disable-model-invocation: true` so their description stays out of context.

## Auto-trigger (optional)

To load the skill at the start of every session, add a line like this to your global `AGENTS.md`, `CLAUDE.md` or rules file:

> At the start of every project session, and whenever I paste large output from another AI agent, repeat a fix 3+ times, seem frustrated, or suddenly send short "I'm done, just fix it" messages, load and follow the `vibe-break` skill (it picks full or light mode by project type).

## Privacy

The decision log is a plain file on your computer, `.vibe-break/DECISION_LOG.md`. You can open, edit or delete it at any time. It holds personal working notes, so it is private by default: when the agent creates it, it adds `.vibe-break/` to the project's `.gitignore` and tells you.

**You choose when you install.** To keep logs private everywhere, do nothing. To choose something else, add one line on its own: in your global `AGENTS.md`, `CLAUDE.md` or rules file for every project, or in a project's `AGENTS.md` or `CLAUDE.md` for that project only. The project's line wins.

| Line | What happens |
|---|---|
| nothing, or `vibe-break: private-log` | The log is kept, and stays out of git. |
| `vibe-break: track-log` | The log is kept in git, so your team sees it. Before the first commit, the agent lists anything you may not want to share and waits for your yes. |
| `vibe-break: no-log` | No log at all. |

Logs created before v1.5.4 use their own `.vibe-break/.gitignore` instead. They stay private and need no change.

Older logs at the project root or in `.agent/` are still found and used. If you keep one there, ignore it yourself:

```gitignore
DECISION_LOG.md
.agent/DECISION_LOG.md
```

## About me (and why this exists)

I'm not an AI engineer, and I wouldn't call myself an expert coder. I spent about nine years in print design and production, then taught myself automation and software from 2022 on. Today I build automations, internal tools and web apps from Honduras.

I didn't build vibe-break from theory. Over many projects I fell, many times: agents that said "done" when nothing worked, fixes pasted from one AI into another, the same bug "solved" five times in an afternoon, and billions of tokens burned across multiple agents. Along the way I kept private notes of every changelog, failure and late night. This skill is those notes turned into rules, so the next person (and the next agent) doesn't have to learn them the hard way.

I hope you find it useful. Issues and pull requests are welcome, especially stories of where it helped or got in your way.

**Martín Castellanos** · [martincast.site](https://martincast.site/) · [LinkedIn](https://www.linkedin.com/in/martin-castellanos-a1bb58144/)

## License

[MIT](LICENSE) © Martín Castellanos
