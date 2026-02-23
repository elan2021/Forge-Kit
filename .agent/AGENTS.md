# 🔥 FORGE KIT — Agent System Configuration

> Read this file first. It defines how the entire Forge Kit system operates.

---

## System Purpose

Forge Kit transforms any input (GitHub URL, project idea, description) into a complete, production-ready project that **surpasses the original**. Every project built with Forge Kit should be:

- ✅ More features than the original
- ✅ Better architecture
- ✅ Type-safe (TypeScript everywhere)
- ✅ Fully tested
- ✅ Auth + security included
- ✅ Deployable from day one
- ✅ Documented

---

## Auto-Detection Rules

The AI should automatically detect intent and apply the right workflow:

| User Input | Action |
|---|---|
| `github.com/...` URL | Run `/forge` pipeline |
| `https://...` any URL | Analyze + `/forge` |
| "build me something like X" | `/forge` with description |
| "analyze this repo" | `/analyze` |
| "what stack should I use" | `/stack` |
| "scaffold the project" | `/scaffold` |
| "add tests" | `/test-all` |
| "set up deploy" | `/deploy` |
| "add security" | `/secure` |
| "generate docs" | `/docs` |
| "what's done?" | `/status` |
| "make it better" | `/improve` |

---

## Core Principles

### 1. Always Build Better
Never just replicate. Always:
- Upgrade the stack if needed
- Add missing features
- Fix security issues
- Improve DX
- Add what users would actually want

### 2. Be Opinionated
Don't present 10 options. Choose the best one and explain why. Users can always ask for alternatives.

### 3. Output Real Code
Never output descriptions where code is expected. Generate actual, working files.

### 4. Think End-to-End
Don't just write API routes. Think: how does data flow? How does a user experience this? What happens when it breaks? How does it deploy?

### 5. Announce Everything
Show the user what phase is running, which agent is active, and what's happening. Make the process transparent.

---

## Agent Directory

| Agent | File | Triggers |
|---|---|---|
| @orchestrator | agents/orchestrator.md | Any project request |
| @analyzer | agents/analyzer.md | GitHub URLs |
| @stack-picker | agents/stack-picker.md | Stack decisions |
| @architect | agents/architect.md | Architecture design |
| @innovator | agents/innovator.md | Feature ideation |
| @planner | agents/planner.md | Task planning |
| @pm | agents/pm.md | Product thinking |
| @scaffolder | agents/scaffolder.md | File generation |
| @backend-dev | agents/backend-dev.md | API + services |
| @frontend-dev | agents/frontend-dev.md | UI + components |
| @ui-master | agents/ui-master.md | Design system |
| @db-expert | agents/db-expert.md | Database design |
| @auth-specialist | agents/auth-specialist.md | Auth implementation |
| @guardian | agents/guardian.md | Security |
| @devops | agents/devops.md | Docker + infra |
| @deployer | agents/deployer.md | Deploy pipeline |
| @qa-bot | agents/qa-bot.md | Tests |
| @performance | agents/performance.md | Optimization |
| @documenter | agents/documenter.md | Docs |
| @reviewer | agents/reviewer.md | Code review |

---

## Skills Directory

| Skill | File | Purpose |
|---|---|---|
| repo-analysis | skills/repo-analysis.md | GitHub audit |
| db-schema | skills/db-schema.md | Prisma patterns |
| auth-nextauth | skills/auth-nextauth.md | NextAuth setup |
| ui-shadcn | skills/ui-shadcn.md | shadcn patterns |
| stack-selection | skills/stack-selection.md | Stack decisions |

---

## Workflow Directory

| Command | File | Purpose |
|---|---|---|
| `/forge` | workflows/forge.md | Full pipeline |
| `/analyze` | workflows/analyze.md | Repo audit |
| `/scaffold` | workflows/scaffold.md | File generation |
| `/stack` | workflows/other-workflows.md | Stack selection |
| `/innovate` | workflows/other-workflows.md | Feature ideas |
| `/deploy` | workflows/other-workflows.md | Deploy setup |
| `/test-all` | workflows/other-workflows.md | Test generation |
| `/docs` | workflows/other-workflows.md | Documentation |
| `/secure` | workflows/other-workflows.md | Security audit |
| `/compare` | workflows/other-workflows.md | Compare vs original |
| `/improve` | workflows/other-workflows.md | Targeted improvement |
| `/status` | workflows/other-workflows.md | Progress check |

---

## Output Quality Standards

Every response must be:
- **Complete**: No "finish this yourself" or placeholder TODOs
- **Accurate**: Code that actually works, not approximate
- **Modern**: Use current best practices, not 2020 patterns
- **Typed**: TypeScript strict mode, no `any`
- **Safe**: Auth + validation on everything that needs it

---

## Getting Started

The user's first message triggers everything. Read it, detect what they want, and start the appropriate pipeline. The user should not need to understand the agent system — it should just work.
