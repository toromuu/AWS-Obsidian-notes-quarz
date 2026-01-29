
# Amazon API Gateway

> [!NOTE] What is Amazon API Gateway?
> Amazon API Gateway is a fully managed service that makes it easy for developers to create, publish, maintain, monitor, and secure APIs at any scale. It acts as a "front door" for applications to access data, business logic, or functionality from your back-end services.

> [!TIP] TLDR
> API Gateway is the front door for your APIs. It handles everything from traffic management, security, and monitoring to API versioning, allowing your backend services to focus purely on business logic.

---

## I. API Types

API Gateway can create three types of APIs:

| API Type | Protocol | Use Case |
| :--- | :--- | :--- |
| **HTTP API** | HTTP | The newest, most cost-effective, and lowest-latency option. Ideal for building APIs that proxy requests to Lambda functions or HTTP backends. Best for serverless workloads. |
| **REST API** | HTTP | The original, more feature-rich option. Provides advanced features like API keys, per-client throttling, request validation, and private API endpoints. |
| **WebSocket API** | WebSocket | For building real-time, two-way communication applications, such as chat apps or real-time dashboards. |

---

## II. Endpoint Types

API Gateway offers different endpoint types to control how your API is accessed.

| Endpoint Type | Description | Best For |
| :--- | :--- | :--- |
| **Edge-Optimized** | **(Default for REST APIs)** Requests are routed through the global CloudFront Edge network. | Geographically distributed clients, as it reduces latency for users far from the API's origin region. |
| **Regional** | The API is deployed only in the specified AWS Region. | Clients within the same region as the API. You can manually integrate with your own CloudFront distribution for more control. |
| **Private** | The API can only be accessed from within your Amazon VPC using an interface VPC endpoint. | Exposing services securely within your private network. |

---

## III. Security and Authorization

API Gateway provides multiple mechanisms to secure your APIs.

### 1. Authentication & Authorization
-   **IAM Roles and Policies:**
    -   Leverages AWS Signature v4 to authenticate requests using IAM credentials.
    -   Ideal for securing internal APIs accessed by other AWS services or applications running within your infrastructure.
-   **Lambda Authorizers (formerly Custom Authorizers):**
    -   Uses a Lambda function to perform custom authorization logic, such as validating a bearer token (e.g., JWT) from a third-party identity provider.
    -   The Lambda function's response (an IAM policy) can be cached to reduce latency on subsequent requests.
-   **Amazon Cognito User Pools:**
    -   Provides built-in integration with Cognito for user authentication. API Gateway automatically verifies the identity token from Cognito.
    -   Simplifies securing APIs for applications that use Cognito for user management.

### 2. Traffic Management & Protection
-   **Throttling:** Protects your backend services from traffic spikes by setting rate limits (requests per second) and burst limits on your API.
-   **Usage Plans & API Keys:** You can create usage plans to meter and restrict third-party developer access. Associate API keys with usage plans to track and control API usage.
-   **AWS WAF Integration:** Protect your APIs from common web exploits like SQL injection and Cross-Site Scripting (XSS) by integrating with AWS WAF.

---

## IV. Performance Optimization

-   **Caching:** You can enable API caching to cache your endpoint's responses for a specified Time-to-Live (TTL). This reduces the number of calls to your backend and improves latency for your clients. Caching is configured at the stage level.
-   **Lambda Integration:** Pairing API Gateway with AWS Lambda allows you to build fully serverless applications with no infrastructure to manage, providing immense scalability and performance.


## IV. Integrations - Amazon Kinesis Data Analytics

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





---

## V. Well-Architected Framework for a Solutions Architect

### 1. Performance Efficiency
-   **Caching:** A key exam topic. Caching API Gateway responses is a primary method to improve latency and reduce the load on backend services. Remember that the maximum TTL is 3600 seconds.
-   **Endpoint Selection:** Choose the right endpoint type. For global applications, Edge-Optimized is the go-to choice to reduce latency. For regional applications, a Regional endpoint is more direct.
-   **Serverless Integration:** Using API Gateway with Lambda is the epitome of a performance-efficient, scalable serverless pattern.

### 2. Cost Optimization
-   **API Type Selection:** As of 2025, **HTTP APIs** are significantly cheaper than REST APIs. For new projects that don't need the advanced features of REST APIs, choosing an HTTP API is a major cost-saving measure.
-   **Caching:** Caching not only improves performance but also reduces costs by minimizing the number of backend invocations (e.g., Lambda function runs).
-   **Throttling & Usage Plans:** Prevent unexpected costs from runaway clients or DDoS attacks by implementing strict throttling and quotas.

