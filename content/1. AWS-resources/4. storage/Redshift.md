# Amazon Redshift

> [!NOTE] What is Redshift?
> Amazon Redshift is a fully managed, petabyte-scale data warehouse service in the cloud. It is designed for Online Analytical Processing (OLAP) and business intelligence (BI) applications, allowing you to run complex analytical queries against large datasets.

**Core Problem Solved:** Redshift solves the challenge of analyzing massive amounts of structured and semi-structured data quickly and cost-effectively. Traditional databases are not optimized for the large-scale aggregation and complex queries typical of data warehousing.

---

## I. Core Architecture: MPP & Columnar Storage

Redshift's performance comes from two key architectural principles.

1.  **Massively Parallel Processing (MPP):**
    -   A Redshift cluster is composed of a **Leader Node** and multiple **Compute Nodes**.
    -   **Leader Node:** Receives queries from client applications, parses the query, develops an execution plan, and coordinates the parallel execution of that plan by the compute nodes.
    -   **Compute Nodes:** Store the data and execute the query steps assigned to them by the leader node. Data is distributed across the compute nodes.
    -   This MPP architecture allows Redshift to execute complex queries on very large datasets with high performance.

2.  **Columnar Storage:**
    -   Unlike traditional row-based databases (like [[RDS]]), Redshift stores data in a **columnar format**.
    -   This means that values for a single column are stored sequentially on disk.
    -   **Benefit:** For analytical queries, which typically only read a few columns from a wide table (e.g., `SELECT SUM(sales) FROM transactions`), columnar storage is vastly more efficient. The database only needs to read the blocks for the `sales` column, ignoring all other columns. This dramatically reduces I/O.
    -   Columnar data is also highly compressible, which reduces storage costs.

![[Pasted image 20250724132510.png]]

---

## II. Key Features

### Redshift Spectrum
-   **What it is:** A feature that allows you to run SQL queries directly against exabytes of data in your [[S3]] data lake **without having to load the data into Redshift**.
-   **How it works:** You define an external schema and table that points to your data in S3. When you query this external table, Redshift Spectrum uses a massive fleet of its own resources to scan the S3 data in parallel and return the results to your Redshift cluster for any final aggregation.
-   **Use Case:** Analyzing large, infrequently accessed datasets in S3 without paying to store them in your Redshift cluster. It extends your data warehouse to your data lake.

### Concurrency Scaling
-   A feature that automatically adds and removes additional cluster capacity to handle bursts of concurrent read queries.
-   When enabled, Redshift will spin up transient "concurrency scaling clusters" to handle query queues, ensuring consistently fast performance even during periods of high demand.

### AQUA (Advanced Query Accelerator)
-   A hardware-accelerated cache that sits on top of Redshift's storage layer.
-   It dramatically speeds up certain types of queries by pushing processing down to the cache layer, reducing data movement.

---

## III. High Availability & Backups

-   **Single-AZ:** A standard Redshift cluster operates within a single Availability Zone. It is **not** a Multi-AZ service like [[RDS]].
-   **Snapshots:** Redshift automatically and periodically takes incremental snapshots of your cluster and stores them in S3. You can also take manual snapshots.
-   **Cross-Region Snapshots:** You can configure Redshift to automatically copy your snapshots to another AWS Region for disaster recovery purposes.
-   **Relocating a Cluster:** If an AZ fails, you can restore a snapshot of your cluster to a different AZ.

---


## USE CASE 

A retail analytics company operates a large-scale data lake on Amazon S3, where they store daily logs of customer transactions, product views, and inventory updates. Each morning, they need to transform and load the data into a data warehouse to support fast analytical queries. The company also wants to enable data analysts to build and train machine learning (ML) models using familiar SQL syntax without writing custom Python code. The architecture must support massively parallel processing (MPP) for fast data aggregation and scoring, and must use serverless AWS services wherever possible to reduce infrastructure management and operational overhead.

**Use a daily AWS Glue job to transform and clean the data stored in Amazon S3. Load the transformed dataset into Amazon Redshift Serverless, which offers MPP capabilities in a serverless model. Enable analysts to use Amazon Redshift ML to build and train ML models**

![[Pasted image 20250725095942.png]]




## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Service:** AWS manages the work to set up, operate, and scale the data warehouse, from provisioning to patching and backups.
-   **Workload Management (WLM):** Use WLM to define query queues and prioritize critical queries to manage cluster performance.

### 2. Security
-   **VPC Native:** Clusters are provisioned in a VPC and access is controlled by security groups.
-   **Encryption:** Enforces encryption at rest (using KMS) and in flight (using SSL).
-   **IAM Control:** Use IAM policies to control access to the Redshift service and clusters. Database permissions are managed within Redshift itself.

### 3. Reliability
-   **Automated Backups:** Snapshots to S3 provide high durability for your data.
-   **Cluster Monitoring:** Redshift continuously monitors the health of the cluster and automatically replaces failed nodes.
-   **DR Strategy:** Use cross-region snapshots as the foundation of your disaster recovery plan.

### 4. Performance Efficiency
-   **MPP & Columnar Storage:** The core architecture is designed for high-performance analytics.
-   **Result Caching:** Redshift automatically caches the results of repeat queries, providing sub-second response times for BI tools and dashboards.
-   **Redshift Spectrum:** Extends the performance of Redshift to your S3 data lake.

### 5. Cost Optimization
-   **Reserved Instances:** Purchase Reserved Instances for steady-state production clusters to get significant savings over on-demand pricing.
-   **Pause and Resume:** You can pause a cluster when it's not in use (e.g., overnight or on weekends) to save on compute costs. You only pay for storage while it's paused.
-   **Redshift Spectrum:** Pay only for the queries you run against your S3 data, avoiding the cost of loading and storing that data in Redshift.