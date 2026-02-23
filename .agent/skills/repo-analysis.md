# Skill: repo-analysis
# GitHub Repository Audit

## Purpose
Systematic process to audit any GitHub repository and extract structured intelligence.

## Analysis Steps

### 1. Entry Point Scan
Read these files first (in order):
1. `README.md` — project description, setup instructions
2. `package.json` / `pyproject.toml` / `go.mod` — dependencies and scripts
3. `src/app` or `pages/` or `app/` — entry routes and structure
4. `.env.example` — required configuration
5. `Dockerfile` / `docker-compose.yml` — infra setup

### 2. Dependency Audit
From package.json, categorize:
- **Core framework**: what's the main framework?
- **Database**: ORM? Raw queries?
- **Auth**: JWT manually? Library?
- **Validation**: Zod? Joi? None?
- **Testing**: Jest? Vitest? None?
- **Outdated packages**: flag anything 2+ major versions behind

### 3. Code Quality Signals
Look for:
- TypeScript usage (strict? any? none?)
- Error handling patterns (`try/catch` everywhere? None?)
- Input validation (any validation on API routes?)
- Code repetition (DRY violations)
- Comments and documentation

### 4. Security Red Flags
- Raw SQL queries → SQL injection risk
- No input validation
- Secrets in code (API keys in source)
- No auth on sensitive endpoints
- No rate limiting

### 5. Architecture Assessment

| Concern | What to Look For |
|---|---|
| Separation of concerns | Is business logic in controllers? |
| Testability | Can services be unit tested? |
| Scalability | Any obvious bottlenecks? |
| Data model | Proper indexes? Relations? |

## Output Template
```
Repository: [name]
Stars: [N] | Language: [X] | Last commit: [date]

STACK:
  Framework: [name + version]
  Database:  [name + ORM]
  Auth:      [method or ❌ None]
  Tests:     [framework or ❌ None]
  TypeScript: [yes/no/partial]

FEATURES (N total):
  [list of what the app does]

WEAKNESSES (N found):
  🔴 Critical: [list]
  🟡 Warning:  [list]
  🟢 Minor:    [list]

QUALITY: [score]/10
REBUILD PRIORITY: [High/Medium/Low]
```
