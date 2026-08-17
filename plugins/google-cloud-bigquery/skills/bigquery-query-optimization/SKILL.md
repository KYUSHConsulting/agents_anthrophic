---
name: bigquery-query-optimization
description: Optimize BigQuery SQL for lower bytes scanned and slot time through partitioning/clustering-aware query design, join strategy, and approximate aggregation. Use when a BigQuery query is slow, expensive, or scanning more data than expected.
---

# BigQuery Query Optimization

Patterns for writing and rewriting BigQuery SQL to minimize bytes scanned and slot time.

## Purpose

Give queries the best chance of pruning partitions/clusters, avoiding full scans, and finishing with minimal slot time — the two levers that drive both latency and cost in BigQuery.

## When to Use

- A query is scanning far more data than its logical filter should require
- A dashboard or scheduled query is slow or expensive
- Designing new queries against large partitioned/clustered tables
- Reviewing SQL before it goes into a production pipeline or dbt model

## Diagnostic Workflow

1. **Dry-run first.** Use `bq query --dry_run` or the BigQuery console's validator to see `totalBytesProcessed` before running anything.
2. **Check the query plan.** Look for full table scans, large shuffle stages, or joins that broadcast a large table.
3. **Compare filtered vs. unfiltered bytes scanned** to confirm partition pruning is actually happening.

```bash
bq query --use_legacy_sql=false --dry_run \
'SELECT user_id, SUM(amount) FROM `proj.dataset.events`
 WHERE event_date = "2026-08-01" GROUP BY user_id'
```

## Partition & Cluster Pruning

- The partition filter must be on the **partition column itself**, using a constant or query parameter — not wrapped in a function that defeats pruning.

```sql
-- Bad: wraps partition column, defeats pruning
WHERE DATE(event_timestamp) = "2026-08-01"

-- Good: filters the partition column directly (if event_date is the partition column)
WHERE event_date = "2026-08-01"
```

- Cluster columns should be the most selective filter/join columns, ordered from most to least selective (BigQuery clustering is hierarchical, like a composite index).
- Verify pruning worked by comparing bytes scanned with the filter present vs. removed (dry-run both).

## Column Pruning

- Never `SELECT *` in production or scheduled queries — BigQuery is columnar and billed per column read.
- Select only the columns actually used downstream, including inside `WHERE`/`JOIN`/`GROUP BY`.

## Join Strategy

- Filter and aggregate each side of a join **before** joining, not after.
- Put the largest table first/last consistently per BigQuery's optimizer expectations, and let the optimizer broadcast the smaller side automatically — avoid manual `CROSS JOIN` hacks.
- Denormalize with nested `STRUCT`/`ARRAY` fields when the same join is repeated in every query against a table — this trades storage for eliminated join cost.
- Avoid joining on functions/expressions; join on raw columns so the optimizer can use partition/cluster metadata.

## Approximate Aggregation

Use approximate functions when exact precision isn't required — they scan the same bytes but finish with far less slot time on high-cardinality data:

```sql
-- Exact (expensive on high cardinality)
SELECT COUNT(DISTINCT user_id) FROM `proj.dataset.events`

-- Approximate (much cheaper, ~1-2% error)
SELECT APPROX_COUNT_DISTINCT(user_id) FROM `proj.dataset.events`
```

Other approximate functions: `APPROX_QUANTILES`, `APPROX_TOP_COUNT`.

## Materialization

- **Materialized views**: for aggregations queried repeatedly (e.g., daily rollups feeding a dashboard) — BigQuery keeps them incrementally updated and automatically rewrites eligible queries to use them.
- **Scheduled queries**: for heavier transformations that don't need materialized-view freshness guarantees.
- Avoid recomputing the same expensive subquery/CTE across multiple scheduled jobs — materialize it once.

## Window Functions

- Partition window functions (`OVER (PARTITION BY ...)`) using columns that align with clustering where possible to reduce shuffle.
- Prefer a single pass with multiple window functions over multiple sequential queries.

## Caching

- Identical queries (byte-for-byte, same tables) hit BigQuery's automatic results cache (free, ~24h) unless the underlying tables changed or non-deterministic functions (e.g., `CURRENT_TIMESTAMP()`) are used.
- Avoid non-deterministic functions in otherwise-cacheable dashboard queries if repeat execution is expected.

## BI Engine

- For dashboards (Looker Studio, Looker, custom BI) hitting the same tables repeatedly, enable BI Engine reservations to serve queries from an in-memory cache instead of re-scanning.

## Checklist

- [ ] Dry-run confirms bytes scanned before running
- [ ] Partition filter present on the raw partition column, not wrapped in a function
- [ ] Clustering columns match actual filter/join predicates
- [ ] No `SELECT *`
- [ ] Joins filter/aggregate before joining
- [ ] `APPROX_*` used where exact precision isn't required
- [ ] Repeated expensive subqueries materialized
- [ ] Dashboard-facing queries evaluated for BI Engine

## Related Skills

- `bigquery-cost-governance` — for pricing model and spend-control decisions once queries are optimized
