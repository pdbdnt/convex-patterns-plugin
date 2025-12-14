---
name: zwoofi-convex
description: |
  Zwoofi-specific Convex patterns. **Load when:**
  - Working in Zwoofi's convex/ directory
  - Modifying Zwoofi tables (savedContent, sourceStructures, generatedTweets)
  - Working with Zwoofi's AI helper or credit system
  - Debugging Zwoofi-specific production errors

  **Also load global skills:** convex-patterns, clerk-convex-auth
allowed-tools: Read, Grep, Glob, Edit, Write
---

# Zwoofi Convex Patterns (Example Project-Specific Skill)

> **Note:** This is a real-world example of a project-specific skill from the Zwoofi project.
> Use this as reference when creating your own project-specific skill.

Zwoofi-specific Convex backend patterns. For generic Convex patterns, see the global `convex-patterns` and `clerk-convex-auth` skills.

## Quick Navigation

- `tables.md` - Large table warnings and safe query patterns

## Critical: Large Tables in Zwoofi

**These tables are DANGEROUS - always use pagination:**

| Table | Why Dangerous | Safe Limit |
|-------|---------------|------------|
| `savedContent` | User-owned, grows constantly | `.take(50)` max |
| `sourceStructures` | Large docs (~10KB each) | `.take(100)` max |
| `generatedTweets` | Grows quickly per session | `.take(50)` max |
| `apiCallLogs` | Grows constantly | `.take(100)` max |

**NEVER do this:**
```typescript
// Will hit 16MB limit with active users!
const allContent = await ctx.db.query("savedContent")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .collect();
```

**Always do this:**
```typescript
// Safe pagination
const content = await ctx.db.query("savedContent")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .take(50);
```

## Zwoofi Schema Fields

When adding new fields to Zwoofi's schema, remember to update ALL returns validators.

**Recent fields added:**
- `primaryMediaType` - video/image/text (savedContent)
- `imageAnalysisStatus` - pending/processing/completed/failed/skipped (savedContent)
- `imageAnalysis` - Full analysis object (savedContent)

## Key Zwoofi Patterns

### 1. AI Helper Integration

All AI API calls MUST go through the centralized `aiHelper.ts`:

```typescript
import { internal } from "./_generated/api";

const aiResult = await ctx.runAction(internal.aiHelper.callAI, {
  userId: user._id,
  featureKey: "your-feature-key",
  systemPrompt: "...",
  userPrompt: "...",
});
```

### 2. Credit System

Check credits before expensive operations:

```typescript
const user = await getUserByStableKey(ctx);
if (!user || user.credits < COST) {
  throw new Error("Insufficient credits");
}

// Deduct credits
await ctx.db.patch(user._id, {
  credits: user.credits - COST,
});
```

### 3. Trial System

Tier values:
- `trial_pup`, `trial_alpha` - Active trials
- `read_only` - Expired trials
- `pup`, `alpha`, `pack_leader` - Paid tiers
- `free` - Legacy grandfathered

```typescript
const isTrialActive = user.tier.startsWith("trial_") &&
  user.trialEndsAt && user.trialEndsAt > Date.now();
```

## Zwoofi Indexes

Key indexes to remember:

```typescript
// savedContent
.index("by_user", ["userId"])
.index("by_image_analysis_status", ["imageAnalysisStatus"])
.index("by_user_and_tags", ["userId", "tags"])

// sourceStructures
.index("by_category", ["category"])
.index("by_hybrid_source", ["hybridSourceId"])

// generatedTweets
.index("by_session", ["sessionId"])
.index("by_user", ["userId"])
```

## Production Error Patterns

### ReturnsValidationError
```
Object contains extra field `fieldName` that is not in the validator
```
**Fix:** Add the field to the returns validator in ALL queries returning this table.

### Too many bytes read (16MB limit)
```
Too many bytes read in a single function execution
```
**Fix:** Use `.take(50)` instead of `.collect()`, use indexed queries with limits.

## Files Reference

- `convex/auth/stableKey.ts` - Stable key helpers
- `convex/aiHelper.ts` - AI API helper
- `convex/savedContent.ts` - Main content queries
- `convex/schema.ts` - Database schema
