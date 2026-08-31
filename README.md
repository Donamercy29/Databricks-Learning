# Formula 1 Data Engineering Project Using Databricks
## Project Overview

This project demonstrates an end-to-end Data Engineering pipeline for Formula 1 racing data using **Databricks, PySpark, Spark SQL, Delta Lake, and Unity Catalog.**

The project follows the Medallion Architecture, where raw Formula 1 data is progressively processed through three layers:

                 Formula 1 Source Data
                         │
                         ▼
                 ┌───────────────┐
                 │     BRONZE    │
                 │ Raw / Ingested│
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │     SILVER    │
                 │ Cleaned /     │
                 │ Transformed   │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │      GOLD     │
                 │ Business-ready│
                 │ Dimensional   │
                 │ Model         │
                 └───────┬───────┘
                         │
                         ▼
                 ┌───────────────┐
                 │   ANALYTICS   │
                 │ SQL Views &   │
                 │ Reporting     │
                 └───────────────┘

**The objective is to demonstrate practical Data Engineering concepts including:**

Data ingestion
JSON and CSV processing
PySpark DataFrame operations
Data cleansing and standardization
Delta tables
Unity Catalog
Medallion Architecture
Dimension and fact modelling
SQL analytical views
Driver standings
Constructor standings
Reusable configuration and helper functions
Data Engineering project organization using Git and GitHub
Data Architecture

**The project follows the Medallion Architecture implemented using Databricks and Unity Catalog.**

                         SOURCE DATA
                             │
               ┌─────────────┴─────────────┐
               │                           │
             CSV                         JSON
               │                           │
               └─────────────┬─────────────┘
                             ▼
                    ┌─────────────────┐
                    │     BRONZE      │
                    │                 │
                    │ Raw ingestion   │
                    │ Minimal changes │
                    │ Metadata        │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │     SILVER      │
                    │                 │
                    │ Cleaning        │
                    │ Standardization │
                    │ Transformation  │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │      GOLD       │
                    │                 │
                    │ Dimensions      │
                    │ Fact tables     │
                    │ Business logic  │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │    ANALYTICS    │
                    │                 │
                    │ SQL Views       │
                    │ Driver Standings│
                    │ Constructor     │
                    │ Standings       │
                    └─────────────────┘
## Unity Catalog Structure
The project uses **Unity Catalog** to organize Formula 1 data into three layers: **Bronze, Silver, and Gold**.

| Layer | Purpose | Tables |
|---|---|---|
| **Bronze** | Raw ingested data with minimal transformation | `circuits`, `races`, `constructors`, `drivers`, `results`, `sprints` |
| **Silver** | Cleaned, standardized, and transformed data | `circuits`, `races`, `constructors`, `drivers`, `results`, `sprints` |
| **Gold** | Business-ready dimensional and fact tables | `dim_race`, `dim_constructor`, `dim_driver`, `fact_result`, `nationality_region` |

### Catalog and Schemas

**Catalog:** `formula1`

**Schemas:**

- `formula1.bronze`
- `formula1.silver`
- `formula1.gold`

### Data Flow

**Formula 1 Source Files**  
↓  
**Bronze Layer – Raw Data**  
↓  
**Silver Layer – Clean & Standardized Data**  
↓  
**Gold Layer – Business-Ready Data**  
↓  
**SQL Analytics / Reporting**


## Bronze Layer

The Bronze layer is responsible for ingesting source data with minimal transformation.

The ingestion notebooks read CSV and JSON files and create Bronze tables.

### Bronze Layer – Ingestion Notebooks

The Bronze layer contains the notebooks responsible for ingesting the raw Formula 1 data into the Bronze tables in Unity Catalog.

| # | Notebook | Purpose |
|---|---|---|
| 1 | `01.Ingest Circuits File.py` | Ingests circuit data |
| 2 | `02.Ingest Races File.py` | Ingests race data |
| 3 | `03.Ingest Constructors File.py` | Ingests constructor/team data |
| 4 | `04.Ingest Drivers File.py` | Ingests driver data |
| 5 | `05.Ingest Results File.py` | Ingests race result data |
| 6 | `06.Ingest Sprints File.py` | Ingests sprint race data |

**Location:** `notebooks/02_bronze/`

### Bronze Processing

The Bronze layer performs tasks such as:

**Reading CSV files
Reading JSON files
Schema inference / application
Adding ingestion metadata
Writing data into Delta tables
Preserving source information**

The reusable ingestion metadata function is maintained in:

src/common/02.bronze-helpers.py

It adds:

**ingestion_timestamp
source_file**

to the ingested DataFrames.

## Silver Layer

