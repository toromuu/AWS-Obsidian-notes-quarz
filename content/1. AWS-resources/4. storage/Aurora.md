![[Pasted image 20221101210837.png]]
# Amazon Aurora

> [!NOTE] What is Aurora?
> Amazon Aurora is a relational database management system (RDBMS) built for the cloud with full MySQL and PostgreSQL compatibility. It combines the performance and availability of high-end commercial databases with the simplicity and cost-effectiveness of open-source databases.

**Core Problem Solved:** Aurora re-imagines relational database architecture for the cloud, providing significantly higher performance, availability, and durability than traditional monolithic databases, while reducing operational overhead.

---

## I. Aurora Architecture: The Cluster Volume

The key innovation in Aurora is the separation of compute and storage.
-   **Compute Layer:** These are the DB instances that handle query processing (reads and writes).
-   **Storage Layer:** A unique, distributed, and self-healing storage volume that is shared across all instances in the cluster.

### The Aurora Cluster Volume
-   The volume is spread across **3 Availability Zones**.
-   Your data is replicated **6 times** (2 copies in each AZ).
-   It can grow automatically, in 10 GB increments, up to **128 TB**.
-   **Quorum Model:**
    -   To perform a **write**, it needs a quorum of **4 out of 6** copies.
    -   To perform a **read**, it needs a quorum of **3 out of 6** copies.
-   **Self-Healing:** The storage volume continuously scans data blocks for errors and automatically repairs them using data from the other copies.

![[Pasted image 20250724094420.png]]

---

## II. Cluster Endpoints & High Availability

An Aurora cluster has different endpoints for different purposes.

1.  **Cluster Endpoint (or Writer Endpoint):**
    -   This endpoint **always** points to the single **primary (writer) DB instance**.
    -   It is the only endpoint that can perform **write operations** (e.g., `INSERT`, `UPDATE`, `DELETE`).
    -   **Use this for all your application's write traffic.**

2.  **Reader Endpoint:**
    -   This endpoint provides **load balancing** for read-only connections across all available **Aurora Replicas**.
    -   Each cluster has a single reader endpoint.
    -   **Use this for all your application's read traffic** to scale out reads and reduce the load on the primary instance.

3.  **Instance Endpoint:**
    -   Connects to a specific DB instance within the cluster.
    -   Used for special cases like running custom administrative commands on a specific replica.


Custom endpoints

When you connect to an Aurora cluster, the host name and port that you specify point to an intermediate handler called an _endpoint_. Aurora uses the endpoint mechanism to abstract these connections. Thus, you don’t have to hardcode all the hostnames or write your own logic for load-balancing and rerouting connections when some DB instances aren’t available.

For certain Aurora tasks, different instances or groups of instances perform different roles. For example, the primary instance handles all data definition language (DDL) and data manipulation language (DML) statements. Up to 15 Aurora Replicas handle read-only query traffic.

