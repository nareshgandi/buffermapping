---
title: "Resolving LWLock Wait Events — BufferMapping & BufferContent"
subtitle: "Unified resolution guide: diagnosis → root cause mapping → fix → verification"
tags: [aurora, postgresql, wait-events, resolution, performance]
---

# Resolving LWLock Wait Events — BufferMapping & BufferContent

> Unified resolution guide: diagnosis → root cause mapping → fix → verification

---

# Resolving LWLock Wait Events

BufferMapping  ·  BufferContent

*Unified Resolution Guide — Aurora PostgreSQL / RDS PostgreSQL*

| **SCOPE** | This guide covers every resolution strategy for both wait events: diagnosis → root cause mapping → fix → verification. Strategies are ordered by impact and ease of implementation. |
| --- | --- |

# 1  Diagnose Before You Fix

The wrong fix makes things worse. A BufferMapping fix (add an index) applied to a BufferContent problem (write contention) reduces read pressure but does nothing for write lock collisions — and could even increase them by adding more index pages to lock on every write. Always identify which event you have first.

## 1.1  Primary Diagnostic Query

-- Run this first. Tells you exactly which wait event and what kind of query

SELECT

```sql
wait_event_type,
wait_event,
count(*)                              AS sessions,
count(*) FILTER (WHERE query ~* '^SELECT') AS read_sessions,
count(*) FILTER (WHERE query ~* '^(INSERT|UPDATE|DELETE)') AS write_sessions
```

FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event IN (

```sql
  'BufferMapping','buffer_mapping',
  'BufferContent','buffer_content'
```

  )

GROUP BY 1,2

ORDER BY sessions DESC;

-- Interpretation:

-- read_sessions high  → BufferMapping  (page miss / eviction pressure)

-- write_sessions high → BufferContent  (write collision on hot pages)

-- Both high           → you have both simultaneously (common after OS upgrade)

## 1.2  The Two-Metric Fingerprint

| **Metric** | **BufferMapping** | **BufferContent** | **How to Check** |
| --- | --- | --- | --- |
| BufferCacheHitRatio | Drops (50-85%) | Stays high (95-99%) | CloudWatch → RDS → BufferCacheHitRatio |
| blks_read | Spikes sharply | Near zero | pg_stat_database.blks_read |
| blks_written | Low | Spikes | pg_stat_database.blks_written |
| n_dead_tup | Low (reads) | Growing fast | pg_stat_user_tables |
| Query type in wait | SELECT statements | INSERT/UPDATE/DELETE | pg_stat_activity.query |

-- The two-metric check (run once, tells you which problem you have)

SELECT

```sql
d.datname,
round(d.blks_hit*100.0/nullif(d.blks_hit+d.blks_read,0),1) AS hit_pct,
d.blks_read,
d.blks_written,
t.n_dead_tup
```

FROM pg_stat_database d

CROSS JOIN (

```sql
SELECT sum(n_dead_tup) AS n_dead_tup
FROM pg_stat_user_tables
```

) t

WHERE d.datname = current_database();

-- hit_pct < 90% AND blks_read high  → BufferMapping

-- hit_pct > 95% AND blks_written high → BufferContent

-- hit_pct > 95% AND n_dead_tup high   → BufferContent + bloat building up

# 2  Resolution Strategy Map

Every resolution strategy is listed below with which wait event it addresses, urgency, and the sequence to apply it. Do not apply all fixes at once — apply one, verify, then proceed.

| **#** | **Strategy** | **Fixes BM** | **Fixes BC** | **Urgency** | **Effort** |
| --- | --- | --- | --- | --- | --- |
| 1 | Add missing index on scan columns | YES | NO (can worsen) | Immediate | Low |
| 2 | Drop unused indexes on write tables | NO | YES | Immediate | Low |
| 3 | VACUUM to remove bloat | YES | YES | Same day | Low |
| 4 | Set FILLFACTOR for HOT updates | NO | YES | Same day | Low |
| 5 | Connection pooling (PgBouncer) | YES | YES | Same day | Medium |
| 6 | Increase shared_buffers | YES | NO | Next reboot | Low |
| 7 | Partition large write tables | YES | YES | Planned | High |
| 8 | Scale up instance class | YES | Partial | Emergency | Low |
| 9 | Fix huge_pages (OS upgrade cause) | YES | NO | Next reboot | Low |
| 10 | Revert OS minor version | YES | NO | Emergency only | High |

