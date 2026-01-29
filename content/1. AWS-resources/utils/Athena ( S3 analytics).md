# Amazon Athena

> [!NOTE] What is Amazon Athena?
> Amazon Athena is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL. Athena is serverless, so there is no infrastructure to manage, and you pay only for the queries that you run.

> [!TIP] TLDR
> Athena lets you run SQL queries directly on your files in S3 without needing to load them into a database.

---

## I. Core Concepts for a Solutions Architect

-   **Serverless:** No servers to manage, no clusters to configure. Athena handles everything for you.
-   **Standard SQL:** Uses Presto, a distributed SQL query engine, so you can use standard SQL syntax. It supports JDBC/ODBC drivers for connectivity.
-   **Data in S3:** Athena queries data directly where it lives in Amazon S3. It does not load the data; it reads it in place.
-   **Schema-on-Read:** Athena uses a data catalog (like the AWS Glue Data Catalog) to store schema information. The schema is applied to the data as the query runs, not when the data is written.
-   **Pay-per-Query:** The pricing model is based on the amount of data scanned by each query (e.g., $5 per terabyte scanned).

---

## II. Key Features & Use Cases

### 1. Supported Data Formats
-   Athena supports a variety of formats, including:
    -   CSV, JSON, Avro
    -   **Columnar Formats:** Apache Parquet and Apache ORC.

is cost-optimal to write the data in the refined zone using a compressed format instead of CSV format. The compressed data would reduce the storage cost incurred on the data in the refined zone. So, this option is incorrect.


### 2. Use Cases
-   **Ad-hoc Analysis:** Quickly query and analyze new datasets in S3 without setting up a data warehouse.
-   **Log Analytics:** Analyze application logs, VPC Flow Logs, or CloudTrail logs stored in S3.
-   **Business Intelligence (BI):** Acts as a data source for BI tools like **Amazon QuickSight** to build dashboards on top of data in S3.

### 3. Federated Query
-   This feature allows Athena to run SQL queries across data stored in sources other than S3 (e.g., relational databases, data warehouses, on-premise systems).
-   It works by using **Data Source Connectors**, which are AWS Lambda functions that translate between Athena and the target data source.

---

## III. Performance & Cost Optimization Best Practices

This is a critical area for the SAA-C03 exam. Since you pay per TB of data scanned, optimizing queries is essential.

1.  **Use Columnar Formats:**
    -   Convert your data to columnar formats like **Apache Parquet** or **Apache ORC**.
    -   Unlike row-based formats (like CSV or JSON), columnar formats allow Athena to read only the specific columns needed for a query, dramatically reducing the amount of data scanned and improving performance.

2.  **Partition Your Data:**
    -   Partitioning divides your data into smaller parts based on the values of a specific column (e.g., year, month, day).
    -   Partitions are stored as separate "folders" in S3 (e.g., `s3://my-bucket/logs/year=2025/month=07/day=25/`).
    -   When you filter on the partition key in your `WHERE` clause, Athena will only scan the data in the corresponding folders, massively reducing scan size.

3.  **Compress Your Data:**
    -   Compressing your data reduces its size in S3. Since you are charged based on the amount of data scanned, this can lower costs.
    -   Use a splittable compression format like Snappy or Gzip.

4.  **Optimize File Sizes:**
    -   Avoid having a huge number of very small files. It's better to have fewer, larger files (ideally > 128 MB).

---

## IV. Well-Architected Framework

### 1. Cost Optimization
-   **Primary Focus:** The best practices above (columnar formats, partitioning, compression) are the key cost optimization strategies for Athena. A query that scans 10 GB of a partitioned Parquet file is much cheaper than one that scans 1 TB of an unpartitioned CSV file.
-   **Pay-per-use:** The serverless, pay-per-query model is inherently cost-effective for workloads with infrequent or unpredictable query patterns.

### 2. Performance Efficiency
-   The same best practices that optimize cost also improve performance. Queries that scan less data run faster.
-   **Serverless Scaling:** Athena automatically scales query execution in parallel, so performance remains high even with large datasets and complex queries.

### 3. Operational Excellence
-   **Serverless:** No operational overhead for managing infrastructure, patching, or scaling. This allows teams to focus on analyzing data, not managing systems.
-   **Integration with AWS Glue:** Athena uses the AWS Glue Data Catalog to manage table metadata. AWS Glue Crawlers can automatically scan data in S3 and create the table schemas for you, simplifying data preparation.

### 4. Reliability
-   As a managed AWS service, Athena is highly available and runs queries across multiple facilities, automatically retrying queries in case of failure.