![Amazon Aurora endpoints](https://media.tutorialsdojo.com/2019-04-03_00-40-18-850e58ca7802358579be53729bfc0cbb.gif)

Using endpoints, you can map each connection to the appropriate instance or group of instances based on your use case. For example, to perform DDL statements you can connect to whichever instance is the primary instance. To perform queries, you can connect to the reader endpoint, with Aurora automatically performing load-balancing among all the Aurora Replicas. For clusters with DB instances of different capacities or configurations, you can connect to custom endpoints associated with different subsets of DB instances. For diagnosis or tuning, you can connect to a specific instance endpoint to examine details about a specific DB instance.

The custom endpoint provides load-balanced database connections based on criteria other than the read-only or read-write capability of the DB instances. For example, you might define a custom endpoint to connect to instances that use a particular AWS instance class or a particular DB parameter group. Then you might tell particular groups of users about this custom endpoint. For example, you might direct internal users to low-capacity instances for report generation or ad hoc (one-time) querying, and direct production traffic to high-capacity instances.

Hence, the correct answer is: **Create a custom endpoint in Aurora based on the specified criteria for the production traffic and another custom endpoint to handle the reporting queries.**



### High Availability and Failover
-   Aurora can have up to **15 low-latency read replicas** (compared to 5 for standard RDS).
-   If the primary instance fails, Aurora automatically promotes one of the read replicas to be the new primary.
-   This failover process is typically completed in **under 30 seconds**, providing high availability with minimal disruption.

---

## III. Aurora Purchasing & Compute Options

### 1. Aurora Standard (Provisioned)
-   The standard model where you provision DB instances with a specific instance class (CPU and RAM).
-   Best for predictable, stable workloads.

### 2. Aurora Serverless
-   **What it is:** An on-demand, auto-scaling configuration. The database automatically starts up, shuts down, and scales compute capacity up or down based on your application's needs.
-   **Use Case:** Excellent for **infrequent, intermittent, or unpredictable workloads**. Think dev/test environments, new applications, or internal tools.
-   **How it works:** You define a minimum and maximum number of **Aurora Capacity Units (ACUs)**. Aurora scales within this range automatically.
-   **Cost Model:** Pay-per-second for the ACUs consumed, making it very cost-effective for spiky traffic patterns.
-   **Limitation:** Does not support all features of provisioned Aurora, like cross-region read replicas.

**Amazon Aurora** is a relational database service that combines the speed and availability of high-end commercial databases with the simplicity and cost-effectiveness of open-source databases. Aurora is fully compatible with MySQL and PostgreSQL, allowing existing applications and tools to run without requiring modification.

![Amazon Aurora Serverless v2](https://media.tutorialsdojo.com/public/AmazonAuroraServerlessv2_09Feb2024.png)

With **Aurora Serverless V2**, you can mix and match provisioned capacity writer/reader instances with serverless writer/reader that match your workloads. Taking an example of a read-heavy but consistent workload with erratic writes, the cluster can be configured to include provisioned reader instance/s and a serverless writer.

In this scenario, due to the unpredictable traffic pattern and the fact that only the range of memory consumption is known, it is best to simply allocate the corresponding number of ACUs and let Aurora Serverless handle the scaling up/down. The unit of measure for Aurora Serverless v2 is the Aurora capacity unit (ACU). Each ACU includes about 2 gibibytes (GiB) of memory, along with the necessary CPU and networking. By setting a range with a minimum of 1 ACU and a maximum of 8 ACUs, you can ensure that the database scales efficiently to meet demand, from minimal to peak usage.

### 3. Aurora Global Database
-   **What it is:** A single database that spans multiple AWS Regions.
-   **Architecture:**
    -   One **primary region** that handles all write operations.
    -   Up to five **secondary (read-only) regions**.
-   **Performance:** Uses dedicated infrastructure for replication, with typical cross-region lag of **less than 1 second**.
-   **Use Case:**
    -   **Disaster Recovery (DR):** If the primary region fails, you can promote a secondary region to be the new primary in **under a minute**. This provides a low RTO (Recovery Time Objective) and RPO (Recovery Point Objective).
    -   **Global Reads:** Provides fast, low-latency reads for applications with a global user base.
-   > [!NOTE] Aurora Global Database is **not** active-active multi-master. For that, you would use DynamoDB Global Tables.

Amazon Aurora Global Database is designed for globally distributed applications, allowing a single Amazon Aurora database to span multiple AWS Regions. It replicates your data with no impact on database performance, enables fast local reads with low latency in each Region, and provides disaster recovery from Region-wide outages.

If your primary Region suffers a performance degradation or outage, you can promote one of the secondary Regions to take read/write responsibilities. An Aurora cluster can recover in less than 1 minute, even in the event of a complete Regional outage. This provides your application with an effective recovery point objective (RPO) of 1 second and a recovery time objective (RTO) of less than 1 minute, providing a strong foundation for a global business continuity plan.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q61-i2.jpg)


### 4. Aurora Multi-Master
-   A cluster configuration where **all DB instances have read/write capability**.
-   **Use Case:** For applications that require continuous write availability and cannot tolerate any downtime for write operations during a failover. This is a more niche and complex use case.

![[Pasted image 20250724094432.png]]
![[Pasted image 20250724094445.png]]





![[Pasted image 20250727191134.png]]

### 5. RDS PROXY

Amazon RDS Proxy helps manage connection pooling and throttling, which are common causes of Aurora timeouts during high-load scenarios. It maintains a pool of database connections and reuses them across clients, reducing the overhead of frequent connection creation. Pairing this with an Auto Scaling group of EC2 instances ensures that application compute can scale dynamically based on demand. This combination improves application resiliency, reduces Aurora connection stress, and addresses peak usage efficiently and cost-effectively.


---

## IV. Key Features & Backups

-   **Backups:**
    -   **Automated backups** are always enabled and do not impact performance. You can perform a Point-In-Time Recovery (PITR).
    -   **Manual snapshots** can be taken at any time and are stored in S3.
-   **Cloning:** You can create a fast, cost-effective "clone" of your database cluster. It uses a copy-on-write protocol, meaning it only uses additional storage when data changes. Excellent for creating staging or test environments.
-   **Security:**
    -   Encryption at rest (via KMS) and in-flight (via SSL/TLS) are standard.
    -   Supports IAM Database Authentication.
-   **Lambda Integration:** You can invoke an AWS Lambda function from within a database stored procedure or trigger.



Babelfish allows Aurora PostgreSQL to understand T-SQL (Microsoft SQL Server's query language) and SQL Server wire protocol, enabling applications to communicate with Aurora using SQL Server-style queries with minimal code changes. This is ideal for minimizing application code refactoring.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q47-i4.jpg)

 via - [https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/babelfish.html](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/babelfish.html)


---

Example architecture 

**Set up a read replica and modify the application to use the appropriate endpoint**

An Amazon Aurora DB cluster consists of one or more DB instances and a cluster volume that manages the data for those DB instances. An Aurora cluster volume is a virtual database storage volume that spans multiple Availability Zones (AZs), with each Availability Zone (AZ) having a copy of the DB cluster data. Two types of DB instances make up an Aurora DB cluster:

Primary DB instance – Supports read and write operations, and performs all of the data modifications to the cluster volume. Each Aurora DB cluster has one primary DB instance.

Aurora Replica – Connects to the same storage volume as the primary DB instance and supports only read operations. Each Aurora DB cluster can have up to 15 Aurora Replicas in addition to the primary DB instance. Aurora automatically fails over to an Aurora Replica in case the primary DB instance becomes unavailable. You can specify the failover priority for Aurora Replicas. Aurora Replicas can also offload read workloads from the primary DB instance.

![](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/images/AuroraArch001.png)

 via - [https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.html)

Aurora Replicas have two main purposes. You can issue queries to them to scale the read operations for your application. You typically do so by connecting to the reader endpoint of the cluster. That way, Aurora can spread the load for read-only connections across as many Aurora Replicas as you have in the cluster. Aurora Replicas also help to increase availability. If the writer instance in a cluster becomes unavailable, Aurora automatically promotes one of the reader instances to take its place as the new writer.

While setting up a Multi-AZ deployment for Aurora, you create an Aurora replica or reader node in a different Availability Zone (AZ).

Multi-AZ for Aurora: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q13-i1.jpg)

You use the reader endpoint for read-only connections for your Aurora cluster. This endpoint uses a load-balancing mechanism to help your cluster handle a query-intensive workload. The reader endpoint is the endpoint that you supply to applications that do reporting or other read-only operations on the cluster. The reader endpoint load-balances connections to available Aurora Replicas in an Aurora DB cluster.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q13-i2.jpg)

 via - [https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)