| **BM = BufferMapping  BC = BufferContent** | Fixes marked 'YES' directly address that wait event. 'NO' means no impact or could worsen. 'Partial' means indirect improvement only. |
| --- | --- |

# 3  BufferMapping Resolution — Step by Step

Apply in this order. Stop when the wait event drops to acceptable levels — you may not need all steps.

| **1** | **Add indexes for columns used in WHERE / JOIN**   *applies to: BufferMapping only* urgency: **Immediate — do this first**   Eliminates full-table scans — the #1 cause of page churn |
| --- | --- |

-- Find which tables are doing the most block reads (scan victims)

SELECT

```sql
relname,
seq_scan,
seq_tup_read,
idx_scan,
heap_blks_read,
heap_blks_hit
```

FROM pg_stat_user_tables

WHERE seq_scan > 10

ORDER BY heap_blks_read DESC

LIMIT 10;

-- For each high-read table, check if the query in pg_stat_activity

-- could use an index. Then create it concurrently (no downtime):

CREATE INDEX CONCURRENTLY idx_name ON table_name(column_name);

-- Verify index is used:

EXPLAIN (ANALYZE, BUFFERS)

SELECT ... FROM table_name WHERE column_name = $1;

-- Look for: Index Scan  (not Seq Scan)

-- Look for: Buffers: shared hit=N read=0  (read=0 = no new page loads)

-- Verify wait event count dropped:

SELECT wait_event, count(*) FROM pg_stat_activity

WHERE backend_type = 'client backend'

GROUP BY wait_event ORDER BY count DESC;

| **2** | **VACUUM to remove index and table bloat**   *applies to: BufferMapping + BufferContent* urgency: **Same day — especially after bulk DML**   Dead tuples inflate page count. More pages = more buffer mapping locks per query. |
| --- | --- |

-- Find bloated tables (high dead tuple ratio)

SELECT

```sql
relname,
n_live_tup,
n_dead_tup,
round(n_dead_tup*100.0/nullif(n_live_tup,0),1) AS dead_pct,
last_autovacuum,
last_vacuum
```

FROM pg_stat_user_tables

WHERE n_dead_tup > 1000

ORDER BY dead_pct DESC;

-- Manual VACUUM on the worst offenders (no lock, safe in production)

VACUUM ANALYZE film_large_payload;

VACUUM ANALYZE payment;

VACUUM ANALYZE rental;

-- If autovacuum is not keeping up, tune it:

ALTER TABLE film_large_payload SET (

```sql
autovacuum_vacuum_scale_factor   = 0.01,  -- was 0.2 (20%)
autovacuum_analyze_scale_factor  = 0.005, -- was 0.1 (10%)
autovacuum_vacuum_cost_delay     = 2       -- ms, default 20ms
```

);

-- Verify bloat cleared:

SELECT relname, n_dead_tup FROM pg_stat_user_tables

WHERE relname = 'film_large_payload';

-- n_dead_tup should be near 0

| **3** | **Increase shared_buffers**   *applies to: BufferMapping only* urgency: **Next maintenance reboot**   Fits more of the working set in memory — reduces evictions and mapping lock acquisitions. |
| --- | --- |

-- Step A: Measure your actual working set size

SELECT

```sql
relname,
pg_size_pretty(pg_total_relation_size(oid)) AS total_size,
heap_blks_hit + heap_blks_read              AS total_accesses
```

FROM pg_statio_user_tables

ORDER BY total_accesses DESC

LIMIT 10;

-- Step B: Sum up the top tables → that is your minimum working set

-- Rule: shared_buffers should be >= working set size

-- Hard ceiling: 25% of instance RAM (PostgreSQL guideline)

-- Step C: Set in Aurora parameter group (requires reboot)

