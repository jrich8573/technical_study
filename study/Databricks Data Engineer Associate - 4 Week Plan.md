---
title: Databricks Certified Data Engineer Associate – 4-Week Study Plan
start_date: 2026-11-30
daily_minutes: 60
exam_target: 2026-12-28
exam_guide_version: 2026-08-06
tags: [study, databricks, certification]
---

# Databricks Certified Data Engineer Associate — 4-Week Plan

**Commitment:** 1 hour/day, 28 days. Start **Mon 2026-11-30** → exam week of **2026-12-28**.
**How progress is tracked:** check off each day (`- [x]`) when done. The daily reminder agent reads this file each morning, counts completed vs. expected days, and texts you today's task.

> [!info] Exam at a glance (from the official exam guide — *Exam Published May 4, 2026 · Guide Updated Aug 6, 2026*)
> - 45 scored multiple-choice questions + up to 10 unscored · 90 minutes · USD 200 + tax · online proctored or test center
> - No prerequisites; ~6 months hands-on recommended · valid 2 years (recertify via Renewal Exam or current full exam)
> - Code is shown in **SQL when possible, otherwise Python**
> - Languages: English, Japanese, pt-BR, Korean · no test aids
> - ⚠️ Re-check the guide **2 weeks before the exam (≈ Dec 14)** — Databricks says it updates the guide when the exam changes.
> - Source: [Exam guide PDF (Aug 2026)](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf) · [Certification page](https://www.databricks.com/learn/certification/data-engineer-associate)

## Exam Outline (official sections & weights)
| # | Section | Weight | Plan days |
|---|---|---|---|
| 1 | Databricks Intelligence Platform | **6%** | 1, 2, 4–6 |
| 2 | Data Ingestion and Loading | **21%** | 8, 9, 10 |
| 3 | Data Transformation and Modeling | **22%** | 11, 12, 13, 15, 16 |
| 4 | Working with Lakeflow Jobs | **16%** | 17, 18 |
| 5 | Implementing CI/CD | **10%** | 3, 19, 20 |
| 6 | Troubleshooting, Monitoring, and Optimization | **10%** | 6, 22, 23 |
| 7 | Governance and Security | **15%** | 24, 25 |

> [!note]- Full objectives (verbatim from the guide, condensed)
> **S1 Platform (6%)**
> - 1.1 Core components: architecture, Delta Lake, Unity Catalog.
> - 1.2 Compute services — characteristics, limitations, cost models; pick the right one per workload.
>
> **S2 Ingestion & Loading (21%)**
> - 2.1 Ingestion patterns (batch, streaming, incremental); import from local files, Lakeflow Connect standard connectors, and managed connectors.
> - 2.2 `COPY INTO` to incrementally load files from cloud object storage into UC tables.
> - 2.3 Auto Loader with schema enforcement & evolution, directory listing vs. file notification, into UC tables.
> - 2.4 Configure Lakeflow Connect to ingest from enterprise sources into UC tables.
> - 2.5 JDBC/ODBC or REST clients in notebooks to land data, scheduled with Lakeflow Jobs.
> - 2.6 Choose between Auto Loader, Lakeflow Connect (standard/managed), partner connectors, etc., by volume, frequency, data type, and governance needs.
> - 2.7 Ingest semi-structured/unstructured data (JSON, nested) into UC Delta tables.
>
> **S3 Transformation & Modeling (22%)**
> - 3.1 Clean bronze → silver with PySpark/SQL (nulls, data types).
> - 3.2 Joins: inner, left, broadcast, multi-key, cross; union / union all.
> - 3.3 Add/drop/split/rename columns, filter, explode arrays.
> - 3.4 Dedup & aggregates: count, approx count distinct, mean, summary.
> - 3.5 Tuning params: `spark.sql.shuffle.partitions`, `spark.default.parallelism`, `spark.executor/driver.memory`, `spark.sql.autoBroadcastJoinThreshold` — then re-measure.
> - 3.6 Gold objects: materialized views vs. views vs. streaming tables vs. tables in UC.
> - 3.7 Data quality checks & validation rules for Silver/Gold.
>
> **S4 Lakeflow Jobs (16%)**
> - 4.1 Control flow: retries, conditional tasks (branching, looping).
> - 4.2 Common tasks (notebook, SQL query, dashboard, pipeline) + DAG dependencies.
> - 4.3 Trigger types: scheduled, file arrival, table update.
> - 4.4 Time-based vs. data-driven triggers.
>
> **S5 CI/CD (10%)**
> - 5.1 Git folders: branches, commit/push, pull requests.
> - 5.2 Bundle variables & overrides across dev/test/prod targets.
> - 5.3 Deploy bundles to package and promote jobs, pipelines, and other assets.
> - 5.4 Databricks CLI to validate/deploy/manage bundles in automated CI/CD.
>
> **S6 Troubleshooting, Monitoring & Optimization (10%)**
> - 6.1 Jobs run history → compare against historical baselines.
> - 6.2 Jobs UI: statuses, DAG task graph, upstream blockers, run times, failure rates.
> - 6.3 Spark UI stage metrics: skew, shuffle, disk spill.
> - 6.4 Liquid clustering & predictive optimization.
> - 6.5 Cluster startup failures, library conflicts, OOM.
>
> **S7 Governance & Security (15%)**
> - 7.1 Managed vs. external UC tables: create, modify, delete, **convert between them**.
> - 7.2 GRANT / REVOKE / DENY to users, groups, and service principals (UI + SQL).
> - 7.3 Column masking & row-level security by user group.
> - 7.4 UC **ABAC policies** for central row filtering & column masking.

> [!warning] Current product names (verified on docs.databricks.com, 2026-12-06)
> | Exam guide / older name | What the docs call it now |
> |---|---|
> | Databricks Asset Bundles (DABs) | **Declarative Automation Bundles** — guide uses this too ([docs](https://docs.databricks.com/aws/en/dev-tools/bundles)) |
> | Delta Live Tables (DLT) / "Lakeflow Declarative Pipelines" (guide) | Page title **"Spark Declarative Pipelines on Lakeflow"**, body says **"Lakeflow pipelines"**, built on Apache Spark Declarative Pipelines (SDP); Python module is `dp`, not `dlt` ([docs](https://docs.databricks.com/aws/en/ldp/)) |
> | Workflows | **Lakeflow Jobs** ([docs](https://docs.databricks.com/aws/en/jobs/monitor)) |
> | Databricks Repos | **Git folders** ([docs](https://docs.databricks.com/aws/en/repos/git-operations-with-repos)) |
> | Academy course "Build Data Pipelines with **Apache Spark™ Declarative Pipelines**" | same product as above |

## Resources
- **Databricks Free Edition** (hands-on workspace, free) — do every lab here
- **Official recommended training** (from the guide):
	- Instructor-led: *Data Engineering with Databricks*
	- Self-paced (Databricks Academy): *Data Ingestion with Lakeflow Connect* · *Deploy Workloads with Lakeflow Jobs* · *DevOps Essentials for Data Engineering* · *Build Data Pipelines with Apache Spark™ Declarative Pipelines* · *Getting started with Governance*
- [Databricks AI Prep Guide](https://www.databricks.com/sites/default/files/2026-06/ai-prep-guide-any-databricks-certification.pdf) — the guide recommends its "Step 5 — Hands-on minimum" prompt to generate 6–10 Free Edition labs mapped to the objectives
- Official sample questions: 10 in the exam guide (pp. 6–11) — answer key notes are in the cheat sheet below
- Quick links: [Certification page](https://www.databricks.com/learn/certification/data-engineer-associate) · [Certification FAQ](https://www.databricks.com/learn/certification/faq) · [Databricks Academy](https://customer-academy.databricks.com/) · [Free Edition](https://www.databricks.com/learn/free-edition) · [Databricks docs](https://docs.databricks.com/aws/en/) · [Databricks YouTube channel](https://www.youtube.com/@Databricks)
- **Source rule:** ground answers in docs.databricks.com + Databricks Academy only. 📖 = official docs. ▶️ = optional YouTube searches; prefer the official Databricks channel and recent uploads, and check anything you hear there against the docs.

---

## Week 1 — Platform & Delta Lake Foundations  *(S1 · parts of S5, S6, S7)*
*Goal: understand the lakehouse, navigate the workspace, master Delta Lake basics.*

- [ ] **Day 1 (2026-11-30)** — Lakehouse architecture: control plane vs. data plane, workspace tour, Free Edition setup. Read the exam guide end-to-end. *(S1.1)*
	- 📖 [High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture) · [Lakehouse architecture](https://docs.databricks.com/aws/en/lakehouse-architecture/) · [Free Edition setup](https://docs.databricks.com/aws/en/getting-started/free-edition) · [Exam guide PDF](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf)
	- ▶️ [databricks lakehouse architecture control plane data plane](https://www.youtube.com/results?search_query=databricks+lakehouse+architecture+control+plane+data+plane) · [databricks free edition tutorial](https://www.youtube.com/results?search_query=databricks+free+edition+tutorial)
- [ ] **Day 2 (2026-12-01)** — Compute: all-purpose vs. job compute, serverless, SQL warehouses, access modes, Photon. **Characteristics, limitations, cost models** — when to pick which. *(S1.2)*
	- 📖 [Compute selection recommendations](https://docs.databricks.com/aws/en/compute/choose-compute) · [Serverless compute](https://docs.databricks.com/aws/en/compute/serverless/) · [Serverless limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations) · [SQL warehouses](https://docs.databricks.com/aws/en/compute/sql-warehouse/) · [Classic compute best practices](https://docs.databricks.com/aws/en/compute/cluster-config-best-practices) · [Photon](https://docs.databricks.com/aws/en/compute/photon)
	- ▶️ [databricks all purpose vs job cluster serverless](https://www.youtube.com/results?search_query=databricks+all+purpose+vs+job+cluster+serverless) · [databricks sql warehouse photon explained](https://www.youtube.com/results?search_query=databricks+sql+warehouse+photon+explained)
- [ ] **Day 3 (2026-12-02)** — Notebooks & dev tooling: magic commands, `dbutils`, widgets, **Git folders** (branches, commit/push, PRs — see Day 19). *(supports S5.1; magic commands/dbutils/widgets aren't named in the guide)*
	- 📖 [Notebooks](https://docs.databricks.com/aws/en/notebooks/) · [Magic commands / code](https://docs.databricks.com/aws/en/notebooks/notebooks-code) · [dbutils](https://docs.databricks.com/aws/en/dev-tools/databricks-utils) · [Widgets](https://docs.databricks.com/aws/en/notebooks/widgets) · [Git folders](https://docs.databricks.com/aws/en/repos/git-operations-with-repos)
	- ▶️ [databricks notebooks magic commands dbutils](https://www.youtube.com/results?search_query=databricks+notebooks+magic+commands+dbutils) · [databricks git folders tutorial](https://www.youtube.com/results?search_query=databricks+git+folders+tutorial)
- [ ] **Day 4 (2026-12-03)** — Delta Lake core: transaction log (`_delta_log`), ACID, `CREATE TABLE`, managed vs. external tables, `DESCRIBE DETAIL/HISTORY`. *(S1.1, S7.1)*
	- 📖 [What is Delta Lake](https://docs.databricks.com/aws/en/delta/) · [Managed tables](https://docs.databricks.com/aws/en/tables/managed) · [External tables](https://docs.databricks.com/aws/en/tables/external) · [Table details](https://docs.databricks.com/aws/en/tables/operations/table-details) · [Table history](https://docs.databricks.com/aws/en/tables/history)
	- ▶️ [delta lake transaction log explained](https://www.youtube.com/results?search_query=delta+lake+transaction+log+explained) · [databricks managed vs external tables](https://www.youtube.com/results?search_query=databricks+managed+vs+external+tables)
- [ ] **Day 5 (2026-12-04)** — Delta DML: `INSERT`, `UPDATE`, `DELETE`, `MERGE INTO` (upserts), `INSERT OVERWRITE` vs. `CREATE OR REPLACE`. *(supports S3.1 silver writes)*
	- 📖 [MERGE (upserts)](https://docs.databricks.com/aws/en/delta/merge) · [MERGE INTO reference](https://docs.databricks.com/aws/en/sql/language-manual/delta-merge-into) · [INSERT reference](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-dml-insert-into)
	- ▶️ [databricks delta merge into upsert](https://www.youtube.com/results?search_query=databricks+delta+merge+into+upsert) · [databricks insert overwrite vs create or replace table](https://www.youtube.com/results?search_query=databricks+insert+overwrite+vs+create+or+replace+table)
- [ ] **Day 6 (2026-12-05)** — Delta maintenance: time travel, `RESTORE`, `OPTIMIZE`, Z-order, **liquid clustering**, `VACUUM` & retention, deletion vectors. *(S1.1, S6.4)*
	- 📖 [Time travel / history](https://docs.databricks.com/aws/en/tables/history) · [OPTIMIZE](https://docs.databricks.com/aws/en/tables/operations/optimize) · [Liquid clustering](https://docs.databricks.com/aws/en/tables/clustering) · [Data skipping & Z-order](https://docs.databricks.com/aws/en/tables/data-skipping) · [VACUUM](https://docs.databricks.com/aws/en/tables/operations/vacuum) · [Deletion vectors](https://docs.databricks.com/aws/en/tables/features/deletion-vectors)
	- ▶️ [databricks delta time travel vacuum optimize zorder](https://www.youtube.com/results?search_query=databricks+delta+time+travel+vacuum+optimize+zorder) · [databricks liquid clustering explained](https://www.youtube.com/results?search_query=databricks+liquid+clustering+explained)
- [ ] **Day 7 (2026-12-06)** — Review Week 1, then try **official sample questions 2 & 4** (exam guide pp. 6–7) plus ~13 more on S1. Note weak spots below.
	- 📖 [Exam guide PDF](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf)
	- ▶️ [databricks data engineer associate practice questions](https://www.youtube.com/results?search_query=databricks+data+engineer+associate+practice+questions)

## Week 2 — Ingestion & Transformation  *(S2 21% + S3 22% = 43% of the exam)*
*Goal: get data into UC tables by the right method, and clean, join, and aggregate it fluently in PySpark and SQL.*

- [ ] **Day 8 (2026-12-07)** — Ingestion patterns: batch vs. streaming vs. incremental. Local file upload (UI → managed table, or upload to a UC volume). `read_files`, CTAS, views. *(S2.1)*
	- 📖 [What is Lakeflow Connect?](https://docs.databricks.com/aws/en/ingestion/overview) · [Ingest with SQL & Spark APIs](https://docs.databricks.com/aws/en/ingestion/) · [Create/modify a table via file upload](https://docs.databricks.com/aws/en/ingestion/create-or-modify-table) · [Upload files to a volume](https://docs.databricks.com/aws/en/volumes/volume-files) · [read_files](https://docs.databricks.com/aws/en/sql/language-manual/functions/read_files) · [Views](https://docs.databricks.com/aws/en/views/)
	- ▶️ [databricks file upload volumes read_files](https://www.youtube.com/results?search_query=databricks+file+upload+volumes+read_files)
- [ ] **Day 9 (2026-12-08)** — `COPY INTO` into UC tables (idempotent: already-loaded files are skipped) vs. **Auto Loader**: directory listing (default) vs. file notification, schema enforcement, schema evolution modes, `_rescued_data`, checkpoints, `availableNow` batch runs. *(S2.2, S2.3)*
	- 📖 [COPY INTO](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/) · [Auto Loader](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/) · [Compare file detection modes](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes) · [Directory listing mode](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/directory-listing-mode) · [File notification mode](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-notification-mode) · [Schema inference & evolution](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) · [Triggers (availableNow)](https://docs.databricks.com/aws/en/structured-streaming/triggers)
	- ▶️ [databricks auto loader schema evolution file notification](https://www.youtube.com/results?search_query=databricks+auto+loader+schema+evolution+file+notification)
- [ ] **Day 10 (2026-12-09)** — **Lakeflow Connect** managed connectors (SaaS/DB, CDC, serverless). JDBC connections and REST calls from notebooks, scheduled by a Job. Choosing an ingestion method. Ingesting JSON/nested data. *(S2.4–S2.7)*
	- 📖 [Lakeflow Connect overview](https://docs.databricks.com/aws/en/ingestion/overview) · [Connector concepts](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/) · [JDBC connection (UC)](https://docs.databricks.com/aws/en/connect/jdbc-connection) · [Query JSON](https://docs.databricks.com/aws/en/semi-structured/json) · [UC Volumes](https://docs.databricks.com/aws/en/volumes/)
	- ▶️ [databricks lakeflow connect managed connector](https://www.youtube.com/results?search_query=databricks+lakeflow+connect+managed+connector)
	- ⚠️ The guide says "standard connectors", but the docs don't use that term. The docs contrast **managed connectors** with **SQL/Spark API ingestion** (Auto Loader, COPY INTO, Kafka via Structured Streaming or pipelines). Learn both framings. The old JDBC page (`/archive/connectors/jdbc`) is legacy; it says to prefer Lakehouse Federation where supported.
- [ ] **Day 11 (2026-12-10)** — Bronze → silver cleaning in PySpark + SQL: nulls (`dropna`/`fillna`/`coalesce`), `cast`, writing silver tables. Column/row work: `withColumn`, `drop`, `split`, `withColumnRenamed`, `filter`, `explode`. *(S3.1, S3.3)*
	- 📖 [PySpark on Databricks](https://docs.databricks.com/aws/en/pyspark/) · [DataFrames tutorial](https://docs.databricks.com/aws/en/getting-started/dataframes) · [Medallion architecture](https://docs.databricks.com/aws/en/lakehouse/medallion) · [Complex types](https://docs.databricks.com/aws/en/semi-structured/complex-types)
	- ▶️ [pyspark data cleaning withColumn explode databricks](https://www.youtube.com/results?search_query=pyspark+data+cleaning+withColumn+explode+databricks)
- [ ] **Day 12 (2026-12-11)** — Joins: inner, left, **broadcast**, multi-key, cross. `union` / `unionAll` / `unionByName`. Dedup (`dropDuplicates`, `ROW_NUMBER`). Aggregates: `count`, `approx_count_distinct`, `mean`, `summary()`/`describe()`. *(S3.2, S3.4)*
	- 📖 [Optimize joins](https://docs.databricks.com/aws/en/transform/optimize-joins) · [Join hints (BROADCAST)](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-qry-select-hints) · [pyspark `broadcast`](https://docs.databricks.com/aws/en/pyspark/reference/functions/broadcast) · [approx_count_distinct](https://docs.databricks.com/aws/en/sql/language-manual/functions/approx_count_distinct)
	- ▶️ [pyspark broadcast join union dropDuplicates](https://www.youtube.com/results?search_query=pyspark+broadcast+join+union+dropDuplicates)
- [ ] **Day 13 (2026-12-12)** — Tuning: `spark.sql.shuffle.partitions`, `spark.default.parallelism`, executor/driver memory, broadcast threshold, AQE. Change one setting, then re-measure. **Gold objects:** materialized view vs. view vs. streaming table vs. table, and which to give BI teams. *(S3.5, S3.6)*
	- 📖 [Adaptive query execution](https://docs.databricks.com/aws/en/optimizations/aqe) · [Materialized views](https://docs.databricks.com/aws/en/ldp/concepts/materialized-views) · [Streaming tables](https://docs.databricks.com/aws/en/ldp/concepts/streaming-tables) · [Views](https://docs.databricks.com/aws/en/views/)
	- ▶️ [spark shuffle partitions autoBroadcastJoinThreshold tuning](https://www.youtube.com/results?search_query=spark+shuffle+partitions+autoBroadcastJoinThreshold+tuning)
	- ⚠️ Not confirmed in the docs: the exact key `spark.sql.autoBroadcastJoinThreshold` wasn't found on docs.databricks.com. The docs mention bare `autoBroadcastJoinThreshold` (Hints page) and `spark.databricks.adaptive.autoBroadcastJoinThreshold` (AQE page, default 30MB). The executor/driver memory and `default.parallelism` keys weren't checked either. Use the guide's names for the exam, and look up behavior on the AQE page.
- [ ] **Day 14 (2026-12-13)** — Review + **official sample Q3** + 20 practice questions on S2/S3.
	- 📖 [Exam guide PDF](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf) · [Audit log delivery](https://docs.databricks.com/aws/en/admin/account-settings/audit-log-delivery) (context for Q3)
	- ▶️ [databricks data engineer associate ingestion practice questions](https://www.youtube.com/results?search_query=databricks+data+engineer+associate+ingestion+practice+questions)

## Week 3 — Pipelines, Lakeflow Jobs & CI/CD  *(S3 · S4 16% · S5 10%)*
*Goal: build a declarative medallion pipeline, orchestrate it with Lakeflow Jobs, and deploy it with bundles.*

- [ ] **Day 15 (2026-12-14)** — **Lakeflow pipelines** (Spark Declarative Pipelines): build a bronze → silver → gold pipeline using streaming tables + materialized views, `CREATE OR REFRESH`, `STREAM()`, triggered vs. continuous, development vs. production. 📅 *Re-check the exam guide today (2 weeks out).* *(S3.6, S2.1)*
	- 📖 [Spark Declarative Pipelines on Lakeflow](https://docs.databricks.com/aws/en/ldp/) · [SDP concepts](https://docs.databricks.com/aws/en/ldp/concepts/spark-declarative-pipelines) · [Streaming tables](https://docs.databricks.com/aws/en/ldp/concepts/streaming-tables) · [Materialized views](https://docs.databricks.com/aws/en/ldp/concepts/materialized-views) · [Medallion](https://docs.databricks.com/aws/en/lakehouse/medallion)
	- ▶️ [lakeflow spark declarative pipelines tutorial](https://www.youtube.com/results?search_query=lakeflow+spark+declarative+pipelines+tutorial)
- [ ] **Day 16 (2026-12-15)** — Data quality: expectations — warn (default) / `ON VIOLATION DROP ROW` / `FAIL UPDATE`; Python `dp.expect*`; event log metrics; validation rules for silver/gold. *(S3.7)*
	- 📖 [Pipeline expectations](https://docs.databricks.com/aws/en/ldp/expectations) · [Pipeline observability / event log](https://docs.databricks.com/aws/en/ldp/observability)
	- ▶️ [databricks pipeline expectations data quality](https://www.youtube.com/results?search_query=databricks+pipeline+expectations+data+quality)
- [ ] **Day 17 (2026-12-16)** — **Lakeflow Jobs** tasks (notebook, SQL query, dashboard, pipeline) and the DAG. Run-if dependencies. **If/else** branching, **For each** loops, retries, timeouts, task values. *(S4.1, S4.2)*
	- 📖 [Configure tasks (retries, timeout)](https://docs.databricks.com/aws/en/jobs/configure-task) · [Run if dependencies](https://docs.databricks.com/aws/en/jobs/run-if) · [If/else task](https://docs.databricks.com/aws/en/jobs/tasks/if-else) · [For each task](https://docs.databricks.com/aws/en/jobs/tasks/for-each) · [Task values](https://docs.databricks.com/aws/en/jobs/task-values)
	- ▶️ [databricks lakeflow jobs if else for each task](https://www.youtube.com/results?search_query=databricks+lakeflow+jobs+if+else+for+each+task)
- [ ] **Day 18 (2026-12-17)** — Triggers: **scheduled**, **file arrival**, **table update**, continuous. When to use time-based vs. data-driven triggers. Notifications and duration warnings. Do **official sample Q9 & Q10**. *(S4.3, S4.4)*
	- 📖 [Schedules & triggers](https://docs.databricks.com/aws/en/jobs/triggers) · [File arrival](https://docs.databricks.com/aws/en/jobs/file-arrival-triggers) · [Table update](https://docs.databricks.com/aws/en/jobs/trigger-table-update) · [Continuous](https://docs.databricks.com/aws/en/jobs/continuous) · [Notifications](https://docs.databricks.com/aws/en/jobs/notifications)
	- ▶️ [databricks jobs file arrival table update trigger](https://www.youtube.com/results?search_query=databricks+jobs+file+arrival+table+update+trigger)
- [ ] **Day 19 (2026-12-18)** — **Git folders**: create/switch branches, commit & push, pull (PRs are opened in your Git provider). **Declarative Automation Bundles**: `databricks.yml`, resources, dev/test/prod targets, **variables** (`--var`, `BUNDLE_VAR_*`) and **target overrides**. *(S5.1, S5.2)*
	- 📖 [Git folders operations](https://docs.databricks.com/aws/en/repos/git-operations-with-repos) · [What are Declarative Automation Bundles?](https://docs.databricks.com/aws/en/dev-tools/bundles) · [Bundle configuration](https://docs.databricks.com/aws/en/dev-tools/bundles/settings) · [Variables](https://docs.databricks.com/aws/en/dev-tools/bundles/variables) · [Target overrides](https://docs.databricks.com/aws/en/dev-tools/bundles/overrides)
	- ▶️ [databricks asset bundles variables targets](https://www.youtube.com/results?search_query=databricks+asset+bundles+variables+targets)
- [ ] **Day 20 (2026-12-19)** — Deploy a bundle (a job + a pipeline) with the CLI: `bundle validate` / `deploy` / `run` / `destroy`. Deployment modes (development vs. production), CI/CD pipeline basics. Do **official sample Q5 & Q6**. *(S5.3, S5.4)*
	- 📖 [bundle command group](https://docs.databricks.com/aws/en/dev-tools/cli/bundle-commands) · [Deployment modes](https://docs.databricks.com/aws/en/dev-tools/bundles/deployment-modes) · [CI/CD](https://docs.databricks.com/aws/en/dev-tools/ci-cd/)
	- ▶️ [databricks bundles ci cd github actions](https://www.youtube.com/results?search_query=databricks+bundles+ci+cd+github+actions)
- [ ] **Day 21 (2026-12-20)** — Review + 20 practice questions on pipelines, Jobs, and CI/CD.
	- 📖 [Exam guide PDF](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf)
	- ▶️ [databricks data engineer associate lakeflow jobs bundles practice questions](https://www.youtube.com/results?search_query=databricks+data+engineer+associate+lakeflow+jobs+bundles+practice+questions)

## Week 4 — Troubleshooting, Governance & Exam Readiness  *(S6 10% · S7 15%)*
*Goal: diagnose slow or failed workloads, lock down data with UC, then do timed practice.*

- [ ] **Day 22 (2026-12-21)** — Monitoring: Jobs **Runs tab matrix view** (durations and statuses vs. history), DAG task graph for upstream blockers, failure rates, repair runs. **Spark UI**: stage task summaries → skew (salting), shuffle, spill. Do **official sample Q1**. *(S6.1–S6.3)*
	- 📖 [Monitor Lakeflow Jobs](https://docs.databricks.com/aws/en/jobs/monitor) · [Repair runs](https://docs.databricks.com/aws/en/jobs/repair-job-failures) · [Spark UI diagnosis guide](https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/) · [Skew and spill](https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/long-spark-stage-page) · [AQE](https://docs.databricks.com/aws/en/optimizations/aqe)
	- ▶️ [databricks spark ui skew spill shuffle](https://www.youtube.com/results?search_query=databricks+spark+ui+skew+spill+shuffle)
- [ ] **Day 23 (2026-12-22)** — **Liquid clustering** (incl. `CLUSTER BY AUTO`) and **predictive optimization** (runs OPTIMIZE/VACUUM/ANALYZE on UC managed tables). Troubleshooting: cluster startup failures and termination codes, library install failures/conflicts, executor/driver OOM. *(S6.4, S6.5)*
	- 📖 [Liquid clustering](https://docs.databricks.com/aws/en/tables/clustering) · [Automatic liquid clustering](https://docs.databricks.com/aws/en/tables/automatic-liquid-clustering) · [Predictive optimization](https://docs.databricks.com/aws/en/optimizations/predictive-optimization) · [Troubleshoot compute](https://docs.databricks.com/aws/en/compute/troubleshooting) · [Termination error codes](https://docs.databricks.com/aws/en/compute/troubleshooting/cluster-error-codes) · [Install libraries](https://docs.databricks.com/aws/en/libraries) · [Spark memory issues](https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/spark-memory-issues) · [Driver overloaded](https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/spark-driver-overloaded)
	- ▶️ [databricks predictive optimization liquid clustering auto](https://www.youtube.com/results?search_query=databricks+predictive+optimization+liquid+clustering+auto)
	- ⚠️ The docs have no single page on "library conflicts" or "driver OOM". The pages above are the closest official sources.
- [ ] **Day 24 (2026-12-23)** — **Unity Catalog** objects: metastore → catalog → schema → table/view/volume/function. Managed vs. external tables and locations, storage credentials. `DROP` and `UNDROP` (7-day default). **Convert external → managed** with `ALTER TABLE … SET MANAGED`; roll back with `UNSET MANAGED` within 14 days. Do **official sample Q8**. *(S7.1)*
	- 📖 [Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/) · [Managed tables](https://docs.databricks.com/aws/en/tables/managed) · [External tables](https://docs.databricks.com/aws/en/tables/external) · [Convert to managed](https://docs.databricks.com/aws/en/tables/convert-to-managed) · [Roll back conversion](https://docs.databricks.com/aws/en/tables/convert-to-managed-rollback) · [UNDROP](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-undrop-table) · [External locations & credentials](https://docs.databricks.com/aws/en/connect/unity-catalog/cloud-storage/)
	- ▶️ [unity catalog managed vs external tables set managed](https://www.youtube.com/results?search_query=unity+catalog+managed+vs+external+tables+set+managed)
- [ ] **Day 25 (2026-12-24)** — Access control: `GRANT`/`REVOKE` to users, groups, and service principals; privilege inheritance; ownership; UI + SQL. **Row filters & column masks** (`is_account_group_member`). **ABAC** policies driven by governed tags. Do **official sample Q7**. *(S7.2–S7.4)*
	- 📖 [Manage privileges](https://docs.databricks.com/aws/en/data-governance/unity-catalog/manage-privileges/) · [Privileges reference](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference) · [Row filters & column masks](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks) · [is_account_group_member](https://docs.databricks.com/aws/en/sql/language-manual/functions/is_account_group_member) · [ABAC](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/) · [ABAC DENY policies](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/deny-policies) · [SQL DENY (HMS only)](https://docs.databricks.com/aws/en/sql/language-manual/security-deny)
	- ▶️ [unity catalog abac row filter column mask](https://www.youtube.com/results?search_query=unity+catalog+abac+row+filter+column+mask)
	- ⚠️ **DENY:** the guide lists DENY, but the docs say the SQL `DENY` statement is *"not supported by Unity Catalog"* and applies only to `hive_metastore`. In UC the only deny mechanism is **ABAC DENY policies (Beta)**, which currently deny only `MANAGE ACCESS CONTROL`, and they always override grants.
- [ ] **Day 26 (2026-12-25)** — **Full practice exam #1** (45 Q, 90 min timed; takes longer than the usual hour). Afterwards, redo all 10 official sample questions. Score and log your misses.
	- 📖 [Exam guide PDF](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf)
	- ▶️ [databricks certified data engineer associate full practice exam](https://www.youtube.com/results?search_query=databricks+certified+data+engineer+associate+full+practice+exam)
- [ ] **Day 27 (2026-12-26)** — Review every miss from Exam #1 against the docs. Re-study the weakest section, weighting toward S3, S2, S4, and S7 (74% of the exam combined).
	- 📖 [Databricks docs](https://docs.databricks.com/aws/en/)
	- ▶️ [databricks data engineer associate exam tips](https://www.youtube.com/results?search_query=databricks+data+engineer+associate+exam+tips)
- [ ] **Day 28 (2026-12-27)** — **Full practice exam #2** (timed, target ≥ 80%), then a quick cheat-sheet pass. Book or confirm the exam slot.
	- 📖 [Certification page](https://www.databricks.com/learn/certification/data-engineer-associate)
	- ▶️ [databricks data engineer associate exam review cram](https://www.youtube.com/results?search_query=databricks+data+engineer+associate+exam+review+cram)

---

## Not in the Aug 2026 exam guide (deprioritize)
These were in the earlier plan, but the current outline doesn't name them. Skim them only if you have spare time: Delta Sharing · Lakehouse Federation (except as the recommended JDBC alternative) · higher-order functions (`transform`/`filter`/`exists`) · Python vs. pandas UDFs · `PIVOT` / window-function depth · system tables · `AUTO CDC` / `APPLY CHANGES` (SCD 1/2) · Structured Streaming output modes · Databricks Connect.

## Cheat Sheet (fill in as you go)
| Concept | Key point | Source |
|---|---|---|
| `COPY INTO` vs Auto Loader | COPY INTO is retriable/idempotent and skips already-loaded files. Docs recommend streaming tables or Auto Loader for scalable ingestion. | [docs](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/) |
| Auto Loader detection | Directory listing is the **default**. Docs recommend file notification (via file events on external locations) for most workloads. | [docs](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/file-detection-modes) |
| Auto Loader schema evolution | Modes: `addNewColumns` (default if no schema given; the stream fails once, then a restart picks up the new columns) · `addNewColumnsWithTypeWidening` · `rescue` · `failOnNewColumns` · `none` (default if you provide a schema). Rescued column: `_rescued_data`. | [docs](https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema) |
| Managed connectors | Fully managed SaaS/DB connectors (e.g. Salesforce, SQL Server) with CDC, retries, schema evolution, serverless | [docs](https://docs.databricks.com/aws/en/ingestion/overview) |
| Managed vs external table | DROP on managed → files deleted after the recovery period (7 days default; `UNDROP` works in that window). External → you delete the files yourself. | [docs](https://docs.databricks.com/aws/en/tables/managed) |
| External → managed | `ALTER TABLE … SET MANAGED` (DBR 17.3 LTS+ or serverless). Roll back with `UNSET MANAGED` **within 14 days**. | [docs](https://docs.databricks.com/aws/en/tables/convert-to-managed-rollback) |
| Streaming table vs MV | ST = incremental processing of append-only/streaming sources. MV = precomputed query result that is refreshed. | [ST](https://docs.databricks.com/aws/en/ldp/concepts/streaming-tables) · [MV](https://docs.databricks.com/aws/en/ldp/concepts/materialized-views) |
| Expectations | warn (default, rows kept) · `DROP ROW` · `FAIL UPDATE`; Python `dp.expect` / `expect_or_drop` / `expect_or_fail` | [docs](https://docs.databricks.com/aws/en/ldp/expectations) |
| Job triggers | Scheduled · File arrival · Table update · Continuous | [docs](https://docs.databricks.com/aws/en/jobs/triggers) |
| Task timeout | Exceeding Timeout → status **"Timed Out"**. The timeout applies to each retry. The default is no retries. | [docs](https://docs.databricks.com/aws/en/jobs/configure-task) |
| Run history | Runs tab matrix view: bar height = duration, color = status; history is kept 60 days | [docs](https://docs.databricks.com/aws/en/jobs/monitor) |
| Bundle secrets/vars | Define in the `variables` block; set with `--var="k=v"` or env var `BUNDLE_VAR_<name>` | [docs](https://docs.databricks.com/aws/en/dev-tools/bundles/variables) |
| Bundle dev mode | `mode: development` prefixes resources `[dev <user>]` | [docs](https://docs.databricks.com/aws/en/dev-tools/bundles/deployment-modes) |
| Git folder PRs | Branch/commit/push happen in Databricks; the PR is created in your Git provider | [docs](https://docs.databricks.com/aws/en/repos/git-operations-with-repos) |
| AQE skew | Handles skew in **sort-merge and shuffle-hash joins** only, not aggregations. Fix skewed `groupBy` by salting the key. | [docs](https://docs.databricks.com/aws/en/optimizations/aqe) · guide Q1 |
| BROADCAST hint | The hinted side is broadcast regardless of `autoBroadcastJoinThreshold` | [docs](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-qry-select-hints) |
| Predictive optimization | Automatically runs OPTIMIZE, VACUUM, and ANALYZE on UC managed tables. `CLUSTER BY AUTO` requires it. | [docs](https://docs.databricks.com/aws/en/optimizations/predictive-optimization) |
| DENY in UC | The SQL `DENY` statement is HMS-only. UC uses GRANT/REVOKE plus ABAC DENY policies (Beta; deny `MANAGE ACCESS CONTROL`). | [docs](https://docs.databricks.com/aws/en/sql/language-manual/security-deny) |
| Column mask by group | Masking function using `is_account_group_member('group')` | [docs](https://docs.databricks.com/aws/en/data-governance/unity-catalog/filters-and-masks) · guide Q7 |
| Audit logs | JSON, typically within 15 min after delivery begins. Files **may be overwritten** (for exactly-once). | [docs](https://docs.databricks.com/aws/en/admin/account-settings/audit-log-delivery) |
| Ad hoc multi-user SQL | Serverless SQL warehouse with autoscaling | guide Q4 · [docs](https://docs.databricks.com/aws/en/compute/choose-compute) |
| `VACUUM` | Default retention 7 days; removes the files older time-travel versions need | [docs](https://docs.databricks.com/aws/en/tables/operations/vacuum) |

**Official sample answers (guide pp. 10–11):** 1-D · 2-B · 3-A · 4-C · 5-D · 6-A · 7-C · 8-A · 9-B · 10-B

## Open questions to verify in the docs
- [ ] Exact config key for the broadcast threshold (guide: `spark.sql.autoBroadcastJoinThreshold`). Check the [AQE page](https://docs.databricks.com/aws/en/optimizations/aqe) and [Hints page](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-qry-select-hints).
- [ ] What the guide means by "Lakeflow Connect **standard** connectors". Check [Lakeflow Connect overview](https://docs.databricks.com/aws/en/ingestion/overview) and [connector concepts](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect/).
- [ ] How "DENY" will be tested, given that UC doesn't support the SQL `DENY` statement. Check [ABAC DENY policies](https://docs.databricks.com/aws/en/data-governance/unity-catalog/abac/deny-policies) and the [privileges reference](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference).
- [ ] Re-check the exam guide on ~Dec 14 for a newer version.

## Weak Spots Log
- 

## Practice Exam Scores
| Date | Source | Score | Weakest section |
|---|---|---|---|
| | | | |