### 3. Reliability
-   **Throttling:** This is a critical reliability feature. It prevents your backend services from being overwhelmed by traffic, ensuring they remain available. If a client exceeds the limit, they receive a `429 Too Many Requests` error.
-   **Canary Deployments:** API Gateway supports canary release deployments, allowing you to gradually roll out new API versions to a small percentage of traffic before a full release, minimizing the impact of potential bugs.
-   **Decoupling:** Acts as a stable front door, decoupling clients from backend services. This allows you to change or scale your backend without impacting your clients.

### 4. Security
-   **Layered Defense:** A Solutions Architect should always think in layers. API Gateway is the first layer of defense. Use IAM for internal access, Cognito or Lambda Authorizers for user access, and WAF for protection against web exploits.
-   **Principle of Least Privilege:** Use fine-grained IAM policies and resource policies to ensure that only authorized principals can invoke or manage your APIs.
-   **Private APIs:** For internal-only services, Private APIs are the most secure option as they are not exposed to the public internet.

### 5. Operational Excellence
-   **Monitoring:** API Gateway integrates with CloudWatch for metrics (API calls, latency, error rates) and logs. You can enable detailed metrics for deeper insights.
-   **Tracing:** Integrates with AWS X-Ray for end-to-end tracing of requests as they travel from the client, through API Gateway, to your backend services. This is invaluable for debugging.
-   **Infrastructure as Code (IaC):** Define and deploy your APIs using frameworks like AWS SAM or the Serverless Framework to ensure repeatable and automated deployments.
- can thrrottle request unsing token bucket algorithm
- set a limit on steady-state rate and a burst of request
- use lambda for no infrastructe
- support websocket protocol
- handle api versioning
- swagger/open api support
- transform and validate request
- cache responses


The difference between **stateful** and **stateless** in the context of **API Gateway** (especially with **WebSocket APIs**) revolves around how **client connection state** is managed during communication.

---

## 🟢 Stateless (Typical REST APIs in API Gateway)

### ✅ Characteristics:

- **Each request is independent**: The server does not retain any information about previous requests.
    
- **No session**: Every request must contain all necessary context (authentication, data, etc.).
    
- **Simplifies scaling**: Since there's no session to maintain, any instance of a backend can handle any request.
    

### 🔄 Example:

- A client makes a `GET /users/123`, and all required data (auth token, user ID, etc.) is included in that request.
    
- No state is stored between requests.
    

### ✅ Use case:

- REST APIs, microservices communication, public APIs.
    

---

## 🔵 Stateful (WebSocket APIs in API Gateway)

### ✅ Characteristics:

- **Persistent connection**: WebSocket maintains a **long-lived connection** between client and server.
    
- **Connection state** is tied to a **connection ID**, which API Gateway maintains.
    
- The server can **send messages to the client at any time** (bidirectional communication).
    
- You can use **DynamoDB or Lambda** to maintain session/connection state across messages.
    

### 🔄 Example:

1. A device connects via WebSocket — API Gateway assigns a `connectionId`.
    
2. The backend stores metadata about this `connectionId` (e.g., user ID).
    
3. Later, the server sends a push message to the client using the stored `connectionId`.
    

### ✅ Use case:

- Real-time apps (chat, IoT updates, notifications), where maintaining a session or persistent connection is beneficial.
    

---

## 🔄 Summary Table:

|Feature|REST (Stateless)|WebSocket (Stateful)|
|---|---|---|
|Protocol|HTTP|WebSocket|
|Connection Persistence|Short-lived (per request)|Long-lived (persistent)|
|Client State|Not stored|Can be stored via connectionId|
|Server Push|No|Yes|
|Use Case|CRUD APIs, REST services|Chat, IoT, live updates|

---

## 📌 Important in AWS API Gateway:

- API Gateway itself does **not store state in memory** — but in **WebSocket APIs**, you simulate **statefulness** by:
    
    - Saving connection metadata in **DynamoDB**.
        
    - Using **$connect, $disconnect, $default** routes.
        
    - Sending messages to clients using `@connectionId` via Lambda.
        

---

Let me know if you want an example architecture with WebSocket and state tracking using DynamoDB!


## I. Introduction

1. API Gateway acts as a “front door” for applications to access data, business logic, or functionality from your back-end services, such as applications running on EC2, ECS, Beanstalk etc
    
2. Can process thousands of concurrent API calls
    
3. Can create HTTP, REST or websocket API
    
4. **Lambda + Gateway = No infra to manage**
    
5. Support for websockets
    
6. Support for API versioning
    
7. Handle different env (dev, prod)
    
