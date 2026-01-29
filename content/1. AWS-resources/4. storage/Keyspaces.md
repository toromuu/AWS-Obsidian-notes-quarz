# Amazon Keyspaces (for Apache Cassandra)

> [!NOTE] What is Amazon Keyspaces?
> Amazon Keyspaces is a scalable, highly available, and managed Apache Cassandra-compatible database service. It allows you to run your Cassandra workloads on AWS using the same Cassandra application code and developer tools that you use today, but without the operational overhead of managing Cassandra clusters.

**Core Problem Solved:** Keyspaces eliminates the need for customers to self-manage Cassandra clusters, which involves complex and time-consuming tasks like hardware provisioning, software patching, cluster scaling, and monitoring. It provides a serverless, pay-as-you-go alternative.

---

## I. Core Concepts & Architecture

-   **Serverless:** There are no clusters to manage, no servers to patch, and no software to install. Keyspaces is entirely serverless.
-   **Cassandra Compatibility:** It supports the Cassandra Query Language (CQL), allowing you to migrate your existing Cassandra applications to Keyspaces with little to no code changes.
-   **Scalability:** Tables scale up and down automatically based on application traffic. There is no need to provision, configure, or manage capacity.
-   **Replication:** Data is automatically replicated **3 times across multiple Availability Zones** by default, providing high durability and availability.

![[Pasted image 20250724130012.png]]

---

## II. Capacity Modes

Similar to [[DynamoDB]], Amazon Keyspaces offers two capacity modes for reads and writes.

1.  **On-Demand Mode:**
    -   **How it works:** You pay per request for the reads and writes your application performs. It automatically scales to accommodate your workload's needs.
    -   **Use Case:** Ideal for applications with unpredictable or spiky traffic, or for new applications where the traffic pattern is unknown.

2.  **Provisioned Mode:**
    -   **How it works:** You specify the number of reads and writes per second you require. You can use **Auto Scaling** to adjust capacity automatically.
    -   **Use Case:** Best for applications with predictable, consistent traffic. This mode is more cost-effective for sustained workloads.

---

## III. Keyspaces vs. Self-Managed Cassandra vs. DynamoDB

| Feature | Amazon Keyspaces | Self-Managed Cassandra | Amazon DynamoDB |
| :--- | :--- | :--- | :--- |
| **Management** | **Serverless** (Fully Managed) | **Self-Managed** | **Serverless** (Fully Managed) |
| **API** | Cassandra Query Language (CQL) | Cassandra Query Language (CQL) | DynamoDB API |
| **Scaling** | Automatic | Manual (add/remove nodes) | Automatic |
| **Use Case** | Migrating existing Cassandra workloads to AWS. | Full control over Cassandra configuration and version. | New cloud-native NoSQL applications. |
| **Data Model** | Wide-column store | Wide-column store | Key-value and document |

> [!TIP]
> - Use **Keyspaces** if you are already using Cassandra and want to offload management.
> - Use **DynamoDB** for new NoSQL applications being built on AWS.
> - Use **self-managed Cassandra on EC2** if you need fine-grained control over the Cassandra version or specific configurations not supported by Keyspaces.

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Serverless:** Eliminates almost all operational overhead associated with managing a distributed database cluster.
-   **Monitoring:** Integrates with CloudWatch for performance metrics and monitoring.

### 2. Security
-   **IAM Integration:** Uses IAM for authentication and authorization, allowing for fine-grained access control using users, roles, and policies.
-   **Encryption:** All data is encrypted at rest by default. In-transit encryption is provided using TLS.
-   **VPC Integration:** Connect to your Keyspaces tables from your VPC using VPC endpoints.

### 3. Reliability
-   **Multi-AZ Replication:** By replicating data three times across multiple AZs, Keyspaces is highly durable and available.
-   **Point-in-Time Recovery (PITR):** You can enable PITR to restore your table data to any second in the preceding 35 days, protecting against accidental writes or deletes.

### 4. Performance Efficiency
-   **Single-Digit Millisecond Latency:** Provides consistent, low-latency performance at any scale.
-   **Automatic Scaling:** The serverless architecture ensures that performance does not degrade as your application scales.

### 5. Cost Optimization
-   **Pay-as-you-go:** With on-demand mode, you pay only for the reads and writes you perform. There are no idle servers or clusters to pay for.
-   **No Licensing Costs:** As an open-source compatible service, there are no commercial license fees.
-   **Provisioned Mode Savings:** For predictable workloads, provisioned capacity offers significant savings compared to on-demand.