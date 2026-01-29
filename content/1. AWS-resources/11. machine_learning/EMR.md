# Amazon EMR (Elastic MapReduce)

> [!NOTE] What is Amazon EMR?
> Amazon EMR is a cloud big data platform for running large-scale distributed data processing jobs, interactive SQL queries, and machine learning applications using open-source analytics frameworks such as Apache Spark, Apache Hive, and Presto.

> [!TIP] TLDR
> EMR is the service for creating and managing clusters of EC2 instances to run big data frameworks like Hadoop and Spark.



---

**Amazon EMR** - Amazon EMR is the industry-leading cloud big data platform for processing vast amounts of data using open source tools such as Apache Spark, Apache Hive, Apache HBase, Apache Flink, Apache Hudi, and Presto. Amazon EMR uses Hadoop, an open-source framework, to distribute your data and processing across a resizable cluster of Amazon EC2 instances. EMR does not offer the same storage and processing speed as FSx for Lustre. So it is not the right fit for the given high-performance workflow scenario.


## I. Core Concepts for a Solutions Architect

-   **Managed Big Data Frameworks:** EMR simplifies the process of setting up, managing, and scaling big data environments. It handles the provisioning and configuration of a cluster of EC2 instances.
-   **Cluster Architecture:** An EMR cluster is composed of different types of nodes:
    -   **Master Node:** Manages the cluster. It coordinates the distribution of data and tasks among the other nodes and tracks their status. Every cluster has one master node.
    -   **Core Nodes:** Run tasks and store data in the Hadoop Distributed File System (HDFS) on your cluster. A cluster must have at least one core node.
    -   **Task Nodes:** Optional nodes that only run tasks and do not store data in HDFS. They are ideal for adding compute power to your cluster and are a perfect use case for **Spot Instances**.
-   **Decoupled Storage:** While EMR nodes can use HDFS for storage, the best practice is to use **EMRFS (EMR File System)** to read and write data directly to **Amazon S3**. This decouples compute from storage, allowing you to terminate the EMR cluster when it's not in use while keeping the data safe and durable in S3, which is a major cost-saving strategy.

---

## II. Key Features & Use Cases

### 1. Supported Frameworks
-   EMR supports a wide range of popular distributed frameworks, including:
    -   **Apache Spark:** A fast, general-purpose cluster computing system.
    -   **Apache Hadoop (MapReduce):** The original framework for distributed processing of large data sets.
    -   **Presto:** A distributed SQL query engine for ad-hoc analysis.
    -   **Apache Hive:** A data warehouse software that facilitates reading, writing, and managing large datasets residing in distributed storage using SQL.

### 2. Use Cases
-   **Large-Scale ETL:** Processing and transforming massive datasets (e.g., from S3 to a data warehouse like Redshift).
-   **Log Analysis:** Analyzing vast amounts of log data.
-   **Genomics and Scientific Simulation:** Processing large-scale scientific data.
-   **Interactive Analytics:** Using tools like Presto or Spark SQL to run interactive queries on big data.

### 3. Pricing & Instance Types
-   You pay for the EC2 instances in your cluster for the time they are running.
-   EMR supports On-Demand, Reserved, and **Spot Instances**. Using Spot Instances for Task Nodes is a common and highly effective cost-saving strategy.

---

## III. Well-Architected Framework

### 1. Cost Optimization
-   **Decoupling Compute and Storage:** Using S3 via EMRFS allows you to shut down your EMR cluster when processing is complete, so you only pay for compute when you need it. This is the single most important cost optimization strategy for EMR.
-   **Auto Scaling:** EMR can automatically scale the number of instances in your cluster based on demand, ensuring you have the right amount of compute.
-   **Spot Instances:** Using Spot Instances for Task Nodes can provide massive cost savings (up to 90%) for fault-tolerant workloads.

### 2. Performance Efficiency
-   **Right-Sizing:** You can choose the optimal EC2 instance types (compute-optimized, memory-optimized) for your specific workload.
-   **Parallel Processing:** EMR is designed for massive parallel processing, allowing you to complete huge jobs much faster than on a single server.

### 3. Reliability
-   **Master Node Failure:** You can launch EMR clusters with multiple master nodes to ensure high availability.
-   **Data Durability:** By using S3 as your data store, your data benefits from the 11 nines of durability provided by S3, making it resilient to node failures within the cluster.

### 4. Operational Excellence
-   **Managed Service:** EMR automates the provisioning, configuration, and management of the big data cluster, which is a complex and time-consuming task to do manually.
-   **Monitoring:** EMR integrates with CloudWatch for monitoring cluster health and performance, and provides detailed logging for troubleshooting jobs.
