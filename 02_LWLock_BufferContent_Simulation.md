---
title: "LWLock:BufferContent — Simulation Playbook"
subtitle: "Write contention on shared buffer pages: simulation with Pagila dataset on Aurora PostgreSQL"
tags: [aurora, postgresql, wait-events, buffercontent, performance]
---

# LWLock:BufferContent — Simulation Playbook

> Write contention on shared buffer pages: simulation with Pagila dataset on Aurora PostgreSQL

---

# LWLock:BufferContent

Simulation with Pagila Dataset — Complete Playbook

*Amazon Aurora PostgreSQL / RDS for PostgreSQL*

| **OBJECTIVE** | Reproduce LWLock:BufferContent using the Pagila database by creating high-concurrency write contention on the same buffer pages — the exact opposite of BufferMapping which was driven by read/miss pressure. |
| --- | --- |

# 1  Why BufferContent Is Different to Simulate

BufferMapping fires when sessions race to load pages. BufferContent fires when sessions race to modify pages already in the pool. To simulate it you need:

| **Requirement** | **BufferMapping (done)** | **BufferContent (this doc)** |
| --- | --- | --- |
| Workload type | Heavy reads / full scans | Heavy concurrent writes |
| Lock mode | EXCLUSIVE on hash partition | EXCLUSIVE on page content |
| Root trigger | Page not in pool → evict | Page in pool → write collision |
| shared_buffers role | Smaller = more pressure | Does NOT need to be small |
| Key amplifier | Many tables, big working set | Many indexes on write target |
| Pagila table used | film_large_payload (reads) | payment + rental + custom hot table |

| **KEY INSIGHT** | For BufferContent you do NOT need to shrink shared_buffers. The page must stay in the pool — that is what allows the write contention. Evicting it would turn the problem back into BufferMapping. |
| --- | --- |

# 2  How Indexes Amplify BufferContent

Every UPDATE or INSERT that modifies a table row must also update every index on that table. Each index page requires its own EXCLUSIVE BufferContent lock. A table with 5 indexes generates 6 EXCLUSIVE content locks per write (1 heap + 5 index pages). With 50 concurrent sessions this becomes 300 simultaneous EXCLUSIVE lock attempts on a small set of pages.

-- Check indexes on Pagila payment table (the hottest write target)

SELECT

```sql
indexname,
indexdef
```

FROM pg_indexes

WHERE tablename = 'payment'

ORDER BY indexname;

-- Expected output (Pagila ships with these):

-- idx_fk_customer_id     → payment(customer_id)

-- idx_fk_rental_id       → payment(rental_id)

-- idx_fk_staff_id        → payment(staff_id)

-- payment_pkey           → payment(payment_id)  -- PK

-- 4 indexes = 5 EXCLUSIVE content locks per INSERT into payment

-- 50 sessions × 5 locks = 250 simultaneous EXCLUSIVE lock attempts

-- All competing for the same small set of index leaf pages

# 3  Dataset Preparation — Pagila + Hot Write Table

Pagila's payment table is the best candidate — it has 4 indexes and is the natural write target in the DVD rental domain. We add a synthetic hot_payment_writes table to amplify the effect without touching real Pagila data.

## 3.1  Verify Pagila Is Loaded

psql -h <aurora-endpoint> -U postgres -d pagila

-- Confirm base tables exist with expected row counts

SELECT relname, n_live_tup

FROM   pg_stat_user_tables

WHERE  relname IN ('payment','rental','customer','film')

ORDER  BY n_live_tup DESC;

-- Expected:

-- payment  | 14596

-- rental   | 16044

-- customer |   599

-- film     |  1000

## 3.2  Create the Hot Write Target Table

This table is engineered specifically to maximise BufferContent contention: many indexes (more locks per write), narrow rows (many rows per page = more threads hit the same page), and no partitioning (all writes go to the same pages).

-- hot_payment_writes: maximises concurrent write collisions

-- Narrow rows → many rows per 8 KB page → more sessions per page

-- Many indexes → multiple EXCLUSIVE content locks per write

CREATE TABLE hot_payment_writes (

```sql
id          BIGSERIAL PRIMARY KEY,
customer_id INT        NOT NULL,
staff_id    SMALLINT   NOT NULL,
amount      NUMERIC(5,2) NOT NULL,
status      CHAR(1)    NOT NULL DEFAULT 'P',  -- P=Pending, C=Complete
created_at  TIMESTAMP  NOT NULL DEFAULT NOW()
```

);

