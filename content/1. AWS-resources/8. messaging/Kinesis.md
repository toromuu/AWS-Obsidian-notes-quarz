# Amazon Kinesis

![[Pasted image 20221101120425.png]]

> [!NOTE] What is Amazon Kinesis?
> Amazon Kinesis makes it easy to collect, process, and analyze real-time, streaming data so you can get timely insights and react quickly to new information. It is a managed alternative to Apache Kafka.

> [!TIP] TLDR
> Kinesis is a suite of services for real-time data streaming and processing. It's generally more complex and expensive than SQS but offers higher performance and more advanced features for streaming workloads.

---

## I. Kinesis Services Overview

Kinesis is composed of several distinct services designed for different stages of the data streaming pipeline.

![[Pasted image 20250724101855.png]]

| Service | Purpose | Key Feature |
| :--- | :--- | :--- |
| **Kinesis Data Streams** | **Ingest:** Low-latency, large-scale data ingestion from hundreds of thousands of sources. | Durable, replayable, ordered records. The core data ingestion service. |
| **Kinesis Data Firehose**| **Deliver:** Reliably load streaming data into data lakes, data stores, and analytics tools. | "ETL without servers." Transforms and delivers data, no stream management. |
| **Kinesis Data Analytics**| **Process:** Analyze streaming data in real-time with SQL or Apache Flink. | Real-time analytics and complex event processing on data from Streams or Firehose. |

---

## II. Kinesis Data Streams

Data Streams is the core ingestion service, built around the concept of **shards**.

### 1. Shards
-   A **stream** is a logical grouping of one or more **shards**.
-   A **shard** is the base unit of throughput, an ordered, append-only log of records.
-   **Write Capacity:** 1 MB/s or 1,000 records/s per shard.
-   **Read Capacity:** 2 MB/s per shard (shared across all consumers).
-   **Billing:** You are billed per provisioned shard-hour.
-   **Scaling:** You can dynamically change the number of shards (resizing) by splitting or merging them to adjust stream capacity.

### 2. Records
-   A **record** is the unit of data stored in a stream. It consists of:
    -   **Sequence Number:** A unique identifier for each record within its shard, assigned by Kinesis.
    -   **Partition Key:** A string you provide (e.g., `userID`, `sessionID`) that determines which shard the record is sent to. Records with the same partition key always go to the same shard, ensuring order for that key.
    -   **Data Blob:** Your actual data, up to 1 MB in size.

### 3. Data Retention & Immutability
-   **Retention Period:** Data is retained for **24 hours by default**, extendable up to **365 days**.
-   **Immutability:** Once a record is written to a stream, it cannot be deleted or modified.
-   **Replayability:** Consumers can re-read (replay) data from any point within the retention period.

### 4. Consumers
-   Multiple consumer applications can read from the same stream.
-   If total read throughput exceeds the 2 MB/s per-shard limit, you must increase the number of shards.
-   **Kinesis Client Library (KCL):** A library that helps you build consumer applications, handling complex issues like checkpointing, worker coordination, and shard leasing.

---

## III. Kinesis Data Firehose

Firehose is the easiest way to load streaming data into destinations.

-   **Fully Managed:** No shards, streams, or throughput to manage. It's fully serverless.
-   **Near Real-Time:** Buffers data and delivers it to destinations with a latency of 60 seconds or more.
-   **Data Transformation:** Can invoke an AWS Lambda function to transform incoming data before delivery.
-   **Data Format Conversion:** Can convert data formats (e.g., from JSON to Parquet or ORC) before storing in S3.
-   **Destinations:**
    -   Amazon S3 (primary destination)
    -   Amazon Redshift (via S3)
    -   Amazon OpenSearch Service (formerly Elasticsearch)
    -   Splunk
    -   HTTP endpoints

---

Firehose is a fully managed service for delivering real-time streaming data to destinations such as Amazon Simple Storage Service (Amazon S3), Amazon Redshift, Amazon OpenSearch Service, Splunk, and any custom HTTP endpoint or HTTP endpoints owned by supported third-party service providers, including Datadog, Dynatrace, LogicMonitor, MongoDB, New Relic, and Sumo Logic.