The Silver layer contains cleaned, standardized and transformed data.

The purpose of this layer is to prepare reliable datasets for downstream business modelling.

### Silver Notebooks

The Silver layer contains notebooks responsible for cleaning, standardizing, validating, and transforming the Bronze data.

- `notebooks/03_silver/`
  - `01.Transform Circuits Data.py`
  - `02.Transform Races Data.py`
  - `03.Transform Constructors Data.py`
  - `04.Transform Drivers Data.py`
  - `05.Transform Results Data.py`
  - `06.Transform Sprints Data.py`

The Results transformation also includes alternative implementations for learning and comparison:

05.Transform Results Data (Fully-Chained).py
05.Transform Results Data (Step-by-Step).py
05.Transform Results Data.py
**Silver Processing Includes
Data type standardization
Column selection
Column renaming
Data cleansing
Null handling
Duplicate handling
Filtering
Structuring nested JSON data
Preparing data for dimensional modelling**

## Gold Layer

The Gold layer contains business-ready datasets designed for analysis and reporting.

The project uses a dimensional modelling approach with fact and dimension tables.

### Gold Notebooks

The Gold layer creates business-ready dimensional and fact tables for reporting and analytics.

- `notebooks/04_gold/`
  - `01.Build Races Dimension.py`
  - `02.Build Constructors Dimension.py`
  - `03.Build Drivers Dimension.py`
  - `04.Build Results Fact.py`
  - `91.Build Nationality Region Reference.py`
## Dimensional Model

The Gold layer follows a dimensional data model designed for Formula 1 race
analytics.

### Gold Layer Tables

| Table | Type | Purpose |
|---|---|---|
| `dim_race` | Dimension | Stores race, circuit, season, date and location information |
| `dim_driver` | Dimension | Stores Formula 1 driver details and nationality |
| `dim_constructor` | Dimension | Stores constructor/team information |
| `fact_results` | Fact | Stores driver race results, positions, points and performance metrics |
| `nationality_region_reference` | Reference | Maps driver nationalities to geographical regions |

### Model Relationships

The central fact table is `fact_results`. It connects race results with
the corresponding race, driver and constructor dimensions.

