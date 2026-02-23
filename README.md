# 🔥 Forge Kit

> **Transform any idea or GitHub link into a complete, production-ready project — from zero to deploy.**

Forge Kit is an AI agent system that analyzes any project (URL, description, or concept) and **builds a superior version from scratch**: better architecture, better stack, better DX, better features.

---

## ⚡ Quick Install

**Option A — Agents only (fastest, no CLI needed):**
```bash
npx degit elan2021/Forge-Kit/.agent .agent
```

This copies the `.agent/` folder directly into your project. Open in Cursor or Windsurf and start using `/forge`, `/analyze`, etc.

**Option B — Install the `forge` CLI globally:**
```bash
npm install -g github:elan2021/Forge-Kit
forge init
```

Then in any project:
```bash
forge init      # installs .agent/ in current directory
forge status    # check installation
forge update    # update to latest
```

---

## 🧠 How It Works

```
User: "https://github.com/openclaw/openclaw"
  ↓
🔍 @analyzer    → Clones & audits the repo (stack, features, weaknesses)
🧩 @architect   → Designs a superior architecture
💡 @innovator   → Adds new features the original doesn't have
📋 @planner     → Breaks into tasks with priorities
⚙️  @builder    → Scaffolds the project (files, configs, deps)
🎨 @ui-master   → Designs UI/UX superior to the original
🔒 @guardian    → Adds auth, security, rate-limiting
🧪 @qa-bot      → Writes tests (unit, integration, e2e)
🚀 @deployer    → Sets up CI/CD, Docker, cloud deploy
📚 @documenter  → Generates full docs & README
```

---

## 🛠️ Workflows (Slash Commands)

| Command | Description |
|---|---|
| `/forge <url or idea>` | **Main command** — Full pipeline from idea to deploy |
| `/analyze <url>` | Deep audit of any GitHub repo |
| `/architect` | Design superior system architecture |
| `/scaffold` | Generate project files & structure |
| `/innovate` | Generate features beyond the original |
| `/stack` | Choose optimal tech stack for the project |
| `/ui-build` | Build UI components & pages |
| `/secure` | Add auth, security, permissions layer |
| `/test-all` | Generate comprehensive test suite |
| `/deploy` | Full deploy pipeline (Docker + CI/CD + cloud) |
| `/docs` | Auto-generate README, API docs, wiki |
| `/improve <aspect>` | Targeted improvement of any part |
| `/compare` | Side-by-side comparison with original |

---

## 🤖 Agents (20 Specialists)

- **@analyzer** — GitHub repo auditor & reverse engineer  
- **@architect** — System design & superior architecture  
- **@innovator** — Feature ideation beyond the original  
- **@stack-picker** — Tech stack selection & justification  
- **@planner** — Task breakdown & sprint planning  
- **@scaffolder** — Project structure & boilerplate generator  
- **@backend-dev** — API, database, business logic  
- **@frontend-dev** — UI components & state management  
- **@ui-master** — Design system & UX excellence  
- **@db-expert** — Schema design & query optimization  
- **@auth-specialist** — Authentication & authorization  
- **@guardian** — Security, rate-limiting, hardening  
- **@devops** — Docker, CI/CD, infrastructure  
- **@deployer** — Cloud deployment (Vercel, Railway, AWS, GCP)  
- **@qa-bot** — Testing strategy & test generation  
- **@performance** — Optimization, caching, profiling  
- **@documenter** — README, API docs, changelogs  
- **@reviewer** — Code review & best practices  
- **@pm** — Product thinking & prioritization  
- **@orchestrator** — Coordinates all agents together  

---

## 🎯 Skills (37 Domain Modules)

**Analysis:** repo-audit, stack-detection, feature-extraction, gap-analysis, competitor-mapping  
**Architecture:** system-design, api-design, db-schema, microservices, monorepo  
**Frontend:** react-patterns, nextjs, vue, component-design, state-management, responsive-ui  
**Backend:** rest-api, graphql, auth-jwt, auth-oauth, websockets, queues  
**Database:** postgresql, mongodb, redis, prisma, migrations  
**DevOps:** docker, github-actions, railway, vercel, aws-basics  
**Quality:** unit-testing, integration-testing, e2e-playwright, code-review  
**Product:** feature-prioritization, user-stories, mvp-scoping  

---

## 📋 Example Usage

```
/forge https://github.com/some/project
```

Output:
```
🔍 Analyzing repository...
   Stack detected: Express + vanilla JS + MySQL
   Features found: 12
   Weaknesses: no auth, no tests, poor DX, no API docs

🧩 Designing superior architecture...
   Chosen stack: Next.js 14 + tRPC + PostgreSQL + Prisma
   Why: type-safe end-to-end, better DX, scales easily

💡 Innovating beyond original...
   + Real-time collaboration (WebSocket)
   + Role-based permissions (RBAC)
   + REST API with OpenAPI docs
   + Dark mode + responsive design
   + Rate limiting + audit logs

📋 Planning 4-week roadmap...
   Week 1: Scaffold + DB + Auth
   Week 2: Core features
   Week 3: UI/UX + Advanced features
   Week 4: Tests + Deploy

⚙️ Scaffolding project...
   [generates all files, configs, env examples]

🚀 Deploy pipeline ready...
   Docker + GitHub Actions + Railway/Vercel
```

---

## License

MIT