Firehose cannot directly write into a DynamoDB table
## IV. Kinesis Data Analytics

-   **Real-Time Processing:** Perform real-time analytics on data from Kinesis Data Streams or Firehose.
-   **SQL & Flink:**
    -   **Kinesis Data Analytics for SQL:** Use standard SQL to query data streams.
    -   **Kinesis Data Analytics for Apache Flink:** Build sophisticated Java or Scala applications using the Apache Flink framework.
-   **Use Cases:** Time-series analytics, real-time dashboards, and complex event processing (e.g., identifying patterns across multiple events).

---

## Example Apigateway - Amazon Kinesis Data Analytics

A logistics company is building a multi-tier application to track the location of its trucks during peak operating hours. The company wants these data points to be accessible in real-time in its analytics platform via a REST API. The company has hired you as an AWS Certified Solutions Architect Associate to build a multi-tier solution to store and retrieve this location data for analysis.

Which of the following options addresses the given use case?

You can use Kinesis Data Analytics to transform and analyze streaming data in real-time with Apache Flink. Kinesis Data Analytics enables you to quickly build end-to-end stream processing applications for log analytics, clickstream analytics, Internet of Things (IoT), ad tech, gaming, etc. The four most common use cases are streaming extract-transform-load (ETL), continuous metric generation, responsive real-time analytics, and interactive querying of data streams. Kinesis Data Analytics for Apache Flink applications provides your application 50 GB of running application storage per Kinesis Processing Unit (KPU).

Amazon API Gateway is a fully managed service that allows you to publish, maintain, monitor, and secure APIs at any scale. Amazon API Gateway offers two options to create RESTful APIs, HTTP APIs and REST APIs, as well as an option to create WebSocket APIs.

