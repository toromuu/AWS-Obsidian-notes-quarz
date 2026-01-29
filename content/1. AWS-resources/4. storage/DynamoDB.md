![[Pasted image 20221101212132.png]]
# Amazon DynamoDB

> [!NOTE] What is DynamoDB?
> Amazon DynamoDB is a fully managed, serverless, key-value and document NoSQL database designed to run high-performance applications at any scale. It delivers single-digit millisecond performance and offers built-in security, backup and restore, and in-memory caching.

**Core Problem Solved:** DynamoDB solves the need for a highly scalable, low-latency NoSQL database without the operational overhead of managing servers. It's ideal for applications with large amounts of data and a high volume of reads/writes, where predictable performance is critical.

---

## I. Core Concepts: Tables, Items, and Keys

-   **Table:** A collection of items.
-   **Item:** A collection of attributes. An item is analogous to a row or record in other database systems. The maximum size of an item is **400 KB**.
-   **Attributes:** The fundamental data elements, similar to columns.
-   **Primary Key (PK):** Uniquely identifies each item in a table. All queries are based on the primary key. There are two types:
    1.  **Partition Key (Simple Primary Key):** A single attribute (e.g., `UserID`). DynamoDB uses the partition key's value as input to an internal hash function to determine the partition (physical storage) where the item will be stored.
    2.  **Composite Primary Key (Partition Key + Sort Key):** Composed of two attributes. The first is the **partition key**, and the second is the **sort key**. All items with the same partition key are stored together, ordered by the sort key value. This allows you to query for all items with a specific partition key and then filter further by the sort key.

![[Pasted image 20250724094946.png]]

---

EXAMPLE 
A Docker application, which is running on an Amazon ECS cluster behind a load balancer, is heavily using Amazon DynamoDB. The application requires improved database performance by distributing the workload evenly and utilizing the provisioned throughput efficiently.

Which of the following should be implemented for the DynamoDB table?

- Use partition keys with high-cardinality attributes, which have a large number of distinct values for each item.
- Use partition keys with low-cardinality attributes, which have a few number of distinct values for each item.
- Reduce the number of partition keys in the DynamoDB table.
- Avoid using a composite primary key, which is composed of a partition key and a sort key.

Hence, the correct answer is: **Use partition keys with high-cardinality attributes, which have a large number of distinct values for each item**.

The partition key portion of a table’s primary key determines the logical partitions in which a table’s data is stored. This in turn affects the underlying physical partitions. Provisioned I/O capacity for the table is divided evenly among these physical partitions. Therefore a partition key design that doesn’t distribute I/O requests evenly can create “hot” partitions that result in throttling and use your provisioned I/O capacity inefficiently.

