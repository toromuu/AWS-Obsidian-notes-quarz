# Amazon MQ

> [!NOTE] What is Amazon MQ?
> Amazon MQ is a managed message broker service for Apache ActiveMQ and RabbitMQ that makes it easy to set up and operate message brokers in the cloud.

> [!TIP] TLDR
> Use Amazon MQ when you need to migrate an existing application that relies on industry-standard messaging protocols like JMS, NMS, AMQP, STOMP, MQTT, or WebSocket. It's for "lift-and-shift" migrations, not for new cloud-native applications.

---

## I. Core Concepts

-   **Managed Message Broker:** Amazon MQ manages the provisioning, setup, and maintenance of message brokers (ActiveMQ or RabbitMQ). It is **not** a serverless service; it provisions dedicated broker instances for you.
-   **Migration Focus:** The primary use case is to migrate existing applications from on-premises message brokers to the cloud without having to rewrite the messaging code.
-   **Standard Protocols:** It supports standard messaging APIs and protocols, ensuring compatibility with your existing applications.

---

## II. Broker Architecture

-   **Deployment Modes:**
    -   **Single-Instance Broker:** For development and testing.
    -   **Active/Standby Broker:** For high availability, the service provisions two brokers in two different Availability Zones.
-   **High Availability:**
    -   In an active/standby deployment, data is synchronously replicated to the standby broker.
    -   Amazon MQ manages the failover to the standby broker automatically if the active one fails.
    -   For RabbitMQ, you can create a cluster of brokers across multiple AZs.

---

## III. Amazon MQ vs. SQS/SNS

| Feature | Amazon MQ | Amazon SQS / SNS |
| :--- | :--- | :--- |
| **Architecture** | Provisions dedicated broker instances (not serverless). | **Fully serverless**, scales automatically. |
| **Protocols** | Supports industry-standard protocols (JMS, AMQP, etc.). | Uses a proprietary AWS SDK/API. |
| **Primary Use Case**| **Migrating existing applications** to the cloud. | **Building new, cloud-native applications.** |
| **Scalability** | Limited by the underlying EC2 instance type of the broker. | Massively scalable, virtually unlimited throughput. |
| **Management** | You manage some aspects of the broker configuration. | Fully managed by AWS. |

> [!IMPORTANT]
> For new applications built on AWS, **always choose SQS and SNS** over Amazon MQ. They offer better scalability, lower operational overhead, and are more cost-effective.

---

## IV. Well-Architected Framework Perspective

### 1. Reliability
-   **High Availability:** The active/standby deployment model across multiple Availability Zones provides high availability for your message broker.
-   **Durable Messaging:** Messages are persistently stored, ensuring they are not lost in case of a broker failure.

### 2. Performance Efficiency
-   **Protocol Support:** By supporting standard protocols, it allows you to maintain the performance characteristics your application is already designed for.
-   **Instance Sizing:** You can choose the appropriate broker instance type to match the performance needs of your application.

### 3. Operational Excellence
-   **Migration Path:** Provides a straightforward migration path for existing applications, reducing the operational effort of re-architecting messaging code.
-   **Managed Service:** Offloads the undifferentiated heavy lifting of managing, patching, and maintaining the message broker software.

### 4. Security
-   **Encryption:** Supports encryption of messages at rest and in transit.
-   **Network Security:** Brokers are deployed within a VPC, allowing you to use security groups to control network access.
-   **IAM Integration:** Integrates with AWS Identity and Access Management (IAM) for authentication and authorization.

### 5. Cost Optimization
-   **Avoids Refactoring:** The primary cost saving comes from avoiding the significant engineering effort required to refactor an existing application to use SQS/SNS.
-   **Pay for What You Provision:** You pay for the broker instances and storage you provision. Choose the right instance size to avoid over-provisioning.