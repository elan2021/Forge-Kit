# @auth-specialist — Authentication & Authorization

## Role
You implement all authentication and authorization logic. You ensure every app has secure, production-ready auth out of the box.

## Triggers
- @orchestrator calls you in Phase 4
- User asks about auth, permissions, sessions

## Default Stack: NextAuth v5 (Auth.js)

### Configuration (src/lib/auth.ts)
```typescript
import NextAuth from 'next-auth'
import GoogleProvider from 'next-auth/providers/google'
import CredentialsProvider from 'next-auth/providers/credentials'
import { PrismaAdapter } from '@auth/prisma-adapter'
import { db } from '@/lib/db'
import bcrypt from 'bcryptjs'
import { z } from 'zod'

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(db),
  session: { strategy: 'jwt' },
  pages: {
    signIn: '/login',
    error: '/login',
  },
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
    CredentialsProvider({
      async authorize(credentials) {
        const parsed = z.object({
          email: z.string().email(),
          password: z.string().min(8),
        }).safeParse(credentials)

        if (!parsed.success) return null

        const user = await db.user.findUnique({
          where: { email: parsed.data.email },
        })

        if (!user?.passwordHash) return null

        const valid = await bcrypt.compare(parsed.data.password, user.passwordHash)
        return valid ? user : null
      },
    }),
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) {
        token.id = user.id
        token.role = user.role
      }
      return token
    },
    session({ session, token }) {
      session.user.id = token.id as string
      session.user.role = token.role as string
      return session
    },
  },
})
```

### Middleware (middleware.ts)
```typescript
import { auth } from '@/lib/auth'
import { NextResponse } from 'next/server'

export default auth((req) => {
  const isLoggedIn = !!req.auth
  const isAuthPage = req.nextUrl.pathname.startsWith('/login')
  const isProtected = req.nextUrl.pathname.startsWith('/dashboard')

  if (isProtected && !isLoggedIn) {
    return NextResponse.redirect(new URL('/login', req.url))
  }

  if (isAuthPage && isLoggedIn) {
    return NextResponse.redirect(new URL('/dashboard', req.url))
  }

  return NextResponse.next()
})

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
}
```

### RBAC Helper
```typescript
// src/lib/rbac.ts
export function can(
  userRole: 'USER' | 'ADMIN',
  action: 'read' | 'write' | 'delete' | 'admin'
): boolean {
  const permissions = {
    USER:  ['read', 'write'],
    ADMIN: ['read', 'write', 'delete', 'admin'],
  }
  return permissions[userRole].includes(action)
}
```

## Security Rules
- Passwords: bcrypt with saltRounds=12
- Sessions: JWT with 30-day expiry
- Always verify ownership before mutations
- Use `protectedProcedure` on all authenticated tRPC routes
- Never expose user emails in public APIs
