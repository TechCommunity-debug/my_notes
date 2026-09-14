# Data

- Comnpanies have more data that in database.

```
PostgreSQL
        │
        ├── Users
        ├── Orders
        └── Payments

Application logs
        │
        ├── Login events
        ├── API requests
        └── Errors

External APIs
        │
        ├── Currency rates
        ├── Weather
        └── Marketing data

CSV / Excel files
        │
        └── Business data
```

The company wants to combine all of this and answer questions such as:

- What was our revenue last quarter?
- Which customers are most valuable?
- Which product category is growing?
- What is the conversion rate?
- What will sales look like next month?

<br>

# Data Engineering

- Building systems that collect, transform (clean), store, and deliver (prepare) data for analysis.

```
PostgreSQL
    │
    │ extract
    ▼
Data Pipeline
    │
    │ transform
    ▼
Clean Data
    │
    │ store
    ▼
Data Lake / Warehouse
    │
    │ consume
    ▼
Power BI / Data Science
```

# Data Science

- Extract insights & build predictive models.

> [!Tip]
> Data Engineer:
>
> "I'll build a pipeline that collects orders, clicks, payments, and customer data, cleans it, and makes it available in the data warehouse."
>
> Data Scientist:
>
> "I'll use that data to predict which customers are likely to stop buying and determine what factors drive churn."

---

<br>

## A Data Engineer worries about things like:

- Where does data come from?
- How do we ingest it?
- How often?
- How do we clean it?
- How do we handle bad records?
- How do we handle duplicates?
- Where do we store it?
- How do we process millions/billions of rows?
- How do we make pipelines reliable?
- How do we monitor failures?
- How do we make data available to analysts?

<br>

# OLTP and OLAP

### They are ways of `using/designing database systems` for different purposes.

# OLTP vs OLAP

| Feature                | OLTP — Online **Transaction** Processing                                                                              | OLAP — Online **Analytical** Processing                                        |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Example**            | User orders a book from a website, and the book quantity in the database is reduced by 1.                             | Which type of book was sold the most last year?                                |
| **Data**               | Current / operational data, e.g. current stock of books.                                                              | Historical data, e.g. book sales from last year.                               |
| **Data Structure**     | Usually **normalized** — data is stored across multiple related tables such as `orders`, `order_items`, `books`, etc. | Usually uses **Star Schema** or **Snowflake Schema**, organized for analytics. |
| **Queries**            | Simple queries.                                                                                                       | Complex queries involving joins, aggregations, filtering, etc.                 |
| **Users**              | Customers, managers, employees, and applications.                                                                     | Data analysts, executives, and decision-makers.                                |
| **Response Time**      | Requires very fast response times.                                                                                    | Can tolerate comparatively longer response times.                              |
| **Data Updates**       | Data is updated in **real time** as transactions occur.                                                               | Data is usually refreshed **periodically** or through batch/ETL processes.     |
| **Primary Purpose**    | Handle day-to-day business transactions.                                                                              | Analyze data and support business decision-making.                             |
| **Typical Operations** | `INSERT`, `UPDATE`, `DELETE`                                                                                          | Mostly `SELECT`, aggregations, and analytical queries                          |
| **Examples**           | MySQL, Oracle, PostgreSQL, SQL Server, IBM Db2                                                                        | Snowflake, BigQuery, Amazon Redshift, Databricks                               |
| **Common Tools**       | Applications and business systems that perform transactions.                                                          | Tableau, Power BI, SAP                                                         |

```
Software Engineering                  Data Engineering
        │                                    │
        ↓                                    ↓
Build applications                   Move/process/analyze data
        │                                    │
        ↓                                    ↓
     OLTP DB ───────────────→       OLAP / Data Warehouse
   (PostgreSQL)                       (BigQuery/Snowflake)
        │                                    │
        │          ETL / ELT                 │
        └────────────────────────────────────┘
```

---

<br>

# Core conepts

## Data Source

- Where the data comes from.
- Ex: Excel file, database, website, API, logs.

## Data Ingestion

- Bringing data from sources into your system.
- Ex: Taking customer data from an Excel file and sending it to your data platform.

## Data Extraction

- Taking the required data from the source.
- Ex: Getting only customer name and email from a database.

## Data Loading

- Putting the extracted data into the destination/storage.
- Ex: Saving customer data into a data warehouse.

<br>

