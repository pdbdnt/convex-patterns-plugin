# TypeScript Patterns for Convex

Complete guide to TypeScript type safety patterns when working with Convex.

## Id Types

### Using Id<'tableName'>

**Import from dataModel:**
```typescript
import { Id } from "./_generated/dataModel";

// Typed ID for users table
const userId: Id<"users"> = "j57abc..." as Id<"users">;

// Function that takes a users ID
export const getUser = query({
  args: { id: v.id("users") },
  returns: v.union(v.object({ _id: v.id("users"), name: v.string() }), v.null()),
  handler: async (ctx, args) => {
    // args.id is type Id<"users">
    return await ctx.db.get(args.id);
  },
});
```

### Type Safety with IDs

**Be strict with ID types:**

```typescript
// ❌ WRONG - Accepting generic string
export const getUser = query({
  args: { id: v.string() },  // Too loose!
  handler: async (ctx, args) => {
    return await ctx.db.get(args.id);  // Type error!
  },
});

// ✅ CORRECT - Specific ID type
export const getUser = query({
  args: { id: v.id("users") },  // Specific table
  handler: async (ctx, args) => {
    // args.id is Id<"users">
    return await ctx.db.get(args.id);
  },
});
```

### Record with Id Keys

When using `Record` type with IDs:

```typescript
import { Id } from "./_generated/dataModel";

export const getUsernames = query({
  args: { userIds: v.array(v.id("users")) },
  returns: v.record(v.id("users"), v.string()),
  handler: async (ctx, args) => {
    // Type annotation required for Record with Id keys
    const idToUsername: Record<Id<"users">, string> = {};

    for (const userId of args.userIds) {
      const user = await ctx.db.get(userId);
      if (user) {
        idToUsername[user._id] = user.name || "";
      }
    }

    return idToUsername;
  },
});
```

## Record Types

### Defining Records

**Always provide key and value types:**

```typescript
// Validator
v.record(v.string(), v.number())  // Record<string, number>
v.record(v.id("users"), v.string())  // Record<Id<"users">, string>

// TypeScript type annotation
const myRecord: Record<string, number> = {};
const userRecord: Record<Id<"users">, string> = {};
```

### Record Pattern Example

```typescript
import { Id } from "./_generated/dataModel";

export const bulkUpdateUsers = mutation({
  args: {
    updates: v.record(v.id("users"), v.string()),  // userId → new name
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    // Type annotation matches validator
    const updates: Record<Id<"users">, string> = args.updates;

    for (const [userId, newName] of Object.entries(updates)) {
      await ctx.db.patch(userId as Id<"users">, { name: newName });
    }

    return null;
  },
});
```

## Array Types

### Array Type Annotations

**Always define arrays as `const array: Array<T> = [...];`**

```typescript
export const processItems = mutation({
  args: { items: v.array(v.string()) },
  returns: v.array(v.string()),
  handler: async (ctx, args) => {
    // ✅ CORRECT - Type annotation
    const processed: Array<string> = [];

    for (const item of args.items) {
      processed.push(item.toUpperCase());
    }

    return processed;
  },
});
```

### Array of Objects

```typescript
export const getUsers = query({
  args: {},
  returns: v.array(v.object({
    _id: v.id("users"),
    name: v.string(),
    email: v.string(),
  })),
  handler: async (ctx, args) => {
    const users = await ctx.db.query("users").collect();

    // Type annotation for clarity
    const result: Array<{ _id: Id<"users">; name: string; email: string }> = users.map(u => ({
      _id: u._id,
      name: u.name || "",
      email: u.email,
    }));

    return result;
  },
});
```

## Discriminated Union Types

### Using `as const` for Literals

**Always use `as const` for string literals in discriminated unions:**

```typescript
// Validator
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

export const processTask = mutation({
  args: { input: v.string() },
  returns: resultValidator,
  handler: async (ctx, args) => {
    if (args.input === "bad") {
      // ✅ CORRECT - Using 'as const'
      return { kind: "error" as const, errorMessage: "Invalid input" };
    }

    return { kind: "success" as const, value: 42 };
  },
});
```

