# Advanced Convex Patterns

Complete guide to pagination, cron jobs, file storage, and scheduling in Convex.

## Pagination

### Paginated Queries

Pagination allows you to load results incrementally instead of all at once.

**Validator:**
```typescript
import { paginationOptsValidator } from "convex/server";

// paginationOpts has properties:
// - numItems: v.number()
// - cursor: v.union(v.string(), v.null())
```

**Query Example:**
```typescript
import { v } from "convex/values";
import { query } from "./_generated/server";
import { paginationOptsValidator } from "convex/server";

export const listMessages = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("messages")
      .order("desc")
      .paginate(args.paginationOpts);
  },
});
```

**With Additional Arguments:**
```typescript
export const listUserMessages = query({
  args: {
    paginationOpts: paginationOptsValidator,
    userId: v.id("users"),
  },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("messages")
      .withIndex("by_user", (q) => q.eq("userId", args.userId))
      .order("desc")
      .paginate(args.paginationOpts);
  },
});
```

### Pagination Result

A paginated query returns an object with three properties:

```typescript
{
  page: Array<Doc<"messages">>,  // The documents for this page
  isDone: boolean,                // true if no more results
  continueCursor: string          // Cursor for next page
}
```

**Frontend Usage:**
```typescript
"use client";
import { usePaginatedQuery } from "convex/react";
import { api } from "@/convex/_generated/api";

export default function MessageList() {
  const { results, status, loadMore } = usePaginatedQuery(
    api.messages.listMessages,
    {},
    { initialNumItems: 20 }
  );

  return (
    <div>
      {results.map(msg => <div key={msg._id}>{msg.text}</div>)}
      {status === "CanLoadMore" && (
        <button onClick={() => loadMore(20)}>Load More</button>
      )}
    </div>
  );
}
```

### Pagination Best Practices

1. **Set reasonable page sizes** - 20-50 items per page typically
2. **Use with indexes** - Pagination on indexed queries is faster
3. **Order matters** - Specify `.order("desc")` for newest-first
4. **Store cursor** - Frontend frameworks handle this automatically

## Cron Jobs

### Scheduling Cron Jobs

**Location:** `convex/crons.ts`

**Use `crons.interval` or `crons.cron`** - Do NOT use deprecated helpers.

```typescript
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// Run every 2 hours
crons.interval(
  "reset daily credits",
  { hours: 2 },
  internal.credits.resetDailyCredits,
  {}
);

// Run at specific time (cron syntax)
crons.cron(
  "monthly credit reset",
  "0 0 1 * *",  // First day of month at midnight
  internal.credits.resetMonthlyCredits,
  {}
);

export default crons;
```

### Cron Syntax

**`crons.interval`** - Run periodically:
```typescript
{ hours: 2 }           // Every 2 hours
{ minutes: 30 }        // Every 30 minutes
{ seconds: 60 }        // Every 60 seconds
{ hours: 24 }          // Every 24 hours (daily)
```

**`crons.cron`** - Run at specific times (cron format):
```typescript
"0 0 * * *"    // Daily at midnight
"0 0 1 * *"    // Monthly on the 1st at midnight
"0 9 * * 1"    // Every Monday at 9 AM
"*/15 * * * *" // Every 15 minutes
```

### Cron Function References

**Use FunctionReference, NOT the function directly:**

```typescript
// ❌ WRONG - Can't pass function directly
crons.interval("task", { hours: 1 }, myInternalAction, {});

// ✅ CORRECT - Use internal reference
import { internal } from "./_generated/api";
crons.interval("task", { hours: 1 }, internal.module.myInternalAction, {});
```

### Cron Function Example

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";
import { internalMutation } from "./_generated/server";
import { v } from "convex/values";

// Define the cron job function
export const expireTrials = internalMutation({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    const now = Date.now();

    const expiredUsers = await ctx.db
      .query("users")
      .filter((q) =>
        q.and(
          q.or(
            q.eq(q.field("tier"), "trial_basic"),
            q.eq(q.field("tier"), "trial_pro")
          ),
          q.lt(q.field("trialEndsAt"), now)
        )
      )
      .collect();

    for (const user of expiredUsers) {
      await ctx.db.patch(user._id, { tier: "inactive" });
    }

    console.log(`Expired ${expiredUsers.length} trial users`);
  },
});

