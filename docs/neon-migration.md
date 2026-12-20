# Neon Migration Plan

**Branch:** `migrate-to-neon`  
**Current database:** Supabase Postgres (`dcfzjobaxplfkfpwumfk`), connected via `POSTGRES_URL` / `POSTGRES_URL_NON_POOLING`  
**Target database:** Neon Postgres, connected via `DATABASE_URL`

---

## Why this is a small lift

The app already supports both backends — `@neondatabase/serverless` is installed, and `src/lib/db/index.ts` routes to the Neon HTTP driver whenever `DATABASE_URL` contains a `.neon.tech` hostname.  The build-time migration script (`scripts/migrate.mjs`) also handles Neon.  The only code change on this branch is a one-liner in `drizzle.config.ts` so that `drizzle-kit` local commands prefer `DATABASE_URL` over Supabase's `POSTGRES_URL_NON_POOLING`, matching the priority already in place everywhere else.

---

## 1. Prerequisites (owner decisions required)

| Decision | Detail |
|---|---|
| **Create a Neon project for Agent Frame** | Do not reuse `northline-db`, `neon-citron-prism`, or `caption-vault`; those belong to other apps.  Create a new project, e.g. `agent-frame-prod`. |
| **Region** | Pick the Neon region closest to the Vercel function region for the production deployment.  The current Supabase pool is on `aws-0-us-east-1` → Vercel `iad1`.  Recommended Neon region: `aws-us-east-2` (closest Neon region, maps to Vercel `cle1`) or `aws-us-east-1` if available. |
| **Branching strategy** | Neon supports database branches, which makes preview environments first-class.  Recommended: create one `main` branch as production and let each Vercel preview deployment get its own Neon branch (see §5). |

---

## 2. Schema migration (apply Drizzle migrations to the new Neon DB)

After the Neon project and database are created:

```bash
DATABASE_URL="postgres://user:pass@ep-xxx.aws.neon.tech/neondb?sslmode=require" \
  npm run db:migrate
```

This runs `drizzle-kit migrate`, which applies all six migrations in `drizzle/` in order:
`0000_init` → `0001_site_assets` → `0002_subscription_session` → `0003_enable_rls` → `0004_retry_queue` → `0005_photo_print_url`

> **Note on `0003_enable_rls`:** The migration enables Row Level Security on every table.  On Neon this is harmless — Neon has no anonymous public data API, so the RLS policies do nothing.  The SQL is valid standard PostgreSQL and runs without error.

---

## 3. Copy existing data from Supabase to Neon

**Do this step during the maintenance window, after all writes to Supabase stop.**

### 3a. Dump from Supabase

Use `POSTGRES_URL_NON_POOLING` (the direct connection) for `pg_dump`.  Supabase's direct host URL is in the Vercel project's Storage → Supabase integration settings, or in the Supabase dashboard → Project Settings → Database → Connection string (URI, not pooler).

```bash
pg_dump \
  --no-owner --no-privileges \
  --data-only \
  --format=plain \
  "$POSTGRES_URL_NON_POOLING" \
  -f supabase-dump.sql
```

Flags explained:
- `--data-only` — schema is already applied to Neon via `db:migrate`; only copy rows
- `--no-owner --no-privileges` — Supabase adds Postgres roles that don't exist on Neon; omitting them prevents restore errors

### 3b. Restore to Neon

```bash
psql \
  "$DATABASE_URL" \
  -f supabase-dump.sql
```

If `pg_dump` / `psql` versions differ, the dump format is plain SQL so it stays compatible.

### 3c. Verify row counts match

```sql
SELECT
  relname AS table_name,
  n_live_tup AS row_count
FROM pg_stat_user_tables
ORDER BY relname;
```

Run this on both databases and diff the output.

---

## 4. Environment variables to set

| Variable | Value | Where |
|---|---|---|
| `DATABASE_URL` | Neon pooled connection string (`postgres://…@ep-xxx-pooler.aws.neon.tech/neondb?sslmode=require`) | Vercel → agent-frame project → Settings → Environment Variables → Production (and Preview) |
| `POSTGRES_URL` | Leave unchanged (Supabase), remove after cutover | — |
| `POSTGRES_URL_NON_POOLING` | Leave unchanged (Supabase), remove after cutover | — |

**Important URL format:**  The app's Neon driver is selected by `isNeon(url)` which checks for `.neon.tech` in the URL.  Use the **pooled** Neon endpoint (`-pooler.` in the hostname) for the application connection — the HTTP driver doesn't hold persistent sockets so there's no connection-count concern, but the pooled endpoint handles burst traffic better.  For migrations (`db:migrate` / build-time), the same `DATABASE_URL` works fine.

---

## 5. Verify on a preview deployment

1. Add `DATABASE_URL` as an environment variable scoped to **Preview** only in Vercel (do not touch Production yet).
2. Push a commit on `migrate-to-neon` (this PR) to trigger a Vercel preview deployment.
3. The preview build runs `node scripts/migrate.mjs` during `npm run build`.  Because `DATABASE_URL` is set and matches `.neon.tech`, it will apply any pending migrations to the Neon DB.
4. Visit the preview URL's `/api/health` endpoint — look for `"Database": true`.
5. Visit `/admin` — the setup checklist should show the database as connected.
6. Place a mock checkout (`ALLOW_MOCK_PAYMENTS=true` on the preview env, or use Stripe test keys) and confirm an order is created in Neon.
7. Run `npm test` locally with the Neon `DATABASE_URL` set to verify the queue test passes against a real Neon DB (the test suite normally uses PGlite locally, so this step is optional but recommended before cutover).

---

## 6. Production switch

This is a zero-downtime cutover.  Because both databases accept connections simultaneously, you can:

1. **Stop writes to Supabase** — put the site in maintenance mode (or just move fast in step 2–3).
2. Do a final incremental dump of rows written since the initial copy (§3), filtered by `created_at > <timestamp of initial dump>`.
3. Restore the incremental dump to Neon.
4. In Vercel → Settings → Environment Variables, change `DATABASE_URL` from Preview-only to **Production** (or add it for Production if not set).
5. Trigger a new Production deployment (re-deploy the current commit).
6. The build will migrate Neon and redeploy. Verify `/api/health` and `/admin` on the live URL.
7. Monitor Vercel function logs for any database errors.

---

## 7. Rollback

If anything goes wrong after the production switch:

1. Remove or clear `DATABASE_URL` from the Vercel Production environment.
2. Redeploy the previous production deployment (Vercel → Deployments → Promote).
3. The app falls back to `POSTGRES_URL` (Supabase) automatically — no code change needed.
4. Supabase data is unmodified; production data written to Neon since the switch will need to be reconciled manually.

---

## 8. Post-cutover cleanup (after a stable period)

- Remove `POSTGRES_URL` and `POSTGRES_URL_NON_POOLING` from Vercel env vars.
- Disconnect the Supabase integration from the Vercel project.
- Pause or delete the Supabase project (after confirming no other consumers).

---

## Owner decisions checklist

- [ ] Create a Neon project named `agent-frame-prod` (or similar)
- [ ] Choose Neon region (recommendation: `aws-us-east-2` for Vercel `cle1`, or `aws-us-east-1`)
- [ ] Decide whether to use Neon branching for preview environments
- [ ] Agree on a maintenance window for the data-copy step
- [ ] Confirm Stripe webhooks and fal.ai webhooks will keep working during the cutover (they hit the live URL, which stays up)
- [ ] Decide what to do with the Supabase project after the switch (pause vs. delete vs. keep as backup)
