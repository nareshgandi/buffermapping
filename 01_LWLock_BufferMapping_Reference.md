---
title: "LWLock:BufferMapping — Complete Reference"
subtitle: "Shared Buffer Contention: simulation, diagnosis, and resolution on Aurora PostgreSQL"
tags: [aurora, postgresql, wait-events, buffermapping, performance]
---

# LWLock:BufferMapping — Complete Reference

> Shared Buffer Contention: simulation, diagnosis, and resolution on Aurora PostgreSQL

---

# LWLock:BufferMapping

Shared Buffer Contention — Complete Reference

*Amazon Aurora PostgreSQL / RDS for PostgreSQL*

| **Source** | Based on acloudfan/Amazon-RDS-Aurora-Postgres-v1 course repo + AWS official documentation |
| --- | --- |

# 1  What Is LWLock:BufferMapping

Aurora PostgreSQL version naming:

| **PG Version** | **Wait Event Name** | **Category** |
| --- | --- | --- |
| ≤ 12 (Aurora PG ≤ 12) | LWLock:buffer_mapping | LWLock |
| ≥ 13 (Aurora PG ≥ 13) | LWLock:BufferMapping | LWLock |

This wait event fires when a session must associate (map) a disk block to an in-memory buffer slot in the shared buffer pool. PostgreSQL protects the mapping table with a set of lightweight (LW) locks. When many sessions race to load new pages simultaneously the lock becomes a bottleneck and you see this wait event accumulate in Performance Insights or pg_stat_activity.

## 1.1  Internal Lock Mechanics

PostgreSQL partitions the buffer-mapping hash table into 128 partitions, each guarded by its own LWLock. Every page access follows these steps:

- Hash the (tablespace, relfilenode, block-number) tuple to find the partition.

- Acquire the partition's LWLock in SHARED mode to search for an existing buffer.

- If the page is not cached, acquire the lock in EXCLUSIVE mode, evict a victim buffer if necessary, and insert the new mapping.

- Release the mapping lock and acquire the buffer-content lock to read/write the page data.

| **KEY INSIGHT** | The bottleneck is Step 3 — exclusive acquisition. When the buffer pool is undersized relative to the working set, pages churn constantly, every session fights for exclusive partition locks at high frequency. |
| --- | --- |

# 2  Root Causes

| **Cause** | **Mechanism** | **Observable Signal** |
| --- | --- | --- |
| Working set > shared_buffers | Pages evicted before reuse; constant new mappings needed | BufferCacheHitRatio drops, blks_read spikes |
| Sequential / full-table scans | Thousands of pages loaded at once, displacing hot data | tup_returned >> tup_fetched |
| Index / table bloat | Dead tuples inflate page count; more pages per query | pg_relation_size grows unexpectedly |
| Large batch operations | Bulk INSERTs / UPDATEs allocate many buffers rapidly | Sudden spike in LWLock:BufferMapping at batch start |
| Missing or wrong indexes | Seq scans used instead of index scans | EXPLAIN shows Seq Scan on large tables |

# 3  Dataset Setup — Pagila

The acloudfan course uses the Pagila database (the PostgreSQL port of Sakila), which ships with a realistic DVD-rental domain: films, actors, customers, rentals, payments. Its large tables — particularly film, rental, payment, and inventory — make it ideal for simulating buffer pressure on a small RDS/Aurora instance.

## 3.1  Install Pagila on Aurora PostgreSQL

### Step 1 — Download Pagila schema + data

# Run on your bastion/EC2 that can reach the Aurora cluster

git clone https://github.com/devrimgunduz/pagila.git

cd pagila

ls

# You will see: pagila-schema.sql  pagila-data.sql  pagila-insert-data.sql

### Step 2 — Create the target database

-- Connect as master user

psql -h <aurora-cluster-endpoint> -U postgres -p 5432

CREATE DATABASE pagila;

\q

### Step 3 — Load schema

psql -h <aurora-cluster-endpoint> -U postgres -d pagila \

```sql
 -f pagila-schema.sql
```

-- Expected output: many CREATE TABLE / CREATE VIEW / CREATE FUNCTION lines

-- Should complete with zero errors

### Step 4 — Load data

psql -h <aurora-cluster-endpoint> -U postgres -d pagila \

```sql
 -f pagila-data.sql
```

-- Or if using the insert variant:

psql -h <aurora-cluster-endpoint> -U postgres -d pagila \

```sql
 -f pagila-insert-data.sql
```

-- Expected: ~600 films, ~16,000 rentals, ~14,000 payments, ~4,500 inventory rows

### Step 5 — Verify

