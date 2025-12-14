---
name: {{PROJECT_NAME}}-convex
description: |
  {{PROJECT_NAME}}-specific Convex patterns. **Load when:**
  - Working in {{PROJECT_NAME}}'s convex/ directory
  - Modifying {{PROJECT_NAME}} tables ({{TABLE_1}}, {{TABLE_2}}, {{TABLE_3}})
  - Working with {{PROJECT_NAME}}'s backend logic
  - Debugging {{PROJECT_NAME}}-specific production errors

  **Also load global skills:** convex-patterns, clerk-convex-auth
allowed-tools: Read, Grep, Glob, Edit, Write
---

# {{PROJECT_NAME}} Convex Patterns (Project-Specific)

{{PROJECT_NAME}}-specific Convex backend patterns. For generic Convex patterns, see the global `convex-patterns` and `clerk-convex-auth` skills.

## Quick Navigation

- `tables.md` - Large table warnings and safe query patterns

## Critical: Large Tables in {{PROJECT_NAME}}

**These tables are DANGEROUS - always use pagination:**

| Table | Why Dangerous | Safe Limit |
|-------|---------------|------------|
| `{{TABLE_1}}` | {{TABLE_1_REASON}} | `.take(50)` max |
| `{{TABLE_2}}` | {{TABLE_2_REASON}} | `.take(100)` max |
| `{{TABLE_3}}` | {{TABLE_3_REASON}} | `.take(50)` max |

**NEVER do this:**
```typescript
// Will hit 16MB limit with active users!
const allItems = await ctx.db.query("{{TABLE_1}}")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .collect();
```

**Always do this:**
```typescript
// Safe pagination
const items = await ctx.db.query("{{TABLE_1}}")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .take(50);
```

## {{PROJECT_NAME}} Schema Fields

When adding new fields to {{PROJECT_NAME}}'s schema, remember to update ALL returns validators.

**Recent fields added:**
- `{{FIELD_1}}` - {{FIELD_1_DESC}}
- `{{FIELD_2}}` - {{FIELD_2_DESC}}

## Key {{PROJECT_NAME}} Patterns

### 1. {{PATTERN_1_NAME}}

{{PATTERN_1_DESCRIPTION}}

```typescript
// Example code here
```

### 2. {{PATTERN_2_NAME}}

{{PATTERN_2_DESCRIPTION}}

```typescript
// Example code here
```

## {{PROJECT_NAME}} Indexes

Key indexes to remember:

```typescript
// {{TABLE_1}}
.index("by_user", ["userId"])
.index("by_status", ["status"])

// {{TABLE_2}}
.index("by_category", ["category"])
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

- `convex/schema.ts` - Database schema
- `convex/{{MAIN_FILE}}.ts` - Main queries