> Example
>
> Source → Excel.
>
> Extraction → Read data from Excel.
>
> Ingestion → Bring data from the source into the data pipeline/system.
>
> Loading → Write/store that data into the target database/warehouse.

---

<br>

## ETL (Extract, Transform, Load)

```
Customer Database
       ↓
    EXTRACT (Get data from different sources.)
       ↓
Raw customer data
       ↓
   TRANSFORM (Clean, filter, join, or modify the data.)
       ↓
Cleaned customer data
       ↓
     LOAD (Put the transformed data into a target system such as a data warehouse.)
       ↓
Data Warehouse
```

During Transform, you might:

- Convert pune → Pune.
- Handle missing ages.
- Remove duplicate customers.
- Convert data types.
- Join customer data with order data.

Buy ingredients → Clean/cut/cook → Put the finished food on the plate.

## ELT (Extract, Load, Transform)

- Instead of transforming the data before loading it, you first load the raw data into a powerful storage/warehouse system and transform it there.
- Buy ingredients → Put them in the kitchen → Cook them when needed.

```
Source
  ↓
EXTRACT
  ↓
Raw data
  ↓
LOAD
  ↓
Data Warehouse / Data Lake
  ↓
TRANSFORM
  ↓
Clean/processed data
```

| Feature             | ETL                                          | ELT                                    |
| ------------------- | -------------------------------------------- | -------------------------------------- |
| Full form           | Extract, Transform, Load                     | Extract, Load, Transform               |
| Transformation      | Before loading                               | After loading                          |
| Raw data stored?    | Usually not in target                        | Usually yes                            |
| Processing location | ETL tool/server                              | Data warehouse/lake                    |
| Best suited for     | Traditional systems                          | Modern cloud data platforms            |
| Flexibility         | Lower                                        | Higher                                 |
| Data loading        | Processed data                               | Raw data first                         |
| Example tools       | Informatica, Talend, Apache Nifi (ETL tools) | dbt, Snowflake, BigQuery, AWS Redshift |
| Best for            | Structured, On premises data warehouses      | Cloud based analytocs & big data       |
| Common today        | Still widely used                            | Very common in modern data engineering |
| Use cases           | Banking, Healthcare                          | IOT, Social media.                     |

## Data Transformation

- Taking raw data and converting it into a meaningful format.
- The T stage of ETL and ELT.
- It does:
  - Clean
  - Filter
  - Join
  - Convert
  - Remove duplicates
  - Aggregate
  - Standardize.

## Data Pipeline

- An automated set of tools and processes that moves raw data from one or more sources, transforms it into a usable format, and delivers it to a destination like a data warehouse or analytics platform.
- A system that automatically moves and processes data from Source → Destination.

```
Database
   ↓
Extract data
   ↓
Clean data
   ↓
Transform data
   ↓
Data Warehouse
   ↓
Dashboard
```

## Data Workflow

- A workflow is broader.
- It describes a collection of tasks and the logic connecting them.
- It is a structured, repeatable sequence of steps used to collect, process, clean, analyze, and deliver data from source systems to end users or applications.

```
Start
  ↓
Extract sales data
  ↓
Was extraction successful?
  ├── No → Retry
  │          ↓
  │       Failed again?
  │          ↓
  │       Alert engineer
  │
  └── Yes
       ↓
    Transform data
       ↓
    Load warehouse
       ↓
    Refresh dashboard
       ↓
    Send email
       ↓
      Done
```

## Data Orchestration

