# Convex Patterns Plugin for Claude Code

A comprehensive collection of Convex serverless backend patterns and best practices for Claude Code.

## Plugin Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                     CONVEX PATTERNS PLUGIN                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 GLOBAL SKILLS (Auto-installed)               │   │
│  │                                                              │   │
│  │  ┌──────────────────────┐    ┌──────────────────────────┐   │   │
│  │  │   convex-patterns    │    │   clerk-convex-auth      │   │   │
│  │  │                      │    │                          │   │   │
│  │  │  • function-patterns │    │  • stable-key-system     │   │   │
│  │  │  • database-patterns │    │                          │   │   │
│  │  │  • typescript-patterns│   └──────────────────────────┘   │   │
│  │  │  • advanced-patterns │                                    │   │
│  │  │  • deployment-tips   │                                    │   │
│  │  └──────────────────────┘                                    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │              TEMPLATES (User copies & customizes)            │   │
│  │                                                              │   │
│  │  ┌──────────────────────┐                                    │   │
│  │  │ project-convex-skill │  →  your-project/.claude/skills/   │   │
│  │  │  • SKILL.md          │                                    │   │
│  │  │  • tables.md         │                                    │   │
│  │  └──────────────────────┘                                    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 EXAMPLES (Reference only)                    │   │
│  │                                                              │   │
│  │  ┌──────────────────────┐                                    │   │
│  │  │    zwoofi-convex     │  ←  Real-world example             │   │
│  │  └──────────────────────┘                                    │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## What's Included

### Global Skills (Auto-Installed)

These skills are automatically available in ANY Convex project after installation:

| Skill | Description |
|-------|-------------|
| **convex-patterns** | Memory limits, validators, pagination, TypeScript patterns, deployment tips |
| **clerk-convex-auth** | Clerk + Convex authentication with Stable Key system |

### Project Templates

Templates you can copy to create project-specific skills:

| Template | Description |
|----------|-------------|
| **project-convex-skill** | Blank template with placeholders for your project |

### Examples

Real-world examples for reference:

| Example | Description |
|---------|-------------|
| **zwoofi-convex** | Complete project-specific skill from the Zwoofi project |

## Installation

### Step 1: Add the Marketplace

```bash
/plugin marketplace add pdbdnt/convex-patterns-plugin
```

### Step 2: Install the Plugin

```bash
/plugin install convex-patterns
```

### Step 3: Verify Installation

The global skills (`convex-patterns` and `clerk-convex-auth`) are now active. They will automatically trigger when:

- Working in any `convex/` directory
- Creating queries, mutations, or actions
- Seeing errors like "Too many bytes read" or "ReturnsValidationError"
- Working on Clerk + Convex authentication

## Pattern Categories

```
┌────────────────────────────────────────────────────────────────────────┐
│                        CONVEX PATTERN CATEGORIES                        │
├────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  FUNCTION LAYER                    DATABASE LAYER                       │
│  ┌─────────────────┐              ┌─────────────────┐                  │
│  │ function-patterns│              │ database-patterns│                  │
│  │                 │              │                 │                  │
│  │ • query/mutation│              │ • schema design │                  │
│  │ • action syntax │───────────→ │ • indexes       │                  │
│  │ • validators    │              │ • queries       │                  │
│  │ • HTTP endpoints│              │ • mutations     │                  │
│  └────────┬────────┘              └────────┬────────┘                  │
│           │                                │                            │
│           ▼                                ▼                            │
│  ┌─────────────────┐              ┌─────────────────┐                  │
│  │typescript-patterns│             │ advanced-patterns│                  │
│  │                 │              │                 │                  │
│  │ • Id<> types    │              │ • pagination    │                  │
│  │ • Doc<> types   │              │ • cron jobs     │                  │
│  │ • circular fixes│              │ • file storage  │                  │
│  │ • Record types  │              │ • actions       │                  │
│  └─────────────────┘              └─────────────────┘                  │
│                                                                         │
│  DEPLOYMENT & AUTH                                                      │
│  ┌─────────────────┐              ┌─────────────────┐                  │
│  │ deployment-tips │              │ stable-key-system│                  │
│  │                 │              │                 │                  │
│  │ • dev vs prod   │              │ • Clerk + Convex│                  │
│  │ • env vars      │              │ • cross-env auth│                  │
│  │ • common errors │              │ • user sync     │                  │
│  │ • CLI commands  │              │ • migration path│                  │
│  └─────────────────┘              └─────────────────┘                  │
│                                                                         │
└────────────────────────────────────────────────────────────────────────┘
```

## Which File Do I Need?

