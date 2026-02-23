# Skill: db-schema
# Database Schema Design with Prisma

## Purpose
Patterns and rules for designing production-grade Prisma schemas.

## Core Patterns

### Standard Model Template
Every model should follow this pattern:
```prisma
model ModelName {
  // Identity
  id        String   @id @default(cuid())
  
  // Timestamps
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  deletedAt DateTime?  // soft delete (optional, for user-facing data)

  // Fields
  // ...your fields here

  // Relations
  // ...your relations here

  // Indexes
  @@index([fieldName])
  
  // Table name (always snake_case)
  @@map("model_names")
}
```

### Relationships

#### One-to-Many
```prisma
model User {
  id    String @id @default(cuid())
  posts Post[]
  @@map("users")
}

model Post {
  id       String @id @default(cuid())
  authorId String
  author   User   @relation(fields: [authorId], references: [id], onDelete: Cascade)
  @@index([authorId])
  @@map("posts")
}
```

#### Many-to-Many (explicit join table)
```prisma
model Post {
  id   String      @id @default(cuid())
  tags PostToTag[]
  @@map("posts")
}

model Tag {
  id    String      @id @default(cuid())
  name  String      @unique
  posts PostToTag[]
  @@map("tags")
}

model PostToTag {
  postId String
  tagId  String
  post   Post   @relation(fields: [postId], references: [id], onDelete: Cascade)
  tag    Tag    @relation(fields: [tagId], references: [id], onDelete: Cascade)
  @@id([postId, tagId])
  @@map("post_to_tags")
}
```

## Rules
1. Always `@id @default(cuid())` — CUID2 is URL-safe and collision-resistant
2. Always `createdAt` + `updatedAt` on every model
3. `deletedAt DateTime?` for soft delete on user data (posts, accounts, etc)
4. `@@index([foreignKeyField])` on EVERY foreign key column
5. `@@map("snake_case")` on every model
6. Use `onDelete: Cascade` for child records that shouldn't exist without parent
7. Use `onDelete: Restrict` for records that should block parent deletion

## Common Enums
```prisma
enum UserRole {
  USER
  ADMIN
}

enum Status {
  ACTIVE
  INACTIVE
  PENDING
  ARCHIVED
}
```
