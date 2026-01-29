# Amazon DocumentDB (with MongoDB compatibility)

> [!NOTE] What is DocumentDB?
> Amazon DocumentDB is a scalable, highly available, and fully managed document database service that supports MongoDB workloads. It is designed from the ground up to give you the performance, scalability, and availability you need when operating mission-critical MongoDB workloads at scale.

**Core Problem Solved:** DocumentDB provides a managed, reliable, and scalable database for applications that use the MongoDB API, without requiring you to manage the underlying database infrastructure. It decouples storage and compute, similar to [[Aurora]], to achieve high performance and availability.

---

## I. Core Architecture & Concepts

DocumentDB's architecture is heavily inspired by [[Aurora]].

-   **Cluster Architecture:** Like Aurora, DocumentDB uses a cluster model consisting of a primary instance and up to 15 read replicas.
-   **Shared Storage Volume:** The cluster shares a single, distributed storage volume that is replicated **6 times across 3 Availability Zones**. This provides extremely high durability (99.999999999%).
-   **Quorum Model:**
    -   Writes require a quorum of **4 out of 6** storage copies.
    -   Reads require a quorum of **3 out of 6** storage copies.
-   **Automatic Failover:** If the primary instance fails, one of the read replicas is promoted to primary in under 30 seconds, ensuring high availability.

![[Pasted image 20250724101510.png]]

---

## II. Key Features & Use Cases

-   **MongoDB Compatibility:** DocumentDB is compatible with the MongoDB 3.6, 4.0, and 5.0 APIs. This allows you to use your existing MongoDB drivers, tools, and application code with little to no change.
-   **Performance:** By using a distributed, log-structured storage system, DocumentDB can achieve twice the throughput of self-managed MongoDB.
-   **Scalability:** You can independently scale compute and storage. Storage automatically grows up to 128 TB. Compute can be scaled by adding more or larger read replicas.
-   **Fully Managed:** AWS handles all the operational heavy lifting, including hardware provisioning, patching, setup, configuration, and backups.

**Common Use Cases:**
-   Content Management Systems (CMS)
-   Catalogs for e-commerce
-   User profile management
-   Mobile and web applications requiring a flexible, JSON-based data model.

> [!IMPORTANT]
> DocumentDB is **not** serverless. For a serverless document database, you should use [[DynamoDB]].

---

## III. Security & Backups

-   **Network Security:** Deployed within a VPC. Access is controlled via Security Groups. By default, it is not exposed to the public internet.
-   **Encryption:**
    -   **Encryption at Rest:** All data is encrypted by default using AWS KMS.
    -   **Encryption in Flight:** Uses TLS to secure connections between your application and the cluster.
-   **Authentication:** Uses standard MongoDB authentication mechanisms. You can also use IAM users and roles for authentication.
-   **Backups:**
    -   **Automated Backups:** Continuous backups are enabled by default, allowing for Point-In-Time Recovery (PITR) up to the last 5 minutes.
    -   **Manual Snapshots:** You can take manual snapshots of your cluster at any time.

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Fully Managed:** Automates database administration tasks, allowing developers to focus on application logic instead of infrastructure management.
-   **Monitoring:** Integrates with Amazon CloudWatch for monitoring metrics and Performance Insights to diagnose performance bottlenecks.

### 2. Security
-   **VPC Native:** Isolates the database within your private network, with access controlled by security groups.
-   **End-to-End Encryption:** Provides encryption at rest and in flight to protect sensitive data.
-   **IAM Integration:** Leverages IAM for centralized access control and authentication to the database cluster.

### 3. Reliability
-   **Multi-AZ by Design:** The self-healing, 6-way replicated storage volume provides exceptional durability and resilience against failures.
-   **Fast Failover:** Automatic promotion of a read replica ensures the database remains available for writes with minimal disruption.

### 4. Performance Efficiency
-   **Read Scaling:** Supports up to 15 low-latency read replicas to scale read throughput for demanding applications.
-   **Decoupled Architecture:** Separating compute and storage allows for optimized performance, as I/O operations don't contend with query processing resources.

### 5. Cost Optimization
-   **Pay-as-you-go:** You pay for the database instances and the storage you consume, with no upfront licensing costs.
-   **Independent Scaling:** The ability to scale storage and compute independently means you don't have to overprovision one to meet the needs of the other.
-   **Stop/Start Clusters:** You can stop a cluster for up to 7 days to save on costs during periods of inactivity (e.g., in development environments).