```
                    ┌─────────────────┐
                    │  What are you   │
                    │   working on?   │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
    ┌───────────┐      ┌───────────┐      ┌───────────┐
    │ Functions │      │ Database  │      │  Deploy/  │
    │           │      │           │      │   Auth    │
    └─────┬─────┘      └─────┬─────┘      └─────┬─────┘
          │                  │                  │
    ┌─────┴─────┐      ┌─────┴─────┐      ┌─────┴─────┐
    │           │      │           │      │           │
    ▼           ▼      ▼           ▼      ▼           ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
│function│ │  type  │ │database│ │advanced│ │deploy- │ │stable- │
│patterns│ │patterns│ │patterns│ │patterns│ │ment    │ │key     │
└────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └────────┘
    │           │          │          │          │          │
    ▼           ▼          ▼          ▼          ▼          ▼
  query/    Id<>/Doc<>  schemas   pagination  env vars   Clerk+
 mutation   types       indexes   cron jobs   --prod     Convex
 actions    circular    queries   file store  errors     auth
```

## File Reference

### convex-patterns (Global Skill)

| File | Key Topics |
|------|------------|
| `function-patterns.md` | query/mutation/action syntax, validators, HTTP endpoints, internal functions, function registration |
| `database-patterns.md` | schema design, indexes, query patterns, SaaS patterns (credits, subscriptions, trials) |
| `typescript-patterns.md` | Id<>/Doc<> types, Record types, circular type fixes (TS7022/TS7023), complex return types |
| `advanced-patterns.md` | pagination (`usePaginatedQuery`), cron jobs, file storage, external API actions |
| `deployment-tips.md` | dev vs prod deployments, environment variables, CLI commands, common gotchas |

### clerk-convex-auth (Global Skill)

| File | Key Topics |
|------|------------|
| `stable-key-system.md` | Clerk environment problem, stable key solution, `getUserByStableKey()`, migration path |

## Quick Reference

### Memory Safe Query (Avoid 16MB limit)

```typescript
// SAFE - Always use .take() with limits
const items = await ctx.db.query("documents")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .take(50);

// DANGEROUS - Can hit 16MB limit!
const allItems = await ctx.db.query("documents")
  .withIndex("by_user", q => q.eq("userId", user._id))
  .collect();  // Never use .collect() on user-owned tables!
```

### Stable Key Auth (Cross-environment)

```typescript
import { getUserByStableKey } from "./auth/stableKey";

export const myQuery = query({
  args: {},
  returns: v.null(),
  handler: async (ctx) => {
    const user = await getUserByStableKey(ctx);  // Works across dev/prod
    if (!user) return null;
    // ...
  },
});
```

### Returns Validator (Required!)

```typescript
export const getDocument = query({
  args: { id: v.id("documents") },
  returns: v.union(
    v.object({
      _id: v.id("documents"),
      _creationTime: v.number(),
      title: v.string(),
      content: v.string(),
    }),
    v.null()
  ),
  handler: async (ctx, args) => {
    return await ctx.db.get(args.id);
  },
});
```

### Pagination

```typescript
import { paginationOptsValidator } from "convex/server";

export const listDocuments = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args) => {
    return await ctx.db.query("documents")
      .order("desc")
      .paginate(args.paginationOpts);
  },
});
```

## Critical Limits

| Limit | Value | Consequence |
|-------|-------|-------------|
| Bytes per function | **16MB** | "Too many bytes read" error |
| Document size | **64KB** | Insert/update fails |
| HTTP response | **8MB** | Response truncated |
| Documents per `.collect()` | ~1000 | Use pagination instead |

## Creating a Project-Specific Skill

For project-specific patterns (like table warnings, custom schema fields), create a local skill:

### Step 1: Copy the Template

```bash
# Copy template to your project
cp -r templates/project-convex-skill/ your-project/.claude/skills/your-project-convex/
```

### Step 2: Customize the Template

Edit the files and replace placeholders:

- `{{PROJECT_NAME}}` → Your project name
- `{{TABLE_1}}`, `{{TABLE_2}}` → Your table names
- Add your specific patterns and schema fields

See `templates/project-convex-skill/README.md` for detailed instructions.

### Step 3: Reference the Example

Look at `examples/zwoofi-convex/` to see a completed project-specific skill.

## Directory Structure

```
convex-patterns-plugin/
├── .claude-plugin/
│   └── plugin.json           # Plugin metadata
│
├── skills/                   # GLOBAL (auto-installed)
│   ├── convex-patterns/
│   │   ├── SKILL.md          # Main entry + triggers
│   │   ├── function-patterns.md
│   │   ├── database-patterns.md
│   │   ├── typescript-patterns.md
│   │   ├── advanced-patterns.md
│   │   └── deployment-tips.md
│   │
│   └── clerk-convex-auth/
│       ├── SKILL.md
│       └── stable-key-system.md
│
├── templates/                # USER COPIES
│   └── project-convex-skill/
│       ├── SKILL.md
│       ├── tables.md
│       └── README.md
│
├── examples/                 # REFERENCE
│   └── zwoofi-convex/
│       ├── SKILL.md
│       └── tables.md
│
└── README.md
```

## Contributing

Found a bug or have a pattern to add? Open an issue or PR!

## License

MIT

## Author

Created by [Dennis](https://github.com/pdbdnt) based on real-world patterns from the Zwoofi project.
