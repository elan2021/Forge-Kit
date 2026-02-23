# Skill: stack-selection
# Tech Stack Decision Framework

## Purpose
A systematic process to choose the best tech stack for any project type.

## Decision Tree

### Step 1: What type of project is this?

```
Web App / SaaS?        → Next.js 14 + tRPC + PostgreSQL + Prisma
REST API only?         → Fastify + PostgreSQL + Prisma (no Next.js)  
Real-time heavy?       → Next.js + Socket.io + Redis
E-commerce?            → Next.js + Stripe + PostgreSQL
CLI Tool?              → Node.js + TypeScript + Commander
Mobile App?            → React Native + Expo + NativeWind
Data Dashboard?        → Next.js + TanStack Table + Recharts
AI App?                → Next.js + AI SDK + pgvector
```

### Step 2: What's the primary constraint?

| Constraint | Recommendation |
|---|---|
| Speed to market | Next.js + Railway (fastest setup) |
| Scale to millions | Next.js + PlanetScale + Redis |
| Team knows Python | FastAPI + PostgreSQL + SQLAlchemy |
| Real-time needed | Next.js + Pusher or Socket.io |
| Budget zero | Next.js + Supabase (generous free tier) |
| Enterprise compliance | Next.js + AWS RDS + Cognito |

### Step 3: Database Choice

| Use Case | Choice |
|---|---|
| Default (90% of apps) | PostgreSQL |
| Needs full-text search | PostgreSQL + pg_trgm |
| Needs vectors (AI) | PostgreSQL + pgvector |
| Document storage | MongoDB |
| Cache / sessions | Redis |
| Edge / SQLite | Turso |

### Step 4: Auth Choice

| Use Case | Choice |
|---|---|
| Control over data | NextAuth v5 (Auth.js) |
| Speed / managed | Clerk |
| Enterprise SSO | WorkOS |
| Just JWT | Jose + manual |

### Step 5: Deploy Choice

| Use Case | Choice |
|---|---|
| Frontend-first | Vercel |
| Full-stack Docker | Railway |
| Container control | Fly.io |
| Enterprise | AWS / GCP |

## Final Output Template
```
Stack Decision for [Project]:

Framework:    [choice]     → [reason]
Database:     [choice]     → [reason]
ORM:          [choice]     → [reason]
Auth:         [choice]     → [reason]
UI Library:   [choice]     → [reason]
Testing:      [choice]     → [reason]
Deploy:       [choice]     → [reason]

Estimated setup time: [N] hours
Monthly infra cost:   $[N] (at early scale)
```
