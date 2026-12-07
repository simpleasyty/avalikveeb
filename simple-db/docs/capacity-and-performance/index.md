---
url: https://simpleasyty.com/simple-db/docs/capacity-and-performance/
language: en
---

STORAGE & PRIVACY

# Capacity, limits and measured performance

Plan Simple DB workloads using verified Forge limits, application safeguards and measured SQL import results.

## What the evidence supports

Checked on 26 November 2026. Platform ceilings, application safeguards and observed performance are different measurements. A successful import does not establish the maximum supported database size or number of concurrent users.

One live Confluence development import through the Forge tunnel completed 100,000 rows with exact integrity checks. Three additional local runs checked preparation and simulated batch execution. Concurrent live imports, production throughput and service-level percentiles have not been established.

## Forge SQL limits in production

These are Atlassian limits, shared by the installation. They are not per page or macro and are not promised Simple DB throughput. The source links below were checked on the date above.

| Resource | Environment | Limit | Unit |
| --- | --- | --- | --- |
| SQL storage | production | 1 | GiB |
| Physical tables | production | 200 | tables |
| DML rate | production | 150 | requests / s |
| DDL rate | production | 25 | requests / min |
| Combined query execution budget | production | 62.5 | s / min |
| SQL request | production | 1 | MiB |
| SQL response | production | 4 | MiB |

- [Atlassian: Forge SQL limits](https://developer.atlassian.com/platform/forge/limits-sql/)

## KVS and invocation budgets

Atlassian documents 240 KiB per KVS value, 1,000 KVS requests per second, and separate read and write budgets of 4,000 units per minute. Payload sizes round up in 10 KB units; request counts alone do not describe storage usage.

Front-end invoke requests have a 500 KB ceiling. SQL, KVS and invocation budgets must all be considered; none measures browser rendering capacity.

- [Atlassian: KVS limits and size rounding](https://developer.atlassian.com/platform/forge/limits-kvs-ce/)

- [Atlassian: invocation limits](https://developer.atlassian.com/platform/forge/limits-invocation/)

## Simple DB import safeguards

These bounds come from the import implementation. A file can hit the prepared JSON budget before its original file size reaches 32 MiB. Three simultaneous upload requests do not mean three simultaneous SQL executions or three supported users.

- Plain oversized INSERT INTO … VALUES statements can be divided; arbitrary large SQL cannot.

- Statements execute in order. The first error stops the import; earlier changes remain committed.

- Checkpoints target short batches, not an eight-second UI refresh guarantee. A platform interruption between commit and checkpoint can leave an uncertain result; do not blindly replay a non-idempotent script.

| Application boundary | Configured bound |
| --- | --- |
| Interactive editor file | 1 MiB |
| Background import source file | 32 MiB |
| Prepared JSON / parts / executable statements | 32 MiB / 600 / 100,000 |
| Characters per SQL statement | 32,768 |
| JSON per upload part / concurrent part uploads | 120 KiB / 3 |
| Statements per checkpoint / batch time budget | 20 / 8 s |
| Staged upload retention | 30 days |

## Live import: measured result

One run on 26 November 2026 used Confluence development with the Forge tunnel: a 14,534,889-byte SQL file, 125 uploaded parts, one CREATE and 1,000 INSERT statements of 100 rows each.

The measured window starts when the process was enqueued and ends at Completed. It includes queueing and execution, excludes file upload and preparation, and used the implementation before parallel uploads and shorter checkpoints. It is not a benchmark of those later optimizations.

- Quoted strings, commas and semicolons were checked in three stored records.

- The isolated test table was removed after verification.

- These are derived averages from one run, not peak rates, p95 latency or actual SQL API request counts. Catalog and permission work was not separately instrumented. Do not infer unused platform capacity by dividing this rate by the 150 RPS limit.

| Observation | Result |
| --- | --- |
| Completed script statements | 1,001 / 1,001 |
| Rows / distinct IDs | 100,000 / 100,000 |
| ID range / checksum | 1–100,000 / 5,000,050,000 |
| Enqueued → Completed | 518.338 s (8 min 38.338 s) |
| Average rows / second in that window | 192.92 |
| Average script statements / second in that window | 1.931 |
| Missing rows / duplicate IDs | 0 / 0 |

## Local repeatability: three runs

Each run used the current import planner, simulated SQL and in-memory KVS on an Apple M4 workstation with 16 GiB RAM, macOS and Node.js v22.16.0. Times below measure preparation only, in milliseconds. MiB names describe approximate generated workloads; exact SQL bytes are shown. They do not measure live database writes.

- All three suites passed: seven scenarios per run, 21 scenario executions in total.

- Each checkpoint simulation completed 9,381 statements across 470 batches, with zero missing or duplicate statements.

- Checks covered oversize and truncated input, excessive statement counts and a failed upload that must not enqueue execution. Simulated execution speed must not be presented as Forge SQL throughput.

| Workload | SQL bytes | Run 1 / 2 / 3 (ms) | Median (ms) | Statements | Parts |
| --- | --- | --- | --- | --- | --- |
| ≈1 MiB script | 1,043,294 | 20 / 18 / 19 | 19 | 671 | 9 |
| ≈14 MiB script | 14,595,725 | 202 / 220 / 214 | 214 | 9,381 | 121 |
| ≈31 MiB script | 32,329,336 | 449 / 476 / 452 | 452 | 20,771 | 267 |
| One INSERT, 120,000 rows | 15,968,933 | 309 / 321 / 328 | 321 | 489 | 163 |

## Reproduce and verify integrity

Use a dedicated non-production installation and uniquely named test tables. Record the app revision, deployment mode, file bytes, row width, indexes, statement count, rows per INSERT, available storage and number of simultaneous jobs.

Measure preparation, upload, queue wait and execution separately. Verify the result with SQL, inspect representative values and remove only the tables created by the test. For integer IDs 1–100,000, expect 100,000 rows, 100,000 distinct IDs and checksum 5,000,050,000.

```sql
SELECT COUNT(*) AS row_count,
       COUNT(DISTINCT id) AS unique_ids,
       MIN(id) AS min_id, MAX(id) AS max_id,
       SUM(id) AS id_sum
FROM your_isolated_test_table;
```

## Before claiming a supported scale

Repeat deployed tests without the tunnel at 1, 14 and 32 MiB, then with one, three and five jobs sharing an installation, using distinct authorized accounts. Run ten successive imports, test normal reads during writes, and exercise cancellation, browser closure, throttling and interrupted execution.

Agree workload-specific latency and completion targets before testing. Publish sample counts, p50/p95 times, error and throttle rates, integrity results, query execution budget and KVS/invocation usage. Check fairness and resource stability across repeated runs.

These live concurrency and endurance tests are still pending. The defensible conclusion today is that one 100,000-row development import completed correctly; no simultaneous-import capacity or production SLA is claimed.
