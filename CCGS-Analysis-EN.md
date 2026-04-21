# Claude Code Game Studios — Analysis & Setup Guide

> A walkthrough of the forked `Claude-Code-Game-Studios` template: what it is,
> what it can do with Unity, what it cannot do, and what you need to actually
> run it.

**Repo analyzed:** `Donchitos/Claude-Code-Game-Studios` (v1.0.0-beta)
**Date:** 2026-04-21

---

## Table of Contents

1. [Question 1 — How does this work, Unity support, required setup?](#question-1)
2. [Answer 1](#answer-1)
   - [What this repo is](#what-this-repo-is)
   - [How it works](#how-it-works)
   - [What it can do with Unity](#what-it-can-do-with-unity)
   - [What it cannot do](#what-it-cannot-do)
   - [Required setup](#required-setup)
3. [Question 2 — Can I use Cursor instead of Claude Code?](#question-2)
4. [Answer 2](#answer-2)
   - [What breaks in Cursor](#what-breaks-in-cursor)
   - [Your options](#your-options)
   - [Straight recommendation](#straight-recommendation)

---

## Question 1

> I've forked this public repo. Please go through all files and details, tell me
> how this works, what it can do with Unity, and what it cannot do. Also what
> setup is required — meaning Claude subscription, or Claude API, or Cursor
> subscription?

---

## Answer 1

### What this repo is

**Claude Code Game Studios (CCGS)** is a *template repository* — it contains no
game code. What it ships is a pre-built "studio" configuration for Anthropic's
**Claude Code** CLI:

- **49** specialized subagents
- **72** slash commands (skills)
- **12** lifecycle hooks
- **11** path-scoped coding rules
- **39** document templates

You clone it, open Claude Code inside it, and instead of talking to one generic
assistant you get a coordinated team that follows game-industry workflow.

The directories `src/`, `design/`, `docs/architecture/` etc. currently contain
only `CLAUDE.md` stub files — they're where *your* future game content lands.

---

### How it works

Three mechanisms do all the work, and they are all plain **Markdown + Bash**:

#### 1. Agents — `.claude/agents/*.md`

Each file is a system-prompt persona with YAML frontmatter
(`name`, `description`, `tools`, `model`, `maxTurns`). Claude Code's `Task` tool
spawns them as subagents. They are organized in three tiers:

| Tier | Model | Example agents |
|------|-------|----------------|
| **Directors** | Opus | `creative-director`, `technical-director`, `producer` |
| **Department Leads** | Sonnet | `game-designer`, `lead-programmer`, `art-director`, `qa-lead` |
| **Specialists** | Sonnet / Haiku | `gameplay-programmer`, `unity-specialist`, `ui-programmer`, etc. |

Agents delegate *down*, escalate conflicts to a shared parent, and never cross
domain boundaries. Nothing magical — it is structured prompting.

#### 2. Skills — `.claude/skills/*/SKILL.md`

Slash commands. Each is a Markdown playbook the main agent follows step-by-step.
Examples:

- `/start` — first-time onboarding
- `/setup-engine unity 2023.3` — pin engine and language
- `/brainstorm` — ideate game concept
- `/design-system` — author a GDD section by section
- `/create-epics` / `/create-stories` — translate design into work items
- `/dev-story` — implement a single story
- `/code-review`, `/architecture-review`, `/balance-check`
- `/team-combat`, `/team-ui`, `/team-audio` — multi-agent orchestration

#### 3. Hooks — `.claude/hooks/*.sh` wired up in `.claude/settings.json`

Bash scripts triggered by Claude Code lifecycle events:

| Hook | Trigger | Purpose |
|------|---------|---------|
| `session-start.sh` | Session open | Shows branch + recent commits |
| `detect-gaps.sh` | Session open | Warns about missing docs |
| `validate-commit.sh` | Pre-bash commit | Blocks hardcoded values, bad TODOs |
| `validate-push.sh` | Pre-bash push | Warns on protected branches |
| `validate-assets.sh` | Post-write | Checks naming in `assets/` |
| `pre-compact.sh` / `post-compact.sh` | Compaction | Preserves session state |
| `log-agent.sh` / `log-agent-stop.sh` | Subagent lifecycle | Audit trail |

Permissions in `settings.json` pre-allow safe commands (`git status`, `ls`,
`pytest`) and deny dangerous ones (`rm -rf`, `git push --force`, reading `.env`).

The workflow is explicitly **collaborative, not autonomous**. Every agent is
instructed to:

> Ask → present options → user decides → show draft → *"May I write to X?"* →
> approval → write.

No silent commits.

---

### What it can do with Unity

Unity is fully supported as one of the three engine presets. Running
`/setup-engine unity [version]` pins Unity + C# in `CLAUDE.md` and
`.claude/docs/technical-preferences.md`, and activates this specialist set:

| Agent | Scope |
|-------|-------|
| `unity-specialist` | Lead — MonoBehaviour vs DOTS, URP/HDRP, project settings, packages |
| `unity-dots-specialist` | ECS, Jobs, Burst, hybrid renderer |
| `unity-shader-specialist` | Shader Graph, VFX Graph, URP/HDRP customization |
| `unity-addressables-specialist` | Addressables, async loading, memory, CDN |
| `unity-ui-specialist` | UI Toolkit / UGUI, data binding, input |

**Concretely, with Unity you get:**

- Guided design pipeline: brainstorm → GDDs (8-section format) → ADRs →
  architecture review → epics → stories → coded implementation → story-done gate
- Unity-specific C# standards enforced via `.claude/rules/*.md` (path-scoped):
  - No `FindObjectOfType`
  - Cache `GetComponent` in `Awake`
  - `[SerializeField] private` instead of public
  - Addressables over `Resources.Load`
  - `NonAlloc` physics APIs
  - `ObjectPool` usage
  - New Input System
- `/code-review`, `/architecture-review`, `/balance-check`, `/perf-profile`,
  `/smoke-check` skills tuned to Unity idioms
- CI hints — the template knows Unity uses `game-ci/unity-test-runner@v4` for
  headless tests
- Team orchestration skills (`/team-combat`, `/team-ui`, `/team-audio` …) that
  spin up coordinated subagent swarms

---

### What it cannot do

- **It does not run Unity, compile C#, or press "Play".** Claude Code runs in a
  terminal; it cannot open the Unity Editor, bake lighting, import FBX, or
  inspect the Game view. You still author and run Unity yourself; the agents
  write and review the scripts.
- **It does not produce art, audio, or 3D models.** Skills like `/asset-spec`
  generate *specifications and AI-image prompts*, not the assets themselves.
- **No playtesting automation.** Visual fidelity, feel, input responsiveness,
  and platform rendering are explicitly called out as "not automatable" — you
  test on hardware.
- **No true autonomous execution.** Every write requires approval. This is a
  feature, not a bug — but don't expect "build me a game overnight."
- **No built-in Unity SDK, MCP server, or Editor plugin.** It does not install
  packages for you or call the Unity Asset Store.
- **Engine-knowledge cutoff risk.** The `docs/engine-reference/` folder is
  where *you* (via `/setup-engine`) pin the Unity version; the default in this
  repo is Godot 4.6. The model's training data lags, so anything post-cutoff
  relies on the reference docs you populate.
- **No multiplayer infrastructure, no hosting, no store submission.** It has
  `release-manager` and `network-programmer` agents that write plans and
  checklists, but they cannot push to Steam or Google Play for you.
- **Platform-wise:** tested on Windows 10 + Git Bash. Hooks are
  POSIX-compatible but `notify.sh` is Windows-only (toast notifications).

---

### Required setup

You need exactly **one** thing to actually use this template:

#### Claude Code (Anthropic's CLI)

Install and run:

```bash
npm install -g @anthropic-ai/claude-code
claude   # inside the cloned repo
```

Claude Code itself needs an authenticated Anthropic account. You have **two
billing paths** — either one works:

| Option | How it's billed | Best for |
|--------|-----------------|----------|
| **Claude subscription (Pro / Max)** | Flat monthly fee via `claude.ai` login; Claude Code draws from your plan's usage limits | Heavy daily use, predictable cost |
| **Anthropic API key** | Pay-as-you-go per token through `console.anthropic.com` | Light/occasional use, or teams with existing API billing |

Either one unlocks every feature this repo uses — subagents, Opus for directors,
Sonnet for leads, Haiku for status checks. The repo itself does not call the
API directly; it runs *inside* Claude Code.

#### Not required

- **Cursor, Windsurf, Copilot, or any IDE subscription** — not used. This
  template is built for Claude Code specifically.
- **OpenAI / Gemini keys** — not used.

#### Recommended but optional

- **Git** — the repo is git-based and hooks validate commits
- **jq** + **Python 3** — used by some hooks for JSON validation; hooks fail
  gracefully without them
- **Unity Editor** (any 2022 LTS+ / 6 version) — you need this to actually open
  and run the Unity project the agents help you build. Not provided by the repo.

---

### Bottom line

Think of this repo as *professional workflow scaffolding* for Claude Code: it
turns a chat tool into a structured indie studio with design review,
architecture gates, story-driven implementation, and QA checkpoints — with Unity
as a first-class engine target. You still run Unity yourself; the agents plan,
design, code, and review.

**Minimum viable setup:** Claude Code CLI + either a Claude Pro/Max
subscription *or* an Anthropic API key. Nothing else is strictly required.

---

## Question 2

> Can you use Cursor instead? We have Cursor with Claude, not Claude directly.

---

## Answer 2

**Short answer: No — not as-is.** This repo is tightly coupled to Claude Code
specifically, and Cursor's Claude is not a drop-in replacement.

---

### What breaks in Cursor

Cursor uses Anthropic's models via API, but the *harness* is completely
different. This template is built around Claude-Code-only plumbing:

| Feature | Claude Code | Cursor |
|---------|-------------|--------|
| **Subagent spawning via `Task` tool** | Reads `.claude/agents/*.md` YAML frontmatter, spawns each as isolated context | **No equivalent.** Cursor has "background agents" but they don't read this format and can't be invoked with `subagent_type: unity-specialist` |
| **Slash commands** | Reads `.claude/skills/*/SKILL.md`, runs `/start`, `/dev-story`, etc. | **No.** Cursor has its own rules/commands in `.cursor/` — different format, not interchangeable |
| **Lifecycle hooks** | 12 hooks fire on `SessionStart`, `PreToolUse`, `PostToolUse`, `PreCompact`, `SubagentStart`, etc. | **None.** You lose all validation, audit trail, gap detection |
| **`allow` / `deny` permissions** | Enforced per tool call | **None.** Cursor has its own allowlist UI but won't read `settings.json` |
| **Per-agent model tier** (Haiku/Sonnet/Opus) | Each agent's `model:` frontmatter routes to the right tier | **None.** Cursor picks one model globally |
| **`CLAUDE.md` auto-loading** | Hierarchical, automatic | Cursor reads `.cursorrules` / `AGENTS.md` — may pick up `CLAUDE.md` as generic context but not with the same semantics |
| **Status line** | Uses `.claude/statusline.sh` | N/A |

In practice, opening this repo in Cursor gives you a folder of ~160 Markdown
files that Cursor treats as regular documents. You would have to manually
copy-paste agent prompts into chat. You lose roughly **90 % of the value**.

---

### Your options

#### Option 1 — Use Claude Code alongside Cursor (recommended)

They coexist fine. Your Cursor + Claude subscription **does not cover Claude
Code** — they're separate products with separate billing, even though both are
Anthropic-powered. You'd need either:

- **Claude Pro** (~$20/mo) or **Claude Max** (~$100–$200/mo) for Claude Code on
  a subscription, *or*
- An **Anthropic API key** (pay-per-token) plugged into Claude Code.

You'd still edit code in Cursor, but run `claude` in the terminal for
studio-workflow work. Many people do exactly this.

#### Option 2 — Strip the repo for parts and run in Cursor

Feasible but labor-intensive. You would:

- Convert the 49 agent `.md` files into Cursor custom agents /
  `.cursor/rules/*.mdc` — different format, YAML keys like `maxTurns` don't
  exist; `Task` delegation has to be replaced with manual prompt-passing
- Rewrite 72 skills as Cursor slash commands or reference docs you `@`-mention
- **Abandon the hooks entirely** — no substitute in Cursor
- **Abandon the permissions model** — Cursor has its own

Result: a watered-down version that keeps the *design knowledge* (the Markdown
playbooks are genuinely useful as prompts) but loses the orchestration, safety
gates, and audit trail.

#### Option 3 — Run Claude Code from Cursor's integrated terminal

Cursor has a terminal. You can `npm install -g @anthropic-ai/claude-code` and
run `claude` inside Cursor's terminal pane — you get Claude Code's full
behavior side-by-side with Cursor's editor. Still requires separate Claude Code
auth (Pro/Max or API key), but keeps your editing habits.

---

### Straight recommendation

If you want this repo's value, pay for **Claude Pro at minimum** (~$20/mo) and
use Claude Code. Cursor with Claude is a different product aimed at IDE-style
pair-programming, not at orchestrated multi-agent studio workflows. Your
existing Cursor subscription **does not transfer**.

If you want to stay Cursor-only, this is the wrong template — you would be
better off with something like `BMAD-METHOD` or a Cursor-native rule pack.

---

*End of English document. See `CCGS-Analysis-ZH.md` for the Simplified Chinese
version.*
