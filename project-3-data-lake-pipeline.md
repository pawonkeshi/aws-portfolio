# Serverless Data Lake Pipeline (S3 + Glue + Athena)

A schema-on-read data pipeline that turns a raw CSV file into a SQL-queryable, analytics-optimized dataset — no database server provisioned at any point.

## Architecture

```mermaid
graph LR
    CSV["Raw CSV in S3<br/>glue-lab-input/"]
    Crawler[Glue Crawler<br/>glue-lab-crawler]
    Catalog[(Glue Data Catalog<br/>glue_lab_db)]
    Athena[Athena<br/>SQL Query Engine]
    ETL[Glue ETL Job<br/>glue-lab-etl-job<br/>Visual ETL / Spark]
    Parquet["Parquet Output in S3<br/>glue-lab-output/"]

    CSV -->|scans schema| Crawler
    Crawler -->|registers table| Catalog
    Catalog -->|queried via| Athena
    Catalog -->|source table| ETL
    ETL -->|transforms & writes| Parquet
```

## What it does

A CSV file lands in S3 with no predefined schema. A Glue Crawler scans it, infers the column names and types automatically, and registers the result as a table in the Glue Data Catalog — without anyone hand-writing a `CREATE TABLE` statement. From there, the same data is queryable instantly via Athena using plain SQL, and separately, a Glue ETL job reads that same cataloged table and rewrites it into Parquet format — a columnar, compressed format suited for large-scale analytics.

## Design decisions

**Schema-on-read over schema-on-write.** The Glue Crawler inferred structure from the raw file itself, rather than requiring a schema to be defined before any data could land in S3. This is the core idea behind data lakes: storage is cheap and schema-flexible, and structure gets applied at query time (via the Data Catalog) rather than enforced upfront like a traditional database.

**Athena for ad-hoc SQL over standing up a database.** Queried the cataloged data directly with `SELECT * FROM glue_lab_input` with zero database server provisioned — Athena queries S3 data directly using the Data Catalog's schema, billed per query rather than per hour of uptime, which matters for infrequent or exploratory analytics workloads.

**CSV to Parquet conversion via a Glue ETL job.** Built a Visual ETL job (Glue Studio's low-code Spark job builder) that reads the cataloged source table and writes Snappy-compressed Parquet to a separate S3 location. This mirrors a genuinely common real pipeline step: land data cheaply in its native format, then convert to a columnar format for materially faster and cheaper downstream queries at scale (Parquet lets a query engine skip columns it doesn't need, instead of scanning entire rows like CSV).

## Problems hit and fixed

**Malformed source file caused a "successful" crawler run with zero columns detected.** The first CSV upload was accidentally saved as RTF (rich text) by the text editor instead of plain text, wrapping the actual data in formatting markup. The crawler completed without error but registered a table with no columns — a reminder that a green checkmark doesn't always mean correct output, and that verifying the actual result (not just the run status) matters.

**Region-specific behavior of the Data Catalog.** This pipeline was built in a different AWS region than the rest of the account's resources. Confirmed Glue crawlers can read S3 source data across regions without issue (small latency/cost, not a blocker), but Athena's query results output bucket must be in the same region Athena is run in, and the Glue Data Catalog database itself is only visible/selectable from within its own region — both required deliberate region-matching to get working, a real constraint worth knowing before designing a multi-region pipeline.

## Verification

Queried the cataloged table directly in the Athena console (`SELECT * FROM glue_lab_input;`) and confirmed all 5 rows returned with the correct schema. Separately confirmed the ETL job's output by finding the resulting `.parquet` file in the target S3 location after the job run succeeded.

## Cost note

The Glue Data Catalog itself (table/database storage) is Always Free up to 1 million objects and requests per month. Crawler runs and ETL jobs are billed per DPU-hour (~$0.44/DPU-hour standard) with no free tier — this pipeline's total cost across crawler runs and one ETL job execution was a few cents, and all resources (crawler, ETL job, database, IAM role, S3 objects) were deleted immediately after verification.
