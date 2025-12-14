# Convex Deployment Tips

Real-world deployment patterns, CLI usage, and production gotchas.

## Production Deployment

### Deploying to Production

**Use `npx convex deploy` for production deployment:**

```bash
# Deploy your functions to production
npx convex deploy

# This:
# - Pushes all functions from convex/ directory
# - Updates schema if changed
# - Runs in production environment
# - Does NOT affect your dev deployment
```

### Development vs Production

**Convex has separate deployments:**
- **Dev deployment:** Created by `npx convex dev`
- **Production deployment:** Created by `npx convex deploy`

**They are completely independent:**
- Different databases
- Different environment variables
- Different URLs

### Deploying Data

**IMPORTANT: Use `--prod` flag when deploying data:**

```bash
# Deploy seed data to PRODUCTION
npx convex import --table templates --path ./seed-data.json --prod

# Without --prod, it deploys to DEV (default)
npx convex import --table templates --path ./seed-data.json
```

**Common mistake:** Forgetting `--prod` flag and wondering why production doesn't have data.

## Environment Variables

### Managing Env Vars

**List all environment variables:**
```bash
# Development
npx convex env list

# Production
npx convex env list --prod
```

**Get specific variable:**
```bash
# Development
npx convex env get ANTHROPIC_API_KEY

# Production
npx convex env get ANTHROPIC_API_KEY --prod
```

**Set environment variable:**
```bash
# Development
npx convex env set ANTHROPIC_API_KEY sk-ant-...

# Production
npx convex env set ANTHROPIC_API_KEY sk-ant-... --prod
```

**Remove environment variable:**
```bash
# Development
npx convex env remove OLD_KEY

# Production
npx convex env remove OLD_KEY --prod
```

### Environment Variable Best Practices

1. **Set in both dev and prod** - Don't forget production!
2. **Use different keys** - Separate API keys for dev/prod
3. **Never commit secrets** - Keep in `.env.local` locally
4. **Verify after setting** - Use `env get` to confirm

### Common Environment Variables

**For actions:**
```bash
# AI APIs
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...

# Email
RESEND_API_KEY=re_...

# Polar.sh (payments)
POLAR_ACCESS_TOKEN=polar_oat_...
POLAR_ORGANIZATION_ID=...
POLAR_WEBHOOK_SECRET=polar_whs_...
```

**Set in both dev AND production:**
```bash
# Dev
npx convex env set ANTHROPIC_API_KEY sk-ant-dev-...

# Production
npx convex env set ANTHROPIC_API_KEY sk-ant-prod-... --prod
```

## Common Deployment Errors

### Error: "Failed to compile"

**Cause:** TypeScript errors in convex/ directory

**Solution:**
```bash
# Check for TypeScript errors
npx tsc --noEmit

# Fix errors, then deploy again
npx convex deploy
```

### Error: "Schema mismatch"

**Cause:** Schema changed but old data doesn't match new schema

**Solution:**
1. Make schema changes backward-compatible
2. Write migration if needed
3. Or clear production database (⚠️ destructive!)

```bash
# Clear production database (USE WITH CAUTION!)
npx convex data clear --prod
```

### Error: "Environment variable not found"

**Cause:** Missing environment variable in production

**Solution:**
```bash
# Set the missing variable in production
npx convex env set YOUR_VAR value --prod

# Verify it's set
npx convex env get YOUR_VAR --prod
```

### Error: "Function not found"

**Cause:** Function exists in dev but not deployed to production

**Solution:**
```bash
# Deploy to production
npx convex deploy
```

## Deployment Checklist

### Before Deploying to Production

