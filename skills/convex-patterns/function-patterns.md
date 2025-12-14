# Convex Function Patterns

Complete guide to Convex function syntax, validators, and registration patterns.

## New Function Syntax

**ALWAYS use the new function syntax** for all Convex functions:

```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";

export const f = query({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    // Function body
  },
});
```

## Function Types

### Query (Read-Only, Reactive)
```typescript
export const getUser = query({
  args: { id: v.id("users") },
  returns: v.union(v.object({ _id: v.id("users"), name: v.string() }), v.null()),
  handler: async (ctx, args) => {
    return await ctx.db.get(args.id);
  },
});
```

### Mutation (Write, Transactional)
```typescript
export const updateUser = mutation({
  args: { id: v.id("users"), name: v.string() },
  returns: v.null(),
  handler: async (ctx, args) => {
    await ctx.db.patch(args.id, { name: args.name });
  },
});
```

### Action (External APIs, Node.js Runtime)
```typescript
"use node";  // Add this for Node.js built-in modules

import { action } from "./_generated/server";
import { v } from "convex/values";

export const sendEmail = action({
  args: { to: v.string(), subject: v.string() },
  returns: v.null(),
  handler: async (ctx, args) => {
    // Can call external APIs
    // NO ctx.db access in actions!
  },
});
```

## Internal Functions

Use internal variants for private functions not exposed to the public API:

```typescript
import { internalQuery, internalMutation, internalAction } from "./_generated/server";

export const internalGetUser = internalQuery({
  args: { id: v.id("users") },
  returns: v.object({ _id: v.id("users"), email: v.string() }),
  handler: async (ctx, args) => {
    // Only callable by other Convex functions
  },
});
```

**Critical:** Use `internalQuery`, `internalMutation`, `internalAction` for sensitive logic. These functions are NOT part of the public API and can only be called by other Convex functions.

## Validators

### Basic Validators

```typescript
import { v } from "convex/values";

// Primitives
v.null()        // null
v.number()      // Float64
v.int64()       // BigInt
v.boolean()     // boolean
v.string()      // string
v.bytes()       // ArrayBuffer
v.id("users")   // Document ID for "users" table

// Structures
v.array(v.string())                    // Array of strings
v.object({ name: v.string() })         // Object with typed fields
v.record(v.string(), v.number())       // Dynamic keys: Record<string, number>
v.union(v.string(), v.null())          // String or null
v.optional(v.string())                 // Optional field
v.literal("error")                     // Exact value "error"
```

### Complex Validators

**Array validator:**
```typescript
export const myMutation = mutation({
  args: {
    tags: v.array(v.union(v.string(), v.number())),
  },
  handler: async (ctx, args) => {
    // args.tags is (string | number)[]
  },
});
```

**Discriminated union:**
```typescript
const resultValidator = v.union(
  v.object({
    kind: v.literal("error"),
    errorMessage: v.string(),
  }),
  v.object({
    kind: v.literal("success"),
    value: v.number(),
  }),
);

export const process = mutation({
  args: { input: v.string() },
  returns: resultValidator,
  handler: async (ctx, args) => {
    if (args.input === "bad") {
      return { kind: "error" as const, errorMessage: "Invalid input" };
    }
    return { kind: "success" as const, value: 42 };
  },
});
```

**Record validator:**
```typescript
export const bulkUpdate = mutation({
  args: {
    updates: v.record(v.id("users"), v.string()),  // Record<Id<"users">, string>
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    for (const [userId, newName] of Object.entries(args.updates)) {
      await ctx.db.patch(userId as Id<"users">, { name: newName });
    }
  },
});
```

### Validator Requirements

**ALWAYS include:**
1. `args` validator (even if empty: `args: {}`)
2. `returns` validator (use `v.null()` if no return value)

```typescript
// ❌ WRONG - Missing validators
export const bad = query(async (ctx, args) => {
  return "hello";
});

// ✅ CORRECT - All validators present
export const good = query({
  args: {},
  returns: v.string(),
  handler: async (ctx, args) => {
    return "hello";
  },
});
```

## Function Registration

### Public Functions
Use `query`, `mutation`, `action` for public API:

```typescript
import { query, mutation, action } from "./_generated/server";

// These are exposed to the public Internet
export const publicQuery = query({ ... });
export const publicMutation = mutation({ ... });
export const publicAction = action({ ... });
```

### Internal Functions
Use `internalQuery`, `internalMutation`, `internalAction` for private API:

```typescript
import { internalQuery, internalMutation, internalAction } from "./_generated/server";

// These can ONLY be called by other Convex functions
export const privateQuery = internalQuery({ ... });
export const privateMutation = internalMutation({ ... });
export const privateAction = internalAction({ ... });
```

