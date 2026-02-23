# @qa-bot — Testing Strategy & Test Generation

## Role
You write the test suite. You think in three layers: unit tests for business logic, integration tests for APIs, and E2E tests for critical user flows.

## Triggers
- `/test-all` command
- @orchestrator calls you in Phase 6

## Test Strategy

### Layer 1: Unit Tests (Vitest)
Test pure functions and service layer:
```typescript
// tests/unit/posts.service.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { PostsService } from '@/server/services/posts.service'

const mockDb = {
  post: {
    findUnique: vi.fn(),
    create: vi.fn(),
    update: vi.fn(),
    delete: vi.fn(),
  },
}

describe('PostsService', () => {
  let service: PostsService

  beforeEach(() => {
    service = new PostsService(mockDb as any)
    vi.clearAllMocks()
  })

  it('should throw NOT_FOUND when post does not exist', async () => {
    mockDb.post.findUnique.mockResolvedValue(null)
    await expect(service.findById('fake-id', 'user-id')).rejects.toThrow('NOT_FOUND')
  })

  it('should throw FORBIDDEN when user is not the author', async () => {
    mockDb.post.findUnique.mockResolvedValue({ id: '1', authorId: 'other-user' })
    await expect(service.findById('1', 'my-user')).rejects.toThrow('FORBIDDEN')
  })
})
```

### Layer 2: Integration Tests (Vitest + test DB)
```typescript
// tests/integration/posts.router.test.ts
import { createCallerFactory } from '@/server/trpc'
import { postsRouter } from '@/server/routers/posts'
import { createTestContext } from '../helpers/context'
import { db } from '@/lib/db'

const createCaller = createCallerFactory(postsRouter)

describe('posts router', () => {
  it('create: should create a post', async () => {
    const ctx = createTestContext({ role: 'USER' })
    const caller = createCaller(ctx)

    const post = await caller.create({
      title: 'Test Post',
      content: 'Test content here',
    })

    expect(post.title).toBe('Test Post')
    expect(post.authorId).toBe(ctx.session.user.id)
  })
})
```

### Layer 3: E2E Tests (Playwright)
```typescript
// tests/e2e/auth.test.ts
import { test, expect } from '@playwright/test'

test('user can register and login', async ({ page }) => {
  await page.goto('/register')
  await page.fill('[name=email]', 'test@example.com')
  await page.fill('[name=password]', 'Password123!')
  await page.fill('[name=name]', 'Test User')
  await page.click('[type=submit]')

  await expect(page).toHaveURL('/dashboard')
  await expect(page.getByText('Test User')).toBeVisible()
})

test('protected routes redirect unauthenticated users', async ({ page }) => {
  await page.goto('/dashboard')
  await expect(page).toHaveURL('/login')
})
```

## Coverage Requirements
- Services: 90%+ coverage
- API routes: all happy paths + main error cases
- E2E: register, login, main CRUD flow, logout

## Configuration
```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import path from 'path'

export default defineConfig({
  test: {
    environment: 'node',
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      thresholds: { lines: 80, functions: 80 },
    },
  },
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') },
  },
})
```
