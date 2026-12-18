# End-to-End Azure Data Engineering Project

An end-to-end Data Engineering project built using **Azure Data Factory (ADF)** and **Azure Data Lake Storage Gen2**, implementing a Medallion Architecture to ingest, transform, and organize data from multiple sources.

The project demonstrates real-world data engineering workflows, including on-premises data ingestion, REST API ingestion, SQL data ingestion, data transformation, pipeline orchestration, and automated data movement across Bronze, Silver, and Gold layers.

## Project Overview

This project focuses on building a scalable data pipeline using Azure Data Factory to integrate data from multiple sources and process it through a structured Medallion Architecture.

The solution handles:
- On-premises file ingestion.
- REST API data ingestion.
- SQL database ingestion.
- Automated pipeline orchestration.
- Data transformation using ADF Mapping Data Flows.
- Data aggregation, filtering, joining, and ranking.
- Organized storage using Bronze, Silver, and Gold layers.

## Architecture

### Medallion Architecture

The project follows the Medallion Architecture, dividing data processing into three layers:

**1. Bronze Layer – Raw Data**
- Ingests raw data from different sources.
- Stores source data in Azure Data Lake Storage Gen2.
- Maintains the original structure of incoming data.

**2. Silver Layer – Cleaned and Transformed Data**
- Performs data cleaning and transformation.
- Handles column selection and data type conversions.
- Applies filtering and data quality transformations.
- Stores structured and refined datasets.

**3. Gold Layer – Business-Ready Data**
- Performs aggregations and joins.
- Applies ranking and filtering logic.
- Creates analytical datasets.
- Prepares transformed data for reporting and analysis.

## Technology Stack

| Technology | Purpose |
|---|---|
| Azure Data Factory | Data ingestion and pipeline orchestration |
| Azure Data Lake Storage Gen2 | Data storage |
| Azure SQL Database | Relational data source |
| REST API | External data ingestion |
| Mapping Data Flows | Data transformation |
| Self-hosted Integration Runtime | On-premises connectivity |
| GitHub | Source control and project versioning |

## Project Workflows

### 1. On-Premises Data Ingestion

Implemented an ingestion pipeline to transfer files from an on-premises Windows environment to Azure Data Lake Storage Gen2.

Key implementations:
- Configured a Self-hosted Integration Runtime.
- Established connectivity with the local file system.
- Used Get Metadata and ForEach activities for file-level processing.
- Implemented Copy Data activity to move files into the Bronze layer.
- Automated ingestion through pipeline orchestration.

### 2. REST API Data Ingestion

Developed an API ingestion pipeline to retrieve external data and store it in Azure Data Lake Storage Gen2.

Key implementations:
- Configured HTTP linked services.
- Connected to external REST API endpoints.
- Used Web Activity to invoke API requests.
- Used Copy Data Activity to transfer API responses.
- Stored ingested data in the data lake.

### 3. SQL Database Ingestion

Implemented SQL database ingestion to transfer relational data into the Azure Data Lake environment.

Key implementations:
- Configured Azure SQL Database connectivity.
- Created source and destination datasets.
- Used Copy Data activities for data movement.
- Integrated SQL ingestion into the Medallion workflow.

### 4. Silver Layer Processing

Implemented transformation workflows using Azure Data Factory Mapping Data Flows.

Transformations include:
- Select – Select and rename required columns.
- Derived Column – Create and update calculated columns.
- Alter Row – Define row-level operations.
- Cast – Convert columns into appropriate data types.
- Filter – Apply filtering conditions.

### 5. Gold Layer Processing

Developed analytical transformations to prepare business-ready datasets.

Transformations include:
- Join – Combine related datasets.
- Aggregate – Calculate aggregated values.
- Window/Ranking – Apply ranking and analytical operations.
- Filter – Retrieve records based on business conditions.
- Derived Column – Generate additional calculated fields.
- Sink – Write the final transformed datasets into the Gold layer.

### 6. Pipeline Orchestration

Designed multiple pipelines to organize and manage ingestion and transformation workflows.

Implemented pipelines include:
- API_Ingestion
- onPrem_ingestion
- SilverLayer
- GoldLayer
- SQLToDatalake
- Parent Pipeline

The Parent Pipeline helps organize the execution of individual workflows.

## Azure Data Factory Activities

The project uses ADF activities and transformation components, including:

- Copy Data
- Get Metadata
- ForEach
- Web Activity
- Data Flow
- Pipeline orchestration
- Join
- Select
- Derived Column
- Filter
- Aggregate
- Alter Row
- Cast
- Ranking / Window transformations
- Sink

## Repository Structure

```text
Azure-Data-Factory-Project/
│
├── ADF/
│   ├── dataflow/
│   ├── dataset/
│   ├── factory/
│   ├── integrationRuntime/
│   ├── linkedService/
│   ├── pipeline/
│   └── publish_config.json
│
└── README.md
```

## Key Learning Outcomes

Through this project, I gained hands-on experience in:

- Designing end-to-end ETL/ELT pipelines.
- Building ingestion workflows for multiple data sources.
- Working with Azure Data Factory activities.
- Configuring Self-hosted Integration Runtime.
- Implementing Medallion Architecture.
- Transforming data using Mapping Data Flows.
- Managing Azure Data Lake Storage Gen2.
- Orchestrating multiple pipelines.
- Integrating Azure Data Factory with GitHub for source control.

## Future Enhancements

- Integrate Azure Databricks and PySpark for advanced transformations.
- Implement Delta Lake for reliable data storage.
- Add automated data quality checks.
- Implement monitoring, logging, and failure-handling mechanisms.
- Build an end-to-end analytical solution with Power BI.

## Author

**Anjali Patel**

B.Tech – Computer Science and Engineering

GitHub: [Anjal08](https://github.com/Anjal08)

LinkedIn: [Add your LinkedIn profile URL]

---

*This project is developed as a hands-on learning initiative to demonstrate practical Azure Data Engineering skills and real-world data pipeline development.*