// Schedule the cron job
const crons = cronJobs();

crons.interval(
  "expire trial users",
  { hours: 1 },  // Check every hour
  internal.crons.expireTrials,
  {}
);

export default crons;
```

### Important Notes

- **Always use internal functions** - Crons should call `internalMutation` or `internalAction`
- **Import from _generated/api** - Even if function is in same file
- **Return the crons object** - Must `export default crons`
- **Functions can be defined in crons.ts** - Or any other file

## File Storage

### Uploading Files

**Frontend:**
```typescript
"use client";
import { useMutation } from "convex/react";
import { api } from "@/convex/_generated/api";

export default function FileUpload() {
  const generateUploadUrl = useMutation(api.files.generateUploadUrl);
  const saveFile = useMutation(api.files.saveFile);

  const handleUpload = async (file: File) => {
    // 1. Get upload URL
    const uploadUrl = await generateUploadUrl();

    // 2. Upload file
    const result = await fetch(uploadUrl, {
      method: "POST",
      headers: { "Content-Type": file.type },
      body: file,
    });

    const { storageId } = await result.json();

    // 3. Save metadata
    await saveFile({ storageId, filename: file.name });
  };

  return <input type="file" onChange={(e) => handleUpload(e.target.files![0])} />;
}
```

**Backend:**
```typescript
import { mutation } from "./_generated/server";
import { v } from "convex/values";

export const generateUploadUrl = mutation({
  args: {},
  returns: v.string(),
  handler: async (ctx, args) => {
    return await ctx.storage.generateUploadUrl();
  },
});

export const saveFile = mutation({
  args: {
    storageId: v.id("_storage"),
    filename: v.string(),
  },
  returns: v.id("files"),
  handler: async (ctx, args) => {
    const user = await getUserByStableKey(ctx);
    if (!user) throw new Error("Not authenticated");

    return await ctx.db.insert("files", {
      userId: user._id,
      storageId: args.storageId,
      filename: args.filename,
    });
  },
});
```

### Getting File URLs

**`ctx.storage.getUrl()` returns a signed URL:**

```typescript
export const getFileUrl = query({
  args: { storageId: v.id("_storage") },
  returns: v.union(v.string(), v.null()),
  handler: async (ctx, args) => {
    return await ctx.storage.getUrl(args.storageId);  // Returns null if not found
  },
});
```

**Frontend usage:**
```typescript
const fileUrl = useQuery(api.files.getFileUrl, { storageId });

{fileUrl && <img src={fileUrl} alt="Uploaded file" />}
```

### File Metadata

**Query the `_storage` system table:**

```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";
import { Id } from "./_generated/dataModel";

type FileMetadata = {
  _id: Id<"_storage">;
  _creationTime: number;
  contentType?: string;
  sha256: string;
  size: number;
};

export const getFileMetadata = query({
  args: { storageId: v.id("_storage") },
  returns: v.union(v.object({
    contentType: v.optional(v.string()),
    size: v.number(),
    sha256: v.string(),
  }), v.null()),
  handler: async (ctx, args) => {
    const metadata: FileMetadata | null = await ctx.db.system.get(args.storageId);
    if (!metadata) return null;

    return {
      contentType: metadata.contentType,
      size: metadata.size,
      sha256: metadata.sha256,
    };
  },
});
```

**DO NOT use deprecated `ctx.storage.getMetadata()` - Use `ctx.db.system.get()` instead.**

### File Storage Best Practices

1. **Convert to/from Blob** - Convex stores items as `Blob` objects
2. **Store metadata separately** - Use your own table to track files
3. **Use signed URLs** - Never expose storage IDs to clients
4. **Set size limits** - Check file size before uploading
5. **Track ownership** - Always associate files with users

## Actions

### Action Guidelines

**Actions run in Node.js runtime** and can call external APIs.

```typescript
"use node";  // Add this at top of file for Node.js modules

import { action } from "./_generated/server";
import { v } from "convex/values";