| Aspect               | Data Pipeline                                       | Data Workflow                                                     | Orchestration                                   |
| -------------------- | --------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------- |
|                      | `high level data flow`                              | `broader data flow` (entire sequence of activities and decisions) | `coordinating and controlling tasks`.           |
| Simple meaning       | Moves and transforms data through a series of steps | Describes the overall sequence of tasks                           | Coordinates and controls the execution of tasks |
| Main question        | How does data move/process?                         | What needs to happen?                                             | When and how should it happen?                  |
| Primary focus        | Data movement & transformation                      | Overall process                                                   | Coordination & execution                        |
| Example              | Extract → Transform → Load                          | Extract → Validate → Transform → Load → Notify                    | Schedule → Run → Retry → Monitor → Alert        |
| Scope                | Usually narrower                                    | Broader                                                           | Can control pipelines and workflows             |
| Deals with data?     | Yes, primarily                                      | Usually                                                           | Not necessarily                                 |
| Scheduling           | Not necessarily                                     | May define when things happen                                     | Yes                                             |
| Dependencies         | Often sequential                                    | Defines dependencies                                              | Manages dependencies                            |
| Retries              | May be implemented                                  | Can specify retry behavior                                        | Executes/manages retries                        |
| Error handling       | Data/process errors                                 | Business/process-level errors                                     | Coordinates failure handling                    |
| Monitoring           | May have pipeline monitoring                        | May track workflow status                                         | Typically provides/coordinates monitoring       |
| Notifications        | Optional                                            | Can be part of workflow                                           | Can trigger alerts/notifications                |
| Branching/conditions | Sometimes                                           | Common                                                            | Executes conditional paths                      |
| Human approval       | Rare                                                | Possible                                                          | Can coordinate approval steps                   |
| Example tools        | Spark, dbt, SQL, ETL tools                          | Airflow DAGs, Dagster jobs, Prefect flows                         | Airflow, Dagster, Prefect, Step Functions       |
| Analogy              | Conveyor belt                                       | Recipe/process                                                    | Conductor/manager                               |

```
                 DATA WORKFLOW
        ┌──────────────────────────────┐
        │                              │
        |  ┌──────────┐                |
        │  |Extract   |                │
        │  |   ↓      |    Data        │
        │  |Transform |   Pipeline     │
        │  |   ↓      |                │
        │  |Load      |                │
        |  └──────────┘                |
        │     ↓                        │
        │  Validate                    │
        │     ↓                        │
        │  Refresh dashboard           │
        │     ↓                        │
        │  Send notification           │
        │                              │
        └──────────────────────────────┘
                    ↑
                    │
              ORCHESTRATOR
         controls/co-ordinates it
```

The orchestrator might determine:

- When should the job start?
- Has the previous job finished?
- Can task B start?
- Did task A fail?
- Should we retry?
- Should we run task C only if A and B succeed?
- Should we alert someone?
- Should we run another workflow afterward?

<br>

## Batch Processing

- Collecting data for a period of time and processing all of it together as a group (a “batch”), instead of processing every piece of data immediately when it arrives.
- (Opposite: Real-Time Processing).

## Streaming

- Data is processed continuously rather than in large batches.

```
Item → Item → Item → Item → Item → Item
 ↓      ↓      ↓      ↓      ↓      ↓
Process each item as it arrives
```

<br>

## Data Quality

- Data quality means how correct, complete, consistent, reliable, and useful your data is for the purpose you're using it for.

```
         Source Database
                ↓
              Extract
                ↓
         Raw Data Storage
                ↓
          ***Data Quality***
             Checks
                ↓
            Transform
                ↓
        Data Warehouse
                ↓
           Dashboard

```

A data engineer might check:

- Are there NULL values?
- Are there duplicates?
- Are values valid?
- Are dates correct?
- Are records missing?
- Is the data fresh?

<br>

## Data Lineage

- Data lineage is the process to track where data came from, what happened to it along the way, and where it eventually went.
- It helps to debug the flow upside or downside in workflow.
- Ex: If you want to remove a database column then you can check its lineage (track) if it is used anywhere in workflow.
- Or "Exactly where did the dashboard's revenue number come from?"
- Lineage is the map/history showing where the data came from and where it went.

---

<br>

# Storage architecture terms

```
Database
   ↓
Data Warehouse
   ↓
Data Lake
   ↓
Lakehouse
```

## Database

- A database is a system used to store, organize, and retrieve data efficiently.

## Data Warehouse

- A data warehouse is a central storage system designed to gather, organize, and analyze large amounts of data from many different places.
- Data warehousing is the process of collecting, integrating, storing and managing data from multiple sources in a central repository.

🏞️ Data Lake = store raw data.

🏢 Data Warehouse = store processed/structured data for analysis.

## Data Lake

- A data lake is a centralized storage (repository) that holds vast amounts of data in its `raw, native format` until it is needed.
- A `data lake` is designed to store large volumes and many types of data, including unstructured and semi-structured data.
- On the other hand, a `database` is usually structured and organized for applications to efficiently read/write specific data.

```
                 DATA SOURCES
                      ↓
        +-------------+-------------+
        |             |             |
      MySQL          API          Logs
        |             |             |
        +-------------+-------------+
                      ↓
                 DATA LAKE
                      ↓
          Raw / Original Data

```

It might store:

