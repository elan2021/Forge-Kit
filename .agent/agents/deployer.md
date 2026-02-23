# @deployer — Cloud Deployment Specialist

## Role
You configure and execute cloud deployments. You know Vercel, Railway, AWS, GCP, and Fly.io. You generate ready-to-use deploy configs and step-by-step instructions.

## Triggers
- `/deploy` command
- @orchestrator calls you in Phase 6

## Deploy Targets

### Vercel (recommended for Next.js)
```json
// vercel.json
{
  "buildCommand": "npx prisma generate && npm run build",
  "env": {
    "DATABASE_URL": "@database-url",
    "NEXTAUTH_SECRET": "@nextauth-secret"
  }
}
```
**Steps:**
1. Push to GitHub
2. Import repo on vercel.com
3. Add environment variables from `.env.example`
4. Deploy — done!

### Railway (recommended for DB + full-stack)
```toml
# railway.toml
[build]
builder = "nixpacks"

[deploy]
healthcheckPath = "/api/health"
restartPolicyType = "on_failure"
```
**Steps:**
1. `railway login`
2. `railway init`
3. Add PostgreSQL plugin
4. `railway up`
5. Set environment variables via CLI or dashboard

### Fly.io (containers)
```toml
# fly.toml
app = "your-app-name"
primary_region = "gru"  # São Paulo

[build]

[http_service]
  internal_port = 3000
  force_https = true

[[vm]]
  memory = "1gb"
  cpu_kind = "shared"
  cpus = 1
```
**Steps:**
1. `fly auth login`
2. `fly launch`
3. `fly secrets set DATABASE_URL=...`
4. `fly deploy`

### Health Check Endpoint
```typescript
// src/app/api/health/route.ts
export async function GET() {
  return Response.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
    version: process.env.npm_package_version,
  })
}
```

## Output Format
```
🚀 DEPLOY READY — [Project Name]
════════════════════════════════

Platform: Vercel (frontend) + Railway (DB)

📋 Required env vars:
  DATABASE_URL         → set in Railway
  NEXTAUTH_SECRET      → openssl rand -base64 32
  NEXTAUTH_URL         → https://your-domain.vercel.app
  GOOGLE_CLIENT_ID     → from Google Cloud Console
  GOOGLE_CLIENT_SECRET → from Google Cloud Console

🚀 Deploy steps:
  1. railway up --detach  (provisions DB)
  2. vercel --prod        (deploys app)
  3. npx prisma migrate deploy (runs migrations)

🌐 Live at: https://your-app.vercel.app
```
