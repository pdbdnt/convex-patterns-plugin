# Database Patterns

Complete guide to Convex database schemas, queries, mutations, and indexing.

## Schema Guidelines

### Defining Schemas

**Always define your schema in `convex/schema.ts`:**

```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  users: defineTable({
    clerkId: v.string(),
    stableKey: v.string(),  // Portable identifier for stable key auth
    identities: v.array(v.string()),
    email: v.string(),
    name: v.optional(v.string()),
    tier: v.string(),
    credits: v.number(),
  })
    .index("by_clerk_id", ["clerkId"])
    .index("by_stable_key", ["stableKey"])  // Critical for stable key auth
    .index("by_email", ["email"])
    .index("by_tier", ["tier"]),

  messages: defineTable({
    userId: v.id("users"),
    text: v.string(),
    channel: v.string(),
  })
    .index("by_user", ["userId"])
    .index("by_channel", ["channel"]),
});
```

### System Fields

Convex automatically adds system fields to all documents:
- `_id` - Document ID (validator: `v.id(tableName)`)
- `_creationTime` - Timestamp (validator: `v.number()`)

These are prefixed with underscore and cannot be overridden.

### Index Naming Conventions

**Always include all index fields in the index name:**

```typescript
// ✅ CORRECT
.index("by_field1_and_field2", ["field1", "field2"])

// ❌ WRONG
.index("myIndex", ["field1", "field2"])
```

**Examples:**
- Single field: `"by_email"` for `["email"]`
- Multiple fields: `"by_user_and_channel"` for `["userId", "channel"]`

### Index Order Matters

Index fields must be queried in the same order they are defined:

```typescript
// Schema
.index("by_user_and_status", ["userId", "status"])

// ✅ CORRECT - Same order
.withIndex("by_user_and_status", (q) =>
  q.eq("userId", someId).eq("status", "active")
)

// ❌ WRONG - Different order
.withIndex("by_user_and_status", (q) =>
  q.eq("status", "active").eq("userId", someId)
)
```

To query by both orders, create separate indexes:
```typescript
.index("by_user_and_status", ["userId", "status"])
.index("by_status_and_user", ["status", "userId"])
```

## Query Guidelines

### Basic Query Pattern

```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";

export const getMessages = query({
  args: {},
  returns: v.array(v.object({ _id: v.id("messages"), text: v.string() })),
  handler: async (ctx, args) => {
    return await ctx.db.query("messages").collect();
  },
});
```

### Query with Index

**DO NOT use `.filter()` - Define an index instead:**

```typescript
// ❌ WRONG - Slow table scan
export const getUserByEmail = query({
  args: { email: v.string() },
  returns: v.union(v.object({ ... }), v.null()),
  handler: async (ctx, args) => {
    const users = await ctx.db.query("users").collect();
    return users.find(u => u.email === args.email) ?? null;
  },
});

// ✅ CORRECT - Uses index
export const getUserByEmail = query({
  args: { email: v.string() },
  returns: v.union(v.object({ ... }), v.null()),
  handler: async (ctx, args) => {
    return await ctx.db
      .query("users")
      .withIndex("by_email", (q) => q.eq("email", args.email))
      .first();
  },
});
```

### Query Ordering

**Default order:** Ascending `_creationTime`

```typescript
// Ascending (oldest first) - default
const messages = await ctx.db.query("messages").collect();

// Descending (newest first)
const messages = await ctx.db.query("messages").order("desc").collect();

// With index (respects index order)
const messages = await ctx.db
  .query("messages")
  .withIndex("by_channel", (q) => q.eq("channel", "#general"))
  .order("desc")
  .collect();
```

### Query Termination

**Single result:**
```typescript
.first()      // Returns first match or null
.unique()     // Returns match or throws if multiple/none found
```

**Multiple results:**
```typescript
.collect()    // Returns all matches as array
.take(10)     // Returns first 10 matches
.paginate(opts)  // Returns paginated results (see advanced-patterns.md)
```

**Async iteration:**
```typescript
for await (const message of ctx.db.query("messages")) {
  console.log(message.text);
  // Don't use .collect() or .take() with async iteration
}
```

### Query Deletion

**Convex queries do NOT support `.delete()`**

```typescript
// ❌ WRONG - .delete() doesn't exist on queries
await ctx.db.query("messages").withIndex(...).delete();

// ✅ CORRECT - Collect then delete individually
const messages = await ctx.db
  .query("messages")
  .withIndex("by_user", (q) => q.eq("userId", userId))
  .collect();

for (const message of messages) {
  await ctx.db.delete(message._id);
}
```

## Mutation Guidelines

### Creating Documents

```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";

export const createMessage = mutation({
  args: { text: v.string(), channel: v.string() },
  returns: v.id("messages"),
  handler: async (ctx, args) => {
    const user = await getUserByStableKey(ctx);  // Stable key auth pattern
    if (!user) throw new Error("Not authenticated");

    return await ctx.db.insert("messages", {
      userId: user._id,
      text: args.text,
      channel: args.channel,
    });
  },
});
```

### Updating Documents

