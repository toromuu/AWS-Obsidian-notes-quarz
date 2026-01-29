# Amazon Managed Streaming for Apache Kafka (MSK)

> [!NOTE] What is Amazon MSK?
> Amazon MSK is a fully managed service that makes it easy for you to build and run applications that use Apache Kafka to process streaming data.

> [!TIP] TLDR
> Use MSK when you need to run Apache Kafka on AWS. It's the managed Kafka alternative to Amazon Kinesis.

---

## I. Core Concepts

-   **Managed Apache Kafka:** MSK manages the provisioning, configuration, and maintenance of Apache Kafka clusters, including the ZooKeeper nodes.
-   **Migration Focus:** Ideal for migrating existing Apache Kafka workloads to AWS with minimal changes.
-   **Kafka Concepts:** MSK uses standard Kafka concepts like topics, partitions, and brokers.

---

## II. MSK Deployment Modes

-   **MSK Provisioned:**
    -   You create a cluster and specify the number and type of broker instances.
    -   You have full control over the cluster configuration.
    -   Best for workloads with predictable throughput.
-   **MSK Serverless:**
    -   A serverless option where you don't need to manage or provision cluster capacity.
    -   Automatically provisions and scales resources based on your traffic.
    -   Best for new applications or workloads with variable or unpredictable throughput.

---

## III. Amazon MSK vs. Amazon Kinesis

| Feature | Amazon MSK | Amazon Kinesis Data Streams |
| :--- | :--- | :--- |
| **Technology** | **Managed Apache Kafka** | Proprietary AWS service |
| **Primary Use Case**| Migrating or running existing Kafka applications. | Building new, cloud-native streaming applications. |
| **Core Unit** | Topics and Partitions | Shards |
| **Max Message Size** | Configurable, typically up to 10 MB. | 1 MB |
| **Scaling** | Add partitions to a topic. For provisioned, add brokers. | Add shards to a stream. |
| **Security** | Highly configurable; SSL/TLS is optional. | Enforces SSL/TLS by default. |

---

## IV. Consumers and Integrations

MSK clusters can be consumed by a wide variety of applications and services:

-   Custom applications on EC2, ECS, or EKS
-   AWS Lambda
-   Amazon Kinesis Data Analytics for Apache Flink
-   AWS Glue
-   Third-party tools that support Apache Kafka

---

## V. Well-Architected Framework Perspective

### 1. Reliability
-   **Multi-AZ Deployment:** MSK runs your broker nodes across multiple Availability Zones by default, providing high availability.
-   **Data Replication:** Kafka's native partition replication ensures that data is durable and protected against broker failure.

### 2. Performance Efficiency
-   **High Throughput:** Apache Kafka is renowned for its high-throughput and low-latency performance, which MSK preserves.
-   **Right-Sizing:** In provisioned mode, you can select the optimal broker instance type and storage for your workload. MSK Serverless handles this automatically.

### 3. Operational Excellence
-   **Managed Service:** MSK significantly reduces the operational burden of running a Kafka cluster, handling tasks like provisioning, patching, and broker replacement.
-   **Monitoring:** Integrates with Amazon CloudWatch for monitoring key Kafka and broker-level metrics.

### 4. Security
-   **Network Isolation:** Deploys clusters into your Amazon VPC.
-   **Encryption:** Supports encryption in transit (using TLS) and at rest (using KMS).
-   **Authentication:** Supports multiple authentication mechanisms, including IAM, SASL/SCRAM, and mTLS.

### 5. Cost Optimization
-   **Avoids Self-Management:** Eliminates the cost and complexity of self-managing a Kafka cluster on EC2.
-   **Pay for What You Use:** In serverless mode, you pay for the data you stream and retain, avoiding idle capacity costs. In provisioned mode, you pay for the resources you provision.