---
name: clerk-convex-auth
description: |
  Clerk + Convex authentication patterns with Stable Key system. **ALWAYS load when:**
  - Working on user authentication with Clerk + Convex
  - Creating user sync patterns between Clerk and Convex
  - Dealing with cross-environment user identity (dev/prod)
  - Seeing user lookup issues or duplicate users
  - Implementing protected routes or user queries
  - Working with getUserByStableKey or similar auth helpers
allowed-tools: Read, Grep, Glob, Edit, Write
---

# Clerk + Convex Authentication (Global)

Authentication patterns for integrating Clerk with Convex, including the Stable Key system for cross-environment user identity.

## Quick Navigation

- `stable-key-system.md` - Complete stable key implementation guide

## The Problem

**Clerk assigns different user IDs per environment:**
- Development: `user_2abc...`
- Production: `user_3xyz...`
- Staging: `user_4def...`

If you look up users by ClerkId, you'll create duplicate users when switching environments, or lose access to data.

## The Solution: Stable Keys

Use a **portable identifier** (normalized email or Clerk externalId) that stays the same across all environments.

### Core Pattern

```typescript
// convex/auth/stableKey.ts

import { QueryCtx, MutationCtx } from "./_generated/server";

// Derive stable key from Clerk identity
export function deriveStableKey(identity: { email?: string; tokenIdentifier: string }): string {
  // Current: normalized email
  // Future: Clerk externalId (swap point)
  const email = identity.email ?? identity.tokenIdentifier;
  return email.toLowerCase().trim();
}

// Get user by stable key (for queries)
export async function getUserByStableKey(ctx: QueryCtx | MutationCtx) {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) return null;

  const stableKey = deriveStableKey(identity);
  return await ctx.db
    .query("users")
    .withIndex("by_stable_key", q => q.eq("stableKey", stableKey))
    .first();
}

// Get or create user by stable key (for mutations)
export async function getOrCreateUserByStableKey(ctx: MutationCtx) {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) throw new Error("Not authenticated");

  const stableKey = deriveStableKey(identity);

  // Try to find existing user
  let user = await ctx.db
    .query("users")
    .withIndex("by_stable_key", q => q.eq("stableKey", stableKey))
    .first();

  if (user) {
    // Update identities array if this ClerkId is new
    if (!user.identities.includes(identity.subject)) {
      await ctx.db.patch(user._id, {
        clerkId: identity.subject,  // Update to current environment
        identities: [...user.identities, identity.subject],
      });
    }
    return user;
  }

  // Create new user
  const userId = await ctx.db.insert("users", {
    stableKey,
    clerkId: identity.subject,
    identities: [identity.subject],
    email: identity.email ?? "",
    name: identity.name,
    // ... other fields
  });

  return await ctx.db.get(userId);
}
```

### Schema Requirements

```typescript
// convex/schema.ts

users: defineTable({
  // Stable Key fields (REQUIRED)
  stableKey: v.string(),           // Portable identifier (email or externalId)
  identities: v.array(v.string()), // All ClerkIds this user has used
  clerkId: v.string(),             // Current environment's ClerkId

  // Standard fields
  email: v.string(),
  name: v.optional(v.string()),
  image: v.optional(v.string()),
  // ... other fields
})
  .index("by_stable_key", ["stableKey"])  // CRITICAL - for user lookup
  .index("by_clerk_id", ["clerkId"])      // For backwards compatibility
  .index("by_email", ["email"]),
```

## Critical Rules

### NEVER use ClerkId directly for user lookup

```typescript
// WRONG - Breaks across environments
const user = await ctx.db
  .query("users")
  .withIndex("by_clerk_id", q => q.eq("clerkId", identity.subject))
  .first();

// CORRECT - Works everywhere
import { getUserByStableKey } from "./auth/stableKey";
const user = await getUserByStableKey(ctx);
```

### ALWAYS use stable key helpers

```typescript
// In queries - use getUserByStableKey
export const myQuery = query({
  args: {},
  returns: v.null(),
  handler: async (ctx) => {
    const user = await getUserByStableKey(ctx);
    if (!user) return null;
    // ...
  },
});

// In mutations - use getOrCreateUserByStableKey
export const myMutation = mutation({
  args: {},
  returns: v.null(),
  handler: async (ctx) => {
    const user = await getOrCreateUserByStableKey(ctx);
    // User is guaranteed to exist
    // ...
  },
});
```

### Update identities array on each login

The `getOrCreateUserByStableKey` helper automatically:
1. Finds user by stable key
2. Adds current ClerkId to identities if new
3. Updates clerkId to match current environment

## Benefits

- Copy data between dev/prod freely
- Admin roles persist across deployments
- No duplicate user creation
- Complete identity history tracking
- Future-proof for Clerk externalId

## Migration Path

**Current:** Uses normalized email as stableKey
**Future:** Swap to Clerk externalId

**SWAP POINT:** Only `deriveStableKey()` function needs changing:

```typescript
export function deriveStableKey(identity: UserIdentity): string {
  // Future implementation:
  // return identity.externalId ?? identity.email?.toLowerCase().trim() ?? identity.tokenIdentifier;

  // Current implementation:
  const email = identity.email ?? identity.tokenIdentifier;
  return email.toLowerCase().trim();
}
```

## See Also

- `stable-key-system.md` - Complete implementation details
