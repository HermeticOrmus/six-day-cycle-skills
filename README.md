<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_moon.gif" alt="Six-Day Cycle Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Six-Day Cycle Skills</h1>

<p align="center">
  <em>A CLAUDE.md for sustainable shipping cadence — 6 days of work mapped to Hermetic principles, mandatory rest, no 7-day weeks. Burnout-aware development rhythm.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/six-day-cycle-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/six-day-cycle-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/six-day-cycle-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/six-day-cycle-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/six-day-cycle-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/six-day-cycle-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

> **A single `CLAUDE.md` for sustainable shipping cadence. Six days of work mapped to Hermetic principles, mandatory rest, no 7-day weeks. Burnout-aware development rhythm.**

Install it with one line: see [Install](#install).

## Why

The standard tech-industry advice — ship faster, optimize the funnel, sprint to launch — produces shippers who burn out at 18-month intervals and codebases that calcify because polish always loses to the next feature.

The 6-Day Development Cycle is the opposite discipline: bounded work, intentional phases, sacred rest. It scales from a single feature (one 6-day cycle) to a multi-quarter program (consecutive cycles with explicit rest between).

## The cycle

| Day | Focus | Principle |
|---|---|---|
| 1 | Ideate & Research | Mentalism |
| 2 | Design & Plan | Correspondence |
| 3-4 | Build | Vibration |
| 5 | Test & Polish | Cause-Effect |
| 6 | Launch | Gender |
| Rest | Integrate, celebrate, prepare | Rhythm |

The principle mapping comes from the Hermetic tradition (see [`hermetic-laws-skills`](https://github.com/HermeticOrmus/hermetic-laws-skills)). You don't have to buy into the philosophy to use the cadence — the day-shape works on its own.

Full content: [`CLAUDE.md`](CLAUDE.md). Worked example: [`EXAMPLES.md`](EXAMPLES.md).

## Install

One line, as a Claude Code plugin (Claude Code 2.1.292 or later). It adds this repo as a marketplace and installs the skill `six-day-cycle:six-day-cycle`:

```bash
claude plugin install six-day-cycle --marketplace HermeticOrmus/six-day-cycle-skills
```

The same in two steps, for an older Claude Code:

```bash
claude plugin marketplace add HermeticOrmus/six-day-cycle-skills
claude plugin install six-day-cycle@six-day-cycle-skills
```

Check what was installed:

```bash
claude plugin details six-day-cycle
```

One line, with the [skills CLI](https://skills.sh/docs) of the open agent skills ecosystem. Run it in your project; it puts the skill in `.agents/skills/` and links it for Claude Code:

```bash
npx skills add HermeticOrmus/six-day-cycle-skills
```

Manual fallback. Take the single `CLAUDE.md`:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/six-day-cycle-skills/main/CLAUDE.md
```

Or copy the skill folder by hand:

```bash
git clone https://github.com/HermeticOrmus/six-day-cycle-skills
mkdir -p ~/.claude/skills
cp -r six-day-cycle-skills/skills/six-day-cycle ~/.claude/skills/
```

Or use the [Cursor rule](.cursor/rules/six-day-cycle.mdc).

## Scaling the cycle

- **1-hour cycle**: 5 ideate / 5 plan / 30 build / 10 test / 10 launch / break
- **3-day cycle**: Ideate+Design / Build+Test / Polish+Launch / rest
- **6-day cycle**: as above
- **2-week cycle**: 2 days each phase / 2 days rest
- **Multi-cycle programs**: consecutive cycles with explicit rest between

The day-shape scales; rest does not get smaller proportionally.

## What this isn't

- **A productivity hack**. The point is sustainability, not output maximization.
- **Anti-deadline**. Deadlines and rhythm coexist. The cycle is how you hit deadlines without breaking.
- **A magic schedule**. Pick whatever rhythm fits your context. The principle is: bounded work, mandatory rest.

## See also

- [`hermetic-laws-skills`](https://github.com/HermeticOrmus/hermetic-laws-skills) — the principle source
- [`riper-workflow-skills`](https://github.com/HermeticOrmus/riper-workflow-skills) — phase discipline within Day 1-5
- [`vibe-engineer-skills`](https://github.com/HermeticOrmus/vibe-engineer-skills) — directing AI codegen during Build days

## License

MIT.

---

## Part of the Libre Open-Source Stack for Claude Code

This repository is part of a growing family of open-source toolkits for Claude Code.

### Libre suite — comprehensive plugin bundles

- [LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code) — UI/UX development (152 agents, 70 plugins, 76 commands, 74 skills)
- [LibreArch-Claude-Code](https://github.com/HermeticOrmus/LibreArch-Claude-Code) — Software architecture and system design
- [LibreCopy-Claude-Code](https://github.com/HermeticOrmus/LibreCopy-Claude-Code) — Technical writing and documentation engineering
- [LibreDevOps-Claude-Code](https://github.com/HermeticOrmus/LibreDevOps-Claude-Code) — DevOps engineering and infrastructure automation
- [LibreEmbed-Claude-Code](https://github.com/HermeticOrmus/LibreEmbed-Claude-Code) — Embedded systems, firmware, and IoT development
- [LibreFinTech-Claude-Code](https://github.com/HermeticOrmus/LibreFinTech-Claude-Code) — Financial technology development
- [LibreGEO-Claude-Code](https://github.com/HermeticOrmus/LibreGEO-Claude-Code) — AI-search optimization (ChatGPT, Perplexity, Gemini, Google AI Overviews)
- [LibreGameDev-Claude-Code](https://github.com/HermeticOrmus/LibreGameDev-Claude-Code) — Game development across Godot, Unity, Unreal
- [LibreMLOps-Claude-Code](https://github.com/HermeticOrmus/LibreMLOps-Claude-Code) — ML engineering and AI operations
- [LibreMobileDev-Claude-Code](https://github.com/HermeticOrmus/LibreMobileDev-Claude-Code) — Mobile app development (Flutter, React Native, native iOS, native Android)
- [LibreSecOps-Claude-Code](https://github.com/HermeticOrmus/LibreSecOps-Claude-Code) — Security operations
- [LibreSessionFlow-Claude-Code](https://github.com/HermeticOrmus/LibreSessionFlow-Claude-Code) — Session lifecycle: handoff, pickup, absorb, explore, close

### Skills mini-repos — single CLAUDE.md drop-ins

- [vibe-engineer-skills](https://github.com/HermeticOrmus/vibe-engineer-skills) — Direct AI codegen well: hypothesis before help, scoped prompts, validate before accepting
- [markdown-discipline-skills](https://github.com/HermeticOrmus/markdown-discipline-skills) — Strip AI-slop from markdown (no em dashes, no marketing fluff)
- [shell-safety-skills](https://github.com/HermeticOrmus/shell-safety-skills) — `set -euo pipefail` discipline plus 15 failure-mode examples
- [commit-standard-skills](https://github.com/HermeticOrmus/commit-standard-skills) — Ormus Commit Standard v1.0 plus commit-msg hook and commitlint
- [unwoke-skills](https://github.com/HermeticOrmus/unwoke-skills) — Strip AI theater (ten sins to eliminate, symmetric engagement)
- [python-conventions-skills](https://github.com/HermeticOrmus/python-conventions-skills) — Modern Python 3.11+ (types, pathlib, async, ruff, mypy, uv)
- [typescript-conventions-skills](https://github.com/HermeticOrmus/typescript-conventions-skills) — TypeScript strict mode, discriminated unions, Result types
- [hermetic-laws-skills](https://github.com/HermeticOrmus/hermetic-laws-skills) — Seven Hermetic Principles applied to engineering
- [riper-workflow-skills](https://github.com/HermeticOrmus/riper-workflow-skills) — Research / Innovate / Plan / Execute / Review systematic dev
- [token-optimization-skills](https://github.com/HermeticOrmus/token-optimization-skills) — Claude Code token and context optimization
- [osint-skills](https://github.com/HermeticOrmus/osint-skills) — OSINT research methodology (multi-wave investigative spiral)
- [calcinate-skills](https://github.com/HermeticOrmus/calcinate-skills) — Stage 1 of the Magnum Opus (burn project bloat)
- [claude-md-overhaul-skills](https://github.com/HermeticOrmus/claude-md-overhaul-skills) — Audit CLAUDE.md and MEMORY.md against caps
- [session-handoff-skills](https://github.com/HermeticOrmus/session-handoff-skills) — Session handoff and pickup discipline
- [naming-skills](https://github.com/HermeticOrmus/naming-skills) — Product naming methodology (mine the brand's vocabulary)
- [magnum-opus-skills](https://github.com/HermeticOrmus/magnum-opus-skills) — Seven-stage alchemy applied to project transformation
- [mem-search-skills](https://github.com/HermeticOrmus/mem-search-skills) — Search claude-mem cross-session memory: search, filter, fetch
- [hypothesis-debugging-skills](https://github.com/HermeticOrmus/hypothesis-debugging-skills) — Hypothesis-driven debugging: reproduce, isolate, test, fix
- [vibe-proof-skills](https://github.com/HermeticOrmus/vibe-proof-skills) — Security hardening for vibe-coded full-stack apps
- [tdd-skills](https://github.com/HermeticOrmus/tdd-skills) — Test-driven development (Red-Green-Refactor) for JS/TS and Python
- [mars-skills](https://github.com/HermeticOrmus/mars-skills) — Production-readiness audit: the five mortal sins of vibe-coded MVPs
- [git-workflow-skills](https://github.com/HermeticOrmus/git-workflow-skills) — Clean git workflow: branch, atomic commits, reviewable PRs
- [code-review-skills](https://github.com/HermeticOrmus/code-review-skills) — Domain-aware code review: classify the code, then focus
- [code-comprehension-skills](https://github.com/HermeticOrmus/code-comprehension-skills) — Understand an unfamiliar codebase fast
- [dx-audit-skills](https://github.com/HermeticOrmus/dx-audit-skills) — Audit developer experience: docs, onboarding, tooling friction
- [setup-env-skills](https://github.com/HermeticOrmus/setup-env-skills) — Set up a project's development environment
- [automate-skills](https://github.com/HermeticOrmus/automate-skills) — Turn repetitive tasks into reliable automation scripts
- [quick-fix-skills](https://github.com/HermeticOrmus/quick-fix-skills) — Fast troubleshooting for common issues
- [prime-context-skills](https://github.com/HermeticOrmus/prime-context-skills) — Prime project context at the start of a session
- [auto-docs-skills](https://github.com/HermeticOrmus/auto-docs-skills) — Generate and maintain project documentation
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
