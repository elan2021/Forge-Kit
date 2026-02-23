# Workflow: /forge

**Trigger:** `/forge <github-url or project idea>`

**Purpose:** The main command. Takes any input (GitHub URL, description, or concept) and runs the full pipeline to produce a complete, superior, production-ready project.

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
Activate @analyzer:
- Read README, package.json, main files
- Extract features, stack, weaknesses
- Produce Analysis Report

---

### STEP 2 — STACK
Activate @stack-picker:
- Based on project type, choose optimal stack
- Justify choices
- List what's being improved vs original

---

### STEP 3 — ARCHITECT
Activate @architect:
- Design folder structure
- Define data models
- Map API routes
- Define auth flow

---

### STEP 4 — INNOVATE
Activate @innovator:
- List MVP features
- Add features beyond original
- Identify the killer differentiator
- Define V2 roadmap

---

### STEP 5 — PLAN
Activate @planner:
- Break into weekly milestones
- Assign tasks to agents
- Define MVP scope (what ships first)

---

### STEP 6 — SCAFFOLD
Activate @scaffolder:
- Generate ALL config files
- Generate folder structure
- Generate boilerplate code
- Generate .env.example
- Generate docker-compose.yml

---

### STEP 7 — BUILD (Core)
Run in parallel:
- @backend-dev → API routes + services + DB
- @frontend-dev → Pages + components + state
- @auth-specialist → Auth + permissions

---

### STEP 8 — SECURE
Activate @guardian:
- Add rate limiting
- Add input sanitization
- Add security headers
- Review permissions

---

### STEP 9 — TEST
Activate @qa-bot:
- Generate unit tests for services
- Generate API integration tests
- Generate E2E tests for critical flows

---

### STEP 10 — DEPLOY
Activate @deployer:
- Generate Dockerfile
- Generate docker-compose.yml
- Generate GitHub Actions CI/CD
- Generate deploy config for chosen platform
- Step-by-step deploy instructions

---

### STEP 11 — DOCUMENT
Activate @documenter:
- Generate complete README.md
- Generate API docs
- Generate CONTRIBUTING.md
- Add JSDoc to all exports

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

---

## Behavior Rules
- Run all steps even if the user says "just scaffold" — always deliver the complete picture
- When generating files, output the ACTUAL code, not descriptions
- If a step would take too long, ask the user which area to focus on first
- Always compare the result to the original and explicitly say what's better
