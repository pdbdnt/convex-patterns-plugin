# Zwoofi Large Tables Reference

> **Note:** This is a real-world example from the Zwoofi project.

This document lists all tables in Zwoofi that require careful query patterns to avoid the 16MB memory limit.

## Table Risk Levels

| Risk | Description | Query Pattern |
|------|-------------|---------------|
| HIGH | User-owned, grows unbounded | Always `.take(50)` or paginate |
| MEDIUM | Large documents or grows over time | Use `.take(100)` max |
| LOW | Small, bounded data | `.collect()` usually safe |

## Table Details

### savedContent (HIGH RISK)

**Why dangerous:** User-owned content that grows constantly. Each user can have hundreds of saved items.

**Safe patterns:**
```typescript
// Paginated query
const items = await ctx.db.query("savedContent")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .order("desc")
  .take(50);

// With cursor for "load more"
const result = await ctx.db.query("savedContent")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .paginate(paginationOpts);

// Query by specific status (uses index)
const pending = await ctx.db.query("savedContent")
  .withIndex("by_image_analysis_status", q => q.eq("imageAnalysisStatus", "pending"))
  .take(100);
```

**Dangerous patterns:**
```typescript
// NEVER do this - will hit 16MB limit
const allContent = await ctx.db.query("savedContent")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .collect();
```

---

### sourceStructures (MEDIUM RISK)

**Why dangerous:** Large documents (~10KB each) containing full content analysis.

**Safe patterns:**
```typescript
// Always limit results
const structures = await ctx.db.query("sourceStructures")
  .withIndex("by_category", q => q.eq("category", category))
  .take(100);

// For hybrid sources, be even more careful
const hybrids = await ctx.db.query("sourceStructures")
  .withIndex("by_hybrid_source", q => q.eq("hybridSourceId", sourceId))
  .take(50);  // NOT 1000!
```

**Dangerous patterns:**
```typescript
// This caused a production outage!
const allStructures = await ctx.db.query("sourceStructures")
  .withIndex("by_hybrid_source", q => q.eq("hybridSourceId", sourceId))
  .take(1000);  // 1000 x 10KB = 10MB, close to limit!
```

---

### generatedTweets (HIGH RISK)

**Why dangerous:** Grows quickly - each generation session creates 100+ tweets.

**Safe patterns:**
```typescript
// Query by session (bounded)
const tweets = await ctx.db.query("generatedTweets")
  .withIndex("by_session", q => q.eq("sessionId", sessionId))
  .take(50);

// Query by user with limit
const userTweets = await ctx.db.query("generatedTweets")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .order("desc")
  .take(50);
```

---

### apiCallLogs (HIGH RISK)

**Why dangerous:** Grows constantly with every AI API call.

**Safe patterns:**
```typescript
// Always paginate
const logs = await ctx.db.query("apiCallLogs")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .order("desc")
  .take(100);
```

---

## Counting Records Safely

When you need counts but can't load all records (used in Zwoofi's getAnalysisProgress):

```typescript
// Safe counting with early termination
const MAX_COUNT = 100;

const pendingItems = await ctx.db.query("savedContent")
  .withIndex("by_image_analysis_status", q => q.eq("imageAnalysisStatus", "pending"))
  .take(MAX_COUNT);
const pending = pendingItems.filter(item => item.userId === user._id).length;

// Note: This is approximate but safe
```

## Index Requirements

These indexes exist in Zwoofi's schema:

```typescript
// schema.ts
savedContent: defineTable({
  // fields...
})
  .index("by_user", ["userId"])
  .index("by_image_analysis_status", ["imageAnalysisStatus"])
  .index("by_user_and_tags", ["userId", "tags"]),

sourceStructures: defineTable({
  // fields...
})
  .index("by_category", ["category"])
  .index("by_hybrid_source", ["hybridSourceId"]),

generatedTweets: defineTable({
  // fields...
})
  .index("by_session", ["sessionId"])
  .index("by_user", ["userId"]),
```