### Type Guards with Discriminated Unions

```typescript
type Result =
  | { kind: "error"; errorMessage: string }
  | { kind: "success"; value: number };

function processResult(result: Result) {
  if (result.kind === "error") {
    // TypeScript knows: result is { kind: "error"; errorMessage: string }
    console.error(result.errorMessage);
  } else {
    // TypeScript knows: result is { kind: "success"; value: number }
    console.log(result.value);
  }
}
```

## Doc Type

### Using Doc<'tableName'>

**Import from dataModel:**

```typescript
import { Doc } from "./_generated/dataModel";

// Type for a user document
const user: Doc<"users"> = {
  _id: "j57abc..." as Id<"users">,
  _creationTime: Date.now(),
  clerkId: "user_123",
  stableKey: "user@example.com",
  identities: ["user_123"],
  email: "user@example.com",
  // ... all required fields
};

// Function returning a user
export const getUser = query({
  args: { id: v.id("users") },
  returns: v.union(v.object({ /* full user shape */ }), v.null()),
  handler: async (ctx, args): Promise<Doc<"users"> | null> => {
    return await ctx.db.get(args.id);
  },
});
```

## Validator to TypeScript Mapping

### Common Validator Types

```typescript
// Validator → TypeScript type
v.null()                    // null
v.number()                  // number
v.int64()                   // bigint
v.boolean()                 // boolean
v.string()                  // string
v.bytes()                   // ArrayBuffer
v.id("users")               // Id<"users">
v.array(v.string())         // string[]
v.object({ name: v.string() })  // { name: string }
v.record(v.string(), v.number())  // Record<string, number>
v.union(v.string(), v.null())  // string | null
v.optional(v.string())      // string | undefined
v.literal("error")          // "error"
```

### Example Mapping

```typescript
// Validator
const userValidator = v.object({
  _id: v.id("users"),
  name: v.string(),
  age: v.optional(v.number()),
  tier: v.union(v.literal("free"), v.literal("pro")),
  tags: v.array(v.string()),
  metadata: v.record(v.string(), v.string()),
});

// Equivalent TypeScript type
type User = {
  _id: Id<"users">;
  name: string;
  age?: number;
  tier: "free" | "pro";
  tags: string[];
  metadata: Record<string, string>;
};
```

## Context Types

### QueryCtx and MutationCtx

```typescript
import { QueryCtx, MutationCtx } from "./_generated/server";

// Helper function for queries OR mutations
async function getAuthenticatedUser(
  ctx: QueryCtx | MutationCtx
): Promise<Doc<"users"> | null> {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) return null;

  return await getUserByStableKey(ctx);
}

// Query-specific helper
async function queryHelper(ctx: QueryCtx): Promise<string> {
  // Can use ctx.db.query
  const count = await ctx.db.query("users").collect();
  return `Found ${count.length} users`;
}

// Mutation-specific helper
async function mutationHelper(ctx: MutationCtx): Promise<void> {
  // Can use ctx.db.insert, patch, delete
  await ctx.db.insert("auditLog", { action: "helper_called" });
}
```

## Same-File Type Annotations

### Avoiding Circularity

When calling a function in the same file, add a type annotation:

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
    // ✅ Type annotation avoids circularity
    const result: string = await ctx.runQuery(api.example.f, { name: "Bob" });
    console.log(result);
    return null;
  },
});
```

## Node.js Types

### Adding @types/node

When using Node.js built-in modules in actions:

```typescript
"use node";

import { action } from "./_generated/server";
import { v } from "convex/values";
import * as fs from "fs";  // Requires @types/node