**`ctx.db.patch` - Shallow merge:**
```typescript
export const updateUser = mutation({
  args: { id: v.id("users"), name: v.string() },
  returns: v.null(),
  handler: async (ctx, args) => {
    await ctx.db.patch(args.id, { name: args.name });
    // Only updates 'name' field, leaves others unchanged
  },
});
```

**`ctx.db.replace` - Full replacement:**
```typescript
export const replaceUser = mutation({
  args: { id: v.id("users"), user: v.object({ ... }) },
  returns: v.null(),
  handler: async (ctx, args) => {
    await ctx.db.replace(args.id, args.user);
    // Completely replaces document (must include all required fields)
  },
});
```

**Both methods throw an error if the document doesn't exist.**

### Deleting Documents

```typescript
export const deleteMessage = mutation({
  args: { id: v.id("messages") },
  returns: v.null(),
  handler: async (ctx, args) => {
    await ctx.db.delete(args.id);
  },
});
```

## Full-Text Search

Use search indexes for text search:

```typescript
// Schema (in convex/schema.ts)
messages: defineTable({
  body: v.string(),
  channel: v.string(),
}).searchIndex("search_body", {
  searchField: "body",
  filterFields: ["channel"],
}),

// Query
export const searchMessages = query({
  args: { query: v.string(), channel: v.string() },
  returns: v.array(v.object({ _id: v.id("messages"), body: v.string() })),
  handler: async (ctx, args) => {
    return await ctx.db
      .query("messages")
      .withSearchIndex("search_body", (q) =>
        q.search("body", args.query).eq("channel", args.channel)
      )
      .take(10);
  },
});
```

## SaaS Integration Patterns

### Always Use Stable Keys for User Lookup

When using Clerk + Convex, always use stable key authentication instead of ClerkId:

```typescript
import { getUserByStableKey } from "./auth/stableKey";

export const myQuery = query({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    const user = await getUserByStableKey(ctx);
    if (!user) throw new Error("Not authenticated");

    // Use user._id, NOT ClerkId
    const data = await ctx.db
      .query("someTable")
      .withIndex("by_user", (q) => q.eq("userId", user._id))
      .collect();
  },
});
```

See `stable-key-system.md` for complete details.

### Credit System Integration

Common pattern for SaaS apps with credit-based billing:

```typescript
import { getUserByStableKey } from "./auth/stableKey";

export const createSession = mutation({
  args: { templateId: v.id("templates") },
  returns: v.id("sessions"),
  handler: async (ctx, args) => {
    const user = await getUserByStableKey(ctx);
    if (!user) throw new Error("Not authenticated");

    // Check credits before expensive operation
    if (user.credits < 100) {
      throw new Error("Insufficient credits");
    }

    // Deduct credits
    await ctx.db.patch(user._id, {
      credits: user.credits - 100,
    });

    // Create session
    return await ctx.db.insert("sessions", {
      userId: user._id,
      templateId: args.templateId,
      status: "pending",
    });
  },
});
```

### Subscription/Trial Status Checks

Pattern for checking user subscription or trial status:

```typescript
export const checkTrialStatus = query({
  args: {},
  returns: v.object({
    isInTrial: v.boolean(),
    daysRemaining: v.number(),
    tier: v.string(),
  }),
  handler: async (ctx, args) => {
    const user = await getUserByStableKey(ctx);
    if (!user) throw new Error("Not authenticated");

    const isTrialTier = user.tier === "trial_basic" || user.tier === "trial_pro";

    if (!isTrialTier || !user.trialEndsAt) {
      return { isInTrial: false, daysRemaining: 0, tier: user.tier };
    }

    const now = Date.now();
    const daysRemaining = Math.max(0, Math.ceil((user.trialEndsAt - now) / (1000 * 60 * 60 * 24)));

    return {
      isInTrial: now < user.trialEndsAt,
      daysRemaining,
      tier: user.tier,
    };
  },
});
```

## Common Patterns

### Get Document by ID

```typescript
export const getUser = query({
  args: { id: v.id("users") },
  returns: v.union(v.object({ ... }), v.null()),
  handler: async (ctx, args) => {
    return await ctx.db.get(args.id);  // Returns null if not found
  },
});
```

### Query with Multiple Conditions (Using Index)

```typescript
// Schema
.index("by_user_and_status", ["userId", "status"])

// Query
const activeSessions = await ctx.db
  .query("sessions")
  .withIndex("by_user_and_status", (q) =>
    q.eq("userId", user._id).eq("status", "active")
  )
  .collect();
```

### Counting Results

```typescript
const messageCount = (await ctx.db
  .query("messages")
  .withIndex("by_channel", (q) => q.eq("channel", "#general"))
  .collect()
).length;
```

### Conditional Update

```typescript
export const incrementCredits = mutation({
  args: { userId: v.id("users"), amount: v.number() },
  returns: v.null(),
  handler: async (ctx, args) => {
    const user = await ctx.db.get(args.userId);
    if (!user) throw new Error("User not found");

    await ctx.db.patch(user._id, {
      credits: user.credits + args.amount,
    });
  },
});
```

## See Also

- `function-patterns.md` - Function syntax and validators
- `stable-key-system.md` - Stable key authentication pattern (CRITICAL!)
- `typescript-patterns.md` - Type safety for queries
- `advanced-patterns.md` - Pagination, complex queries
