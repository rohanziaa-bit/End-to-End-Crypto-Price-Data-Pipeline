# Cryptocurrency End-to-End Data Engineering Pipeline

An automated cryptocurrency market data pipeline built using Python, Apache Airflow, Amazon S3, Snowflake, Snowpipe, dbt, and Power BI.

This project focuses on collecting cryptocurrency market data from CoinGecko, processing it with Python, storing it in Parquet format, and loading it into Snowflake through Snowpipe. dbt is used to transform the data, while Power BI provides a dashboard to explore cryptocurrency market trends.

The main goal was to build a complete data engineering workflow and understand how different technologies work together in a modern data pipeline.

## Project Architecture

![Cryptocurrency Data Engineering Architecture](architecture.png)

**Pipeline Flow:**

CoinGecko API → Python → Apache Airflow → Parquet → Amazon S3 → Snowflake Snowpipe → Snowflake → dbt → Power BI

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data extraction and processing |
| CoinGecko Demo API | Cryptocurrency market data source |
| Apache Airflow | Pipeline orchestration |
| Docker Compose | Running the Airflow environment |
| PostgreSQL | Airflow metadata database |
| Pandas | Data processing |
| PyArrow | Parquet file handling |
| Amazon S3 | Cloud data storage |
| AWS IAM | Access permissions |
| Snowflake | Cloud data warehouse |
| Snowpipe | Automated data ingestion |
| dbt Core | Data transformation |
| SQL | Data modeling and transformation |
| Power BI | Data visualization |

## 1. Data Source – CoinGecko API

The pipeline uses the CoinGecko Demo API to collect cryptocurrency market information.

Cryptocurrencies included:

- Bitcoin (BTC)
- Ethereum (ETH)
- Solana (SOL)

Data fields collected include:

- Coin ID
- Coin Name
- Symbol
- Current Price
- Market Capitalization
- Total Volume
- 24-Hour High
- 24-Hour Low
- 24-Hour Price Change Percentage
- Last Updated Timestamp

The API key is configured through an environment variable rather than being hardcoded in the source code.

## 2. Data Pipeline Orchestration – Apache Airflow

Apache Airflow is used to schedule and manage the pipeline.

The project runs using Docker Compose with Airflow LocalExecutor.

**DAG:** `crypto_etl_pipeline`

**Schedule:** Every 15 minutes

The DAG uses the TaskFlow API and contains three main tasks:

1. `extract()` – Fetches cryptocurrency market data from CoinGecko.
2. `transform()` – Processes the API response and prepares the dataset.
3. `load()` – Uploads the processed Parquet file to Amazon S3.

Additional Airflow configurations include:

- `catchup=False`
- `max_active_runs=1`
- Retry configuration with 2 attempts
- Retry delay of 2 minutes

PostgreSQL is used as the Airflow metadata database.

## 3. Data Processing – Python and Parquet

Python handles the data processing before uploading it to cloud storage.

The processing workflow includes:

- Extracting API responses.
- Selecting required cryptocurrency fields.
- Structuring the data using Pandas.
- Handling timestamps.
- Adding an `ingested_at` timestamp.
- Converting the processed data into Parquet format.

Parquet was selected as the storage format for its efficient columnar data representation.

## 4. Cloud Storage – Amazon S3

Amazon S3 acts as the cloud storage layer for the processed cryptocurrency data.

**Bucket:** `coin-ai-bucket`

**AWS Region:** `eu-north-1`

The files are organized using date and hour partitions.

```text
coin-ai-bucket/
└── raw/
    └── coingecko/
        ├── dt=2026-11-23/
        │   ├── hour=14/
        │   │   └── prices_140001.parquet
        │   └── hour=15/
        │       └── prices_155602.parquet
        └── ...
```

Each execution generates a timestamped Parquet file and uploads it to the appropriate S3 partition.

## 5. Automated Data Ingestion – Snowflake Snowpipe

One of the important parts of this project is the integration between Amazon S3 and Snowflake using Snowpipe.

Instead of relying only on manually executed loading commands, Snowpipe is configured to ingest new data files from the configured S3 location.

**Snowflake Configuration:**

| Component | Name |
|---|---|
| Database | `CRYPTO_DB` |
| Schema | `RAW` |
| Target Table | `CRYPTO_PRICES` |
| Storage Integration | `CRYPTO_S3_INTEGRATION` |
| External Stage | `CRYPTO_S3_STAGE` |
| File Format | `CRYPTO_PARQUET` |
| Snowpipe | `CRYPTO_PIPE` |
| Warehouse | `CRYPTO_WH` |