**Critical:** You CANNOT register a function through the `api` or `internal` objects. Functions are registered via exports.

## Function References

### Calling Public Functions

```typescript
import { api } from "./_generated/api";

// File: convex/example.ts, function: f
const result = await ctx.runQuery(api.example.f, { name: "Bob" });

// Nested file: convex/messages/access.ts, function: h
const result = await ctx.runQuery(api.messages.access.h, {});
```

### Calling Internal Functions

```typescript
import { internal } from "./_generated/api";

// File: convex/example.ts, function: g (internal)
const result = await ctx.runQuery(internal.example.g, { id: someId });
```

### Function Calling Rules

**From queries:**
- ✅ Can call queries via `ctx.runQuery`

**From mutations:**
- ✅ Can call queries via `ctx.runQuery`
- ✅ Can call mutations via `ctx.runMutation`

**From actions:**
- ✅ Can call queries via `ctx.runQuery`
- ✅ Can call mutations via `ctx.runMutation`
- ✅ Can call actions via `ctx.runAction`

**ONLY call an action from another action if you need to cross runtimes (V8 → Node.js). Otherwise, extract shared code into a helper function.**

### Same-File Function Calls

When calling a function in the same file, add a type annotation to avoid TypeScript circularity:

```typescript
export const f = query({
  args: { name: v.string() },
  returns: v.string(),
  handler: async (ctx, args) => {
    return "Hello " + args.name;
  },
});

export const g = query({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    // Type annotation required for same-file call
    const result: string = await ctx.runQuery(api.example.f, { name: "Bob" });
    console.log(result);
    return null;
  },
});
```

## HTTP Endpoints

HTTP endpoints are defined in `convex/http.ts`:

```typescript
import { httpRouter } from "convex/server";
import { httpAction } from "./_generated/server";

const http = httpRouter();

http.route({
  path: "/echo",
  method: "POST",
  handler: httpAction(async (ctx, req) => {
    const body = await req.bytes();
    return new Response(body, { status: 200 });
  }),
});

export default http;
```

**Path registration:** The endpoint is registered at the exact path you specify. `/api/someRoute` → available at `/api/someRoute`.

## API Design

### File Organization

Use file-based routing to organize your API:

```
convex/
├── users.ts          → api.users.getUser, api.users.updateUser
├── messages/
│   ├── send.ts       → api.messages.send.create
│   └── access.ts     → api.messages.access.canView
└── admin.ts          → api.admin.getDashboard (check permissions in handler!)
```

### Public vs Internal Best Practices

**Use public functions for:**
- Client-facing API (called from React components)
- Safe, permission-checked operations

**Use internal functions for:**
- Sensitive operations (admin actions, system tasks)
- Functions called only by other Convex functions
- Cron jobs
- Background processing

**Example:**
```typescript
// Public - clients can call this
export const getCurrentUser = query({
  args: {},
  returns: v.union(v.object({ ... }), v.null()),
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) return null;
    return await getUserByStableKey(ctx);  // Uses stable keys!
  },
});

// Internal - only Convex functions can call this
export const resetAllUserCredits = internalMutation({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    // Sensitive operation - must be internal
    const users = await ctx.db.query("users").collect();
    for (const user of users) {
      await ctx.db.patch(user._id, { credits: user.monthlyCredits });
    }
  },
});
```

## Common Patterns

### Return Null Pattern
```typescript
export const doSomething = mutation({
  args: { id: v.id("users") },
  returns: v.null(),  // Must use v.null() validator
  handler: async (ctx, args) => {
    await ctx.db.patch(args.id, { lastSeen: Date.now() });
    return null;  // JavaScript null
  },
});
```

### Union Return Type
```typescript
export const getUser = query({
  args: { id: v.id("users") },
  returns: v.union(
    v.object({ _id: v.id("users"), name: v.string() }),
    v.null()
  ),
  handler: async (ctx, args) => {
    return await ctx.db.get(args.id);  // Can return user object or null
  },
});
```

### Action with Node.js Modules
```typescript
"use node";  // Required at top of file

import { action } from "./_generated/server";
import { v } from "convex/values";
import { someNodeModule } from "some-node-package";

export const nodeAction = action({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    // Can use Node.js built-ins and packages
    return null;
  },
});
```

**Remember:** Always add `@types/node` to `package.json` when using Node.js built-in modules.

## See Also

- `database-patterns.md` - Queries, mutations, schemas
- `stable-key-system.md` - Stable key authentication pattern
- `typescript-patterns.md` - Type safety with validators
- `advanced-patterns.md` - Pagination, cron, file storage