Amazon API Gateway: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q57-i1.jpg)

 via - [https://aws.amazon.com/blogs/aws/amazon-rds-custom-for-oracle-new-control-capabilities-in-database-environment/](https://aws.amazon.com/blogs/aws/amazon-rds-custom-for-oracle-new-control-capabilities-in-database-environment/)

For the given use case, you can use Amazon API Gateway to create a REST API that handles incoming requests having location data from the trucks and sends it to the Kinesis Data Analytics application on the back end.

Amazon Kinesis Data Analytics: 

![](https://d1.awsstatic.com/architecture-diagrams/Product-Page-Diagram_Amazon-Kinesis-Data-Analytics_HIW.82e3aa53a5c87db03c766218b3d51f1a110c60eb.png)




Category: CSAA – Design High-Performing Architectures

A healthcare organization wants to build a system that can predict drug prescription abuse. The organization will gather real-time data from multiple sources, which include Personally Identifiable Information (PII). It’s crucial that this sensitive information is anonymized prior to landing in a NoSQL database for further processing.

Which solution would meet the requirements?

- Create a data lake in Amazon S3 and use it as the primary storage for patient health data. Use an S3 trigger to run an AWS Lambda function that performs anonymization. Send the anonymized data to Amazon DynamoDB.
- Stream the data in an Amazon DynamoDB table. Enable DynamoDB Streams, and configure a function that performs anonymization on newly written items.
- Ingest real-time data using Amazon Kinesis Data Stream. Use an AWS Lambda function to anonymize the PII, then store it in Amazon DynamoDB.
- Deploy an Amazon Data Firehose stream to capture and transform the streaming data. Deliver the anonymized data to Amazon Redshift for analysis.

Incorrect

**Amazon Kinesis Data Streams (KDS)** is a massively scalable and durable real-time data streaming service. KDS can continuously capture gigabytes of data per second from hundreds of thousands of sources.

![How Amazon Kinesis Data Streams works](https://media.tutorialsdojo.com/product-page-diagram_Amazon-Kinesis-Data-Streams.074de94302fd60948e1ad070e425eeda73d350e7.png "How Amazon Kinesis Data Streams works")

Kinesis Data Streams integrates seamlessly with AWS Lambda, which can be utilized to transform and anonymize the Personally Identifiable Information (PII) in transit prior to storage. This ensures that sensitive information is appropriately anonymized at the earliest opportunity, significantly reducing the risk of any data breaches or privacy violations. Finally, the anonymized data is stored in Amazon DynamoDB, a NoSQL database suitable for handling the processed data.

Hence, the correct answer is: **Ingest real-time data using Amazon Kinesis Data Stream. Use an AWS Lambda function to anonymize the PII, then store it in Amazon DynamoDB.**

The option that says: **Create a data lake in Amazon S3 and use it as the primary storage for patient health data. Use an S3 trigger to run an AWS Lambda function that performs anonymization. Send the anonymized data to Amazon DynamoDB** is incorrect. This approach only doesn’t guarantee the anonymization of data before it lands on DynamoDB. The data will first be stored in S3 and then anonymized, potentially exposing sensitive information. This violates the principle of ensuring PII is anonymized prior to storage.

The option that says: **Stream the data in an Amazon DynamoDB table. Enable DynamoDB Streams, and configure a function that performs anonymization on newly written items** is incorrect. DynamoDB streams typically operate on changes to data that has already been written to the database. Therefore, the PII will be stored in DynamoDB before the anonymization function is triggered, which is a potential privacy concern.

The option that says: **Deploy an Amazon Data Firehose stream to capture and transform the streaming data. Deliver the anonymized data to Amazon Redshift for analysis** is incorrect. The requirement was to store the data in a NoSQL database. Amazon Redshift is primarily a data warehousing solution built on a relational database model, not a NoSQL model, which makes this option unsuitable to meet the given requirements.



## V. Security

-   **Encryption:** Supports in-flight (TLS) and at-rest (KMS) encryption. Client-side encryption is also possible.
-   **Private Access:** Use VPC endpoints to access Kinesis services from within your VPC without traversing the public internet.
-   **IAM:** Access is controlled via fine-grained IAM policies.

---

## VI. Well-Architected Framework Perspective

### 1. Reliability
-   **Durability:** Data Streams automatically replicates data across three Availability Zones.
-   **Decoupling:** Kinesis services decouple data producers from consumers, increasing the resilience of the overall system.
-   **Replayability (Streams):** The ability to replay data from Streams allows for recovery from consumer-side failures.

### 2. Performance Efficiency
-   **High Throughput:** Designed for high-throughput, real-time data ingestion and processing.
-   **Scalability:** Both Streams (by adding shards) and Firehose/Analytics (automatically) can scale to handle massive volumes of data.

### 3. Operational Excellence
-   **Managed Services:** As fully managed services, Kinesis reduces the operational burden of running and maintaining a streaming data pipeline.
-   **Monitoring:** Integrates with Amazon CloudWatch for monitoring key metrics (e.g., `GetRecords.Latency`, `PutRecord.Success`). Shard-level metrics can be enabled for detailed monitoring.

### 4. Security
-   **Comprehensive Security:** Provides multiple layers of security, including encryption, private network access, and fine-grained IAM controls.

### 5. Cost Optimization
-   **Pay-as-you-go:** You pay for what you use (e.g., per shard-hour for Streams, per GB ingested for Firehose).
-   **Serverless:** Firehose and Analytics are serverless, eliminating idle capacity costs. For Streams, you can scale the number of shards to match your throughput needs, avoiding over-provisioning.
    
4. Message sent gets a "sequence key"
    
5. Shard balancing is done be key and should be chosen wisely.
    
6. You might get `ProvisionedThroughputExceeded` if go over the limit, use retry or exponential backoff to reduce rate.
    
    1. Happens when you exceed the limit MB/s or TPS per shard
    2. Make sure you don't have a hot shard
    3. **Solution: Increase shard and/or ensure a good partition key (high cardinality)**
7. Consumers
    
    1. Can use CLI/SDK or client libraries aka KCL (Node, python etc)
    2. KCL uses DynamoDB to checkpoint offsets and track other workers to share among shards
8. **KCL**
    
    1. It is a Java library that helps read record from a Kinesis stream with distributed applications sharing the read workload
    2. Rule: Each shard is to be read from only one KCL instance e.g. 4 shards = max 4 KCL instances
    3. Progress of KCL instances is checkpointed into DynamoDB
    4. KCL can run on EC2, beanstalk or on-prem
    5. **Records are read in order at the shard level**
    
![[Pasted image 20250724101921.png]]

## IV. Firehose

1. Fully managed, no administration, automatic scaling and serverless
2. Load data into Redshift, S3, ES, Splunk
3. Near real-time — 60s latency minimum for non-full batches or 32MB of data at a time
4. Supports many data formats, conversions, transformations and compression
5. Can convert incoming data into another format before storing e.g. JSON → ORC
6. Only pay for the data going through firehose

![[Pasted image 20250724101930.png]]
## V. Kinesis Data Streams vs Firehose

1. Kinesis Data Stream
    
    1. Write custom code for producer and consumer
    2. Real-time (~200ms)
    3. Must manage scaling (shard splitting and merging)
    4. Data storage for 1-7 days, replay capability, multi-consumers
2. Firehose
    
    1. Fully managed, send to S3/ES/Splunk/Redshift
    2. Serverless data transformation with lambda
    3. Near real-time (60s)
    4. Automated scaling
    5. No data storage

## VI. Kinesis Analytics

1. Perform real-time analytics on Kinesis Streams using SQL
2. Pay for actual consumption rate
3. Can create streams out of query results
4. Kinesis Data Analytics
    1. Auto scaling
    2. Managed
    3. Real-time

## VII. Kinesis vs SQS FIFO

Assuming 100 trucks, 5 shards and 1 FIFO queue

**Kinesis Data Streams**

1. Avg 20 trucks per shard
2. Trucks will have their data ordered within each shard with partition key is `truck_id`
3. Max consumers in parallel = 5
4. Can receive up to 5MB/s of data
5. Can handle large real-time data compared to SQS FIFO
6. **Guaranteed ordering using partition key**

**SQS FIFO**

1. Only one FIFO queue
2. 100 GroupIDs
3. 100 consumers (one per GroupID)
4. 300msgs/s or 3000 (when using batches)

## VIII. SQS vs SNS vs Kinesis
![[Pasted image 20250724101944.png]]
**Kinesis use cases**

1. Routing related records to the same record processor (as in streaming MapReduce).
2. Ordering of records.
3. Ability for multiple applications to consume the same stream concurrently.
4. Ability to consume records in the same order a few hours later.

**SQS use cases**

1. Messaging semantics (such as message-level ack/fail) and visibility timeout.
2. Individual message delay.
3. Dynamically increasing concurrency/throughput at read time.
4. Leveraging Amazon SQS’ ability to scale transparently e.g. you buffer requests and the load changes as a result of occasional load spikes.

## IX. Kinesis Tips

1. **You can increase per-shard limit for reads if facing hot shard using `UpdateShardCount` API.**
2. Kinesis Data Streams can automatically encrypt sensitive data as a producer enters it into a stream. It uses KMS master keys for encryption.
3. You are charged for each shard at an hourly rate.
4. You can create Directed Acyclic Graphs (DAGs) of Amazon Kinesis Applications and data streams.
5. **Each shard can support up to five read transactions per second.**
6. If the shard iterator expires immediately before you can use it, this might indicate that the DynamoDB table used by Kinesis does not have enough capacity to store the lease data. This situation is more likely to happen if you have a large number of shards. To solve this problem, increase the write capacity assigned to the shard table.
7. You can privately access Kinesis Data Streams APIs from your Amazon Virtual Private Cloud (VPC) by creating VPC Endpoints. With VPC Endpoints, the routing between the VPC and Kinesis Data Streams is handled by the AWS network without the need for an Internet gateway, NAT gateway, or VPN connection.
8. You can encrypt using SSE or write encrypted data directly to stream.
9. A Kinesis data stream stores records from 24 hours by default, up to 168 hours.
    1. You can increase the retention period up to 168 hours using the `IncreaseStreamRetentionPeriod` operation.
    2. You can decrease the retention period down to a minimum of 24 hours using the `DecreaseStreamRetentionPeriod` operation.





## Features
- region scoped
- real time data streaming service
- gigabytes of data per second
- 100ks of sources
- 2MBs/shard default shared between all consumers of kinesis streams
- use enhanced fan out to support multiple consumers, each consumer gets the 2mbs/shard
- 1mbs input per shard 
- shards need to be provioned ahead of time
- consume records up to 7 days later
- multi applications consume the same stream
- keep order of records
- routing related records to the same consumer

## Kineis Data Streams Detail
- shards which split data and computing power

### Record
- entry in kinesis
- parition key which targets the shard
- data blob (up to 1mb)
- Producers can set 1mbs and 1000msg per sec per SHARD

#### Consumer
- recieves partion key, secuence number and blob
- thoughput 2mbs per sec shared for all consumers
- enhances 2mb per sec per consumer
- apps using sdk
- [[Lambda]]
- kinesis firehouse
- kinesis data analytics

### Retention
- between 1 and 365 days
- can replay data
- immutabilty

### Modes

#### Provisoned Mode 
- choose numer of shards, scale manualy
- 1mbs in 2 mbs sec out per shard
- pay per shard per hour

#### On demand
- default capacity provisoned (4mbs)
- scales on throughput peak observed within the last 30 days
- pay per hour and data in out per GB

### Security
- [[KMS]] at rest
- https in flight
- [[IAM - Identities]] for access
- can also use client side encryption
- [[VPC]] endpoint for access from [[VPC]]
- monitor with [[CloudTrail]]

## Kinesis Streams vs Firehouse
- Streams to capture data in real time, and ingest at scale
- Firehouse to load streaming into aws data stores
- Firehouse is not real time
- Firehouse has close ended consumer options
- Firehouse has a single target

## Firehouse
- load steaming data into data stores/lakes and analytic tools
- serverless
- scales to data throughput
- aws managed
- batch
- transform
- encrypt
- SINGLE consumer

### Cost
- pay per Data send
- near real time (60 sec minimum)

### Producers
- Clients
- Apps
- SDK
- Kinesis Agent
- AWS IOT
- [[CloudWatch]] logs and events
- kinesis data streams

### Targets
- [[S3]]
- [[Redshift]]
- Elasticsearch
- Splunk
- custom http endpoints

## Data Analytics for SQL Application
- serverless
- pay per consumption rate
- read from Data Streams or Firehouse
- use SQL Statements while refrencing [[S3]]
- send againt to another Kinesis Stream or Firehouse
- stores data

### Usage
- Real Time anaytics

## Data Anaytics for Apache Flink
- Use Flink (Java, Scala or SQL) to process or analyse streaming data
- provison compute resources
- parallel computing
- automatic scaling
- backups
- any apache flink feature
- uses aws manged cluster behind the scenes

## Sources
- Kinesis Data Steams
-  [[MSK]]

## Usage
- more powerful queries
- run complex queries

## Data Ordering in SQS vs Kinesis
- kinesis your producers need to use the same partition/shard key for related data
- in [[SQS]] there is no ordering
- in [[SQS]] FIFO there is only one consumer and order stays the same
- in [[SQS]] FIFO queue if you want to send related data to diffrent consumers you use a group id, which works then similar to kinesis

### [[SQS]] VS [[SNS]] VS [[Kinesis]]

#### [[SQS]] 
- pull data then delete message via api call from consumer
- Message is processed by exacly one consumer (hopefully)
- as many workers at you want
- scales indefiently
- need fifo for order

#### [[SNS]]
- push same data to multiple subscribers
- data is not persistent
- fan out to combine with SQS

#### Kinesis
- standard 2mb per shard pull data
- consumers can consume data concurrently
- enhanced fan ut 2mb per shard per consumer, push data
- limited amount of consumers (by shard)
- replay data
- ment for real time big data
- ordering at shard level
- data will expire after x days