### Snowpipe Ingestion Flow

```text
Amazon S3
    |
    v
Snowflake Storage Integration
    |
    v
External Stage
    |
    v
Parquet File Format
    |
    v
Snowpipe
    |
    v
COPY INTO CRYPTO_PRICES
    |
    v
Snowflake RAW Table
```

This integration helps automate the movement of cryptocurrency data from cloud storage into Snowflake.

## 6. Data Transformation – dbt Core

After ingestion into Snowflake, dbt Core is used for SQL-based data transformation.

**dbt Project:** `crypto_intelligent_platform`

The project follows a medallion-style data organization.

### Bronze Layer

Model: `bronze_crypto_data`

The bronze layer represents the initial data processing layer based on the ingested cryptocurrency records.

### Silver Layer

Model: `silver_crypto_data`

The silver transformation includes:

- Trimming coin names and symbols.
- Converting price-related fields into decimal data types.
- Classifying price movement as POSITIVE or NEGATIVE.
- Identifying NULL values.
- Performing data quality checks.

NULL values are identified rather than automatically removed.

dbt provides a structured way to manage SQL transformations and data quality testing.

## 7. Data Visualization – Power BI

Microsoft Power BI is used to visualize the transformed cryptocurrency data.

**Dashboard:** Crypto Market Price Dashboard

The dashboard uses two main tables:

- `dim_coin`
- `fact_coin`

A one-to-many relationship is established between the dimension and fact tables.

The dashboard focuses on:

- Cryptocurrency market prices.
- Bitcoin market information.
- Ethereum market information.
- Solana market information.
- 24-hour price changes.
- Market movement comparisons.

The purpose of the dashboard is to make the collected and transformed market data easier to understand.

## End-to-End Pipeline Summary

| Stage | Technology | Responsibility |
|---|---|---|
| Data Source | CoinGecko API | Collect market data |
| Orchestration | Apache Airflow | Schedule pipeline tasks |
| Processing | Python, Pandas | Process API responses |
| File Format | PyArrow, Parquet | Prepare structured files |
| Storage | Amazon S3 | Store processed files |
| Ingestion | Snowflake Snowpipe | Load data into Snowflake |
| Data Warehouse | Snowflake | Store analytical data |
| Transformation | dbt Core | Clean and transform data |
| Visualization | Power BI | Build market dashboard |

## Project Setup

### Prerequisites

Make sure you have the following installed:

- Python
- Docker Desktop
- Docker Compose
- AWS Account
- Snowflake Account
- CoinGecko Demo API Key
- dbt Core with Snowflake adapter
- Microsoft Power BI Desktop

### Environment Variables

Configure the required credentials in your environment configuration.

```env
COINGECKO_API_KEY=your_coingecko_api_key

AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_DEFAULT_REGION=eu-north-1

S3_BUCKET=coin-ai-bucket
```

Never commit actual credentials, API keys, or passwords to GitHub.

### Run the Airflow Environment

Start Docker Desktop and run:

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

Open the Airflow web interface using the configured local port.

Locate the `crypto_etl_pipeline` DAG and enable it.

### dbt Commands

Check dbt installation:

```bash
dbt --version
```

Check the Snowflake connection:

```bash
dbt debug
```

Run dbt models and tests:

```bash
dbt build
```

## What I Learned

Building this project helped me understand several practical data engineering concepts:

- Working with external APIs for data extraction.
- Building scheduled pipelines using Apache Airflow.
- Running data engineering infrastructure with Docker Compose.
- Processing structured data using Python and Pandas.
- Working with Parquet files.
- Organizing data in Amazon S3 using date-based partitions.
- Configuring AWS and Snowflake integrations.
- Implementing automated ingestion using Snowpipe.
- Building SQL transformations using dbt.
- Connecting Snowflake with Power BI.
- Understanding how different components work together in an end-to-end data pipeline.

## Project Scope

This repository focuses on data ingestion, orchestration, cloud storage, warehouse loading, SQL transformations, and visualization.

AI/ML models, predictive analytics, and automated trading functionality are not part of the implemented project.

## Author

**Mohammad Areeb**

Aspiring Data Engineer | Python | SQL | Apache Airflow | Snowflake | dbt | AWS

I built this project to get practical experience with modern data engineering tools and understand how to develop an automated data pipeline from an external API to a cloud data warehouse and business intelligence dashboard.

---

If you find this project useful, feel free to explore the repository and share your feedback.