psql -h <aurora-cluster-endpoint> -U postgres -d pagila

\dt

SELECT relname, n_live_tup

FROM   pg_stat_user_tables

ORDER  BY n_live_tup DESC;

-- Expected top tables by row count:

-- rental       | 16044

-- payment      | 14596

-- inventory    |  4581

-- film_actor   |  5462

-- film         |  1000

## 3.2  Key Pagila Tables Used in Simulation

| **Table** | **~Rows** | **Role in Simulation** |
| --- | --- | --- |
| film | 1,000 | Central lookup; many joins; wide rows |
| rental | 16,044 | High-read table for seq-scan load |
| payment | 14,596 | Parallel full-scan pressure |
| inventory | 4,581 | JOIN target; frequent page loads |
| film_large_payload (custom) | 100,000+ | Synthetic wide-row table added for buffer pressure |

## 3.3  Synthetic Wide-Row Table (Buffer Pressure Amplifier)

The stock Pagila data is too small to visibly stress a modern Aurora instance. The course adds a synthetic wide-row table so the working set exceeds shared_buffers on a small instance (db.t3.medium has 1 GB RAM → ~128 MB shared_buffers by default).

-- Run in pagila database

-- Creates a table whose total size easily exceeds shared_buffers

CREATE TABLE film_large_payload (

```sql
id            SERIAL PRIMARY KEY,
film_id       INT REFERENCES film(film_id),
payload       TEXT,          -- wide column to inflate page count
created_at    TIMESTAMP DEFAULT NOW()
```

);

-- Populate with ~200,000 rows of wide data (~500 bytes per payload)

-- This creates ~100 MB+ of table data, pressuring a 128 MB buffer pool

INSERT INTO film_large_payload (film_id, payload)

SELECT

```sql
(random() * 999 + 1)::INT,
repeat(md5(random()::TEXT), 12)   -- ~384-byte payload per row
```

FROM generate_series(1, 200000);

-- Verify size

SELECT

```sql
pg_size_pretty(pg_total_relation_size('film_large_payload')) AS total_size,
pg_size_pretty(pg_relation_size('film_large_payload'))        AS table_size;
```

-- Expected output (approximate):

-- total_size | table_size

-- -----------+-----------

-- 165 MB     | 135 MB

# 4  Adjust shared_buffers to Guarantee Buffer Pressure

| **WHY** | On a db.t3.medium, the default shared_buffers is already small (~128 MB). But on larger instances it may be 25% of RAM (several GB). You want the working set to be significantly larger than shared_buffers to force the buffer mapping contention. |
| --- | --- |

## 4.1  Check Current Value

SHOW shared_buffers;

SELECT name, setting, unit, source

FROM   pg_settings

WHERE  name = 'shared_buffers';

## 4.2  Reduce via Aurora Parameter Group (Console or CLI)

-- Option A: AWS CLI (modify cluster parameter group)

aws rds modify-db-cluster-parameter-group \

  --db-cluster-parameter-group-name <your-param-group> \

  --parameters ParameterName=shared_buffers,ParameterValue=16384,ApplyMethod=pending-reboot

# 16384 = 16384 x 8 KB pages = 128 MB

# For aggressive simulation on t3.medium, try 8192 (64 MB)

-- Option B: verify after reboot

SHOW shared_buffers;    -- confirm new value

| **NOTE** | shared_buffers is a static parameter on Aurora — requires instance reboot. On RDS for PostgreSQL you can set it as a pending-reboot change in your DB parameter group. |
| --- | --- |

# 5  Workload Simulation Scripts

Two approaches are used in the course: (A) psql-based session scripts for targeted observation, and (B) pgbench custom scripts for sustained concurrent load.

## 5.1  Approach A — Direct SQL Simulation (psql sessions)

### Script 1: Cold-Read Pressure — Force Page Eviction

Run this in 3–5 separate psql sessions simultaneously. Each session scans the entire film_large_payload table, forcing thousands of page loads and constant buffer mapping lock contention.

-- simulate-buffer-mapping-cold-read.sql

-- Run this in MULTIPLE psql sessions concurrently (3-5 sessions minimum)

\timing on

DO $$

DECLARE

```sql
i INT := 0;
```

BEGIN

