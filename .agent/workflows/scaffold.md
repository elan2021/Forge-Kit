# Workflow: /scaffold

**Trigger:** `/scaffold`

**Purpose:** Generate the complete project structure and all boilerplate files for a Next.js + tRPC + Prisma project, ready to run.

---

## Execution Steps

### STEP 1 — Acknowledge
```
⚙️ SCAFFOLDER ACTIVATED
════════════════════════════════════════
Generating project structure...
```

---

### STEP 2 — Generate Config Files

Activate @scaffolder. Generate in this order:

#### `package.json`
Full deps: next, react, typescript, tailwindcss, prisma, @prisma/client, trpc, zod, next-auth, react-hook-form, @hookform/resolvers, sonner, lucide-react, clsx, tailwind-merge

#### `tsconfig.json`
```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  }
}
```

#### `.env.example`
Full documented template with all required vars

#### `.gitignore`
Comprehensive: node_modules, .env, .next, dist, coverage

#### `docker-compose.yml`
PostgreSQL + Redis for local dev

---

### STEP 3 — Generate Folder Structure

Create all directories and index files:
```
src/
├── app/
│   ├── (auth)/login/page.tsx
│   ├── (auth)/register/page.tsx
│   ├── (dashboard)/layout.tsx
│   ├── (dashboard)/dashboard/page.tsx
│   ├── api/auth/[...nextauth]/route.ts
│   ├── api/trpc/[trpc]/route.ts
│   ├── layout.tsx
│   └── page.tsx
├── components/ui/     (shadcn components)
├── server/
│   ├── routers/index.ts
│   └── trpc.ts
├── lib/
│   ├── auth.ts
│   ├── db.ts
│   ├── trpc.ts
│   └── utils.ts
└── types/index.ts
prisma/
├── schema.prisma
└── seed.ts
middleware.ts
```

---

### STEP 4 — Generate Core Files

Output full content of each file:
- `src/lib/db.ts` — Prisma singleton
- `src/lib/auth.ts` — NextAuth config
- `src/lib/trpc.ts` — tRPC client
- `src/server/trpc.ts` — tRPC server base
- `src/lib/utils.ts` — `cn()` helper
- `middleware.ts` — route protection
- `prisma/schema.prisma` — data models

---

### STEP 5 — Completion Summary

```
✅ SCAFFOLD COMPLETE
════════════════════════════════════════

Generated: [N] files
Ready to run:
  1. npm install
  2. docker compose up -d
  3. cp .env.example .env  (fill in values)
  4. npx prisma db push
  5. npm run dev
```
