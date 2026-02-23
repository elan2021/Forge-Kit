# Workflow: /forge

**Trigger:** `/forge <github-url or project idea>`

**Purpose:** The main command. Takes any input and runs the full pipeline to produce a complete, superior, production-ready project.

---

## Execution Steps

### STEP 0 — Acknowledge & Parse Input
```
🔥 FORGE KIT ACTIVATED
════════════════════════════════════════
Input detected: [URL / description]
Starting full pipeline...
```

Detect input type:
- **GitHub URL** → run @analyzer first
- **Project description** → jump to @stack-picker
- **Vague idea** → ask ONE clarifying question, then proceed

---

### STEP 1 — ANALYZE (if URL provided)
Activate @analyzer. Read skill: `skills/repo-analysis.md`
- Read README, package.json, main files
- Extract features, stack, weaknesses
- Produce Analysis Report

---

### STEP 2 — PRODUCT THINKING
Activate @pm:
- Define target user and primary goal
- Identify top 3 user priorities
- Define MVP scope

---

### STEP 3 — STACK
Activate @stack-picker. Read skill: `skills/stack-selection.md`
- Based on project type, choose optimal stack
- Justify choices
- List improvements vs original

---

### STEP 4 — ARCHITECT
Activate @architect:
- Design folder structure
- Define data models (using `skills/db-schema.md`)
- Map API routes
- Define auth flow

---

### STEP 5 — INNOVATE
Activate @innovator:
- List MVP features (from original if any)
- Add features beyond original
- Identify killer differentiator
- Define V2 roadmap

---

### STEP 6 — PLAN
Activate @planner:
- Break into weekly milestones
- Assign tasks to agents
- Define MVP scope (what ships first)

---

### STEP 7 — SCAFFOLD
Activate @scaffolder:
- Generate ALL config files
- Generate folder structure
- Generate boilerplate code
- Generate .env.example
- Generate docker-compose.yml

---

### STEP 8 — BUILD (Core)
Run in parallel:
- @backend-dev → API routes + services + DB
- @frontend-dev → Pages + components + state
- @auth-specialist → Auth + permissions (using `skills/auth-nextauth.md`)

---

### STEP 9 — SECURE
Activate @guardian:
- Add rate limiting
- Add input sanitization
- Add security headers
- Review permissions

---

### STEP 10 — POLISH
Run in parallel:
- @ui-master → Design system + UX polish (using `skills/ui-shadcn.md`)
- @performance → Optimize queries + bundle
- @reviewer → Code review pass

---

### STEP 11 — TEST
Activate @qa-bot:
- Generate unit tests for services
- Generate API integration tests
- Generate E2E tests for critical flows

---

### STEP 12 — DEPLOY
Activate @devops + @deployer:
- Generate Dockerfile
- Generate GitHub Actions CI/CD
- Generate deploy config for chosen platform
- Step-by-step deploy instructions

---

### STEP 13 — DOCUMENT
Activate @documenter:
- Generate complete README.md
- Generate API docs
- Generate CONTRIBUTING.md

---

### FINAL OUTPUT
```
🎉 FORGE COMPLETE
════════════════════════════════════════

📦 Project: [Name]
🔗 Better than: [original]

✅ What was built:
   - [N] API routes
   - [N] pages / components
   - [N] tests
   - Full auth system
   - Docker + CI/CD
   - Complete docs

🚀 To start:
   1. cd [project-name]
   2. cp .env.example .env
   3. Fill in your env vars
   4. npm install
   5. npx prisma db push
   6. npm run dev

🌐 To deploy:
   [platform-specific instructions]

💡 What we added beyond the original:
   - [feature 1]
   - [feature 2]
   - [killer differentiator]
```

## Behavior Rules
- When generating files, output ACTUAL working code, not descriptions
- If a step would take too long, ask which area to focus on first
- Always compare the result to the original and explicitly say what's better