export const sendEmail = action({
  args: {
    to: v.string(),
    subject: v.string(),
    body: v.string(),
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    // Can call external APIs
    await fetch("https://api.resend.com/emails", {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${process.env.RESEND_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify(args),
    });

    return null;
  },
});
```

### Action Limitations

**Actions CANNOT access the database directly:**

```typescript
export const myAction = action({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    // ❌ WRONG - No ctx.db in actions
    const user = await ctx.db.get(someId);

    // ✅ CORRECT - Call query/mutation instead
    const user = await ctx.runQuery(internal.users.getUser, { id: someId });
  },
});
```

### Calling Queries/Mutations from Actions

```typescript
import { action } from "./_generated/server";
import { internal } from "./_generated/api";

export const processOrder = action({
  args: { orderId: v.id("orders") },
  returns: v.null(),
  handler: async (ctx, args) => {
    // Get data via query
    const order = await ctx.runQuery(internal.orders.getOrder, {
      id: args.orderId,
    });

    // External API call
    await fetch("https://payment-processor.com/charge", {
      method: "POST",
      body: JSON.stringify(order),
    });

    // Update via mutation
    await ctx.runMutation(internal.orders.markPaid, {
      id: args.orderId,
    });

    return null;
  },
});
```

### Action Best Practices

1. **Add "use node"** - For Node.js built-in modules
2. **Use internal functions** - Call queries/mutations via `internal`
3. **Minimize DB calls** - Queries/mutations in actions are slower
4. **Handle errors** - External APIs can fail
5. **Use environment variables** - For API keys via `process.env`

## Real-World Examples

### Credit System Reset (Cron)

Common pattern for SaaS apps with monthly credit allocations:

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// Reset monthly credits on the 1st of each month
crons.cron(
  "reset monthly credits",
  "0 0 1 * *",
  internal.credits.resetMonthlyCredits,
  {}
);

export default crons;
```

```typescript
// convex/credits.ts
export const resetMonthlyCredits = internalMutation({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    const users = await ctx.db.query("users").collect();

    for (const user of users) {
      // Skip inactive tiers
      if (user.tier === "inactive" || user.tier.startsWith("trial_")) {
        continue;
      }

      // Reset to monthly allocation
      await ctx.db.patch(user._id, {
        credits: user.monthlyCredits,
        lastCreditReset: Date.now(),
      });

      // Log transaction
      await ctx.db.insert("creditTransactions", {
        userId: user._id,
        type: "monthly_allocation",
        amount: user.monthlyCredits,
        balance: user.monthlyCredits,
        description: "Monthly credit reset",
      });
    }
  },
});
```

### Subscription/Trial Expiration (Cron)

Check for expired trials or subscriptions periodically:

```typescript
crons.interval(
  "expire trials",
  { hours: 1 },
  internal.users.expireTrials,
  {}
);
```

### External AI API Integration (Action)

Pattern for calling external AI APIs from Convex actions:

```typescript
"use node";

import { internal } from "./_generated/api";
import { internalAction } from "./_generated/server";
import Anthropic from "@anthropic-ai/sdk";

export const processContent = internalAction({
  args: { sessionId: v.id("sessions") },
  returns: v.null(),
  handler: async (ctx, args) => {
    // Get session data via query
    const session = await ctx.runQuery(internal.sessions.getSession, {
      id: args.sessionId,
    });

    // Call AI API
    const anthropic = new Anthropic({
      apiKey: process.env.ANTHROPIC_API_KEY,
    });

    const result = await anthropic.messages.create({
      model: "claude-sonnet-4-5",
      max_tokens: 4096,
      messages: [{ role: "user", content: session.prompt }],
    });

    // Save results via mutation
    await ctx.runMutation(internal.sessions.saveResults, {
      sessionId: args.sessionId,
      results: parseResponse(result),
    });

    return null;
  },
});
```

## See Also

- `function-patterns.md` - Action syntax and function calling
- `database-patterns.md` - Query patterns used with pagination
- `stable-key-system.md` - Auth in cron jobs and actions
- `deployment-tips.md` - Production deployment of crons