-- Add multiple indexes to amplify EXCLUSIVE lock count per write

-- Each index = one more EXCLUSIVE BufferContent lock per INSERT/UPDATE

CREATE INDEX idx_hpw_customer  ON hot_payment_writes(customer_id);

CREATE INDEX idx_hpw_staff     ON hot_payment_writes(staff_id);

CREATE INDEX idx_hpw_status    ON hot_payment_writes(status);

CREATE INDEX idx_hpw_created   ON hot_payment_writes(created_at);

-- Total: 5 locks per write (1 heap + 4 indexes + 1 PK index = 5)

-- Seed with some existing rows so UPDATE workload has targets

INSERT INTO hot_payment_writes (customer_id, staff_id, amount, status)

SELECT

```sql
(random() * 598 + 1)::INT,
(random() * 1  + 1)::SMALLINT,
(random() * 10 + 0.99)::NUMERIC(5,2),
'P'
```

FROM generate_series(1, 50000);

-- Keep it small enough to stay in shared_buffers

-- (we WANT pages to stay in pool for write contention)

SELECT

```sql
pg_size_pretty(pg_total_relation_size('hot_payment_writes')) AS total,
pg_size_pretty(pg_relation_size('hot_payment_writes'))       AS heap;
```

-- Expected: ~10-15 MB total -- fits comfortably in 128 MB pool

## 3.3  Restore shared_buffers to Default

Unlike the BufferMapping simulation, you need the buffer pool to be large enough to keep the hot table's pages in memory. If you reduced shared_buffers earlier, set it back.

-- Check current value

SHOW shared_buffers;

-- If it was reduced for BufferMapping simulation,

-- restore via parameter group and reboot the instance

-- Target: default for your instance class

-- db.t3.medium: 1 GB RAM → shared_buffers ~128 MB (16384 x 8KB pages)

-- After reboot, warm the hot table into the pool:

SELECT COUNT(*) FROM hot_payment_writes;

-- This single scan loads all pages into shared_buffers

-- Now they stay there -- write contention can begin

# 4  Simulation Scripts

Two approaches: Approach A uses direct psql sessions for targeted observation. Approach B uses pgbench for sustained high-concurrency load. Run the monitor query in a separate session during both.

## 4.1  Monitor Session (Run This First, Keep It Open)

-- monitor-buffercontent.sql

-- Open a dedicated psql session and run \watch 2

SELECT

```sql
pid,
wait_event_type,
wait_event,
state,
left(query, 70) AS sql,
now() - query_start AS duration
```

FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event IN (

```sql
  'BufferContent',  'buffer_content',   -- PG13+ / PG12-
  'BufferMapping',  'buffer_mapping'    -- confirm which one you see
```

  )

ORDER BY wait_event, duration DESC;

-- In psql: \watch 2

-- Also track the aggregate count:

SELECT wait_event, count(*)

FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event IS NOT NULL

GROUP BY wait_event

ORDER BY count DESC;

-- \watch 2

## 4.2  Approach A — Direct psql Simulation

### Script 1: Concurrent INSERT Storm (run in 5+ sessions simultaneously)

Open 5 terminal windows. Run this script in each simultaneously. Each session hammers INSERTs into hot_payment_writes. With 5+ indexes, each INSERT fires 5 EXCLUSIVE BufferContent lock acquisitions — all competing for the same index leaf pages.

-- simulate-buffercontent-insert.sql

-- Run in 5-10 simultaneous psql sessions

\timing on

DO $$

DECLARE

```sql
i          INT := 0;
v_cust_id  INT;
v_staff_id SMALLINT;
v_amount   NUMERIC(5,2);
```

BEGIN

```sql
LOOP
    -- Random values from existing Pagila customers/staff
    v_cust_id  := (random() * 598 + 1)::INT;
    v_staff_id := (random() * 1   + 1)::SMALLINT;
    v_amount   := (random() * 10  + 0.99)::NUMERIC(5,2);
    -- Single INSERT = 5 EXCLUSIVE BufferContent locks
    -- (heap page + 5 index pages all must be locked exclusively)
    INSERT INTO hot_payment_writes
        (customer_id, staff_id, amount, status)
    VALUES
        (v_cust_id, v_staff_id, v_amount, 'P');
    -- Also update a random existing row
    -- UPDATE on status column → touches heap + ALL 5 index pages
    UPDATE hot_payment_writes
    SET    status = 'C',
           amount = amount * 1.01
    WHERE  id = (random() * 50000 + 1)::BIGINT;
    i := i + 1;
    EXIT WHEN i >= 5000;
END LOOP;
RAISE NOTICE 'Session complete: % operations', i * 2;
```

