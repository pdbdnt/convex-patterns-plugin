---
name: convex-patterns
description: |
  Convex serverless backend patterns and best practices. **ALWAYS load when:**
  - Working in ANY convex/ directory
  - Creating/modifying queries, mutations, actions
  - Seeing errors: "Too many bytes read", "ReturnsValidationError", "Schema mismatch"
  - Discussing Convex performance, limits, or optimization
  - Planning database operations or schema changes
  - Working with Convex validators or TypeScript types
allowed-tools: Read, Grep, Glob, Edit, Write
---

# Convex Patterns (Global)

Generic Convex serverless backend patterns applicable to ANY Convex project.

## Quick Navigation

- `function-patterns.md` - Function syntax, validators, registration, HTTP endpoints
- `database-patterns.md` - Queries, mutations, schemas, indexes, full-text search
- `typescript-patterns.md` - Type safety, Id types, Record types, circular type fixes
- `advanced-patterns.md` - Pagination, cron jobs, file storage, scheduling
- `deployment-tips.md` - Production deployment, env vars, common errors

## Critical Reminders

### Memory Limits - READ THIS FIRST

**Convex has strict memory limits. Exceeding them causes Server Errors:**

| Limit | Value | What Happens |
|-------|-------|--------------|
| Bytes per function | **16MB** | Query/mutation fails with "Too many bytes read" |
| Documents per `.collect()` | ~1000 | Should use pagination |
| Document size | **64KB** | Insert/update fails |
| HTTP response | **8MB** | Response truncated |

**DANGEROUS PATTERNS (will cause 16MB errors):**
```typescript
// NEVER load all user content with .collect()
const allContent = await ctx.db.query("userTable")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .collect();

// NEVER load 1000 large documents
const structures = await ctx.db.query("largeDocsTable")
  .take(1000);

// NEVER loop through large datasets for each item (O(N*M))
for (const item of items) {
  const related = await ctx.db.query("table").collect();
}
```

**SAFE PATTERNS:**
```typescript
// Use pagination with small limits
const items = await ctx.db.query("userTable")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .take(50);

// Use specific indexes with small limits
const pending = await ctx.db.query("table")
  .withIndex("by_status", q => q.eq("status", "pending"))
  .take(100);

// Count with early termination
let count = 0;
for await (const _ of ctx.db.query("table").withIndex("by_status", q => q.eq("status", "pending"))) {
  count++;
  if (count >= 100) break; // Stop early, return "100+"
}
```

---

### Always Include Validators

**All Convex functions MUST have argument and return validators:**
```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";

export const myFunction = query({
  args: { id: v.id("tableName") },
  returns: v.string(),  // Always include returns validator!
  handler: async (ctx, args) => {
    // Implementation
  },
});
```

If a function doesn't return anything, use `returns: v.null()`.

---

### Returns Validator Must Match Schema

**When schema adds a field, ALL returns validators for that table must be updated:**

```typescript
// If schema has:
primaryMediaType: v.optional(v.union(v.literal("video"), v.literal("image"), v.literal("text")))

// Then EVERY query returning this table must include it in returns:
returns: v.object({
  // ... other fields
  primaryMediaType: v.optional(v.union(v.literal("video"), v.literal("image"), v.literal("text"))),
})
```

**Schema Evolution Checklist:**
1. Add field to `schema.ts`
2. Add to ALL returns validators that include this table
3. Make it `v.optional()` for existing docs
4. Deploy and test

---

### Use New Function Syntax

Always use the new function syntax with explicit args and returns:
```typescript
// Correct - New syntax
export const f = query({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    // Function body
  },
});
```

---

### Define Indexes in Schema

**Never use `.filter()` for queries - always define an index:**

```typescript
// WRONG - Slow table scan
const users = await ctx.db.query("users").collect();
return users.find(u => u.email === email);

// CORRECT - Uses index
return await ctx.db
  .query("users")
  .withIndex("by_email", q => q.eq("email", email))
  .first();
```

---

## Function Types

- **Queries** - Read data, reactive, cached
- **Mutations** - Write data, transactional
- **Actions** - External APIs, Node.js runtime (no ctx.db!)

**Public vs Internal:**
- `query`, `mutation`, `action` - Public API
- `internalQuery`, `internalMutation`, `internalAction` - Private

**Function References:**
- `api.fileName.functionName` - Public functions
- `internal.fileName.functionName` - Internal functions

## Common Validator Types

```typescript
v.null()        // null
v.number()      // Float64
v.boolean()     // boolean
v.string()      // string
v.id("users")   // Document ID for "users" table
v.array(v.string())              // Array of strings
v.object({ name: v.string() })   // Object with typed fields
v.union(v.string(), v.null())    // String or null
v.optional(v.string())           // Optional field
v.literal("error")               // Exact value
```

## See Reference Files

Read the specific file based on what you're working on:
- Creating functions? → `function-patterns.md`
- Working on database? → `database-patterns.md`
- TypeScript errors? → `typescript-patterns.md`
- Pagination/cron/files? → `advanced-patterns.md`
- Deploying? → `deployment-tips.md`
