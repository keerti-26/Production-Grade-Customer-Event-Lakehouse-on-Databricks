# Production-Grade Customer Event Lakehouse on Databricks

## Overview

This project demonstrates the design and implementation of a production-style Customer Event Lakehouse using Databricks, Delta Lake, and PySpark.

The solution ingests customer, order, clickstream, and CDC data into a Medallion Architecture (Bronze → Silver → Gold), applies data quality validation, handles invalid records through quarantine processing, maintains historical customer changes using SCD Type 2, and produces a Customer 360 analytics model for downstream reporting and AI-ready analytics.

## Architecture

```text
Raw Files (CSV / JSON / Nested JSON)
        │
        ▼
Bronze Layer
├── bronze_customers
├── bronze_orders
├── bronze_web_events
└── bronze_customer_cdc
        │
        ▼
Silver Layer
├── silver_customers
├── silver_orders
├── silver_web_events
└── silver_customer_cdc
        │
        ├── quarantine_records
        └── dq_metrics
        │
        ▼
CDC Processing
└── silver_customers_current
        │
        ▼
SCD Type 2 Dimension
└── dim_customer_scd2
        │
        ▼
Gold Layer
└── gold_customer_360
        │
        ▼
Observability
├── pipeline_run_log
├── table_freshness_metrics
└── dq_summary
```

---

## Technologies Used

* Databricks
* Delta Lake
* PySpark
* Spark SQL
* Unity Catalog
* Delta MERGE
* Medallion Architecture
* Slowly Changing Dimension (SCD Type 2)
* CDC Processing
* Data Quality Validation
* Observability & Monitoring

---

## Data Sources

The project uses generated sample data representing common enterprise systems:

### Customers (CSV)

```text
customer_id
name
email
city
signup_date
```

### Orders (JSON)

```text
order_id
customer_id
order_amount
order_date
order_status
```

### Web Events (Nested JSON)

```text
event_id
customer_id
event_type
event_timestamp

device
geo
page
```

### Customer CDC Events (JSON)

```text
customer_id
operation (I/U/D)
name
email
city
updated_at
```

---

## Bronze Layer

The Bronze layer stores raw immutable data with ingestion metadata.

Additional metadata columns:

```text
ingestion_timestamp
source_system
batch_id
```

Purpose:

* Raw data preservation
* Replay capability
* Auditing
* Lineage tracking

---

## Silver Layer

The Silver layer applies validation, standardization, and cleansing rules.

### Validation Rules

Customers:

* customer_id cannot be null
* email must contain '@'

Orders:

* order_id cannot be null
* customer_id cannot be null
* order_amount > 0

Web Events:

* event_id cannot be null
* customer_id cannot be null
* event_timestamp cannot be null

CDC Events:

* customer_id cannot be null
* operation must be I, U, or D

---

## Quarantine Processing

Invalid records are never dropped.

Failed records are routed into:

```text
quarantine_records
```

Captured information:

```text
source_table
failure_reason
raw_record
batch_id
source_system
quarantine_timestamp
```

This enables:

* Root cause analysis
* Data correction
* Replay processing
* Data governance

---

## CDC Processing

CDC records are applied using Delta Lake MERGE statements.

Supported operations:

```text
I = Insert
U = Update
D = Delete
```

Resulting table:

```text
silver_customers_current
```

Features:

* Incremental processing
* Idempotent updates
* Soft deletes
* Latest customer state

---

## SCD Type 2 Customer Dimension

Historical customer changes are tracked in:

```text
dim_customer_scd2
```

Schema:

```text
customer_sk
customer_id
name
email
city

effective_start_date
effective_end_date

is_current
created_at
```

Example:

| customer_id | city      | effective_start_date | effective_end_date | is_current |
| ----------- | --------- | -------------------- | ------------------ | ---------- |
| 101         | Boston    | 2024-01-01           | 2024-06-01         | false      |
| 101         | Cambridge | 2024-06-01           | NULL               | true       |

This enables point-in-time analysis and historical reporting.

---

## Gold Layer

### gold_customer_360

Customer 360 aggregates customer, order, and event data into a business-ready analytical model.

Metrics include:

```text
customer_id
name
city

total_orders
total_revenue
average_order_value

last_order_date

total_web_events
last_event_timestamp

customer_segment
```

Customer Segments:

```text
High Value   : Revenue >= 1000
Medium Value : Revenue >= 300
Low Value    : Revenue < 300
```

---

## Observability & Monitoring

The project includes operational monitoring tables.

### pipeline_run_log

Tracks pipeline executions.

```text
pipeline_name
status
bronze_count
silver_count
gold_count
quarantine_count
run_timestamp
```

### table_freshness_metrics

Tracks table health and freshness.

```text
table_name
row_count
checked_at
```

### dq_summary

Tracks data quality issues.

```text
source_table
failure_reason
failed_record_count
```

---

## Project Structure

```text
databricks-customer-event-lakehouse/
│
├── notebooks/
│   ├── 00_setup.py
│   ├── 01_generate_sample_data.py
│   ├── 02_bronze_ingestion.py
│   ├── 03_silver_cleaning_quarantine.py
│   ├── 04_cdc_merge.py
│   ├── 05_scd2_customer_dimension.py
│   ├── 06_gold_customer_360.py
│   ├── 07_observability_metrics.py
│   └── 08_dashboard_queries.sql
│
├── docs/
│   ├── architecture.png
│   ├── dashboard.png
│   └── data_model.png
│
└── README.md
```

---

## Key Engineering Concepts Demonstrated

* Medallion Architecture
* Delta Lake
* CDC Processing
* Delta MERGE
* SCD Type 2
* Data Quality Framework
* Quarantine Handling
* Incremental Processing
* Customer 360 Modeling
* Observability and Monitoring
* Lakehouse Design Patterns

---

## Future Enhancements

* Auto Loader
* Structured Streaming
* Delta Live Tables (DLT)
* Unity Catalog Governance Policies
* Databricks Workflows
* MLflow Integration
* Vector Search & AI Assistant
* Real-time Customer Analytics

---

## Author

Keerti Ojha

Data Engineer | PySpark | Databricks | Azure | AI Engineering
