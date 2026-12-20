# SkyPoints — Data Engineering Assessment

## Project Overview

SkyPoints is a data engineering solution designed to process airline loyalty program member information and redemption transactions from multiple source systems.

The solution implements an end-to-end data pipeline using Databricks, PySpark, Spark SQL and Delta Lake, following the Medallion Architecture.

The project focuses on data standardization, data quality, incremental processing, country-specific data distribution and nested JSON transformation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Development and execution environment |
| Python | Pipeline development |
| PySpark | Distributed data processing and transformations |
| Spark SQL | DDL, validation and analytical queries |
| Delta Lake | Storage, ACID transactions and MERGE operations |
| Unity Catalog | Catalog, schema and table management |
| GitHub | Version control |

## Business Requirements

- Ingest historical member data from multiple countries.
- Process daily pipe-delimited member feeds.
- Standardize heterogeneous source schemas and date formats.
- Validate mandatory fields and member identities.
- Calculate member age and identify stale members.
- Maintain country-specific member tables.
- Implement incremental updates using the latest-record-wins approach.
- Handle member migration between countries.
- Flatten nested JSON redemption transactions.
- Enrich redemption transactions with member information.
- Support idempotent batch reprocessing.

## Solution Architecture

```mermaid
flowchart TD
    A[Historical Country CSV Files] --> D[Bronze Raw Members]
    B[Daily Pipe-Delimited Files] --> D
    C[Nested Redemption JSON] --> E[Bronze Raw Redemptions]

    D --> F[Silver Member Staging]
    F --> G[Silver Member Master]
    F --> Q[Quarantine]

    G --> H[Gold India]
    G --> I[Gold USA]
    G --> J[Gold Australia]
    G --> K[Gold Canada]
    G --> L[Gold Philippines]

    E --> M[JSON Parsing and Flattening]
    M --> N[Silver Redemptions]
    M --> Q

    N --> O[Member Redemption Enrichment]
    G --> O
    O --> P[Gold Member Redemptions View]
```

## Data Architecture

### Bronze Layer

The Bronze layer preserves incoming source records with ingestion metadata.

Supported source formats:

- CSV files
- Pipe-delimited flat files
- Nested JSON files

Metadata includes source file, source system, batch identifier, feed date and ingestion timestamp.

### Silver Layer

The Silver layer performs:

- Schema standardization
- Date parsing
- Member identity generation
- Mandatory field validation
- Duplicate detection
- Age calculation
- Stale member identification
- Incremental member updates
- Nested JSON parsing and flattening

Invalid records are stored in a dedicated quarantine table along with their rejection reasons.

### Gold Layer

The Gold layer provides country-specific member tables and an enriched redemption view for downstream consumption.

Country tables are synchronized using the latest member master records.

## Data Model

| Layer | Table | Description |
|---|---|---|
| Bronze | raw_members | Raw historical and daily member records |
| Bronze | raw_redemptions | Raw redemption JSON records |
| Silver | member_staging | Standardized and validated member records |
| Silver | member_master | Latest member profile per member key |
| Silver | redemptions | Flattened redemption transactions |
| Gold | table_india | Members belonging to India |
| Gold | table_usa | Members belonging to USA |
| Gold | table_australia | Members belonging to Australia |
| Gold | table_canada | Members belonging to Canada |
| Gold | table_philippines | Members belonging to Philippines |
| Gold | member_redemptions | Enriched redemption view |
| Quarantine | rejected_records | Invalid records and rejection reasons |

All tables are maintained under the `skypoints` catalog.

## Member Identity Management

Historical source files contain overlapping member IDs across different countries.

To prevent incorrect member matching, a composite member key is generated using the source system and member ID.

Examples:

```text
LEGACY_IND:1
LEGACY_USA:1
LEGACY_AUS:1
GLOBAL:223458
```

The global member key remains unchanged when a member migrates between countries.

## Incremental Processing

Delta Lake MERGE operations are used to maintain the latest member profile.

| Incoming Record Scenario
