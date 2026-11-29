
# Automated Event-Driven ETL Pipeline for Scalable Data Processing and Analytics

## Project Overview

Designed and implemented an automated, serverless ETL data pipeline using AWS services to ingest, clean, transform, and aggregate data stored in Amazon S3. The pipeline leverages AWS Lambda, Amazon SQS, AWS Glue, AWS Glue Crawlers, and Amazon Athena to build a structured data lake for analytics and querying.

The pipeline also supports incremental data processing using AWS Glue Job Bookmarks to track previously processed data and avoid unnecessary reprocessing during subsequent job runs.

## Architecture & Workflow

<img width="1536" height="1024" alt="Event-Driven AWS ETL Pipeline" src="https://github.com/user-attachments/assets/0727df22-9530-4b94-a09c-b7b94d57022e" />


### 1. Data Ingestion
- CSV files are uploaded to the landing layer of an Amazon S3 bucket, serving as the initial data ingestion point for raw datasets.

### 2. Automated Data Cleaning
- A new file uploaded to the raw S3 bucket generates an S3 event notification, which is sent to an SQS queue.
- SQS is configured with a 2-minute delivery delay before making the message available to the AWS Lambda function.
- The Lambda function initiates an AWS Glue ETL job to clean and transform the raw data.
- AWS Glue Job Bookmarks track previously processed data and enable incremental data processing, reducing redundant processing during subsequent job runs.
- The processed data is stored in a separate cleaned S3 bucket.

### 3. Data Aggregation
- An AWS Glue ETL job processes the cleaned data.
- Performs data aggregations and transformations.
- Stores the final aggregated datasets in a dedicated aggregation S3 bucket.

### 4. Data Cataloging
- AWS Glue Crawlers discover schemas and register tables for both cleaned and aggregated datasets.
- Metadata is maintained in the AWS Glue Data Catalog.

### 5. Data Analytics
- Amazon Athena is used to query cleaned and aggregated datasets directly using SQL.
- Enables data analysis without requiring additional data infrastructure.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Data storage across landing, cleaned, and aggregated layers |
| Amazon SQS | Receives S3 event notifications and introduces a 2-minute delivery delay before Lambda processing |
| AWS Lambda | Event-driven automation to trigger ETL workflows |
| AWS Glue | Data cleaning, transformation, aggregation, and incremental data processing using Job Bookmarks |
| AWS Glue Crawlers | Schema discovery and table registration |
| AWS Glue Data Catalog | Centralized metadata management |
| Amazon Athena | SQL-based querying and data analysis |

## Key Features

- Automated, event-driven ETL processing using Amazon S3, SQS, and AWS Lambda.
- Delayed message delivery through Amazon SQS before Lambda processing.
- Multi-layer data lake architecture.
- Separation of raw, cleaned, and aggregated datasets.
- Incremental data loading using AWS Glue Job Bookmarks to track previously processed data and avoid redundant processing.
- Centralized metadata management using AWS Glue Data Catalog.
- Serverless data processing and SQL-based analytics through Amazon Athena.

## AWS Views

<img width="1913" height="658" alt="AWS Architecture View" src="https://github.com/user-attachments/assets/5d32e786-d3a1-4d6e-898e-08816111cac6" />

<img width="1222" height="462" alt="AWS S3 View" src="https://github.com/user-attachments/assets/964881a1-e1b2-4c3b-8365-5516ce32ab91" />

<img width="1549" height="666" alt="AWS Glue View" src="https://github.com/user-attachments/assets/8255330c-5558-4180-bf70-820602617eb1" />

<img width="1567" height="718" alt="AWS Athena View" src="https://github.com/user-attachments/assets/32050e23-9e01-430b-9e0e-d35cf4528703" />