-- Parameter: shared_buffers

-- Unit: 8 KB pages

-- Instance sizing reference:

-- db.t3.medium  ( 4 GB RAM) → max 131072  pages = 1 GB

-- db.r6g.large  (16 GB RAM) → max 524288  pages = 4 GB

-- db.r6g.xlarge (32 GB RAM) → max 1048576 pages = 8 GB

-- AWS CLI to update parameter group:

aws rds modify-db-cluster-parameter-group \

  --db-cluster-parameter-group-name <your-pg-name> \

  --parameters ParameterName=shared_buffers,\

```sql
           ParameterValue=524288,\
           ApplyMethod=pending-reboot
```

-- Step D: After reboot, verify

SHOW shared_buffers;

-- Step E: Warm the buffer pool immediately after reboot

-- (prevents a temporary BufferMapping spike from cold cache)

SELECT COUNT(*) FROM film_large_payload;   -- largest table

SELECT COUNT(*) FROM payment;

SELECT COUNT(*) FROM rental;

| **4** | **Fix huge_pages (OS upgrade root cause)**   *applies to: BufferMapping only — OS upgrade scenario* urgency: **Next reboot — highest priority if OS upgrade caused this**   When huge_pages silently fail after OS upgrade, TLB misses inflate every buffer lookup. Fixing this can resolve the wait event without any other change. |
| --- | --- |

-- Step A: Confirm the current setting

SHOW huge_pages;

-- 'try' = use if available, fall back silently (dangerous)

-- 'on'  = require them (fails at startup if unavailable)

-- 'off' = never use

-- Step B: Check PostgreSQL startup log for huge pages outcome

-- Download from RDS console or CLI:

aws rds download-db-log-file-portion \

  --db-instance-identifier <instance-id> \

  --log-file-name postgresql.log \

  --output text | grep -i huge

-- Good (huge pages working):

-- LOG: huge pages: on (success)

-- Bad (silently fell back):

-- LOG: huge pages: off (not configured)

-- LOG: huge pages: unknown

-- Step C: If huge pages are not working after OS upgrade

-- Set huge_pages = 'on' in the parameter group

-- This forces PostgreSQL to fail loudly if they are unavailable

-- rather than silently degrading performance

aws rds modify-db-cluster-parameter-group \

  --db-cluster-parameter-group-name <your-pg-name> \

  --parameters ParameterName=huge_pages,\

```sql
           ParameterValue=on,\
           ApplyMethod=pending-reboot
```

-- Step D: Reboot and check the log again

-- If it says 'on (success)' → huge pages restored

-- If startup fails → OS kernel huge pages not configured

-- In that case: set huge_pages='off' and rely on shared_buffers increase instead

| **5** | **Connection pooling with PgBouncer**   *applies to: BufferMapping + BufferContent* urgency: **Same day — especially if idle connections are high**   Fewer concurrent backends = fewer simultaneous lock acquisitions on both event types. Most effective when idle connection count is high. |
| --- | --- |

-- First: diagnose connection profile

SELECT

```sql
state,
count(*)                              AS connections,
count(*) FILTER (WHERE wait_event IS NOT NULL) AS waiting
```

FROM pg_stat_activity

WHERE backend_type = 'client backend'

GROUP BY state

ORDER BY connections DESC;

-- If idle >> active → too many connections, pooler will help

-- Rule of thumb: if idle > 2× active → add PgBouncer

-- PgBouncer key settings for this problem (pgbouncer.ini):

-- pool_mode = transaction          (not session — more aggressive pooling)

-- max_client_conn = 1000           (what the app sees)

-- default_pool_size = 25           (actual backends to Aurora)

-- server_idle_timeout = 60         (seconds before idle backend closed)

-- On Aurora: RDS Proxy is the managed alternative

-- Enable via console: RDS → Proxies → Create proxy

-- Proxy handles connection pooling transparently

-- Verify improvement (before and after):

SELECT count(*) AS total_backends FROM pg_stat_activity

WHERE backend_type = 'client backend';

-- Should drop from e.g. 200 → 25 with PgBouncer

