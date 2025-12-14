# Stable Key Authentication System

**CRITICAL: Portable authentication pattern for Clerk + Convex. Always use stable keys, never ClerkId directly.**

## Overview

The stable key system solves Clerk's environment ID problem by using a portable identifier that remains constant across development, staging, and production environments.

## The Problem

**Clerk assigns different user IDs across environments:**
- Dev environment: `user_abc123`
- Production environment: `user_xyz789`

**This breaks:**
- Data migration between environments
- User lookup after environment switches
- Admin role assignments across deployments

## The Solution: Stable Keys

**Stable Key** = A normalized identifier (currently email) that never changes across environments.

**Key Fields:**
- `stableKey` (string) - Normalized email address
- `identities` (array) - All ClerkIds this user has had
- `clerkId` (string) - Current environment's Clerk user ID

## Core Principles

### ✅ ALWAYS Use Stable Key Helpers

```typescript
import { getUserByStableKey, getOrCreateUserByStableKey } from "./auth/stableKey";

// In queries - Get authenticated user
export const myQuery = query({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    const user = await getUserByStableKey(ctx);
    if (!user) throw new Error("Not authenticated");
    // Use user
  },
});

// In mutations - Get or create user
export const myMutation = mutation({
  args: { data: v.object({ name: v.string() }) },
  returns: v.null(),
  handler: async (ctx, args) => {
    const user = await getOrCreateUserByStableKey(ctx);
    await ctx.db.patch(user._id, args.data);
  },
});
```

### ❌ NEVER Use ClerkId Directly

```typescript
// ❌ DON'T DO THIS (breaks across environments)
const identity = await ctx.auth.getUserIdentity();
const user = await ctx.db
  .query("users")
  .withIndex("by_clerk_id", (q) => q.eq("clerkId", identity.subject))
  .first();

// ✅ DO THIS INSTEAD
import { getUserByStableKey } from "./auth/stableKey";
const user = await getUserByStableKey(ctx);
```

## How It Works

### 1. User Login Flow

```
User logs in via Clerk
  ↓
Clerk provides JWT with identity
  ↓
deriveStableKey(identity) extracts normalized email
  ↓
System looks up user by stableKey (NOT ClerkId)
  ↓
If found: Update clerkId, append to identities array
If not found: Create new user with stableKey
  ↓
User has single userId across all environments
```

### 2. Environment Changes

**Scenario:** User created in production, now logging into dev

```
Production: user_prod_123 → stableKey: "user@example.com" → userId: "j57abc..."
Dev login:  user_dev_456 → stableKey: "user@example.com" → finds userId: "j57abc..."
  ↓
System updates user:
  clerkId: "user_dev_456"  (current environment)
  identities: ["user_prod_123", "user_dev_456"]  (history)
  ↓
Same userId, same data, works in dev!
```

### 3. Admin Access (Dual-Key Lookup)

Admin lookups work via userId OR stableKey:

```typescript
// First try: userId (fast)
let adminUser = await ctx.db
  .query("adminUsers")
  .withIndex("by_user", (q) => q.eq("userId", user._id))
  .first();

// Fallback: stableKey (portable after migration)
if (!adminUser && user.stableKey) {
  adminUser = await ctx.db
    .query("adminUsers")
    .withIndex("by_stable_key", (q) => q.eq("stableKey", user.stableKey))
    .first();
}
```

## Implementation Details

### deriveStableKey Function

**Location:** `convex/auth/stableKey.ts`

```typescript
export function deriveStableKey(identity: UserIdentity): string {
  // Current: Normalized email
  const email = identity.email || identity.emailVerified;
  if (!email) throw new Error("No email in identity");
  return email.toLowerCase().trim();

  // Future: Swap to Clerk externalId
  // return identity.externalId || email.toLowerCase().trim();
}
```

**🔄 SWAP POINT:** Only this function needs changing to switch from email to externalId.

### getUserByStableKey Helper

```typescript
export async function getUserByStableKey(
  ctx: QueryCtx | MutationCtx
): Promise<Doc<"users"> | null> {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) return null;

  const stableKey = deriveStableKey(identity);

  return await ctx.db
    .query("users")
    .withIndex("by_stable_key", (q) => q.eq("stableKey", stableKey))
    .first();
}
```

### getOrCreateUserByStableKey Helper

```typescript
export async function getOrCreateUserByStableKey(
  ctx: MutationCtx
): Promise<Doc<"users">> {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) throw new Error("Not authenticated");

  const stableKey = deriveStableKey(identity);

  let user = await ctx.db
    .query("users")
    .withIndex("by_stable_key", (q) => q.eq("stableKey", stableKey))
    .first();

  if (user) {
    // Update clerkId and identities for current environment
    const currentClerkId = identity.subject;
    if (!user.identities.includes(currentClerkId)) {
      await ctx.db.patch(user._id, {
        clerkId: currentClerkId,
        identities: [...user.identities, currentClerkId],
      });
    }
    return user;
  }

  // Create new user
  const userId = await ctx.db.insert("users", {
    clerkId: identity.subject,
    stableKey,
    identities: [identity.subject],
    email: identity.email || "",
    // ... other fields
  });

  return (await ctx.db.get(userId))!;
}
```