## V. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Service:** Aurora automates time-consuming tasks like patching, backups, and failover, reducing operational burden.
-   **Monitoring:** Deep integration with CloudWatch and Performance Insights provides detailed visibility into database performance.

### 2. Security
-   **Network Isolation:** Runs within a VPC, allowing you to use security groups to control access.
-   **Encryption:** Enforces encryption at rest and in flight.
-   **IAM Authentication:** Avoids the need to manage database passwords by using IAM roles for authentication.

### 3. Reliability
-   **Multi-AZ by Design:** The storage volume is inherently multi-AZ and self-healing, providing exceptional durability.
-   **Fast Failover:** Automatic promotion of a read replica ensures high availability for your application.
-   **Global Database for DR:** Provides a robust, low-RPO/RTO disaster recovery solution.

### 4. Performance Efficiency
-   **High Throughput:** Delivers significantly higher throughput than traditional MySQL and PostgreSQL.
-   **Read Scaling:** Up to 15 low-latency read replicas allow you to scale reads for demanding applications.
-   **Parallel Query:** A feature that pushes query processing down to the storage layer, dramatically speeding up analytical queries.

### 5. Cost Optimization
-   **Aurora Serverless:** Eliminates the cost of idle database capacity for intermittent workloads.
-   **I/O-Optimized:** A new configuration that offers improved price-performance for I/O-intensive applications by bundling I/O costs into the instance price.
-   **Cloning:** Fast, cheap database cloning saves money in dev/test environments.