| **6** | **Partition large tables**   *applies to: BufferMapping + BufferContent* urgency: **Planned maintenance — highest long-term impact**   Each partition has its own set of pages and indexes. Queries/writes touch smaller page sets → less contention on both mapping and content locks. |
| --- | --- |

-- When to partition for BufferMapping:

-- Table > 10× shared_buffers AND it is regularly fully scanned

-- When to partition for BufferContent:

-- High-write table where all writes hit the same pages (no natural spread)

-- Strategy A: RANGE partition for time-series write tables

CREATE TABLE payment_partitioned (

```sql
payment_id   INT,
customer_id  INT,
staff_id     SMALLINT,
rental_id    INT,
amount       NUMERIC(5,2),
payment_date TIMESTAMP
```

) PARTITION BY RANGE (payment_date);

CREATE TABLE payment_2005 PARTITION OF payment_partitioned

```sql
FOR VALUES FROM ('2005-01-01') TO ('2006-01-01');
```

CREATE TABLE payment_2006 PARTITION OF payment_partitioned

```sql
FOR VALUES FROM ('2006-01-01') TO ('2007-01-01');
```

-- Strategy B: HASH partition for write tables without a natural range key

-- (as shown in BufferContent simulation doc)

-- PARTITION BY HASH (customer_id) with 8 partitions

-- → writes spread evenly across 8 sets of pages

-- Verify partition pruning is working after migration:

EXPLAIN (ANALYZE, BUFFERS)

SELECT * FROM payment_partitioned WHERE payment_date >= '2006-01-01';

-- Look for: Partitions selected: 1 (not all partitions)

| **7** | **Scale up instance class**   *applies to: BufferMapping (primary) + BufferContent (secondary)* urgency: **Emergency — when nothing else can be done immediately**   More RAM = larger possible shared_buffers = working set fits in memory. Immediate relief while permanent fixes are planned. |
| --- | --- |

-- When to scale up:

-- BufferCacheHitRatio < 90% consistently over 24h

-- AND adding indexes + VACUUM did not restore it

-- AND shared_buffers is already at 25% of current RAM

-- Scale up path on Aurora (minimal downtime with replica failover):

-- Step 1: Add a reader with the new (larger) instance class

--         The reader syncs with the writer — no data movement needed

-- Step 2: Failover to the reader (becomes new writer)

--         Failover typically completes in < 30 seconds

-- Step 3: Remove or resize the old writer

-- After scaling up, increase shared_buffers to match new RAM:

-- db.r6g.large  → db.r6g.xlarge (16→32 GB)

-- shared_buffers: 524288 → 1048576 pages (4→8 GB)

-- Verify improvement:

SELECT name, setting FROM pg_settings WHERE name = 'shared_buffers';

-- Then check CloudWatch BufferCacheHitRatio over next 30 mins

-- Should climb back toward 99%

# 4  BufferContent Resolution — Step by Step

These strategies address write contention on pages already in the buffer pool. Apply in this order.

| **1** | **Drop unused indexes on write-heavy tables**   *applies to: BufferContent only* urgency: **Immediate — single highest-impact action**   Each index = one more EXCLUSIVE BufferContent lock per write. Dropping 2 unused indexes halves the lock count per INSERT/UPDATE instantly. |
| --- | --- |

-- Find unused or rarely used indexes on your hottest write tables

SELECT

```sql
s.schemaname,
s.relname              AS table_name,
s.indexrelname         AS index_name,
s.idx_scan             AS times_scanned,
pg_size_pretty(pg_relation_size(s.indexrelid)) AS size,
i.indisprimary         AS is_pk,
i.indisunique          AS is_unique
```

FROM pg_stat_user_indexes s

JOIN pg_index i ON i.indexrelid = s.indexrelid

WHERE s.idx_scan < 50         -- rarely used

  AND NOT i.indisprimary      -- never drop PK

  AND NOT i.indisunique       -- be careful with unique constraints

ORDER BY s.relname, s.idx_scan;

-- Safe to drop: non-unique, non-PK, idx_scan near zero

-- Check with team: was this index created for a specific report?