## Schema Requirements

**In `convex/schema.ts`:**

```typescript
users: defineTable({
  // Stable key fields
  stableKey: v.string(),              // Portable identifier
  identities: v.array(v.string()),    // ClerkId history

  // Legacy field (still used for current environment)
  clerkId: v.string(),

  // Other fields
  email: v.string(),
  name: v.optional(v.string()),
  // ...
})
  .index("by_stable_key", ["stableKey"])  // CRITICAL index!
  .index("by_clerk_id", ["clerkId"])      // Legacy index
```

## User Sync Pattern (Frontend)

**In React components:**

```typescript
"use client";
import { useQuery, useMutation } from "convex/react";
import { api } from "@/convex/_generated/api";
import { useUser } from "@clerk/nextjs";
import { useEffect } from "react";

export default function MyPage() {
  const { user: clerkUser } = useUser();
  const user = useQuery(api.users.getCurrentUser);
  const upsertUser = useMutation(api.users.upsertFromClerk);

  // Sync user on mount (uses stable key system internally)
  useEffect(() => {
    if (clerkUser && user === null) {
      upsertUser({
        clerkId: clerkUser.id,
        email: clerkUser.primaryEmailAddress?.emailAddress ?? "",
        name: clerkUser.fullName ?? undefined,
        image: clerkUser.imageUrl ?? undefined,
      });
    }
  }, [clerkUser, user, upsertUser]);

  if (user === undefined) return <div>Loading...</div>;
  if (user === null) return <div>Creating account...</div>;

  // Render page with user data
  return <div>Welcome {user.name}</div>;
}
```

**Backend (users.ts):**

```typescript
export const getCurrentUser = query({
  args: {},
  returns: v.union(v.object({ ... }), v.null()),
  handler: async (ctx, args) => {
    return await getUserByStableKey(ctx);  // Uses stable key!
  },
});

export const upsertFromClerk = mutation({
  args: {
    clerkId: v.string(),
    email: v.string(),
    name: v.optional(v.string()),
    image: v.optional(v.string()),
  },
  returns: v.id("users"),
  handler: async (ctx, args) => {
    const user = await getOrCreateUserByStableKey(ctx);
    // Update user fields if provided
    if (args.name || args.image) {
      await ctx.db.patch(user._id, {
        name: args.name,
        image: args.image,
      });
    }
    return user._id;
  },
});
```

## Migration Path

### Current Implementation
- **stableKey:** Normalized email (`user@example.com`)
- **Pros:** Works immediately, no setup
- **Cons:** Users can't change email easily

### Future Implementation
- **stableKey:** Clerk externalId
- **Pros:** User-controlled, immutable, Clerk-native
- **Cons:** Requires setting externalId in Clerk

### Migration Process
1. Update `deriveStableKey()` to use externalId with email fallback
2. Run migration script to backfill externalIds in Clerk
3. Users with externalId use that; others fall back to email
4. Gradually migrate all users

**Critical:** Only `deriveStableKey()` function needs changing!

## Benefits

✅ **Environment portability** - Copy data between dev/prod freely
✅ **No duplicate users** - Same stableKey = same userId
✅ **Admin persistence** - Admin roles work across deployments
✅ **Identity tracking** - Complete history in identities array
✅ **Future-proof** - Easy swap to externalId later
✅ **Self-healing** - Updates clerkId/identities on each login

## Common Patterns

### Check if User Exists
```typescript
const user = await getUserByStableKey(ctx);
if (!user) {
  throw new Error("User not found");
}
```

### Get or Create User
```typescript
const user = await getOrCreateUserByStableKey(ctx);
// User always exists after this call
```

### Admin Check with Stable Keys
```typescript
const user = await getUserByStableKey(ctx);
if (!user) throw new Error("Not authenticated");

const adminUser = await ctx.db
  .query("adminUsers")
  .withIndex("by_stable_key", (q) => q.eq("stableKey", user.stableKey))
  .first();

if (!adminUser) throw new Error("Not an admin");
```

## Files

- **Core utilities:** `convex/auth/stableKey.ts`
- **Schema definition:** `convex/schema.ts` (stableKey fields + indexes)
- **User functions:** `convex/users.ts` (getCurrentUser, upsertFromClerk)
- **Admin functions:** `convex/admin.ts` (dual-key lookup)

## See Also

- `../clerk-auth-patterns/user-sync-patterns.md` - Frontend user sync
- `function-patterns.md` - Convex function syntax
- `database-patterns.md` - Query patterns with stable keys