```sql
LOOP
    -- Full sequential scan: loads ALL pages into shared_buffers
    -- With film_large_payload >> shared_buffers, this evicts hot pages
    -- causing constant exclusive buffer mapping lock acquisitions
    PERFORM COUNT(*)
    FROM film_large_payload flp
    JOIN film f ON f.film_id = flp.film_id
    WHERE flp.payload LIKE '%a%';   -- non-selective to force full scan
    -- Also scan rental and payment to mix working sets
    PERFORM SUM(amount)
    FROM payment p
    JOIN rental r ON r.rental_id = p.rental_id
    JOIN inventory inv ON inv.inventory_id = r.inventory_id;
    i := i + 1;
    RAISE NOTICE 'Iteration % complete', i;
    EXIT WHEN i >= 100;   -- run 100 iterations (~3-5 minutes)
END LOOP;
```

END;

$$;

### Script 2: Observe Wait Events in Real Time

Run this in a separate monitoring session while the simulation scripts are running.

-- monitor-wait-events.sql

-- Run repeatedly (\watch 2) to see BufferMapping accumulate

SELECT

```sql
pid,
wait_event_type,
wait_event,
state,
left(query, 80)  AS query_snippet,
now() - query_start AS duration
```

FROM   pg_stat_activity

WHERE  backend_type = 'client backend'

  AND  state != 'idle'

ORDER  BY wait_event NULLS LAST, duration DESC;

-- In psql, auto-refresh every 2 seconds:

-- \watch 2

-- Filter specifically for BufferMapping:

SELECT pid, wait_event_type, wait_event, left(query,60) AS sql

FROM   pg_stat_activity

WHERE  wait_event = 'BufferMapping'    -- PG13+

   OR  wait_event = 'buffer_mapping';  -- PG12-

### Script 3: Buffer Hit Ratio Monitoring

-- buffer-hit-ratio.sql

-- Run alongside simulation to watch ratio drop

SELECT

```sql
datname,
blks_hit,
blks_read,
ROUND(
    blks_hit::NUMERIC / NULLIF(blks_hit + blks_read, 0) * 100,
    2
) AS buffer_hit_ratio_pct
```

FROM   pg_stat_database

WHERE  datname = 'pagila';

-- Healthy: > 99%

-- During BufferMapping pressure: expect this to drop toward 70-90%

-- Per-table breakdown:

SELECT

```sql
relname,
heap_blks_read,
heap_blks_hit,
ROUND(
    heap_blks_hit::NUMERIC / NULLIF(heap_blks_hit + heap_blks_read, 0) * 100,
    2
) AS hit_ratio_pct
```

FROM   pg_statio_user_tables

WHERE  relname IN ('film_large_payload','rental','payment','film')

ORDER  BY heap_blks_read DESC;

## 5.2  Approach B — pgbench Sustained Concurrent Load

### Step 1: Create pgbench custom script file

# On your EC2 bastion, create the custom workload file:

cat > /tmp/buffermapping_workload.sql << 'EOF'

-- Custom pgbench transaction: forces full scans on wide table

\set film_id random(1, 1000)

SELECT COUNT(*) FROM film_large_payload

WHERE  film_id = :film_id;

SELECT SUM(amount) FROM payment p

JOIN   rental r ON r.rental_id = p.rental_id

JOIN   inventory i ON i.inventory_id = r.inventory_id

JOIN   film_large_payload flp ON flp.film_id = i.film_id

LIMIT 500;

EOF

### Step 2: Run pgbench with high concurrency

# -c 50  : 50 concurrent clients (more than CPU cores on t3.medium)

# -j 10  : 10 pgbench worker threads

# -T 300 : run for 300 seconds (5 minutes)

# -P 10  : print progress every 10 seconds

pgbench \

  -h <aurora-cluster-endpoint> \

  -U postgres \

  -d pagila \

  -c 50 \

  -j 10 \

  -T 300 \

  -P 10 \

  -f /tmp/buffermapping_workload.sql \

  --no-vacuum

# Expected output during run (progress lines every 10s):

# progress: 10.0 s, 42.1 tps, lat 1184.2 ms stddev 392.1

# progress: 20.0 s, 38.7 tps, lat 1291.0 ms stddev 441.8

# (low TPS with high latency = lock contention is working)

### Step 3: Simultaneous Aurora Performance Insights

While pgbench runs, open the AWS Console → RDS → Performance Insights for your Aurora instance. You should see:

- LWLock:BufferMapping climbing to top 1–3 wait events

- BufferCacheHitRatio dropping in CloudWatch

- blks_read spiking in the Performance Insights counter metrics

## 5.3  Approach C — Aggressive Bloat Simulation

This simulates the bloat-induced variant of BufferMapping. First create bloat, then run queries that must scan through dead tuples.

-- Step 1: Create bloat in film_large_payload

-- This inflates the page count without adding real rows

-- Mass update (creates dead tuples because of MVCC)

UPDATE film_large_payload

SET    payload = payload || 'x'

