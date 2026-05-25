# Data Pipeline PRD Template

Use when the product is an ETL/ELT pipeline, streaming data processor, or batch data system — moving data from sources, transforming it, and landing it in sinks for downstream consumption.

This file shows what concrete, specific content looks like for a data pipeline — it is not a structural rewrite of SKILL.md.

---

## Common features to consider

Surface these in the Phase 2 interview:

- **Sources** — databases (Postgres CDC, MySQL binlog), files (S3, GCS, Azure Blob), APIs (REST, GraphQL, webhooks), message queues (Kafka, Kinesis, PubSub), SaaS connectors (Salesforce, Stripe, Segment)
- **Sinks** — data warehouse (Snowflake, BigQuery, Redshift, Databricks), data lake (S3/GCS/Parquet/Iceberg), OLTP db, search index, downstream API
- **Cadence** — batch (hourly, daily), micro-batch (every N minutes), streaming (continuous), event-triggered
- **Transformations** — schema mapping, normalization, deduplication, enrichment via lookup, aggregation, partitioning
- **Orchestration** — Airflow, Dagster, Prefect, Argo, native cloud scheduler; DAG vs imperative
- **State management** — checkpoints, last-processed offsets, incremental vs full refresh
- **Data quality** — schema validation, freshness checks, row count thresholds, value distributions, dbt tests / Great Expectations
- **Lineage & catalog** — column-level lineage, dataset documentation, ownership metadata
- **Backfills & replays** — re-running for a historical window, idempotency guarantee
- **PII & compliance** — masking, hashing, retention windows, GDPR/CCPA delete propagation
- **SLAs & SLOs** — freshness target (data is < X minutes old), completeness target (> Y% of records ingested per window), latency for streaming
- **Observability** — pipeline run status, per-step metrics, alerts on failure or SLA breach
- **Cost** — compute spend per run, storage growth rate, optimization targets

---

## What "specific" looks like — data pipeline capabilities

> Bad: "Ingest data from Salesforce."

> Good: "Pulls from Salesforce REST API (`/services/data/v59.0/`) on a 15-minute cadence using bulk query for incremental sync. Tracks per-object high-water-mark in `SystemModstamp`; first run does a full backfill. Objects synced: Account, Contact, Opportunity, Lead, User, Custom_Object__c. Rate-limited to 80% of the org's daily API quota; pauses on 429 with exponential backoff (max 5 retries, 2x backoff starting at 30s). Each run writes raw JSON to `s3://lake/raw/salesforce/<object>/<date>/<run_id>.jsonl.gz` and a manifest with row counts and the run's HWM range."

> Bad: "Transform and load to warehouse."

> Good: "Transformations are dbt models running in Snowflake on a 30-min schedule, triggered by the ingestion job completion. `stg_*` models cast types and rename columns; `int_*` models join across sources; `dim_*` and `fct_*` models implement the dimensional layer. SCD2 is applied to `dim_customer` and `dim_account`. Tests (not_null, unique, accepted_values, custom freshness < 60min) run after each model. On test failure, the downstream model is skipped and a Slack alert fires to #data-alerts with the failing test name and a link to the dbt Cloud run."

Always specify:
- Concrete source endpoints, table names, file paths
- Exact cadence and triggering mechanism
- High-water-mark fields and incremental strategy
- Row volume expectations (e.g., ~5M records/day, ~50GB/day)
- Latency targets (e.g., source-to-warehouse < 60 min p95)
- Failure & retry semantics per step
- Output locations and partition layout
- Schema evolution policy (additive only? require migrations?)
- PII handling per field

---

## Common Foundation features for data pipelines

Often Foundation in Section 8 Part 2:

- **Orchestrator setup** — Airflow/Dagster/Prefect deployment, DAG conventions, secrets management, connection registry
- **Warehouse & schema setup** — database, schemas (raw, staging, intermediate, marts), role/permission model, naming conventions
- **dbt project (or equivalent)** — project scaffolding, base profiles, source declarations, generic tests, macros library
- **Observability baseline** — run logging, metric emission, alert channels, lineage capture (e.g., OpenLineage)
- **Storage layout & lake conventions** — bucket structure, partition scheme, file format (Parquet/JSON/Avro), compaction policy

Sometimes Foundation:
- **CDC infrastructure** — Debezium/Fivetran setup if many sources use CDC
- **Schema registry** — when many sources/sinks need contract management

---

## Error Handling — common data pipeline scenarios

- **Source API rate-limited (429)** — exponential backoff, max retries; on exhaustion, fail the run and alert; preserve last-processed HWM for next run
- **Source schema change** — detect via schema diff; for additive change, ingest the new column; for breaking change (renamed/removed/type change), fail the run with a clear message and require manual intervention
- **Duplicate / replay** — pipeline must be idempotent per partition; re-running an already-processed partition produces identical output
- **Partial write to sink** — use transactional load (staging table + atomic swap, or warehouse-native MERGE) so consumers never see partial state
- **Late-arriving data** — define watermark window (e.g., accept records up to 7 days late); records older than the window are routed to a quarantine table and counted
- **Data quality test failure** — block downstream models, alert on-call, do not silently produce bad data
- **Job timeout** — define max run duration; on exceed, kill the run, alert, and do not commit partial results
- **PII leak to non-PII sink** — schema-level enforcement; pre-commit check on new columns to require explicit classification

---

## Cross-Feature Integration — data pipeline examples

- "Records ingested by F02 (Salesforce sync) are available in the raw schema within 15 min, consumed by F04 (dbt staging models) on the next run"
- "Schema changes detected by F05 (schema diff) emit an event consumed by F06 (alerting) and pause F04 until acknowledged"
- "Failed runs in F03 (orchestrator) emit metrics consumed by F07 (SLO monitoring), which triggers a paged alert when freshness exceeds 90 min"
- "PII fields tagged in F08 (catalog) are automatically masked in F09 (analyst-facing views) without per-model configuration"
- "GDPR delete requests received by F10 propagate to all downstream tables tracked in lineage (F11) within 24 hours and emit a verification report"
