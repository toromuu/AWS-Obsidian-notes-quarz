![[Pasted image 20221031103642.png]]
# AWS Database Migration Service (DMS)

> [!NOTE] What is AWS Database Migration Service (DMS)?
> AWS Database Migration Service (DMS) is a managed migration and replication service that helps you move database and analytics workloads to AWS quickly, securely, and with minimal downtime. It supports migration between a wide variety of commercial and open-source databases.

**Core Problem Solved:** Migrating databases, especially between different database engines (heterogeneous migration), is complex and risky. DMS automates much of this process, handling the data replication, schema conversion, and continuous synchronization to ensure a smooth transition.

---

## I. How DMS Works

DMS uses a replication instance to connect to your source database, read the data, format it for the target database, and load it into the target.

1.  **Replication Instance:** You provision an [[EC2]] instance that runs the DMS replication software. The size of this instance determines the performance of your migration.
2.  **Source & Target Endpoints:** You define connection endpoints for your source and target databases.
3.  **Migration Task:** You create a migration task that connects the source and target endpoints using the replication instance. The task defines what to migrate (which tables, schemas) and how.

![[Pasted image 20250725110010.png]]

---

## II. Key Features & Migration Types

### Migration Types
-   **Full Load:** Migrates all existing data from the source to the target.
-   **Change Data Capture (CDC):** After the full load is complete, DMS can capture ongoing changes from the source database and apply them to the target in near real-time. This is the key to minimizing downtime.
-   **Full Load + CDC:** The most common approach. DMS performs an initial full load and then seamlessly transitions to replicating ongoing changes, allowing you to switch over to the new database at your convenience.

### Supported Sources and Targets
-   **Sources:** On-premises databases (Oracle, SQL Server, PostgreSQL, MySQL), databases on [[EC2]], [[RDS]] instances, [[Aurora]], and even non-relational sources like [[S3]].
-   **Targets:** A wide range of AWS services including [[RDS]], [[Aurora]], [[Redshift]], [[DynamoDB]], [[OpenSearch]], [[DocumentDB]], [[Kinesis]] Data Streams, and Amazon MSK.

### Schema Conversion Tool (SCT)
-   **Purpose:** When migrating between different database engines (e.g., Oracle to PostgreSQL), the database schema (tables, views, stored procedures, functions) is often incompatible.
-   **Functionality:** The AWS Schema Conversion Tool (SCT) analyzes your source schema and automatically converts it to a format compatible with your target database. It provides a detailed report on what can be converted automatically and what may require manual intervention.
-   **Usage:** You typically run SCT *before* the DMS migration task to prepare the target database schema.



**Use AWS Schema Conversion Tool (AWS SCT) along with AWS Database Migration Service (AWS DMS) to migrate the schema and data**

The AWS Schema Conversion Tool (SCT) helps convert the SQL Server schema to PostgreSQL-compatible syntax, and AWS Database Migration Service (DMS) can move the actual data with minimal downtime. These tools are designed for database migration and are essential for schema and data transfer.


---

## III. Common Migration Scenarios

-   **Homogeneous Migration:** Migrating between the same database engines (e.g., on-premises MySQL to Amazon [[RDS]] for MySQL). DMS handles the data replication.
-   **Heterogeneous Migration:** Migrating between different database engines (e.g., on-premises SQL Server to Amazon [[Aurora]] PostgreSQL-Compatible Edition). This requires both **SCT** (for schema conversion) and **DMS** (for data replication).
-   **Continuous Data Replication:** Using DMS for ongoing replication for disaster recovery, data warehousing, or feeding real-time analytics platforms like [[Kinesis]].

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Automation:** Automates the complex and error-prone tasks of data extraction, transformation, and loading.
-   **Monitoring:** Provides detailed metrics and status updates on migration tasks, allowing you to monitor progress and troubleshoot issues.

### 2. Security
-   **Encryption:** Data is encrypted in transit using SSL/TLS. You can use AWS KMS to encrypt your data at rest in the target database and for the replication task's storage.
-   **IAM Control:** Uses IAM roles and policies to securely manage access to endpoints and replication instances.

### 3. Reliability
-   **Resilience:** DMS is a managed service with built-in resilience. If a replication instance fails, AWS can automatically provision a new one.
-   **Minimal Downtime:** The Change Data Capture (CDC) feature allows for migrations with near-zero downtime, as the source database can remain fully operational during the migration process.

### 4. Performance Efficiency
-   **Scalable:** You can scale the performance of your migration by choosing a more powerful replication instance.
-   **Parallelism:** DMS can be configured to load data into the target in parallel to speed up the full load phase.

### 5. Cost Optimization
-   **Pay-as-you-go:** You pay for the replication instance only for the duration of your migration.
-   **Engine Freedom:** Facilitates migration from expensive, commercial database licenses (e.g., Oracle) to lower-cost, open-source engines in AWS (e.g., PostgreSQL), which can lead to significant long-term savings.