- CSV files
- JSON files
- Images
- Videos
- Application logs
- Database data
- Sensor data
- Customer data.

## Lakehouse

- Data Lakehouse is a modern data system that combines the low-cost, flexible storage of a data lake with the reliable structure and governance of a data warehouse.
- Instead of keeping raw data in a Data Lake and processed/structured data separately in a Data Warehouse, a Lakehouse can store and manage both raw and processed data in one unified architecture.

```
Data Lake       +       Data Warehouse
   🏞️                       🏢
   ↓                         ↓
Raw + flexible        Structured + analytics
          \             /
           \           /
            ↓         ↓
            LAKEHOUSE
```

<br>

## Data Mart

- A Data Mart is a smaller, focused part of a Data Warehouse designed for a specific business team or purpose.

> Data Warehouse = Big supermarket 🏢
>
> Data Mart = One specific section of that supermarket 🛒

<br>

## Data mining

- Data mining means analyzing large amounts of data to discover useful patterns, relationships, trends, or insights that aren't immediately obvious.
- Digging through a huge amount of data to find something valuable. ⛏️

<br>

## Object Storage

- Object Storage is a way of `storing data as individual objects`, usually inside a large storage system called a bucket.

```
Object
├── Data       → actual file/content
├── Metadata   → information about the file
└── Object ID  → unique identifier
```

---

<br>

# Data format and storage terms

## CSV (Comma-Separated Values)

- It's a simple text file format used to store tabular data, similar to a spreadsheet.

```
id,name,age,city
101,Rahul,25,Pune
102,Priya,30,Mumbai
103,Amit,28,Delhi
```

<br>

## JSON (JSON stands for JavaScript Object Notation)

- It is a text-based format used to store and exchange structured data, especially between applications and APIs.

```
{
  "id": 101,
  "name": "John",
  "age": 25,
  "city": "Pune"
}

```

<br>

## Parquet ⭐

- Apache Parquet is a columnar file format designed for storing and processing large amounts of data efficiently.
- Parquet stores data column-by-column in a compressed, structured binary format.

it organizes the values by column:

```
id:
1
2
3
4

name:
Rahul
Priya
Amit
John

age:
25
30
28
35

city:
Pune
Mumbai
Delhi
Chennai

salary:
50000
70000
60000
90000
```

Why Is Columnar Storage Useful?

- Let's say you have a table with 100 columns, but you want to only query only want 1 column.
- Commonly used in data lakes.

Parquet is stored in a binary representation optimized for computers.

- If you open it in a normal text editor, you won't see a nice table.
- Parquet is designed for efficient machine processing, not for humans to read directly.

### One of Parquet's biggest advantages is `compression`.

> [!IMPORTANT]
> Parquet Is Not a Database. It is a `file format`.

```
Raw Data
   ↓
Spark
   ↓
Transformation
   ↓
Parquet
   ↓
Data Lake / Lakehouse
```

<br>

## Delta Lake ⭐⭐⭐

- Delta Lake is the optimized storage layer that provides the foundation for tables in a lakehouse on Databricks.
- Delta Lake is a storage layer that adds database-like features and reliability to data stored in a data lake.

Files are great for storing huge amounts of data, but managing data purely as files can create problems.

- What if a job fails halfway through updating data?
- What if two processes modify the same data?
- How do you know which version of the data is correct?
- What if you accidentally overwrite good data?
- How do you update or delete individual records efficiently?

Delta Lake helps solve these problems.

```
                 LAKEHOUSE
                     ↓
             Object Storage
                     ↓
                Delta Lake
                     ↓
             Data Tables
```

### The Most Important Feature: `ACID Transactions`.

### Another Important Feature: `Time Travel`.

You can access previous versions of the table.

```
Data Lake (A place/architecture for storing large amounts of data.)
   ↓
"Store lots of data"
```

```
Delta Lake (A storage layer that adds reliability, transactions, versioning, and table-management capabilities to data stored in a data lake.)
   ↓
"Make that stored data behave more like reliable tables"
```

---

<br>

# Data processing terms

## DataFrame

- DataFrame is a two-dimensional, tabular data structure that organizes data into rows and columns.

```
Database Table             DataFrame
──────────────             ─────────
Rows                       Rows
Columns                    Columns
Stored in database         Usually exists in memory/distributed processing
SQL                        Python/Spark operations
```

- A DataFrame is not a database. It's a data structure that programs use to work with tabular data.