END;

$$;

### Script 2: Hot Row UPDATE Storm (maximum contention on same rows)

This is even more aggressive. All sessions UPDATE the same small set of rows — same heap pages, same index pages, all needing EXCLUSIVE locks simultaneously. This is the classic hot-row pattern.

-- simulate-buffercontent-hotrow.sql

-- Run in 5-10 simultaneous psql sessions

-- This targets the SAME rows → guaranteed page-level collision

DO $$

DECLARE

```sql
i INT := 0;
```

BEGIN

```sql
LOOP
    -- Update only rows 1-1000 (small range = all on same pages)
    -- Every session fights for the SAME ~10 heap pages
    -- and SAME index leaf pages for idx_hpw_status
    UPDATE hot_payment_writes
    SET    status    = CASE WHEN status = 'P' THEN 'C' ELSE 'P' END,
           amount    = amount + 0.01
    WHERE  id BETWEEN 1 AND 1000
      AND  id % 10 = (i % 10);  -- each iteration hits different slice
                                -- but all sessions overlap heavily
    i := i + 1;
    EXIT WHEN i >= 1000;
END LOOP;
RAISE NOTICE 'Done: % update batches', i;
```

END;

$$;

### Script 3: FK Constraint Pressure (Pagila native tables)

This uses Pagila's native payment table and its FK to rental. When updating the rental table, PostgreSQL acquires a SHARED BufferContent lock on the referenced payment rows to validate FK integrity. Combined with concurrent writers, this creates a mix of SHARED and EXCLUSIVE content locks on the same pages.

-- simulate-buffercontent-fk.sql

-- Uses native Pagila tables to show FK-induced BufferContent

DO $$

DECLARE

```sql
i          INT := 0;
v_rental   INT;
v_amount   NUMERIC(5,2);
```

BEGIN

```sql
LOOP
    -- INSERT into payment references rental(rental_id) via FK
    -- PostgreSQL must acquire SHARED BufferContent lock on rental page
    -- while also needing EXCLUSIVE lock on payment page
    -- With many concurrent sessions → lock storm
    v_rental := (random() * 16043 + 1)::INT;
    v_amount := (random() * 5 + 0.99)::NUMERIC(5,2);
    INSERT INTO payment (
        customer_id, staff_id, rental_id, amount, payment_date
    )
    SELECT
        r.customer_id,
        r.staff_id,
        r.rental_id,
        v_amount,
        NOW()
    FROM rental r
    WHERE r.rental_id = v_rental
    LIMIT 1;
    i := i + 1;
    EXIT WHEN i >= 2000;
END LOOP;
```

END;

$$;

-- Cleanup (run after simulation)

-- DELETE FROM payment WHERE payment_date > '2006-01-01';

## 4.3  Approach B — pgbench Sustained Load

### Step 1: Create the pgbench workload file

cat > /tmp/buffercontent_workload.sql << 'EOF'

-- pgbench custom script for BufferContent simulation

-- Mix of INSERT and UPDATE on the hot table

\set cust_id  random(1, 599)

\set staff_id random(1, 2)

\set amount   random(100, 1099)

\set row_id   random(1, 50000)

-- INSERT: 5 EXCLUSIVE content locks (heap + 5 index pages)

INSERT INTO hot_payment_writes (customer_id, staff_id, amount, status)

VALUES (:cust_id, :staff_id, :amount::numeric / 100, 'P');

-- UPDATE same row range: collides with other sessions on same pages

UPDATE hot_payment_writes

SET    status = 'C', amount = amount + 0.01

WHERE  id = :row_id;

EOF

### Step 2: Run pgbench — write-heavy concurrent load

# Key difference from BufferMapping simulation:

# -c 30 clients is enough (writes are more expensive than reads)

# You will see BufferContent appear much faster than BufferMapping did

pgbench \

  -h <aurora-cluster-endpoint> \

  -U postgres \

  -d pagila \

  -c 30 \

  -j 5 \

  -T 300 \

  -P 10 \

  -f /tmp/buffercontent_workload.sql \

  --no-vacuum

# Expected output:

# progress: 10.0 s, 280.3 tps, lat 107.1 ms stddev 45.2

# progress: 20.0 s, 251.7 tps, lat 119.2 ms stddev 61.4

# TPS will be HIGHER than BufferMapping simulation

# because writes that hit cached pages are faster than loading new pages