WHERE  id % 2 = 0;   -- updates 100,000 rows

-- Do NOT run VACUUM yet — leave dead tuples in place

-- Verify bloat

SELECT

```sql
n_dead_tup,
n_live_tup,
ROUND(n_dead_tup::NUMERIC / NULLIF(n_live_tup,0) * 100, 1) AS dead_pct
```

FROM   pg_stat_user_tables

WHERE  relname = 'film_large_payload';

-- Now run full-scan queries — more pages loaded due to dead tuples

SELECT COUNT(*), AVG(LENGTH(payload))

FROM   film_large_payload;

-- After observing in PI, clean up:

VACUUM ANALYZE film_large_payload;

# 6  What to Observe in Performance Insights

## 6.1  Top Wait Events Panel

During active simulation you should see this ordering in the PI dashboard:

| **Wait Event** | **Expected Level** | **What It Means** |
| --- | --- | --- |
| LWLock:BufferMapping | HIGH — top wait | Many sessions racing to load pages into shared pool |
| IO:DataFileRead | MEDIUM — second | Actual disk reads feeding the buffer misses |
| CPU | LOW / background | Queries waiting for data, not compute-bound |

## 6.2  Counter Metrics to Check

| **Metric** | **Source** | **Expected Behaviour During Simulation** |
| --- | --- | --- |
| BufferCacheHitRatio | CloudWatch | Drops from ~99% toward 70–85% |
| blks_read | PI Counters | Spikes sharply — pre-cursor to the LWLock event |
| blks_hit | PI Counters | Spikes AFTER LWLock event — pages loaded and reused temporarily |
| tup_returned | PI Counters | Very high (full-scan rows examined) |
| tup_fetched | PI Counters | Low relative to tup_returned — confirms missing index |

## 6.3  pg_stat_activity Query for Manual Monitoring

-- Snapshot of all sessions currently in BufferMapping wait

SELECT

```sql
pid,
usename,
application_name,
wait_event_type,
wait_event,
state,
LEFT(query, 100)           AS current_query,
now() - query_start        AS query_duration,
now() - state_change       AS state_duration
```

FROM   pg_stat_activity

WHERE  wait_event IN ('BufferMapping', 'buffer_mapping')

ORDER  BY query_duration DESC;

-- Count by wait event (macro view)

SELECT

```sql
wait_event_type,
wait_event,
COUNT(*) AS session_count
```

FROM   pg_stat_activity

WHERE  backend_type = 'client backend'

  AND  wait_event IS NOT NULL

GROUP  BY 1, 2

ORDER  BY session_count DESC;

# 7  Resolution Strategies

## 7.1  Increase shared_buffers (Immediate Impact)

Most effective when the working set is only slightly larger than the buffer pool. On Aurora, increase the DB cluster parameter and reboot.

-- Check current shared_buffers vs working set size

SHOW shared_buffers;

-- Estimate working set (top tables by active block usage)

SELECT

```sql
relname,
pg_size_pretty(pg_total_relation_size(oid)) AS total_size,
heap_blks_hit + heap_blks_read              AS total_block_accesses
```

FROM   pg_statio_user_tables

ORDER  BY total_block_accesses DESC

LIMIT  10;

-- Aurora parameter group guideline:

-- Set shared_buffers to 25% of instance RAM

-- db.r6g.large  (16 GB):  shared_buffers = 4 GB  = 524288  (x 8KB pages)

-- db.r6g.xlarge (32 GB):  shared_buffers = 8 GB  = 1048576

## 7.2  Add Indexes for Frequently Scanned Columns

-- The simulation query scans film_large_payload.film_id without an index

-- Adding the index eliminates the full scan → fewer page loads → less contention

CREATE INDEX CONCURRENTLY idx_flp_film_id

```sql
ON film_large_payload(film_id);
```

-- Verify index is used:

EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)

SELECT COUNT(*) FROM film_large_payload WHERE film_id = 42;

-- Look for: Index Scan using idx_flp_film_id

-- Buffers: should show far fewer shared reads

## 7.3  VACUUM to Remove Bloat

-- Remove dead tuples so queries scan fewer pages

VACUUM ANALYZE film_large_payload;

-- If bloat is severe, consider VACUUM FULL (locks table):

VACUUM FULL ANALYZE film_large_payload;

-- For production: use pg_repack (online, no table lock)

-- sudo apt install pg_repack

-- pg_repack -h <host> -U postgres -d pagila -t film_large_payload

-- Verify bloat removed:

SELECT relname, n_dead_tup, n_live_tup

FROM   pg_stat_user_tables

WHERE  relname = 'film_large_payload';