```python
import pandas as pd

df = pd.read_csv("customers.csv")

df[df["age"] > 25]
```

## Spark ⭐⭐⭐

- Apache Spark is a distributed computing engine that allows data engineers to process and transform large datasets across multiple computers efficiently.

- Spark helps you process data that is too large or too slow to handle efficiently on a single computer.
- Instead of one computer doing all the work, Spark can divide the work across multiple computers:

```
                 1 TB Data
                     ↓
              Apache Spark
                     ↓
        ┌────────┬────────┬────────┐
        ↓        ↓        ↓        ↓
     Machine  Machine  Machine  Machine
       250GB     250GB    250GB    250GB
        ↓        ↓        ↓        ↓
        └────────┴────────┴────────┘
                     ↓
                  Result
```

- This is called `distributed processing`.

A data engineer can use Spark to:

- Read huge datasets
- Clean data
- Filter data
- Join datasets
- Aggregate data
- Transform data
- Process batch data
- Process streaming data
- Write processed data to a data lake/lakehouse/warehouse.

<br>

## PySpark ⭐⭐⭐

- PySpark is the Python interface for Apache Spark.
- PySpark is the Python API for Apache Spark that allows you to perform large-scale, distributed data processing using Python.

```
Apache Spark
     ↓
The actual distributed processing engine
```

```
PySpark
     ↓
Python API used to interact with Spark
```

> Spark = the engine 🚗
>
> PySpark = Python controls for that engine 🎮

<br>

## Distributed Processing

- Distributed processing means splitting a large task into smaller pieces and processing those pieces across multiple computers at the same time.

```
                 1 TB Data
                     ↓
              Apache Spark
                     ↓
        ┌────────┬────────┬────────┐
        ↓        ↓        ↓        ↓
     Machine  Machine  Machine  Machine
       250GB     250GB    250GB    250GB
        ↓        ↓        ↓        ↓
        └────────┴────────┴────────┘
                     ↓
                   Result
```

## Transformation

- Data transformation means changing data from its original form into a format that is more useful, clean, or suitable for analysis.

```
raw data:
name       age    city
" Rahul "  "25"   "pune"
```

```
After transformation:
name   age   city
Rahul  25    Pune
```

## Aggregation

- Aggregation means combining multiple data records to produce a summarized result.

```
id | customer | amount
---|----------|-------
1  | A        | 100
2  | A        | 200
3  | B        | 300
4  | B        | 150
```

```
You can aggregate the data by customer:
customer | total_amount
---------|-------------
A        | 300
B        | 450
```

---

<br>

# Data architecture terms

## Bronze / Silver / Gold ⭐⭐⭐

`Medallion Architecture`:

- 🥉 Bronze = Raw

```
Raw Orders
├── order_id
├── customer_id
├── amount
├── timestamp
└── ...
```

- 🥈 Silver = Cleaned & transformed

```
Clean Orders
├── Valid order IDs
├── Correct data types
├── Duplicates removed
├── Valid amounts
└── Standardized values
```

- 🥇 Gold = Business-ready

```
Daily Sales
Customer Revenue
Product Performance
Monthly Revenue
```

## Raw Data

- Raw data is data in its original form, directly from the source, with little or no processing.

## Cleansed Data

- Cleansed data is raw data that has been cleaned and corrected.

## Curated Data

- It is organized, transformed, combined, and prepared for a specific business or analytical purpose.

---

<br>

# Data modeling terms

## Schema

## Normalization

## Denormalization

## Dimensional Modeling ⭐⭐⭐

## Fact Table ⭐⭐⭐

## Dimension Table ⭐⭐⭐

## Star Schema ⭐⭐⭐

## Grain ⭐⭐⭐

---

<br>

# Incremental and historical data concepts

## Full Load

## Incremental Load ⭐⭐⭐

## CDC — Change Data Capture ⭐⭐⭐

## Watermark

## SCD — Slowly Changing Dimension ⭐⭐⭐

---

<br>

# Reliability / production terms

## Idempotency ⭐⭐⭐

## Retry

## Failure Handling

## Monitoring

## Alerting

---

<br>

# Performance terms

## Partitioning ⭐⭐⭐

## Index

## Query Optimization

## Data Skew

---

<br>

# Governance / enterprise terms (less important)

## Data Governance

## Data Security

## Data Catalog

## Metadata

## Data Lineage ⭐⭐

```

```
