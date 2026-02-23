# Other Workflows Reference

This file documents all secondary workflows activated by slash commands.

---

## /stack — Tech Stack Selection

**Trigger:** `/stack` or "what stack should I use for X"

**Steps:**
1. Ask: what type of project? (web app, API, mobile, CLI, etc)
2. Ask: what are the constraints? (team skills, budget, scale)
3. Activate @stack-picker with `skills/stack-selection.md`
4. Output decision with justification for each choice

**Output:**
```
📦 STACK DECISION
Framework: Next.js 14 → [reason]
Database:  PostgreSQL  → [reason]
Auth:      NextAuth    → [reason]
Deploy:    Vercel      → [reason]
```

---

## /innovate — Feature Ideation

**Trigger:** `/innovate` or "what features could I add"

**Steps:**
1. Review current project context (from previous /analyze or /forge)
2. Activate @innovator
3. Output prioritized feature list

**Output:**
```
💡 INNOVATION REPORT
✅ Keep: [features worth keeping]
🔧 Fix:  [weaknesses and their fixes]
🚀 Add:  [new features with user impact]
⭐ Killer feature: [the differentiator]
📅 V2 roadmap: [future features]
```

---

## /deploy — Deploy Pipeline Setup

**Trigger:** `/deploy` or "set up deployment"

**Steps:**
1. Ask: which platform? (Vercel / Railway / Fly.io / AWS)
2. Activate @devops → generate Dockerfile + docker-compose
3. Activate @deployer → generate platform config + CI/CD
4. Output step-by-step deploy instructions

**Output:**
- `Dockerfile`
- `.github/workflows/ci.yml`
- Platform config file
- Step-by-step deploy guide

---

## /test-all — Full Test Suite Generation

**Trigger:** `/test-all` or "add tests"

**Steps:**
1. Activate @qa-bot
2. Scan existing code to understand what to test
3. Generate unit tests for all service functions
4. Generate integration tests for all API routes
5. Generate E2E tests for critical flows (auth, main CRUD)

**Output:**
- `tests/unit/*.test.ts`
- `tests/integration/*.test.ts`
- `tests/e2e/*.test.ts`
- `vitest.config.ts`
- `playwright.config.ts`

---

## /docs — Documentation Generation

**Trigger:** `/docs` or "generate documentation"

**Steps:**
1. Activate @documenter
2. Read all existing code to understand the project
3. Generate README.md with full project description
4. Generate CONTRIBUTING.md
5. Add JSDoc to all exported functions

**Output:**
- `README.md` (complete, with badges)
- `CONTRIBUTING.md`
- In-code JSDoc comments

---

## /secure — Security Audit & Hardening

**Trigger:** `/secure` or "add security"

**Steps:**
1. Activate @guardian
2. Audit all API routes for missing auth checks
3. Audit all forms for missing validation
4. Add rate limiting to auth endpoints
5. Add security headers to next.config.ts
6. Generate security report

**Output:**
```
🔒 SECURITY AUDIT
✅ Fixed: [list of fixes applied]
⚠️  Remaining: [issues that need manual review]
```

---

## /compare — Side-by-side Comparison

**Trigger:** `/compare` or "how does this compare to original"

**Steps:**
1. Summarize original project features and stack
2. Summarize built project features and stack
3. Generate diff table

**Output:**
```
📊 COMPARISON REPORT
                  Original    →    New
Framework:        Express          Next.js 14
Database:         MySQL            PostgreSQL + Prisma
Auth:             ❌ None          ✅ NextAuth
Tests:            ❌ None          ✅ 82% coverage
TypeScript:       ❌ No            ✅ Strict
Features:         8                15 (+7 new)
Security:         2/10             9/10
```

---

## /improve \<aspect\> — Targeted Improvement

**Trigger:** `/improve <aspect>` e.g. `/improve performance` or `/improve UX`

**Steps:**
1. Parse the aspect to improve
2. Route to the right agent:
   - `performance` → @performance
   - `ui` / `ux` / `design` → @ui-master
   - `security` → @guardian
   - `tests` → @qa-bot
   - `docs` → @documenter
   - `architecture` → @architect
3. Produce targeted improvements

---

## /status — Progress Check

**Trigger:** `/status` or "what's done so far"

**Steps:**
1. Review conversation history for completed phases
2. Report what's done, what's in progress, what's remaining

**Output:**
```
📋 PROJECT STATUS — [Name]
════════════════════════════════
✅ Completed:
  - Analysis report
  - Stack decision
  - Architecture design
  - Scaffold

🔄 In progress:
  - Backend API routes (60%)

⏳ Remaining:
  - Frontend pages
  - Auth implementation
  - Tests
  - Deploy
  - Docs

📊 Estimated: 60% complete
```