## 7.4  Partition Large Tables

Partitioning reduces the number of pages loaded per query because each partition is smaller. This is the AWS-recommended approach for batch workloads.

-- Example: partition film_large_payload by film_id range

-- (requires recreation of the table — do on a test cluster first)

CREATE TABLE film_large_payload_partitioned (

```sql
id         SERIAL,
film_id    INT,
payload    TEXT,
created_at TIMESTAMP DEFAULT NOW()
```

) PARTITION BY RANGE (film_id);

-- 10 partitions of 100 film IDs each

DO $$

DECLARE r INT;

BEGIN

```sql
FOR r IN 0..9 LOOP
    EXECUTE format(
        'CREATE TABLE film_large_payload_p%s
         PARTITION OF film_large_payload_partitioned
         FOR VALUES FROM (%s) TO (%s)',
        r, r*100+1, (r+1)*100+1
    );
END LOOP;
```

END;

$$;

-- Queries on a single partition touch far fewer pages

-- → fewer buffer mapping lock acquisitions

## 7.5  Scale Up Instance Class

More RAM = larger shared_buffers possible = entire working set fits in memory = near-zero BufferMapping events. Use Performance Insights BufferCacheHitRatio to determine if a scale-up will help before committing.

-- Rule of thumb for Aurora PostgreSQL:

-- If BufferCacheHitRatio < 95% consistently → scale up

-- Target: > 99% hit ratio at steady state

-- Instance sizing guide (shared_buffers = 25% RAM):

-- db.t3.medium  (4 GB RAM)  → 1 GB  shared_buffers

-- db.r6g.large  (16 GB RAM) → 4 GB  shared_buffers

-- db.r6g.xlarge (32 GB RAM) → 8 GB  shared_buffers

-- db.r6g.2xl    (64 GB RAM) → 16 GB shared_buffers

## 7.6  Reduce Concurrency with Connection Pooling

Fewer concurrent sessions = fewer simultaneous buffer mapping lock acquisitions. PgBouncer in transaction-pooling mode is the standard approach.

-- Verify current connection count

SELECT COUNT(*) AS total_connections,

```sql
   COUNT(*) FILTER (WHERE state = 'active') AS active,
   COUNT(*) FILTER (WHERE state = 'idle')   AS idle
```

FROM   pg_stat_activity

WHERE  backend_type = 'client backend';

-- If idle >> active: too many connections, use pooler

-- PgBouncer pool_mode = transaction

-- max_client_conn = 1000, default_pool_size = 25

# 8  Cleanup — Restore Normal State

-- After simulation, clean up the synthetic load table

DROP TABLE IF EXISTS film_large_payload;

DROP TABLE IF EXISTS film_large_payload_partitioned CASCADE;

-- Reset shared_buffers back to default in the parameter group

-- (Remove the custom value or set it back to {DBInstanceClassMemory/32768})

-- Reset pg_stat_database counters for a clean baseline:

SELECT pg_stat_reset();

-- Verify wait events are gone:

SELECT wait_event_type, wait_event, COUNT(*)

FROM   pg_stat_activity

WHERE  backend_type = 'client backend'

GROUP  BY 1,2 ORDER BY 3 DESC;

# 9  Quick Reference Cheatsheet

| **Step** | **Command / Action** |
| --- | --- |
| 1. Detect | SELECT wait_event,COUNT(*) FROM pg_stat_activity WHERE backend_type='client backend' GROUP BY 1 ORDER BY 2 DESC; |
| 2. Buffer ratio | SELECT blks_hit*100/(blks_hit+blks_read) FROM pg_stat_database WHERE datname='pagila'; |
| 3. Find top tables | SELECT relname,heap_blks_read FROM pg_statio_user_tables ORDER BY heap_blks_read DESC LIMIT 5; |
| 4. Check bloat | SELECT relname,n_dead_tup,n_live_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC; |
| 5. Fix bloat | VACUUM ANALYZE <table>; |
| 6. Check indexes | EXPLAIN (ANALYZE,BUFFERS) <slow_query>;  -- look for Seq Scan |
| 7. Add index | CREATE INDEX CONCURRENTLY idx_name ON table(col); |
| 8. Scale buffers | Increase shared_buffers in RDS parameter group → reboot |
| 9. Partition | Partition large tables to reduce pages per query |
| 10. Pool conns | Add PgBouncer (transaction mode) to cap concurrent backend count |

*Reference: AWS Aurora PostgreSQL Wait Events Documentation — https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/apg-waits.lwl-buffer-mapping.html*

*Course repo: https://github.com/acloudfan/Amazon-RDS-Aurora-Postgres-v1*