- [ ] All TypeScript errors fixed (`npx tsc --noEmit`)
- [ ] All environment variables set in production
- [ ] Schema changes are backward-compatible
- [ ] Tested in development deployment
- [ ] Cron jobs reviewed (won't run in dev)
- [ ] File uploads tested (different storage in prod)

### After Deploying to Production

- [ ] Verify functions deployed (`npx convex deploy` shows success)
- [ ] Check dashboard for errors (https://dashboard.convex.dev)
- [ ] Test critical user flows
- [ ] Monitor cron job execution
- [ ] Check environment variables loaded correctly

## Convex Dashboard

**Access your production deployment:**
https://dashboard.convex.dev

**What you can do:**
- View logs in real-time
- Monitor function performance
- Check database tables
- View cron job executions
- Manage environment variables (UI)
- See error traces

## Data Migration

### Migrating Data from Dev to Prod

**Option 1: Export/Import JSON**

```bash
# Export from dev
npx convex export --path ./backup.zip

# Extract the data you need
# Edit JSON files as needed

# Import to prod
npx convex import --table users --path ./users.json --prod
```

**Option 2: Migration Script**

```typescript
// convex/migrations/migrateUsers.ts
import { internalMutation } from "../_generated/server";

export const migrateUsers = internalMutation({
  args: {},
  returns: v.null(),
  handler: async (ctx, args) => {
    const users = await ctx.db.query("users").collect();

    for (const user of users) {
      // Add stableKey field if missing
      if (!user.stableKey) {
        await ctx.db.patch(user._id, {
          stableKey: user.email.toLowerCase().trim(),
          identities: [user.clerkId],
        });
      }
    }
  },
});
```

```bash
# Run migration in production
npx convex run migrations/migrateUsers --prod
```

### Stable Key Migration

When adding stable keys to existing users (see `stable-key-system.md`):

```bash
# Run the migration script
npx convex run migrations:addStableKeys --prod

# Verify all users have stableKey
npx convex run migrations:verifyStableKeys --prod
```

## Cron Jobs

### Cron Jobs Only Run in Production

**IMPORTANT:** Cron jobs defined in `convex/crons.ts` **only execute in production**, not in dev.

**To test cron jobs:**
```bash
# Manually trigger the cron job function
npx convex run crons:expireTrials

# Or deploy to production and check dashboard
npx convex deploy
# Then check https://dashboard.convex.dev for cron execution
```

### Monitoring Cron Jobs

**In dashboard:**
1. Go to Functions → Crons
2. See execution history
3. Check for errors
4. View logs for each execution

## Performance Monitoring

### Function Metrics

**In dashboard, view:**
- Execution time
- Call frequency
- Error rate
- Database query performance

**Optimize slow functions:**
1. Add indexes for queries
2. Reduce database calls
3. Use pagination for large datasets
4. Cache results when possible

### Database Indexes

**Missing indexes cause slow queries:**

```bash
# Check query performance in dashboard
# If slow, add index to schema:

.index("by_user_and_status", ["userId", "status"])

# Then deploy
npx convex deploy
```

## Rollback Strategy

### Rolling Back Deployments

**Convex doesn't have built-in rollback**, but you can:

1. **Revert code changes:**
```bash
git revert <commit-hash>
npx convex deploy
```

2. **Use git tags for releases:**
```bash
# Tag before deploy
git tag -a v1.2.0 -m "Release 1.2.0"

# If needed, checkout old tag and redeploy
git checkout v1.1.0
npx convex deploy
```

3. **Keep backups:**
```bash
# Before major deployment
npx convex export --path ./backup-before-v1.2.0.zip --prod
```

## Production Best Practices

### 1. Use Internal Functions for Sensitive Operations

```typescript
// ❌ BAD - Exposed to public
export const deleteAllUsers = mutation({
  handler: async (ctx) => {
    // Anyone can call this!
  },
});

// ✅ GOOD - Internal only
export const deleteAllUsers = internalMutation({
  handler: async (ctx) => {
    // Only cron jobs or other Convex functions can call
  },
});
```

### 2. Validate All Inputs

```typescript
export const updateUser = mutation({
  args: {
    userId: v.id("users"),
    tier: v.union(
      v.literal("free"),
      v.literal("pup"),
      v.literal("alpha"),
      v.literal("pack_leader")
    ),  // Strict validation!
  },
  handler: async (ctx, args) => {
    // Input is guaranteed valid
  },
});
```

### 3. Handle Errors Gracefully

```typescript
export const processPayment = mutation({
  args: { orderId: v.id("orders") },
  returns: v.object({ success: v.boolean(), error: v.optional(v.string()) }),
  handler: async (ctx, args) => {
    try {
      // Process payment
      return { success: true };
    } catch (error) {
      console.error("Payment failed:", error);
      return {
        success: false,
        error: error instanceof Error ? error.message : "Unknown error",
      };
    }
  },
});
```

### 4. Use Stable Keys (Clerk + Convex)

**Never use ClerkId directly in production:**

```typescript
// ❌ WRONG - Breaks across environments
const user = await ctx.db
  .query("users")
  .withIndex("by_clerk_id", (q) => q.eq("clerkId", identity.subject))
  .first();

// ✅ CORRECT - Works across dev/prod
import { getUserByStableKey } from "./auth/stableKey";
const user = await getUserByStableKey(ctx);
```

### 5. Monitor Logs

Check production logs regularly:
- https://dashboard.convex.dev
- Look for error patterns
- Monitor function performance
- Check cron job executions

## Gotchas & Lessons Learned

### 1. Forgot --prod Flag

**Problem:** Deployed seed data to dev instead of prod

**Solution:** Always double-check for `--prod` flag

```bash
# ❌ Goes to dev
npx convex import --table templates --path ./data.json

# ✅ Goes to prod
npx convex import --table templates --path ./data.json --prod
```

### 2. Environment Variables Not Set in Prod

**Problem:** Actions fail in production with "API key not found"

**Solution:** Set all env vars in BOTH dev and prod

```bash
# Don't forget --prod!
npx convex env set API_KEY value --prod
```

### 3. Cron Jobs Don't Run in Dev

**Problem:** Cron job works in production but can't test locally

**Solution:** Manually trigger cron functions for testing

```bash
# Test cron function manually
npx convex run crons:expireTrials
```

### 4. Schema Changes Break Production

**Problem:** Added non-optional field, existing docs fail validation

**Solution:** Make new fields optional or write migration

```typescript
// ✅ Safe schema change
newField: v.optional(v.string())

// Then backfill with migration
```

### 5. File Storage URLs Expire

**Problem:** Cached file URLs stop working after 1 hour

**Solution:** Always fetch fresh URLs, don't cache long-term

```typescript
// ❌ WRONG - URL expires
const url = await ctx.storage.getUrl(storageId);
// Cache url for days... won't work!

// ✅ CORRECT - Get fresh URL each time
export const getFileUrl = query({
  handler: async (ctx, args) => {
    return await ctx.storage.getUrl(args.storageId);
  },
});
```

## Deployment URL

**Production Convex URL:** `https://your-deployment.convex.cloud`

Set in `.env.local`:
```
NEXT_PUBLIC_CONVEX_URL=https://your-deployment.convex.cloud
CONVEX_DEPLOYMENT=your-deployment:prod
```

## See Also

- `function-patterns.md` - Function syntax for production code
- `database-patterns.md` - Query optimization for performance
- `stable-key-system.md` - Critical for prod/dev parity
- `advanced-patterns.md` - Cron jobs and file storage