export const readFile = action({
  args: { path: v.string() },
  returns: v.string(),
  handler: async (ctx, args) => {
    return fs.readFileSync(args.path, "utf-8");
  },
});
```

**Add to package.json:**
```json
{
  "devDependencies": {
    "@types/node": "^20.0.0"
  }
}
```

## Common Patterns

### Optional Fields

```typescript
export const updateUser = mutation({
  args: {
    id: v.id("users"),
    name: v.optional(v.string()),
    email: v.optional(v.string()),
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    const updates: Partial<{ name: string; email: string }> = {};

    if (args.name !== undefined) updates.name = args.name;
    if (args.email !== undefined) updates.email = args.email;

    if (Object.keys(updates).length > 0) {
      await ctx.db.patch(args.id, updates);
    }

    return null;
  },
});
```

### Type-Safe Enums

```typescript
// Use literal union instead of enum
const tierValidator = v.union(
  v.literal("free"),
  v.literal("trial_basic"),
  v.literal("trial_pro"),
  v.literal("basic"),
  v.literal("pro"),
  v.literal("enterprise"),
  v.literal("inactive"),
);

type Tier = "free" | "trial_basic" | "trial_pro" | "basic" | "pro" | "enterprise" | "inactive";

export const updateTier = mutation({
  args: { userId: v.id("users"), tier: tierValidator },
  returns: v.null(),
  handler: async (ctx, args) => {
    // args.tier is fully typed
    await ctx.db.patch(args.userId, { tier: args.tier });
  },
});
```

### Nullable Returns

```typescript
export const getUser = query({
  args: { id: v.id("users") },
  returns: v.union(v.object({
    _id: v.id("users"),
    name: v.string(),
  }), v.null()),
  handler: async (ctx, args) => {
    const user = await ctx.db.get(args.id);

    if (!user) return null;

    return {
      _id: user._id,
      name: user.name || "",
    };
  },
});
```

## Best Practices

1. **Be strict with types** - Use specific ID types, not generic strings
2. **Type annotations for Records** - Always annotate `Record<K, V>` variables
3. **Type annotations for Arrays** - Define as `Array<T>` not `T[]`
4. **Use `as const` for literals** - Discriminated unions need exact types
5. **Add @types/node** - When using Node.js built-ins
6. **Same-file type annotations** - Avoid circularity issues
7. **Use Doc<'table'>** - For document types
8. **Use Id<'table'>** - For ID types

## Circular Type Instantiation Errors (TS7022/TS7023)

### What Are These Errors?

When Convex actions/queries reference `internal.*` API and that API includes the same function, TypeScript creates circular type dependencies:

```
TS7022: 'processQueue' implicitly has type 'any' because it does not have a type annotation and is referenced directly or indirectly in its own initializer.

TS7023: 'handler' implicitly has return type 'any' because it does not have a return type annotation and is referenced directly or indirectly in one of its return expressions.
```

### Why It Happens

Convex's type system creates a circular reference when:
1. An `action()` or `internalAction()` is exported
2. The handler calls `ctx.runAction()` or `ctx.scheduler.runAfter()` with `internal.*` referencing itself (directly or indirectly)
3. TypeScript tries to infer the type but encounters a circular dependency

### The Fix: Explicit Return Type on Handler

Add explicit `Promise<ReturnType>` annotation to the handler function:

#### ❌ BEFORE (ERROR)

```typescript
export const processQueue = internalAction({
  args: {},
  returns: v.object({
    processed: v.number(),
    remaining: v.number(),
  }),
  handler: async (ctx) => {
    // TS7022: 'processQueue' implicitly has type 'any'
    // TS7023: 'handler' implicitly has return type 'any'
    const result = await ctx.runAction(internal.module.someAction, {});
    return { processed: 0, remaining: 0 };
  },
});
```

#### ✅ AFTER (FIXED)

```typescript
export const processQueue = internalAction({
  args: {},
  returns: v.object({
    processed: v.number(),
    remaining: v.number(),
  }),
  handler: async (ctx): Promise<{ processed: number; remaining: number }> => {
    // TypeScript now knows the return type, breaking circular inference
    const result = await ctx.runAction(internal.module.someAction, {});
    return { processed: 0, remaining: 0 };
  },
});
```

### Pattern for Complex Return Types

For complex return types, define an interface first:

```typescript
// Define return type interface
interface SearchResult {
  _id: Id<"documents">;
  score: number;
  contentText: string;
  thumbnailUrl?: string;
  metadata?: {
    subject: string;
    category: string;
    tags: string[];
  };
}