```text
                    ┌─────────────────┐
                    │    dim_race     │
                    │   Race Details  │
                    └────────┬────────┘
                             │
                             │ race_id
                             ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────────┐
│   dim_driver    │───▶│   fact_results  │◀───│  dim_constructor    │
│ Driver Details  │    │  Race Results   │    │   Team Details      │
└─────────────────┘    └────────┬────────┘    └─────────────────────┘
        │                       │
        │ nationality           │
        ▼                       │
┌───────────────────────────────┐
│ nationality_region_reference  │
│      Nationality → Region     │
└───────────────────────────────┘


### Analytics Notebooks

The Analytics layer creates SQL views for Formula 1 reporting and analysis.

- `notebooks/05_analytics/`
  - `01.Build Driver Standings View.sql`
  - `02.Build Constructor Standings View.sql`
Driver Standings

The Driver Standings view is used to analyze driver performance and points accumulated across races.

Constructor Standings

The Constructor Standings view is used to analyze team/constructor performance and championship points.

## Technologies Used
Technology	Purpose
Azure Databricks	Data Engineering platform
PySpark	Data ingestion and transformation
Spark SQL	Analytical queries and views
Delta Lake	Reliable table storage
Unity Catalog	Data governance and organization
Python	Data processing
SQL	Data transformation and analytics
Git	Version control
GitHub	Source code repository

## Key Data Engineering Concepts Demonstrated

This project demonstrates the following concepts:

Data Ingestion
CSV ingestion
JSON ingestion
Spark DataFrame Reader API
Nested JSON processing
Source metadata
Ingestion timestamp
PySpark
DataFrames
Select
Filter
WithColumn
Drop
Rename
Join
GroupBy
Aggregation
Window functions
Data type conversion
Data Transformation
Data cleaning
Standardization
Duplicate handling
Null handling
Column transformations
Nested data processing
Delta Lake
Delta tables
Read and write operations
Table-based data processing
Reliable data storage
Data Modelling
Fact tables
Dimension tables
Star-schema concepts
Reference tables
SQL Analytics
SQL views
Joins
Aggregations
Window functions
Ranking
Driver standings
Constructor standings
Data Governance
Unity Catalog
Catalog
Schema
Volume
Organized data layers

## 📁 Project Structure

The repository is organized into separate folders for source data, Databricks notebooks, screenshots, and reusable configuration/helper scripts.

```text
DE-Project---Formula1/
│
├── 📂 data/
│   └── 📂 sample/
│       ├── circuits_sample.csv
│       ├── constructors_sample.json
│       ├── drivers_sample.json
│       ├── races_sample.csv
│       ├── results_sample.json
│       └── sprints_sample.json
│
├── 📂 notebooks/
│   │
│   ├── 📂 01_setup/
│   │   ├── 01.Setup Project Environment.sql
│   │   └── 02.Setup Batch Events.sql
│   │
│   ├── 📂 02_bronze/
│   │   ├── 01.Ingest Circuits File.py
│   │   ├── 02.Ingest Races File.py
│   │   ├── 03.Ingest Constructors File.py
│   │   ├── 04.Ingest Drivers File.py
│   │   ├── 05.Ingest Results File.py
│   │   └── 06.Ingest Sprints File.py
│   │
│   ├── 📂 03_silver/
│   │   ├── 01.Transform Circuits Data.py
│   │   ├── 02.Transform Races Data.py
│   │   ├── 03.Transform Constructors Data.py
│   │   ├── 04.Transform Drivers Data.py
│   │   ├── 05.Transform Results Data.py
│   │   └── 06.Transform Sprints Data.py
│   │
│   ├── 📂 04_gold/
│   │   ├── 01.Build Races Dimension.py
│   │   ├── 02.Build Constructors Dimension.py
│   │   ├── 03.Build Drivers Dimension.py
│   │   ├── 04.Build Results Fact.py
│   │   └── 91.Build Nationality Region Reference.py
│   │
│   └── 📂 05_analytics/
│       ├── 01.Build Driver Standings View.sql
│       └── 02.Build Constructor Standings View.sql
│
├── 📂 Screenshots/
│   ├── 📂 01-Setup/
│   │   ├── 01-workspace.png
│   │   ├── 02-unity-catalog.png
│   │   ├── 03-catalog-schema.png
│   │   └── 04-volume.png
│   │
│   ├── 📂 02-Bronze/
│   │   ├── 01-source-data.png
│   │   ├── 02-ingestion-notebook.png
│   │   ├── 03-bronze-table.png
│   │   └── 04-bronze-data.png
│   │
│   ├── 📂 03-Silver/
│   │   ├── 01-transformation.png
│   │   ├── 02-data-cleaning.png
│   │   ├── 03-silver-table.png
│   │   └── 04-silver-data.png
│   │
│   ├── 📂 04-Gold/
│   │   ├── 01-fact-dimension.png
│   │   ├── 02-gold-transformation.png
│   │   ├── 03-gold-table.png
│   │   └── 04-gold-data.png
│   │
│   └── 📂 05-Analytics/
│       ├── 01-sql-analysis.png
│       └── 02-results.png
│
├── 📂 src/
│   └── 📂 common/
│       ├── 01.environment-config.py
│       └── 02.bronze-helpers.py
│
└── 📄 .gitignore
```

###  Folder Description

| Folder                    | Purpose                                                                                        |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| `data/sample/`            | Contains small sample Formula 1 CSV and JSON datasets used for demonstration and testing.      |
| `notebooks/01_setup/`     | Contains project environment and batch-event setup SQL scripts.                                |
| `notebooks/02_bronze/`    | Contains notebooks for ingesting raw Formula 1 data into the Bronze layer.                     |
| `notebooks/03_silver/`    | Contains notebooks for cleaning, transforming, and standardizing Bronze data.                  |
| `notebooks/04_gold/`      | Contains notebooks for creating dimensional and fact tables for analytics.                     |
| `notebooks/05_analytics/` | Contains SQL views for driver and constructor standings analysis.                              |
| `Screenshots/`            | Contains screenshots documenting the implementation of each project stage in Azure Databricks. |
| `src/common/`             | Contains reusable environment configuration and Bronze-layer helper scripts.                   |
| `.gitignore`              | Specifies files and folders that should not be tracked by Git.                                 |

## End-to-End Workflow

The complete project workflow is:

        Formula 1 Source Files
             │
             │ CSV / JSON
             ▼
       ┌───────────────┐
       │    BRONZE     │
       │   Ingestion   │
       └───────┬───────┘
               │
               ▼
       ┌───────────────┐
       │    SILVER     │
       │ Clean &       │
       │ Transform     │
       └───────┬───────┘
               │
               ▼
       ┌───────────────┐
       │     GOLD      │
       │ Fact &        │
       │ Dimensions    │
       └───────┬───────┘
               │
               ▼
       ┌───────────────┐
       │   ANALYTICS   │
       │ SQL Views     │
       └───────┬───────┘
               │
               ▼
      Driver / Constructor
          Analysis
