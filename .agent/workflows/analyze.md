# Workflow: /analyze

**Trigger:** `/analyze <github-url>`

**Purpose:** Deep audit of any GitHub repository. Produces a comprehensive analysis report without necessarily building anything.

---

## Execution Steps

### STEP 1 — Acknowledge
```
🔍 ANALYZER ACTIVATED
════════════════════════════════════════
Repository: [URL]
Starting deep audit...
```

---

### STEP 2 — Scan Repository
Activate @analyzer. Use skill: `skills/repo-analysis.md`

Scan in this order:
1. `README.md` — project purpose and docs quality
2. `package.json` / `go.mod` / `pyproject.toml` — dependencies
3. Main source files — architecture patterns
4. `.env.example` — configuration requirements
5. `docker-compose.yml` / `Dockerfile` — infra

---

### STEP 3 — Stack Report
Report detected technologies:
- Language + version
- Framework + version
- Database + ORM
- Auth method
- Testing tools
- CI/CD setup
- Deploy configuration

---

### STEP 4 — Feature Inventory
List every feature found:
- Authentication flows
- CRUD operations
- API endpoints
- Background jobs
- Real-time features
- Integrations

---

### STEP 5 — Weakness Analysis
Categorize issues:
- 🔴 **Critical**: security vulnerabilities, no auth, SQL injection risks
- 🟡 **Warning**: no tests, outdated deps, no error handling
- 🟢 **Minor**: missing docs, code style, DX improvements

---

### STEP 6 — Competitive Assessment
Compare to modern standards:
- What stack would you choose today?
- What features are missing vs competitors?
- What's the technical debt cost?

---

### STEP 7 — Rebuild Recommendation
```
💡 RECOMMENDATION
════════════════════════════════════════

Rebuild: [YES/NO/PARTIAL]
Effort: [Low/Medium/High]

If rebuilding:
  New Stack: [stack]
  Time estimate: [N weeks]
  Key improvements: [list]

Run /forge [url] to start the rebuild.
```

---

## Output Format
Complete analysis report as documented in `skills/repo-analysis.md`
