# Data Model

## Overview

This project follows a Medallion Architecture (Bronze → Silver → Gold) to progressively improve data quality, enforce business rules, and create analytics-ready datasets.

The data model combines transactional order data, customer master data, clickstream events, and change data capture (CDC) events to create a unified Customer 360 view.

---

# Entity Relationship Overview

```text
Customers
    │
    │ 1:M
    ▼
Orders

Customers
    │
    │ 1:M
    ▼
Web Events

Customers
    │
    │ 1:M
    ▼
Customer CDC Events

Customers Current
    │
    │ 1:M
    ▼
Customer SCD2 History

Customers Current
      +
Orders
      +
Web Events
      │
      ▼
Gold Customer 360
```

---

# Bronze Layer

The Bronze layer stores raw source data with minimal transformation.

## bronze_customers

| Column              | Type      | Description               |
| ------------------- | --------- | ------------------------- |
| customer_id         | bigint    | Customer identifier       |
| name                | string    | Customer name             |
| email               | string    | Customer email            |
| city                | string    | Customer city             |
| signup_date         | date      | Registration date         |
| ingestion_timestamp | timestamp | Load timestamp            |
| source_system       | string    | Source application        |
| batch_id            | string    | Pipeline batch identifier |

---

## bronze_orders

| Column              | Type      | Description               |
| ------------------- | --------- | ------------------------- |
| order_id            | bigint    | Order identifier          |
| customer_id         | bigint    | Customer identifier       |
| order_amount        | decimal   | Order value               |
| order_date          | date      | Order date                |
| order_status        | string    | Order status              |
| ingestion_timestamp | timestamp | Load timestamp            |
| source_system       | string    | Source application        |
| batch_id            | string    | Pipeline batch identifier |

---

## bronze_web_events

| Column              | Type      | Description               |
| ------------------- | --------- | ------------------------- |
| event_id            | string    | Event identifier          |
| customer_id         | bigint    | Customer identifier       |
| event_type          | string    | Event category            |
| event_timestamp     | timestamp | Event time                |
| device              | struct    | Device metadata           |
| geo                 | struct    | Geographic metadata       |
| page                | struct    | Page metadata             |
| ingestion_timestamp | timestamp | Load timestamp            |
| source_system       | string    | Source application        |
| batch_id            | string    | Pipeline batch identifier |

---

## bronze_customer_cdc

| Column              | Type      | Description               |
| ------------------- | --------- | ------------------------- |
| customer_id         | bigint    | Customer identifier       |
| operation           | string    | CDC operation (I/U/D)     |
| name                | string    | Customer name             |
| email               | string    | Customer email            |
| city                | string    | Customer city             |
| updated_at          | timestamp | Source update timestamp   |
| ingestion_timestamp | timestamp | Load timestamp            |
| source_system       | string    | Source application        |
| batch_id            | string    | Pipeline batch identifier |

---

# Silver Layer

The Silver layer contains validated and standardized records.

---

## silver_customers

Validated customer master data.

### Business Rules

* customer_id cannot be null
* email must contain '@'

### Primary Key

```text
customer_id
```

---

## silver_orders

Validated transactional orders.

### Business Rules

* order_id cannot be null
* customer_id cannot be null
* order_amount > 0

### Primary Key

```text
order_id
```

---

## silver_web_events

Validated clickstream events.

### Business Rules

* event_id cannot be null
* customer_id cannot be null
* event_timestamp cannot be null

### Primary Key

```text
event_id
```

---

## silver_customer_cdc

Validated CDC events.

### Business Rules

* customer_id cannot be null
* operation must be I, U, or D

---

## silver_customers_current

Latest customer state after CDC processing.

### Purpose

Provides the current operational view of customer data.

### Key Columns

| Column      | Description              |
| ----------- | ------------------------ |
| customer_id | Business key             |
| name        | Current name             |
| email       | Current email            |
| city        | Current city             |
| signup_date | Registration date        |
| created_at  | First inserted timestamp |
| updated_at  | Last source modification |
| is_deleted  | Soft delete flag         |

### Primary Key

```text
customer_id
```

---

# Data Quality Model

## quarantine_records

Stores failed records for debugging and replay.

| Column               | Description        |
| -------------------- | ------------------ |
| source_table         | Source table       |
| failure_reason       | Validation failure |
| raw_record           | Original payload   |
| source_system        | Source application |
| batch_id             | Pipeline batch     |
| quarantine_timestamp | Failure timestamp  |

---

## dq_metrics

Tracks validation outcomes.

| Column               | Description          |
| -------------------- | -------------------- |
| source_table         | Source table         |
| valid_record_count   | Passed records       |
| invalid_record_count | Failed records       |
| dq_run_timestamp     | Validation timestamp |

---

# Historical Dimension Model

## dim_customer_scd2

Tracks customer attribute changes over time using Slowly Changing Dimension Type 2.

### Grain

One row per customer version.

### Primary Key

```text
customer_sk
```

### Business Key

```text
customer_id
```

### Schema

| Column               | Description                |
| -------------------- | -------------------------- |
| customer_sk          | Surrogate key              |
| customer_id          | Business key               |
| name                 | Customer name              |
| email                | Customer email             |
| city                 | Customer city              |
| effective_start_date | Version start              |
| effective_end_date   | Version end                |
| is_current           | Current record indicator   |
| created_at           | Warehouse insert timestamp |

### Example

| customer_sk | customer_id | city      | effective_start_date | effective_end_date | is_current |
| ----------- | ----------- | --------- | -------------------- | ------------------ | ---------- |
| 1           | 101         | Boston    | 2024-01-01           | 2024-06-01         | false      |
| 2           | 101         | Cambridge | 2024-06-01           | NULL               | true       |

---

# Gold Layer

## gold_customer_360

Customer-centric analytical model.

### Grain

One row per customer.

### Primary Key

```text
customer_id
```

### Metrics

| Column               | Description               |
| -------------------- | ------------------------- |
| customer_id          | Customer identifier       |
| name                 | Customer name             |
| email                | Customer email            |
| city                 | Customer city             |
| total_orders         | Total completed orders    |
| total_revenue        | Lifetime revenue          |
| average_order_value  | Average order size        |
| last_order_date      | Most recent purchase      |
| total_web_events     | Number of tracked events  |
| last_event_timestamp | Most recent activity      |
| unique_event_types   | Distinct event categories |
| customer_segment     | Revenue-based segment     |

### Customer Segments

| Segment      | Rule            |
| ------------ | --------------- |
| High Value   | Revenue >= 1000 |
| Medium Value | Revenue >= 300  |
| Low Value    | Revenue < 300   |

---

# Modeling Decisions

### Why CDC?

CDC enables incremental processing and avoids full table reloads.

### Why SCD Type 2?

Business users frequently require historical reporting and point-in-time analysis.

### Why Customer 360?

Combining transactional and behavioral data provides a unified customer view for analytics and AI use cases.

### Why Quarantine Tables?

Invalid records are preserved for auditing, debugging, and replay instead of being silently discarded.

### Why Surrogate Keys?

The SCD2 dimension uses surrogate keys to uniquely identify each historical customer version while preserving the original business key.
