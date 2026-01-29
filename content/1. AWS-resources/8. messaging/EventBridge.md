# Amazon EventBridge

![[Pasted image 20221101205129.png]]

> [!NOTE] What is Amazon EventBridge?
> Amazon EventBridge is a serverless event bus that makes it easy to connect applications together using data from your own applications, integrated Software-as-a-Service (SaaS) applications, and AWS services.

> [!TIP] TLDR
> EventBridge is a central, serverless messaging service that routes events from various sources to a wide array of targets. It's the backbone of event-driven architectures in AWS.

---

## I. Core Concepts

-   **Event-Driven Architecture:** EventBridge enables you to build loosely coupled, event-driven architectures. Producers emit events without knowledge of the consumers.
-   **Event Format:** Events are represented as JSON objects. The event JSON is structured and typed, which is beneficial for custom code and Lambda integrations.
-   **Scheduling:** You can generate events on a schedule using cron-like expressions (e.g., for running cron jobs).
-   **Event Pattern Matching:** Rules can filter events based on their content, allowing you to route specific events to specific targets.
-   **Archive and Replay:** You can archive events and replay them later, which is useful for testing, debugging, or reprocessing historical data.

---

## II. Event Buses

An event bus is a pipeline that receives events. EventBridge supports different types of event buses.

| Event Bus Type | Description | Use Case |
| :--- | :--- | :--- |
| **Default Event Bus** | A pre-built bus that receives events from AWS services in your account. | Responding to state changes in your AWS resources (e.g., an EC2 instance terminating). |
| **Partner Event Bus** | Receives events from SaaS partner applications (e.g., Zendesk, Datadog). | Integrating third-party applications directly into your AWS environment. |
| **Custom Event Bus** | A bus you create to receive events from your own custom applications. | Decoupling your own microservices. |

> [!IMPORTANT]
> Event buses support resource-based policies, allowing you to receive events from other AWS accounts, enabling cross-account communication.

---

## III. Sources and Targets

EventBridge has a vast number of integrations.

-   **Common Sources:**
    -   AWS Services (EC2, S3, CodeBuild, etc.)
    -   AWS CloudTrail (for any API call)
    -   AWS Trusted Advisor
    -   Scheduled Events (cron)
    -   Your own applications
    -   Third-party SaaS applications
-   **Common Targets:**
    -   AWS Lambda
    -   Amazon SQS
    -   Amazon SNS
    -   AWS Step Functions
    -   Amazon Kinesis Streams & Firehose
    -   AWS Batch
    -   Amazon ECS
    -   AWS Systems Manager (SSM)
    -   Third-party APIs via API Destinations

---



**Amazon EventBridge (Amazon CloudWatch Events)** is a serverless event bus that makes it easy to connect applications together. It uses data from your own applications, integrated software as a service (SaaS) applications, and AWS services. This simplifies the process of building event-driven architectures by decoupling event producers from event consumers. This allows producers and consumers to be scaled, updated, and deployed independently. Loose coupling improves developer agility in addition to application resiliency.

![](https://media.tutorialsdojo.com/eventbridge-diagram-sample.jpg)

You can use Amazon EventBridge (Amazon CloudWatch Events) to run Amazon ECS tasks when certain AWS events occur. You can set up an EventBridge rule that runs an Amazon ECS task whenever a file is uploaded to a certain Amazon S3 bucket using the Amazon S3 PUT operation.

## IV. Well-Architected Framework Perspective

### 1. Reliability
-   **Decoupling:** By decoupling producers from consumers, EventBridge improves the fault tolerance of your system. The failure of a consumer does not impact the producer.
-   **Serverless:** As a managed, serverless offering, EventBridge is highly available and scalable by default, with built-in fault tolerance across multiple Availability Zones.
-   **Retry Policies:** You can configure retry policies and dead-letter queues (DLQs) for targets, ensuring that events are not lost if a target is temporarily unavailable.

### 2. Performance Efficiency
-   **Asynchronous Processing:** Enables asynchronous workflows, allowing producers to offload tasks without waiting for a response, improving application responsiveness.
-   **Scalability:** Scales automatically to handle high volumes of events without requiring you to manage any underlying infrastructure.

### 3. Operational Excellence
-   **Observability:** Integrates with AWS CloudWatch and AWS X-Ray, providing metrics and traces to monitor your event-driven applications.
-   **Simplicity:** Simplifies the architecture by removing the need for custom polling mechanisms or complex point-to-point integrations.

### 4. Security
-   **IAM & Resource Policies:** Access to event buses and rules is controlled through fine-grained IAM and resource-based policies.
-   **In-Transit Encryption:** All events are encrypted in transit using TLS.
-   **Private Connectivity:** You can use VPC endpoints to send and receive events without traversing the public internet.

### 5. Cost Optimization
-   **Pay-per-Event:** You pay only for the events published to the event bus. There are no idle costs, making it highly cost-effective for event-driven architectures.
-   **Free Tier:** Includes a generous free tier for events published from AWS services.