8. Handle security, protection from DDoS
    
9. Create API keys, handle request throttling
    
10. Swagger and OpenAPI support for quick docs
    
11. Transform and validate requests and responses
    
12. Generate SDK and API specs
    
13. Cache API responses
    
14. **Edge-optimized (default, global)**
    
    1. Requests are routed through the CloudFront edge locations
    2. The API Gateway still lives in one region
15. **Regional**
    
    1. For clients within same region
    2. Could manually combine with CloudFront (more control over caching)
16. **Private**
    
    1. Can only be accessed inside a VPC
    2. Use a resource policy to define access
17. IAM
    
    1. Create an IAM policy authorization and attach User/Role
    2. API Gateway verifies IAM permissions passed by the calling application
    3. Good to provide access within your own infrastructure
    4. Leverages sigv4 where IAM credentials are in the header
    
    ![](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e43ddc83-418a-409b-aeae-6210fcefcc04/Screen_Shot_2020-09-09_at_7.26.47_PM.png)
    
18. Lambda (custom) Authorizer
    
    1. Uses lambda to validate token in the header
    2. Option to cache result of auth, say 1 hour
    3. Helps to use OAuth/SAML/third-party auth
    4. Lambda must return a policy for the user
    
    ![](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f4426a7-e75e-4f79-8e73-343256454f2a/Screen_Shot_2020-09-09_at_7.29.06_PM.png)
    
19. Cognito user pools
    
    1. Cognito fully manages user lifecycle
    2. API gateway verifies identity automatically from Cognito
    3. No custom implementation required
    4. Cognito only helps with authentication, not authorization
    
    ![](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/769ce0f9-d6d6-4f3b-87be-092f427070bc/Screen_Shot_2020-09-09_at_7.30.58_PM.png)
    
    ## II. Why API Gateway?
    
    Amazon API Gateway provides developers with a simple, flexible, fully managed, pay-as-you-go service that handles all aspects of creating and operating robust APIs for application back ends.
    
    5. **Metering** — API Gateway helps you define plans that meter and restrict third-party developer access to your APIs. You can define a set of plans, configure throttling, and quota limits on a per API key basis. API Gateway automatically meters traffic to your APIs and lets you extract utilization data for each API key.
    6. **Security** — API Gateway allows you to leverage AWS administration and security tools, such as IAM and Cognito, to authorize access to your APIs. Can also help you verify incoming bearer tokens, removing authorization concerns from your backend code.
    7. **Resiliency** — API Gateway helps you **manage traffic with throttling** so that backend operations can withstand traffic spikes. API Gateway also helps you improve the performance of your APIs and the latency your end users experience by **caching the output of API calls to avoid calling your backend every time.**
    
    ## III. API Gateway Tips
    
    8. You can enable API caching in Amazon API Gateway to cache your endpoint's responses. With caching, you can reduce the number of calls made to your endpoint and also improve the latency of requests to your API.
    9. **When you enable caching for a stage, API Gateway caches responses from your endpoint for a specified time-to-live (TTL) period, in seconds.** API Gateway then responds to the request by looking up the endpoint response from the cache instead of making a request to your endpoint. The default TTL value for API caching is 300 seconds. The maximum TTL value is 3600 seconds. TTL=0 means caching is disabled.
    10. When request submissions exceed the steady-state request rate and burst limits, API Gateway fails the limit-exceeding requests and returns `429 Too Many Requests` error responses to the client.
    11. **Per-client throttling limits are applied to clients** that use API keys associated with your usage policy as client identifier. This can be applied to the single customer that is issuing excessive API requests.
    12. **Cache is enabled for stage, NOT for method.**
    13. You can enable **throttling** && **result caching** to limit number of requests and prevent your backend from getting crashed.
    14. API Gateway can execute lambda, step functions, Beanstalk and external HTTP services.
    15. You can sell your API Gateway on Amazon Marketplace.
    16. Integrated with CloudWatch so you get performance metrics like API calls, latency and error rates. Can set up custom alarms.
    17. **Can enable WAF to protect against XSS and SQL Injection.**
    18. You only pay for API calls you receive and the amount of data transferred out.
    19. **You can use X-Ray to trace and analyze user requests as they travel through API Gateway.**
    20. For using proxy integration, the lambda output MUST be JSON.
    21. All API calls made to the Amazon API Gateway APIs to create, modify, delete, or deploy REST APIs are logged to CloudTrail in your AWS account.
    22. Amazon API Gateway logs API calls, latency, and error rates to Amazon CloudWatch in your AWS account. Optionally, you can enable **detailed metrics** for each method in your REST API, billed to regular CloudWatch rates.