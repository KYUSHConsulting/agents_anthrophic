---
name: bigquery-cost-governance
description: Govern and control BigQuery spend through pricing-model selection (on-demand vs. Editions/slots), cost attribution, budget alerts, and storage lifecycle policies. Use when BigQuery costs are unpredictable, growing, or need attribution and controls.
---

# BigQuery Cost Governance

Patterns for keeping BigQuery spend predictable, attributable, and under control.

## Purpose

BigQuery bills for storage and for query processing (or slot reservations), and both can grow silently. This skill covers choosing the right pricing model and putting guardrails in place before costs become a problem — not just reacting after a large invoice.

## When to Use

- BigQuery costs are growing or unpredictable
- Deciding between on-demand and Editions/flat-rate (slot reservation) pricing
- Setting up cost attribution across teams/projects
- Preventing a single runaway query from generating a large bill
- Reviewing storage costs and lifecycle policy

## Pricing Models

### On-Demand
- Billed per TB of data scanned (bytes billed), first 1 TB/month typically free-tier eligible
- Best for: unpredictable, bursty, or low-volume query workloads
- Risk: a single unoptimized query (missing partition filter, `SELECT *` on a huge table) can be expensive

### Editions / Slot Reservations (flat-rate)
- Billed per slot-hour (Standard/Enterprise/Enterprise Plus editions), independent of bytes scanned
- Best for: predictable, high-volume, steady-state query workloads (data platforms, BI-heavy orgs)
- Autoscaling reservations let capacity flex within a min/max slot range
- Break-even: compare monthly on-demand spend against reservation cost at your actual average slot utilization — reservations typically pay off once utilization is consistently in the 60-70%+ range

### Decision Process
1. Pull 30-90 days of `INFORMATION_SCHEMA.JOBS` bytes-billed history
2. Compute actual on-demand cost for that period
3. Estimate slot-hours needed for the same workload and compare against Editions pricing
4. If workload is bursty/unpredictable → stay on-demand with byte caps
5. If workload is steady and high-volume → move to Editions with autoscaling reservations

## Cost Controls

### Query-Level Caps
```sql
-- Set via bq CLI
bq query --maximum_bytes_billed=1000000000 ...  -- caps at 1GB billed

-- Or via job config in client libraries: maximumBytesBilled
```
Apply this to any ad hoc query tooling, notebooks, or BI tool connections where an accidental full scan is possible.

### Custom Quotas
- Set custom query-processing quotas per project/user in the Admin Console to hard-cap daily spend exposure.

### Dry-Run Before Execute
- Enforce dry-run-and-confirm in any internal query tool or Slack bot before executing queries above a size threshold.

## Cost Attribution

### Labels
```sql
-- Apply labels to jobs for cost attribution in billing export
bq query --label=team:analytics --label=env:production ...
```
- Label datasets and tables (`team`, `product`, `environment`, `cost-center`) and propagate labels to jobs run against them.
- Export billing data to BigQuery (billing export) and join against job labels for chargeback reporting.

### INFORMATION_SCHEMA Auditing
```sql
-- Top spenders by user/query over the last 7 days
SELECT
  user_email,
  ROUND(SUM(total_bytes_billed) / POW(10, 12), 2) AS tb_billed,
  ROUND(SUM(total_bytes_billed) / POW(10, 12) * 6.25, 2) AS estimated_usd,  -- adjust rate to your region/price
  COUNT(*) AS query_count
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = "QUERY"
GROUP BY user_email
ORDER BY tb_billed DESC
LIMIT 20;
```
- `JOBS` / `JOBS_BY_PROJECT` / `JOBS_BY_ORGANIZATION` — query cost and slot time history
- `TABLE_STORAGE` — logical/physical storage size per table, for storage cost review
- `RESERVATIONS` / `RESERVATION_CHANGES` — slot reservation utilization

## Storage Cost Optimization

- **Long-term storage discount**: tables/partitions untouched for 90+ days automatically bill at the lower long-term storage rate — avoid unnecessary DML on cold data that would reset this.
- **Physical vs. logical storage billing**: newer physical-bytes billing (with automatic compression) can be cheaper for compressible data — check which model the dataset uses.
- **Partition/table expiration**: set `partition_expiration_days` on staging/transient tables so old data ages out automatically instead of accumulating.
- **Delete unused datasets/tables**: use `TABLE_STORAGE` to find tables with no recent query activity (cross-reference against `JOBS` read patterns) as deletion candidates.

## Budget Alerts & Anomaly Detection

- Set up Cloud Billing budget alerts scoped to the BigQuery SKU or the project, with thresholds at 50/80/100% of expected monthly spend.
- Enable Cost Anomaly Detection (or a scheduled query comparing day-over-day `JOBS` spend) to catch runaway growth early.
- Route alerts to the team/channel that owns the workload, not just a central finance inbox — attribution makes response fast.

## Checklist

- [ ] Pricing model (on-demand vs. Editions) chosen based on actual utilization data, not guesswork
- [ ] `maximum_bytes_billed` set on ad hoc/BI tool connections
- [ ] Labels applied to datasets/tables and propagated to jobs
- [ ] `INFORMATION_SCHEMA.JOBS` reviewed regularly for top spenders
- [ ] Partition/table expiration set on transient data
- [ ] Budget alerts configured with tiered thresholds
- [ ] Storage reviewed for unused tables/datasets

## Related Skills

- `bigquery-query-optimization` — for reducing bytes scanned/slot time at the query level