DROP INDEX CONCURRENTLY idx_name;  -- CONCURRENTLY = no table lock

-- Verify: watch write latency improve and BufferContent drop

SELECT wait_event, count(*) FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event = 'BufferContent'

GROUP BY wait_event;

| **2** | **Set FILLFACTOR to enable HOT updates**   *applies to: BufferContent only* urgency: **Same day — no downtime with VACUUM**   HOT (Heap Only Tuple) updates skip index page modifications entirely. Zero EXCLUSIVE content locks on index pages for qualifying updates. |
| --- | --- |

-- HOT update conditions (PostgreSQL applies automatically when met):

-- 1. Updated columns are NOT part of any index

-- 2. Free space exists on the same page as the old row (requires FILLFACTOR < 100)

-- Check current HOT update rate:

SELECT

```sql
relname,
n_tup_upd,
n_tup_hot_upd,
round(n_tup_hot_upd*100.0/nullif(n_tup_upd,0),1) AS hot_pct
```

FROM pg_stat_user_tables

WHERE relname IN ('hot_payment_writes','payment')

ORDER BY n_tup_upd DESC;

-- If hot_pct < 30% → FILLFACTOR will help significantly

-- Apply FILLFACTOR (leaves 30% of each page free for HOT updates)

ALTER TABLE hot_payment_writes SET (fillfactor = 70);

-- Rebuild the table to apply new fillfactor to existing pages

-- Option A: No lock (slow, uses more WAL)

VACUUM FULL hot_payment_writes;

-- Option B: Online rebuild with pg_repack (no table lock, production safe)

-- pg_repack -h <host> -U postgres -d pagila -t hot_payment_writes

-- Wait for some write traffic, then re-check hot_pct

-- Target: hot_pct > 50%

-- Each HOT update = 0 index page EXCLUSIVE locks (vs 4+ before)

| **3** | **VACUUM aggressively to reclaim page space**   *applies to: BufferContent + BufferMapping* urgency: **Same day — especially if FILLFACTOR was just set**   Dead tuples on pages reduce free space available for HOT updates. VACUUM reclaims that space and enables HOT to work again. |
| --- | --- |

-- Dead tuples prevent HOT updates (no free space on page)

-- Check how fast dead tuples are building:

SELECT

```sql
relname,
n_dead_tup,
n_live_tup,
round(n_dead_tup*100.0/nullif(n_live_tup,0),1) AS dead_pct,
last_autovacuum
```

FROM pg_stat_user_tables

WHERE n_dead_tup > 100

ORDER BY dead_pct DESC;

-- If dead_pct > 10% → VACUUM immediately

VACUUM ANALYZE hot_payment_writes;

-- If autovacuum keeps falling behind on this table, tune it:

ALTER TABLE hot_payment_writes SET (

```sql
autovacuum_vacuum_scale_factor  = 0.01,
autovacuum_vacuum_cost_delay    = 2,
autovacuum_vacuum_cost_limit    = 400   -- default 200, allow faster vacuum
```

);

-- On Aurora: check autovacuum worker count

SHOW autovacuum_max_workers;  -- default 3, can increase for write-heavy workloads

-- Set via parameter group: autovacuum_max_workers = 5

| **4** | **Remove or batch foreign key constraint writes**   *applies to: BufferContent only* urgency: **Planned — requires application change**   FK checks acquire SHARED BufferContent locks on referenced pages. With many concurrent writes these shared locks block exclusive writers. |
| --- | --- |

-- Find FK constraints on your hot write table

SELECT

```sql
tc.constraint_name,
tc.table_name,
kcu.column_name,
ccu.table_name  AS references_table,
ccu.column_name AS references_column
```

FROM information_schema.table_constraints tc

JOIN information_schema.key_column_usage kcu

```sql
ON tc.constraint_name = kcu.constraint_name
```

JOIN information_schema.constraint_column_usage ccu

```sql
ON ccu.constraint_name = tc.constraint_name
```

WHERE tc.constraint_type = 'FOREIGN KEY'

  AND tc.table_name = 'payment';

-- Options (in order of invasiveness):

