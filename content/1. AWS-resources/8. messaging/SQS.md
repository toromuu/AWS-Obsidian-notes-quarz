# Amazon Simple Queue Service (SQS)

![[Pasted image 20221101125233.png]]

> [!NOTE] What is Amazon SQS?
> Amazon Simple Queue Service (SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications.

> [!TIP] TLDR
> SQS is AWS's standard message queue service. It's used to reliably store messages as they travel between different parts of a system. It offers virtually unlimited scaling and is a cornerstone of many cloud-native architectures.

---

## I. Core Concepts

-   **Decoupling:** SQS allows different components of an application (producers and consumers) to communicate asynchronously. The producer adds a message to the queue and can immediately move on, while the consumer processes the message at its own pace.
-   **Producers & Consumers:**
    -   **Producers:** Components that send messages to the queue.
    -   **Consumers:** Components that poll the queue, retrieve messages, process them, and then delete them from the queue.
-   **Scalability:** SQS offers virtually unlimited throughput and can store an unlimited number of messages in a queue. It scales automatically.
-   **Message Retention:** By default, messages are retained for 4 days. This can be configured to be as short as 60 seconds or as long as 14 days.
-   **Message Size:** Messages are limited to 256 KB of text. For larger messages, the **SQS Extended Client Library** can be used, which stores the message payload in S3 and sends only a reference to it in the SQS message.

![[Pasted image 20250724101626.png]]

---




![[Pasted image 20250729082818.png]]




## II. Queue Types

### 1. Standard Queues (Default)
-   **Throughput:** Nearly unlimited.
-   **Delivery:** **At-least-once delivery.** This means a message is delivered at least once, but occasionally, more than one copy of a message might be delivered. Your application must be idempotent to handle this.
-   **Ordering:** **Best-effort ordering.** Messages are generally delivered in the order they are sent, but it is not guaranteed.

### 2. FIFO (First-In, First-Out) Queues
-   **Throughput:** Limited (300 messages/sec without batching; 3,000 messages/sec with batching).
-   **Delivery:** **Exactly-once processing.** Duplicates are not introduced into the queue.
-   **Ordering:** **Strictly preserved order.** The order in which messages are sent and received is guaranteed.
-   **Message Groups:** FIFO queues use a `MessageGroupId` to group related messages. Messages within the same group are always processed in order by a single consumer.

	SQS FIFO (First-In-First-Out) queues are designed for exactly-once message processing with order preservation. They prevent duplicate deliveries, making them ideal for transactional workflows such as registration or permit submissions. FIFO queues guarantee that each message is delivered and processed once and only once, which satisfies the application’s reliability and data integrity requirements.
---

## III. Key Features

### 1. Visibility Timeout
-   When a consumer polls a message, it becomes "invisible" to other consumers for a period of time called the **Visibility Timeout** (default: 30 seconds).
-   This prevents multiple consumers from processing the same message simultaneously.
-   The consumer is expected to process and delete the message within this timeout. If it fails to do so, the message becomes visible again and another consumer can process it.
-   The `ChangeMessageVisibility` API can be used to extend the timeout if a consumer needs more time.

![[Pasted image 20250724101655.png]]

### 2. Dead-Letter Queues (DLQ)
-   A DLQ is a separate queue used to store messages that have failed to be processed successfully by a consumer.
-   You configure a `MaximumReceives` threshold on the source queue. If a message is received more than this number of times, SQS moves it to the configured DLQ.
-   This is crucial for debugging and isolating problematic messages without blocking the main queue.

### 3. Delay Queues
-   You can configure a **Delay Queue** to postpone the delivery of new messages to a queue for a specified number of seconds (0 seconds to 15 minutes).

---

## IV. Well-Architected Framework Perspective

### 1. Reliability
-   **Decoupling:** SQS is a primary tool for building decoupled architectures. If a consumer component fails, messages are safely retained in the queue until the consumer recovers, preventing data loss.
-   **Durability:** SQS stores messages redundantly across multiple Availability Zones.
-   **DLQs:** Dead-letter queues are a critical reliability pattern for handling message processing failures gracefully.

### 2. Performance Efficiency
-   **Asynchronous Processing:** Allows producers to offload tasks and consumers to process them independently, improving the overall performance and responsiveness of the application.
-   **Auto-Scaling Integration:** SQS queue length is a common metric used to drive Auto Scaling Groups, allowing your consumer fleet to scale in and out based on load.

![[Pasted image 20250724101638.png]]

### 3. Operational Excellence
-   **Serverless:** As a fully managed service, SQS removes the operational overhead of managing a message broker.
-   **Monitoring:** Integrates with Amazon CloudWatch to provide key metrics like `ApproximateNumberOfMessagesVisible`.

### 4. Security
-   **Encryption:** Supports in-flight (HTTPS) and at-rest (KMS) encryption.
-   **Access Control:** Use IAM policies for user/role-based access and SQS Access Policies (resource-based policies) for cross-account access.
-   **VPC Endpoints:** Access SQS from your VPC without traversing the public internet.

### 5. Cost Optimization
-   **Pay-as-you-go:** You pay for the number of requests made to SQS. There are no idle costs.
-   **Free Tier:** Includes a generous perpetual free tier.
-   **Batching:** Batching `SendMessage`, `ReceiveMessage`, and `DeleteMessage` calls is a key cost optimization strategy, as it reduces the number of API requests.

1. SQS, SNS and Kinesis are cloud-native. If you are already using MQ protocol locally, you would not want to rewrite everything to fit into SQS. This is where Amazon MQ comes into play.
2. Amazon MQ = Managed Apache ActiveMQ
3. Doesn't scale as much as SQS/SNS
4. Runs on a dedicated machine, can run in HA with failover
5. Has both queue and topic features

## V. Advanced SQS (for CDA)

1. When a consumer requests a message from the queue, it can optionally "wait" for messages to arrive if there are currently none, this is called long polling.
2. Long polling decreases the number of API calls made to SQS while increasing the efficiency and latency of your application. It can be enabled at the queue level or at the API level using `WaitTimeSeconds`. The wait time can be 1-20s.
3. Some important APIs
    1. `CreateQueue`
    2. `PurgeQueue`
    3. `SendMessage`
    4. `ReceiveMessageWaitTimeSeconds` (for long polling)
    5. `ChangeMessageVisibility` (change timeout)

## VI. SQS Tips

1. Poll the queue after a delayed duration (for 30s over keep-alive connection) to avoid polling too frequently. This is because you are charged per request.
2. Always remember that the messages in the SQS queue will continue to exist even after the EC2 instance has processed it, until you delete that message. **You have to ensure that you delete the message after processing to prevent the message from being received and processed again once the visibility timeout expires. SQS does not automatically delete messages on its own.**
3. **Long polling helps reduce the cost of using SQS by eliminating the number of empty responses** (when there are no messages available for a `ReceiveMessage` request) and false empty responses (when messages are available but aren't included in a response).
4. In almost all cases, Amazon SQS long polling is preferable to short polling. Long-polling requests let your queue consumers receive messages as soon as they arrive in your queue while reducing the number of empty `ReceiveMessageResponse` instances returned.
5. Monitor SQS queues using CloudWatch.
6. Log SQS API calls with CloudTrail.
7. You can delete all messages in an Amazon SQS message queue using the `PurgeQueue` action.
8. **You CANNOT convert an existing standard queue to FIFO.**
9. **When setting up DLQ for FIFO, the DLQ itself must be FIFO as well.**
10. Queues can be encrypted using SSE (using KMS). SSE encrypts the body of a message but not the metadata.
11. **Messages are NOT encrypted by default.**
12. A single Amazon SQS message queue can contain an unlimited number of messages. However, there is a 120,000 limit for the number of inflight messages for a standard queue and 20,000 for a FIFO queue. Messages are inflight after they have been received from the queue by a consuming component, but have not yet been deleted from the queue.

## VII. SQS CDA

1. The `ReceiveMessage` API call retrieves one or more messages (up to 10), from the specified queue. This should be the first step to resolve the issue. With more messages received with each call the application should be able to process messages faster.
2. Add a `MessageDeduplicationId` parameter to the `SendMessage` API request. Ensure that the messages are sent at least 5 minutes apart.



## VII. QUESTIONS

1 major bank is using Amazon Simple Queue Service (Amazon SQS) to migrate several core banking applications to the cloud to ensure high availability and cost efficiency while simplifying administrative complexity and overhead. The development team at the bank expects a peak rate of about 1000 messages per second to be processed via SQS. It is important that the messages are processed in order.

Which of the following options can be used to implement this system?

Correct option:

**Use Amazon SQS FIFO (First-In-First-Out) queue in batch mode of 4 messages per operation to process the messages at the peak rate**

Amazon Simple Queue Service (SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. SQS offers two types of message queues - Standard queues vs FIFO queues.

For FIFO queues, the order in which messages are sent and received is strictly preserved (i.e. First-In-First-Out). On the other hand, the standard SQS queues offer best-effort ordering. This means that occasionally, messages might be delivered in an order different from which they were sent.

By default, FIFO queues support up to 300 messages per second (300 send, receive, or delete operations per second). When you batch 10 messages per operation (maximum), FIFO queues can support up to 3,000 messages per second. Therefore you need to process 4 messages per operation so that the FIFO queue can support up to 1200 messages per second, which is well within the peak rate.


![[Pasted image 20250724121850.png]]


Incorrect options:

**Use Amazon SQS standard queue to process the messages** - As messages need to be processed in order, therefore standard queues are ruled out.

**Use Amazon SQS FIFO (First-In-First-Out) queue to process the messages** - By default, FIFO queues support up to 300 messages per second and this is not sufficient to meet the message processing throughput per the given use-case. Hence this option is incorrect.

**Use Amazon SQS FIFO (First-In-First-Out) queue in batch mode of 2 messages per operation to process the messages at the peak rate** - As mentioned earlier in the explanation, you need to use FIFO queues in batch mode and process 4 messages per operation, so that the FIFO queue can support up to 1200 messages per second. With 2 messages per operation, you can only support up to 600 messages per second.