![DynamoDB Adaptive Capacity](https://media.tutorialsdojo.com/public/DynamoDB-adaptive-capacity.png)

The optimal usage of a table’s provisioned throughput depends not only on the workload patterns of individual items, but also on the partition-key design. This doesn’t mean that you must access all partition key values to achieve an efficient throughput level, or even that the percentage of accessed partition key values must be high. It does mean that the more distinct partition key values that your workload accesses, the more those requests will be spread across the partitioned space. In general, you will use your provisioned throughput more efficiently as the ratio of partition key values accessed to the total number of partition key values increases.



The option that says: **Reducing the number of partition keys in the DynamoDB table** is incorrect. Instead of doing this, you should actually add more to improve its performance to distribute the I/O requests evenly and not simply avoid “hot” partitions.

The option that says: **Using partition keys with low-cardinality attributes, which have a few number of distinct values for each item** is incorrect because this is only the exact opposite of the correct answer. Remember that the more distinct partition key values your workload accesses, the more those requests will be spread across the partitioned space. Conversely, the less distinct partition key values, the less evenly spread it would be across the partitioned space, which effectively slows the performance.

The option that says: **Avoid using a composite primary key, which is composed of a partition key and a sort key** is incorrect because as mentioned, a composite primary key will provide more partition for the table and in turn, improves the performance. Hence, it should be used and not avoided.





OTHER USE CASE - handle frequent schema changes.

A company is in the process of migrating their applications to AWS. One of their systems requires a database that can scale globally and handle frequent schema changes. The application should not have any downtime or performance issues whenever there is a schema change in the database. It should also provide a low latency response to high-traffic queries.

Which is the most suitable database solution to use to achieve this requirement?

- An Amazon RDS instance in Multi-AZ Deployments configuration
- Redshift
- Amazon DynamoDB
- An Amazon Aurora database with Read Replicas



Before we proceed in answering this question, we must first be clear with the actual definition of a “**schema**“. Basically, the english definition of a schema is: _a representation of a plan or theory in the form of an outline or model_.

Just think of a schema as the “structure” or a “model” of your data in your database. Since the scenario requires that the schema, or the structure of your data, changes frequently, then you have to pick a database which provides a non-rigid and flexible way of adding or removing new types of data. This is a classic example of choosing between a relational database and non-relational (NoSQL) database.

![](https://media.tutorialsdojo.com/2019-03-08_21-57-30-7860e883ac634eb2e771a5f4694cbafa.png)

A relational database is known for having a rigid schema, with a lot of constraints and limits as to which (and what type of ) data can be inserted or not. It is primarily used for scenarios where you have to support complex queries which fetch data across a number of tables. It is best for scenarios where you have complex table relationships but for use cases where you need to have a flexible schema, this is not a suitable database to use.

For NoSQL, it is not as rigid as a relational database because you can easily add or remove rows or elements in your table/collection entry. It also has a more flexible schema because it can store complex hierarchical data within a single item which, unlike a relational database, does not entail changing multiple related tables. Hence, the best answer to be used here is a NoSQL database, like DynamoDB. When your business requires a low-latency response to high-traffic queries, taking advantage of a NoSQL system generally makes technical and economic sense.

Amazon DynamoDB helps solve the problems that limit the relational system scalability by avoiding them. In DynamoDB, you design your schema specifically to make the most common and important queries as fast and as inexpensive as possible. Your data structures are tailored to the specific requirements of your business use cases.

Remember that a relational database system **does not scale** well for the following reasons:

– It normalizes data and stores it on multiple tables that require multiple queries to write to disk.

– It generally incurs the performance costs of an ACID-compliant transaction system.

– It uses expensive joins to reassemble required views of query results.

For **DynamoDB**, it scales well due to these reasons:

– Its **schema flexibility** lets DynamoDB store complex hierarchical data within a single item. DynamoDB is not a totally _schemaless_ database since the very definition of a schema is just the model or structure of your data.

– Composite key design lets it store related items close together on the same table.


## II. Capacity Modes & Throughput

DynamoDB offers two capacity modes for processing reads and writes on your tables.

### 1. On-Demand Capacity Mode
-   **How it works:** DynamoDB instantly accommodates your workload as it ramps up or down. You pay per request for the data reads and writes your application performs.
-   **Use Case:** Ideal for **new applications, unpredictable workloads, or spiky traffic**. It eliminates the need for capacity planning.
-   **Cost:** More expensive per-request than provisioned capacity if traffic is high and predictable.

### 2. Provisioned Capacity Mode
-   **How it works:** You specify the number of reads and writes per second that you require for your application. You can use **Auto Scaling** to automatically adjust your table’s capacity based on the specified utilization rate to maintain performance while reducing cost.
-   **Read Capacity Unit (RCU):**
    -   1 RCU = 1 strongly consistent read of up to 4 KB/s.
    -   1 RCU = 2 eventually consistent reads of up to 4 KB/s.
-   **Write Capacity Unit (WCU):**
    -   1 WCU = 1 write of up to 1 KB/s.
-   **Use Case:** Best for **predictable, consistent traffic** where you can forecast capacity requirements.
-   **Throttling:** If you exceed your provisioned throughput, requests will be throttled, resulting in a `ProvisionedThroughputExceededException`.

---

## III. Key Features

### DynamoDB Accelerator (DAX)
-   **What it is:** A fully managed, highly available, in-memory cache for DynamoDB.
-   **Benefit:** Delivers up to a 10x performance improvement – from milliseconds to **microseconds** – even at millions of requests per second.
-   **How it works:** DAX is API-compatible with DynamoDB. You point your application to the DAX endpoint, and it handles caching reads. Writes are passed through to DynamoDB.
-   **Use Case:** Solves the "hot key" problem (too many reads on a single item) and accelerates read-heavy workloads.

### DynamoDB Streams
-   **What it is:** A time-ordered sequence of item-level modifications (create, update, delete) in a DynamoDB table. It's an event log.
-   **How it works:** When enabled, any change to the table is captured in a stream. You can then have services like [[Lambda]] consume this stream to trigger actions.
-   **Use Case:** Event-driven programming, cross-region replication, sending notifications, etc.
-   **Retention:** Data is retained in the stream for **24 hours**. For longer retention, you can use [[Kinesis]] Data Streams for DynamoDB.

### Global Tables
-   **What it is:** A fully managed, **multi-region, active-active** database.
-   **How it works:** You create replica tables in multiple AWS Regions. DynamoDB automatically propagates data changes between the regions.
-   **Use Case:**
    -   **Disaster Recovery (DR):** Provides a robust DR solution with a low RTO and RPO.
    -   **Low-Latency Global Reads/Writes:** Serve users from the closest AWS region to reduce latency.
-   **Prerequisite:** DynamoDB Streams must be enabled.

### Time to Live (TTL)
-   A feature that allows you to define a per-item timestamp to determine when an item is no longer needed. DynamoDB automatically deletes expired items at no cost.
-   **Use Case:** Managing session data, logs, and other transient information.

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Serverless:** No servers to manage, patch, or scale, which significantly reduces operational burden.
-   **Monitoring:** Deep integration with CloudWatch for metrics and alarms. Use CloudWatch Contributor Insights to identify the most frequently accessed keys.

### 2. Security
-   **IAM Control:** Access is fully controlled by IAM policies at the table and item level.
-   **Encryption:** Default encryption at rest using AWS-owned keys. You can also use AWS managed keys (KMS) or customer-managed keys. Encryption in flight via TLS.
-   **VPC Endpoints:** Allows EC2 instances in a VPC to access DynamoDB without traversing the public internet.

### 3. Reliability
-   **Multi-AZ by Default:** Data is synchronously replicated across three facilities (AZs) in a region, providing high availability and durability.
-   **Backup and Restore:** Provides on-demand backups and Point-In-Time Recovery (PITR), which allows you to restore your table to any second during the preceding 35 days.

### 4. Performance Efficiency
-   **Consistent Performance:** Delivers single-digit millisecond latency that does not degrade as the dataset grows.
-   **DAX Caching:** Provides microsecond read latency for caching layers.
-   **Global Tables:** Delivers fast, local read and write performance for globally distributed applications.

### 5. Cost Optimization
-   **Pay-per-what-you-use:** With On-Demand mode, you pay only for the reads and writes you perform. With Provisioned mode, Auto Scaling helps match capacity to demand, avoiding overprovisioning.
-   **No Upfront Costs:** No licensing or hardware costs.
-   **TTL:** Free deletion of expired items saves on storage and write costs associated with manual deletion.