-- Option A: Batch writes to reduce FK check frequency

-- Instead of 1000 single INSERTs → one INSERT with 1000 rows

-- Fewer transactions = fewer FK lock acquisitions

-- Option B: DEFERRABLE constraints

-- FK check deferred to end of transaction instead of per-row

ALTER TABLE payment

```sql
ALTER CONSTRAINT payment_rental_id_fkey DEFERRABLE INITIALLY DEFERRED;
```

-- Option C: Remove the constraint entirely if referential integrity

-- is enforced at the application layer (discuss with dev team first)

-- ALTER TABLE payment DROP CONSTRAINT payment_rental_id_fkey;

# 5  Verification After Each Fix

Run this full verification suite after applying each fix. Save the output so you can compare before/after across multiple fixes.

-- ================================================================

-- FULL VERIFICATION SUITE

-- Run after each fix, compare results to pre-fix baseline

-- ================================================================

-- 1. Wait event count (primary signal)

SELECT wait_event_type, wait_event, count(*) AS sessions

FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event IS NOT NULL

GROUP BY 1,2 ORDER BY 3 DESC;

-- Target: BufferMapping and BufferContent both at 0 or near 0

-- 2. Buffer hit ratio (BufferMapping indicator)

SELECT

```sql
round(blks_hit*100.0/nullif(blks_hit+blks_read,0),2) AS hit_pct,
blks_read, blks_written
```

FROM pg_stat_database

WHERE datname = current_database();

-- Target: hit_pct > 99%

-- 3. HOT update rate (BufferContent indicator)

SELECT relname, n_tup_upd, n_tup_hot_upd,

```sql
round(n_tup_hot_upd*100.0/nullif(n_tup_upd,0),1) AS hot_pct
```

FROM pg_stat_user_tables

WHERE n_tup_upd > 0

ORDER BY n_tup_upd DESC LIMIT 5;

-- Target: hot_pct > 50% on write-heavy tables

-- 4. Dead tuple ratio (bloat indicator)

SELECT relname, n_dead_tup,

```sql
round(n_dead_tup*100.0/nullif(n_live_tup,0),1) AS dead_pct
```

FROM pg_stat_user_tables

WHERE n_live_tup > 1000

ORDER BY dead_pct DESC LIMIT 5;

-- Target: dead_pct < 5%

-- 5. Index usage on previously-scanned tables

SELECT relname, seq_scan, idx_scan,

```sql
round(idx_scan*100.0/nullif(seq_scan+idx_scan,0),1) AS idx_pct
```

FROM pg_stat_user_tables

WHERE seq_scan + idx_scan > 0

ORDER BY seq_scan DESC LIMIT 5;

-- Target: idx_pct > 90% on large tables

-- 6. Connection profile

SELECT state, count(*) FROM pg_stat_activity

WHERE backend_type = 'client backend'

GROUP BY state ORDER BY count DESC;

-- Target: idle count < 2× active count

# 6  Quick Decision Tree

| **START HERE** | Run the diagnostic query in Section 1. Then follow the branch for what you see. |
| --- | --- |

| **IF you see...** | **THEN apply...** |
| --- | --- |
| BufferMapping + hit_pct < 90% + read queries | Fix #1 (index) → Fix #3 (shared_buffers) |
| BufferMapping after OS minor upgrade | Fix #4 (huge_pages) first → Fix #3 if still present |
| BufferContent + write queries + many indexes | Fix #1 (drop indexes) → Fix #2 (FILLFACTOR) |
| BufferContent + growing n_dead_tup | Fix #3 (VACUUM) → Fix #2 (FILLFACTOR) |
| Both events simultaneously | Fix #5 (PgBouncer) first — reduces both — then address each root cause |
| All queries slower uniformly after OS upgrade | Fix #4 (huge_pages) → Fix #3 (shared_buffers) |
| Emergency: system slow, no time for investigation | Fix #7 (scale up) now → investigate root cause after |

# Reference — AWS documentation:

*BufferMapping: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-waits.lwl-buffer-mapping.html*

*BufferContent: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-waits.lockbuffercontent.html*