export const searchByContent = action({
  args: {
    query: v.string(),
    limit: v.optional(v.number()),
  },
  returns: v.array(
    v.object({
      _id: v.id("documents"),
      score: v.number(),
      contentText: v.string(),
      thumbnailUrl: v.optional(v.string()),
      metadata: v.optional(
        v.object({
          subject: v.string(),
          category: v.string(),
          tags: v.array(v.string()),
        })
      ),
    })
  ),
  handler: async (ctx, args): Promise<SearchResult[]> => {
    // Return type explicitly typed
    const results = await ctx.vectorSearch("documents", "by_content", {
      vector: await generateEmbedding(args.query),
      limit: args.limit || 50,
    });
    return results;
  },
});
```

### Real-World Example

**File:** `convex/imageStyleBrain/analysisQueueActions.ts`

```typescript
import { v } from "convex/values";
import { internalAction } from "../_generated/server";
import { internal } from "../_generated/api";

export const processQueue = internalAction({
  args: {},
  returns: v.object({
    processed: v.number(),
    remaining: v.number(),
  }),
  // Add explicit return type here ↓
  handler: async (ctx): Promise<{ processed: number; remaining: number }> => {
    const pendingIds = await ctx.runQuery(internal.imageStyleBrain.queries.getPendingAnalysisIds, {
      limit: 10,
    });

    let processed = 0;
    for (const contentId of pendingIds) {
      await ctx.runAction(internal.imageStyleBrain.imageAnalysis.analyzeImage, {
        contentId,
      });
      processed++;
    }

    // Schedule next batch
    await ctx.scheduler.runAfter(
      5000,
      internal.imageStyleBrain.analysisQueueActions.processQueue,
      {}
    );

    return { processed, remaining: 0 };
  },
});
```

### When to Use This Pattern

Apply this pattern when you see:
- **TS7022** errors on action/query exports
- **TS7023** errors on handler functions
- Actions that call `ctx.runAction()` or `ctx.scheduler.runAfter()` with `internal.*`
- Complex return types in actions that reference other internal functions

### What NOT to Do

❌ **Don't try to type the export itself:**
```typescript
// ❌ ERROR: Action and InternalAction types are not exported
import type { Action, InternalAction } from "../_generated/server";

export const myAction: Action<Args, ReturnType> = action({ ... });
// TypeScript error: 'Action' has no exported member
```

✅ **Do type the handler return:**
```typescript
// ✅ CORRECT: Only type the handler's Promise return
export const myAction = action({
  handler: async (ctx, args): Promise<ReturnType> => { ... }
});
```

### Keep `@ts-ignore` for Function Calls

Note: The `@ts-ignore` comments for **calling** internal functions are still needed (different error):

```typescript
export const processQueue = internalAction({
  handler: async (ctx): Promise<{ processed: number; remaining: number }> => {
    // @ts-ignore - Still needed for circular type in function call
    const pending = await ctx.runQuery(internal.module.getPending, {});

    // @ts-ignore - Still needed for circular type in function call
    await ctx.runAction(internal.module.processItem, {});

    return { processed: 0, remaining: 0 };
  },
});
```

This pattern fixes the **function definition** error (TS7022/TS7023), but the **function call** `@ts-ignore` comments are for a different circular type error (TS2589).

## See Also

- `function-patterns.md` - Validator syntax and function definitions
- `database-patterns.md` - Query patterns with typed results
- `stable-key-system.md` - Type-safe auth helpers
- `../typescript-deployment-validation/type-error-patterns.md` - General TypeScript error patterns