# But latency stddev will be HIGH -- showing lock wait spikes

### Step 3: Escalate — add UPDATE-only storm for maximum contention

cat > /tmp/buffercontent_update_storm.sql << 'EOF'

-- UPDATE-only workload targeting the same 1000 rows

-- Maximum page collision: all 30 sessions fight for ~10 heap pages

\set row_id random(1, 1000)

UPDATE hot_payment_writes

SET    status = CASE WHEN status = 'P' THEN 'C' ELSE 'P' END,

```sql
   amount = amount + 0.01
```

WHERE  id = :row_id;

EOF

pgbench \

  -h <aurora-cluster-endpoint> \

  -U postgres \

  -d pagila \

  -c 40 \

  -j 8 \

  -T 300 \

  -P 10 \

  -f /tmp/buffercontent_update_storm.sql \

  --no-vacuum

# This is the most aggressive configuration.

# 40 sessions all updating rows 1-1000:

# → ~10 heap pages + ~10 pages per index = ~60 pages total

# → 40 sessions × 5 EXCLUSIVE locks = 200 lock attempts

# → all on 60 pages → very high collision probability

# 5  What to Observe

## 5.1  Expected pg_stat_activity Output

During the simulation, your monitor query should show this pattern — note BufferContent instead of BufferMapping:

```sql
            Wednesday 20 May 2026 11:53:17 PM (every 2s)
```

  pid  | wait_event_type | wait_event    | sql

-------+-----------------+---------------+-----------------------------------

 39441 | LWLock          | BufferContent | UPDATE hot_payment_writes SET stat+

 39442 | LWLock          | BufferContent | UPDATE hot_payment_writes SET stat+

 39443 | LWLock          | BufferContent | INSERT INTO hot_payment_writes    +

 39444 | LWLock          | BufferContent | UPDATE hot_payment_writes SET stat+

 39445 | LWLock          | BufferContent | INSERT INTO hot_payment_writes    +

 39446 | LWLock          | BufferContent | UPDATE hot_payment_writes SET stat+

-- Key difference from your BufferMapping output:

-- All queries are INSERT or UPDATE (writes), not SELECT

-- wait_event = BufferContent, not BufferMapping

## 5.2  Metrics to Watch

| **Metric** | **Source** | **Expected During Simulation** |
| --- | --- | --- |
| BufferCacheHitRatio | CloudWatch | Stays HIGH (~99%) — pages are in pool, writes are hitting cache |
| blks_written (shared) | pg_stat_statements | Spikes — confirms dirty page writes |
| n_tup_upd | pg_stat_user_tables | Very high on hot_payment_writes |
| n_dead_tup | pg_stat_user_tables | Growing fast — MVCC dead tuples from updates |
| wait_event = BufferContent | pg_stat_activity | Multiple sessions, all on write queries |

-- Confirm it is BufferContent not BufferMapping

SELECT

```sql
wait_event,
count(*)                       AS sessions,
array_agg(left(query,50))      AS queries
```

FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event IS NOT NULL

GROUP BY wait_event

ORDER BY sessions DESC;

-- Confirm writes are hitting the hot table

SELECT

```sql
relname,
n_tup_ins   AS inserts,
n_tup_upd   AS updates,
n_dead_tup  AS dead_tuples
```

FROM pg_stat_user_tables

WHERE relname = 'hot_payment_writes';

-- Confirm buffer hit ratio is still high (pages in pool)

SELECT

```sql
relname,
heap_blks_hit,
heap_blks_read,
round(heap_blks_hit * 100.0 /
      nullif(heap_blks_hit + heap_blks_read, 0), 1) AS hit_pct
```

FROM pg_statio_user_tables

WHERE relname = 'hot_payment_writes';

-- hit_pct should be near 100% -- confirming pages ARE in pool

-- This is what distinguishes BufferContent from BufferMapping

# 6  Side-by-Side: Your Two Simulations

|  | **BufferMapping (done)** | **BufferContent (this doc)** |
| --- | --- | --- |
| Query type in wait | SELECT COUNT / SELECT SUM | INSERT / UPDATE |
| Tables involved | film_large_payload, payment, rental | hot_payment_writes |
| shared_buffers setting | Reduced (64-128 MB) | Default (keep large) |
| BufferCacheHitRatio | Drops to 50-80% | Stays at 95-99% |
| blks_read | Spikes (pages loading) | Near zero (pages already in pool) |
| blks_written | Low | Spikes (dirty pages being written) |
| n_dead_tup | Low (reads only) | Growing fast (MVCC from updates) |
| pgbench -c setting | 50 clients | 30 clients (writes cost more) |
| Diagnostic fingerprint | hit_pct down + LWLock:BufferMapping | hit_pct high + LWLock:BufferContent |

