# AWS Glue

> [!NOTE] What is AWS Glue?
> AWS Glue is a fully managed, serverless data integration service that makes it easy to discover, prepare, and combine data for analytics, machine learning, and application development. It is primarily an Extract, Transform, and Load (ETL) service.

> [!TIP] TLDR
> Glue is a serverless ETL service used to prepare and load data for analytics. Its key components are the Data Catalog, Crawlers, and ETL jobs.

---
**AWS Glue** - AWS Glue is a fully managed extract, transform, and load (ETL) service that makes it easy for customers to prepare and load their data for analytics. AWS Glue job is meant to be used for batch ETL data processing. AWS Glue does not offer the same storage and processing speed as FSx for Lustre. So it is not the right fit for the given high-performance workflow scenario.

## I. Core Components of AWS Glue

### 1. AWS Glue Data Catalog
-   **Function:** A central metadata repository for all your data assets. It's a persistent, managed catalog that stores table definitions, schemas, and other control information to help you manage your data.
-   **Analogy:** Think of it as the "card catalog" for your data lake. It tells you what data you have and where it is.
-   **Integration:** It is the primary metadata store used by services like **Amazon Athena**, **Amazon EMR**, and **Amazon Redshift Spectrum**.

### 2. AWS Glue Crawlers
-   **Function:** A program that connects to a data store (source or target), progresses through a prioritized list of classifiers to determine the schema for your data, and then creates or updates metadata tables in your Glue Data Catalog.
-   **Use Case:** You point a crawler at a data source (e.g., an S3 bucket), and it automatically scans the data, infers the schema (e.g., columns and data types), and creates a table definition in the Data Catalog. This automates a significant part of data preparation.

### 3. AWS Glue ETL Jobs
-   **Function:** This is the data processing engine of Glue. An ETL job runs a script that performs the work of extracting data from sources, transforming it, and loading it into targets.
-   **Serverless Apache Spark:** Glue runs these jobs on a serverless Apache Spark environment. AWS manages the provisioning, configuration, and scaling of the required compute resources.
-   **Auto-Generated Code:** Glue can automatically generate the Python or Scala script for your ETL job, which you can then customize.
-   **Job Bookmarks:** A key feature that prevents the reprocessing of old data. Glue tracks the data that has already been processed in a previous run of an ETL job, so that on subsequent runs, only new data is processed.

---

## II. Other Glue Features

-   **Glue DataBrew:** A visual data preparation tool that allows users to clean and normalize data with a graphical interface and pre-built transformations, without writing any code.
-   **Glue Studio:** A graphical interface for creating, running, and monitoring ETL jobs in AWS Glue. It makes it easier to build complex ETL pipelines.
-   **Streaming ETL:** Glue can perform ETL jobs on streaming data from sources like Amazon Kinesis, Apache Kafka, and Amazon MSK.

DataBrew provides built-in data profiling capabilities. It automatically generates column-level statistics such as distributions, cardinality, null value counts, standard deviations, and outlier detection. This visibility enables better data quality assessment before the data is used for reporting or machine learning. DataBrew’s recipe model supports auditability and traceability, satisfying the requirement for data lineage. All transformation steps are recorded and can be exported or replicated across projects. The output of a DataBrew job is written back to Amazon S3, keeping the transformed data accessible for downstream tools like Amazon Athena, Redshift, or QuickSight.

While AWS Glue Studio does offer a low-code visual interface for building ETL workflows, it is still primarily intended for developers and data engineers. The canvas generates and manages Apache Spark scripts, which may require customization and still involve code for advanced logic. More importantly, Glue Studio does not natively provide built-in data profiling or column-level statistics, unlike AWS Glue DataBrew. Additionally, Glue Studio is less suited for collaboration among non-technical users, and lacks the ability to share visual "recipes" with reusable, human-readable steps like DataBrew offers

---


**AWS Glue** is a powerful ETL service that easily moves data between different data stores. By using AWS Glue, you can easily create and manage ETL jobs to transfer data from various sources, such as Amazon S3, Amazon RDS, and Amazon Redshift. Additionally, AWS Glue enables you to transform your data as needed to fit your specific needs. One of the key advantages of AWS Glue is its automatic schema discovery and mapping, which allows you to easily map data from different sources with different schemas.

![AWS Glue S3 Event Notification via SQS](https://media.tutorialsdojo.com/aws_glue_s3_event_notification_via_SQS.png)  
When working with big data processing, it is often necessary to convert data from one format to another to optimize processing efficiency. Apache Parquet is a columnar storage format that is designed to provide higher efficiency and performance for big data processing. By storing and processing large amounts of data with high compression rates and faster query times, Parquet can offer significant benefits to the company. Fortunately, Parquet is compatible with many data processing frameworks such as Spark, Hive, and Hadoop, making it a versatile format for big data processing. By using AWS Glue and other AWS services, you can easily convert their .csv files to the more efficient Apache Parquet format and store the output files in an S3 bucket, making it easy to access and process large amounts of data.


## III. Well-Architected Framework

### 1. Operational Excellence
-   **Serverless:** Glue is a fully managed service, which removes the significant operational overhead of managing and scaling an ETL infrastructure like a Spark cluster.
-   **Automation:** Crawlers and auto-generated ETL scripts automate much of the manual effort involved in data preparation and integration.

### 2. Performance Efficiency
-   **Distributed Processing:** By using Apache Spark under the hood, Glue can process massive datasets in parallel, providing high performance for demanding ETL workloads.
-   **Right-Sizing:** You can choose the appropriate capacity (Data Processing Units or DPUs) for your job to match its performance requirements.

### 3. Cost Optimization
-   **Pay-per-use:** You pay an hourly rate, billed by the second, only for the time your ETL job takes to run. There are no resources to manage and no idle costs.
-   **Job Bookmarks:** By avoiding the reprocessing of data, job bookmarks can significantly reduce the data volume processed and therefore lower the cost of recurring ETL jobs.

### 4. Reliability
-   **Managed Service:** AWS manages the underlying infrastructure, ensuring it is reliable and resilient.
-   **Error Handling:** Glue ETL jobs have built-in support for retries and error reporting, allowing you to build resilient data pipelines.