# {{PROJECT_NAME}} Large Tables Reference

This document lists all tables in {{PROJECT_NAME}} that require careful query patterns to avoid the 16MB memory limit.

## Table Risk Levels

| Risk | Description | Query Pattern |
|------|-------------|---------------|
| HIGH | User-owned, grows unbounded | Always `.take(50)` or paginate |
| MEDIUM | Large documents or grows over time | Use `.take(100)` max |
| LOW | Small, bounded data | `.collect()` usually safe |

## Table Details

### {{TABLE_1}} (HIGH RISK)

**Why dangerous:** {{TABLE_1_REASON}}

**Safe patterns:**
```typescript
// Paginated query
const items = await ctx.db.query("{{TABLE_1}}")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .order("desc")
  .take(50);

// With cursor for "load more"
const result = await ctx.db.query("{{TABLE_1}}")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .paginate(paginationOpts);
```

**Dangerous patterns:**
```typescript
// NEVER do this - will hit 16MB limit
const allItems = await ctx.db.query("{{TABLE_1}}")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .collect();
```

---

### {{TABLE_2}} (MEDIUM RISK)

**Why dangerous:** {{TABLE_2_REASON}}

**Safe patterns:**
```typescript
const items = await ctx.db.query("{{TABLE_2}}")
  .withIndex("by_category", q => q.eq("category", category))
  .take(100);
```

---

### {{TABLE_3}} (HIGH RISK)

**Why dangerous:** {{TABLE_3_REASON}}

**Safe patterns:**
```typescript
const items = await ctx.db.query("{{TABLE_3}}")
  .withIndex("by_session", q => q.eq("sessionId", sessionId))
  .take(50);
```

---

## Counting Records Safely

When you need counts but can't load all records:

```typescript
// Safe counting with early termination
let count = 0;
const MAX_COUNT = 100;

for await (const _ of ctx.db.query("{{TABLE_1}}")
  .withIndex("by_status", q => q.eq("status", "pending"))) {
  count++;
  if (count >= MAX_COUNT) break;
}

// Return "100+" if we hit the limit
const displayCount = count >= MAX_COUNT ? "100+" : String(count);
```

## Index Requirements

Make sure these indexes exist in your schema:

```typescript
// schema.ts
{{TABLE_1}}: defineTable({
  // fields...
})
  .index("by_user", ["userId"])
  .index("by_status", ["status"])
  .index("by_user_and_status", ["userId", "status"]),

{{TABLE_2}}: defineTable({
  // fields...
})
  .index("by_category", ["category"]),
```
