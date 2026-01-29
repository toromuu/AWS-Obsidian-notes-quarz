# Amazon OpenSearch Service

> [!NOTE] What is OpenSearch?
> Amazon OpenSearch Service is a managed service that makes it easy to deploy, operate, and scale OpenSearch (and legacy Elasticsearch) clusters in the AWS Cloud. OpenSearch is a distributed, open-source search and analytics suite used for a broad set of use cases like real-time application monitoring, log analytics, and website search.

**Core Problem Solved:** OpenSearch provides a powerful engine for searching and analyzing large volumes of text or semi-structured data. The managed service removes the operational overhead of managing the cluster, including provisioning, patching, and monitoring.

---

## I. Core Concepts & Use Cases

OpenSearch is commonly used as the engine for a "search" feature, but its capabilities extend to analytics and visualization.

-   **Search Engine:** At its core, OpenSearch is a search engine based on the Lucene library. It indexes documents (in JSON format) and allows you to perform fast, full-text searches across them.
-   **Analytics:** It is also a powerful analytics engine. You can aggregate and analyze data to gain insights, often for operational intelligence.
-   **Visualization:** OpenSearch Dashboards (and its predecessor, Kibana) is an integrated visualization tool that allows you to create interactive dashboards, charts, and graphs from the data stored in OpenSearch.

**Common Use Cases:**
1.  **Log Analytics:** Ingest, analyze, and visualize log data from applications, servers, and network devices to monitor operations and troubleshoot issues. This is one of the most popular use cases.
2.  **Real-Time Application Monitoring:** Monitor application performance metrics, visualize trends, and set up alerts.
3.  **Full-Text Search:** Power the search functionality for websites, e-commerce platforms, and document repositories.

![[Pasted image 20250724131030.png]]

---

## II. Architecture & Key Features

-   **Cluster-Based:** An OpenSearch Service "domain" is synonymous with a cluster of instances. You provision the number and type of EC2 instances for your cluster.
-   **Nodes:**
    -   **Master Nodes:** Manage the cluster's state.
    -   **Data Nodes:** Store the data and handle search and analytics queries.
-   **Index:** An index is a collection of documents that have somewhat similar characteristics. It is the highest-level entity you can query against in OpenSearch.
-   **Document:** A document is a basic unit of information that can be indexed. It is expressed in JSON format.
-   **Integration:**
    -   Integrates seamlessly with [[Kinesis]] Data Firehose, [[Lambda]], and other AWS services for data ingestion.
    -   Can be a target for [[DynamoDB]] Streams or [[RDS]] logs.

---

## III. OpenSearch Serverless

For workloads that are intermittent or unpredictable, AWS offers a serverless option for OpenSearch.

-   **No Clusters to Manage:** Automatically provisions and scales the underlying resources.
-   **Pay-per-use:** You pay only for the resources consumed by your search and query workload.
-   **Use Case:** Ideal for development/test environments, or applications with infrequent search or analytics needs where you don't want to pay for idle cluster instances.

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Service:** AWS handles the heavy lifting of cluster management, including patching, failure detection, and node replacement.
-   **Monitoring:** Deep integration with CloudWatch provides dozens of metrics to monitor the health and performance of your cluster.

### 2. Security
-   **Network Isolation:** Domains are deployed within a VPC.
-   **Fine-Grained Access Control:** Integrates with IAM and Amazon Cognito to provide granular control over who can access which indices and perform which operations.
-   **Encryption:** Supports encryption at rest (using KMS) and in transit (using TLS).

### 3. Reliability
-   **Multi-AZ Deployments:** You can configure your domain to spread nodes across two or three Availability Zones to protect against an AZ failure.
-   **Automated Snapshots:** The service automatically takes daily snapshots of your indices to S3, which can be used to restore your cluster.

### 4. Performance Efficiency
-   **Scalability:** You can easily scale your cluster horizontally (by adding more data nodes) or vertically (by choosing larger instance types) to meet performance demands.
-   **UltraWarm & Cold Storage:** For log analytics use cases, OpenSearch offers storage tiers. UltraWarm provides a lower-cost, S3-backed storage for less-frequently accessed data, while Cold storage is for historical data that you rarely query.

### 5. Cost Optimization
-   **Right-Sizing:** Choose the appropriate instance types and count for your workload.
-   **Reserved Instances:** You can purchase Reserved Instances for OpenSearch to get a significant discount compared to on-demand pricing for steady-state workloads.
-   **Storage Tiers:** Use UltraWarm and Cold storage to reduce costs for large volumes of historical data.
-   **Serverless:** Use the serverless option for intermittent workloads to avoid paying for idle resources.