# 7  Resolution Strategies for BufferContent

## 7.1  Drop Unused Indexes (Highest Impact)

-- Find unused indexes on the hot write table

SELECT

```sql
s.schemaname,
s.relname           AS table_name,
s.indexrelname      AS index_name,
s.idx_scan          AS times_used,
pg_size_pretty(pg_relation_size(s.indexrelid)) AS index_size
```

FROM pg_stat_user_indexes s

JOIN pg_index i ON i.indexrelid = s.indexrelid

WHERE s.relname = 'hot_payment_writes'

  AND s.idx_scan < 100    -- rarely or never used

  AND NOT i.indisprimary  -- keep the PK

ORDER BY s.idx_scan;

-- Drop an index and watch BufferContent sessions drop immediately

DROP INDEX CONCURRENTLY idx_hpw_status;

-- Verify: fewer EXCLUSIVE locks per write → less contention

## 7.2  Partition the Write Table

-- Partitioning splits heap pages AND index pages across partitions

-- Each partition is smaller → fewer sessions hit the same page

CREATE TABLE hot_payment_writes_partitioned (

```sql
id          BIGSERIAL,
customer_id INT          NOT NULL,
staff_id    SMALLINT     NOT NULL,
amount      NUMERIC(5,2) NOT NULL,
status      CHAR(1)      NOT NULL DEFAULT 'P',
created_at  TIMESTAMP    NOT NULL DEFAULT NOW()
```

) PARTITION BY HASH (customer_id);

-- 8 partitions: customers spread across 8 sets of pages

-- 30 sessions → average 3-4 per partition → much less collision

DO $$

BEGIN

```sql
FOR i IN 0..7 LOOP
    EXECUTE format(
        'CREATE TABLE hot_payment_writes_p%s
         PARTITION OF hot_payment_writes_partitioned
         FOR VALUES WITH (MODULUS 8, REMAINDER %s)',
        i, i
    );
END LOOP;
```

END;

$$;

## 7.3  Use FILLFACTOR to Reduce HOT Update Contention

-- FILLFACTOR leaves free space on each heap page

-- PostgreSQL can do Heap Only Tuple (HOT) updates in that free space

-- HOT updates do NOT update index pages → fewer EXCLUSIVE locks

ALTER TABLE hot_payment_writes SET (fillfactor = 70);

-- Rebuild the table to apply the new fillfactor

VACUUM FULL hot_payment_writes;

-- Verify HOT updates are happening

SELECT

```sql
n_tup_upd,
n_tup_hot_upd,
round(n_tup_hot_upd * 100.0 / nullif(n_tup_upd,0), 1) AS hot_pct
```

FROM pg_stat_user_tables

WHERE relname = 'hot_payment_writes';

-- Target: hot_pct > 50%

-- HOT updates skip index page locks entirely

## 7.4  Cap Concurrent Writers with Connection Pooling

-- Fewer concurrent backends = fewer simultaneous EXCLUSIVE lock attempts

-- PgBouncer transaction mode is the standard fix

-- To see the effect: rerun pgbench with fewer clients

pgbench \

  -h <aurora-cluster-endpoint> \

  -U postgres \

  -d pagila \

  -c 5 \         -- was 30-40

  -j 2 \

  -T 120 \

  -P 10 \

  -f /tmp/buffercontent_workload.sql \

  --no-vacuum

-- BufferContent sessions should drop to near zero

-- TPS will be similar because lock contention removed

# 8  Cleanup

-- Remove simulation tables

DROP TABLE IF EXISTS hot_payment_writes CASCADE;

DROP TABLE IF EXISTS hot_payment_writes_partitioned CASCADE;

-- Remove any extra payments added during FK simulation

DELETE FROM payment WHERE payment_date > '2007-01-01';

-- Reset stats for a clean baseline

SELECT pg_stat_reset();

-- Confirm no BufferContent sessions remain

SELECT wait_event, count(*)

FROM pg_stat_activity

WHERE backend_type = 'client backend'

  AND wait_event IS NOT NULL

GROUP BY 1;

*Reference: https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-waits.lockbuffercontent.html*

*AWS Blog: https://aws.amazon.com/blogs/database/avoid-postgresql-lwlockbuffer_content-locks-in-amazon-aurora-tips-and-best-practices/*