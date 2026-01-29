# Amazon Simple Notification Service (SNS)

![[Pasted image 20221101163353.png]]

> [!NOTE] What is Amazon SNS?
> Amazon Simple Notification Service (SNS) is a fully managed messaging service for both application-to-application (A2A) and application-to-person (A2P) communication.

> [!TIP] TLDR
> SNS is a publish/subscribe (Pub/Sub) messaging service. A single message is published to a "topic" and broadcast to many different subscribers simultaneously.

---

## I. Core Concepts

-   **Publish/Subscribe (Pub/Sub) Model:**
    -   **Producers** publish messages to a central **Topic**.
    -   **Subscribers** subscribe to the topic to receive messages.
    -   This creates a "fan-out" pattern where one event can trigger multiple downstream actions in parallel.
-   **Topics:** A topic is a logical access point and communication channel. Topic names must be unique within an account.
-   **Subscribers:** SNS can deliver messages to a wide variety of subscriber types:
    -   Amazon SQS
    -   AWS Lambda
    -   HTTP/S endpoints
    -   Email / Email-JSON
    -   SMS text messages
    -   Mobile Push Notifications (Apple, Google, Fire OS)
    -   Amazon Kinesis Data Firehose

---

## II. Key Features & Patterns

### 1. SNS + SQS (Fan-Out Pattern)
-   This is a very common and powerful architecture pattern for building decoupled and resilient systems.
-   An SNS topic fans out a message to multiple SQS queues. Each queue can then be processed independently by its own set of consumers.
-   This ensures that each downstream system gets a copy of the message and can process it at its own pace.
-   **Important:** You must configure the SQS queue's access policy to allow the SNS topic to send messages to it.

![[Pasted image 20250724101801.png]]

### 2. Message Filtering
-   Subscribers can define a **filter policy** so that they only receive a subset of the messages published to a topic.
-   Filtering is based on message attributes (metadata about the message).

### 3. Message Ordering and Duplication
-   **Standard Topics (Default):**
    -   Provide **at-least-once** delivery.
    -   Do **not** guarantee message ordering. Messages may be delivered out of order from how they were published.
-   **FIFO Topics:**
    -   Provide **exactly-once** delivery.
    -   Preserve **strict message ordering**.
    -   **Limitation:** Can only have SQS FIFO queues as subscribers.

### 4. Security
-   **Encryption:** Supports encryption in-transit (TLS) and at-rest (using AWS KMS).
-   **Access Control:** Use IAM policies to control who can publish to a topic. Use topic policies (similar to S3 bucket policies) to control cross-account access and subscriber permissions.
-   **VPC Endpoints:** Publish messages from within your VPC without traversing the public internet.
-   **AWS X-Ray:** Can be enabled to trace messages as they pass through SNS.

---

## III. Well-Architected Framework Perspective

### 1. Reliability
-   **Decoupling:** The pub/sub model decouples producers from consumers, increasing the overall system's resilience. A failure in a subscriber does not impact the producer or other subscribers.
-   **Durability:** SNS provides durable storage, storing multiple copies of a message across multiple Availability Zones before acknowledging receipt to the sender.
-   **Retries:** Implements a multi-phase retry policy for delivering messages to subscribers like Lambda or HTTP endpoints, increasing the likelihood of successful delivery.

### 2. Performance Efficiency
-   **High Throughput & Scalability:** SNS is a fully managed service that scales automatically to handle high message throughput.
-   **Parallel Processing:** The fan-out pattern enables massive parallel processing of messages, improving overall system performance.

### 3. Operational Excellence
-   **Serverless:** As a serverless offering, SNS removes the operational burden of managing messaging infrastructure.
-   **Monitoring:** Integrates with Amazon CloudWatch to provide metrics on message delivery, failures, and filter rates.

### 4. Security
-   **Layered Security:** Provides multiple layers of security, including encryption, fine-grained access control with IAM and topic policies, and private network connectivity.

### 5. Cost Optimization
-   **Pay-as-you-go:** You pay only for the number of messages you publish and the number of deliveries made. There are no minimum fees or idle costs.
-   **Efficient Architecture:** The pub/sub model can be more cost-effective than point-to-point integrations, as a single published message can serve many downstream systems.




## Features
- subscriber async model
- one producer multiple consumers/subscribers
- up to 12 million subscribtions per topic
- up to 100k topics

## Sources
- [[CloudWatch]] alarms
- [[1. AWS-resources/9. scalabily/ASG]] Notifications
- AWS Budgets [[AWS Billing and Cost Management]]
- [[Lambda]]
- [[DynamoDB]]
- Cloudformation
- ...

## Targets
- [[Kinesis]] Data Firehouse
- [[SQS]]
- [[Lambda]]
- HTTP
- E-Mail
- push
- sms

## Topic Publish
- create a topic
- add subscriptions to topic
- publish to the topic

## Direct Publish
- for mobile apps
- create platform app
- create platform endpoint
- publish to endpoint
- Google GCM
- Apple APNS
- Amazon ADM ...

## Security
- https by default
- at rest using [[KMS]]
- client side optional
- iam for access control
- sns access policies, resource based for cross account or other services

## Fifo
- same as [[SQS]] Fifo

## Filtering
- json policies on a subscriber 
- will only recive msg which match the filter
- can be used with fan out to split sns msgs to multiple deticated [[SQS]] queues