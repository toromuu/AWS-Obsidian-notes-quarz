![[Pasted image 20221030233208.png]]
# AWS Lambda

> [!NOTE] What is Lambda?
> AWS Lambda is a **serverless, event-driven compute service** that lets you run code for virtually any type of application or backend service without provisioning or managing servers. You can trigger Lambda from over 200 AWS services and software as a service (SaaS) applications, and only pay for what you use.

---

## I. Core Concepts

-   **Serverless:** You never see or manage any servers. AWS handles all the operational complexity of capacity provisioning, patching, and scaling.
-   **Event-Driven:** Lambda functions are designed to execute in response to an **event**.
    -   **Event Source:** The AWS service or application that triggers the function (e.g., an API Gateway endpoint being called, a file being uploaded to S3, a message arriving in an SQS queue).
    -   **Event Payload:** A JSON document containing data from the event source that is passed to your function.
-   **Stateless:** By design, Lambda functions are stateless. No state is preserved between invocations. For persistent data, you must use an external service like DynamoDB, S3, or EFS.
-   **Scaling:** Lambda scales automatically and horizontally. If 1000 events happen at once, AWS will try to run 1000 concurrent executions of your function (up to your account's concurrency limit).

---

## II. Key Features & Configuration

### Packaging and Runtimes
-   **Runtimes:** Lambda supports numerous runtimes out-of-the-box (Python, Node.js, Java, Go, Ruby, .NET). You can also provide a **custom runtime**.
-   **Deployment Package:** You can deploy your code as a **.zip file archive** or as a **container image**.
    -   Using a container image allows you to package larger dependencies and benefit from familiar container tooling. The image must implement the Lambda Runtime API.

### Resource Allocation
-   **Memory:** You allocate memory to your function, from **128 MB to 10 GB**.
-   **CPU:** CPU power is allocated **proportionally** to the amount of memory you configure. More memory = more CPU.
-   **Timeout:** The maximum amount of time a function can run per execution. The default is 3 seconds, but it can be set up to a maximum of **15 minutes (900 seconds)**.
-   **Ephemeral Disk:** Each function gets access to a temporary, writable file system at `/tmp`, which can be sized from 512 MB to 10 GB.

### Lambda Layers
-   A mechanism for sharing code and dependencies between multiple Lambda functions.
-   A Layer is a .zip archive containing libraries, a custom runtime, or other dependencies.
-   A function can use up to 5 layers.
-   This helps keep your deployment package size small and avoids duplicating common libraries in every function.
-   The total unzipped size of the function and all its layers cannot exceed **250 MB**.

more commonly utilized for build/space optimization or dependency reuse.

---


## III. Networking and Security

### VPC Access
-   By default, a Lambda function runs in an AWS-owned VPC and can access the public internet and public AWS APIs.
-   If your function needs to access private resources in your own VPC (like an RDS database or an ElastiCache cluster), you must **enable VPC access** for the function.
-   When you do this, Lambda places an **Elastic Network Interface (ENI)** in your VPC's subnets.
-   > [!WARNING] When a Lambda is placed in a VPC, it loses its default internet access. To access the internet, you must route its traffic through a **NAT Gateway** located in a public subnet.

### IAM Execution Role
-   Every Lambda function has an **IAM role** associated with it.
-   This role defines what AWS services and resources the function is allowed to access.
-   The role must at a minimum have permissions to write logs to **CloudWatch Logs**.

### Lambda Authorizers (for API Gateway)
-   A feature of [[APIGateway]] that uses a Lambda function to control access to your API.
-   The authorizer function takes the caller's identity information (e.g., a bearer token) and returns an IAM policy that either allows or denies the request.
-   This is a powerful way to implement custom authentication and authorization logic for your APIs.

---

## IV. Concurrency and Throttling

-   **Concurrency:** The number of executions of your function that are running at any given time.
-   **Account Limit:** By default, your AWS account has a total concurrency limit of **1000** across all functions in a region (this is a soft limit that can be increased).
-   **Throttling:** If requests come in faster than your function can scale, or if you hit your concurrency limit, Lambda will start rejecting requests (throttling).
-   **Reserved Concurrency:** You can reserve a specific amount of concurrency for a critical function to guarantee that it can always scale to that level. This also protects other functions from a "runaway" function consuming all the account's concurrency.
-   **Provisioned Concurrency:** Keeps a specified number of execution environments "warm" and ready to respond instantly. This is used to eliminate "cold start" latency for highly sensitive applications.



Lambda SnapStart ( only for java, NET, python)

![](https://media.tutorialsdojo.com/public/AWSLambdaSnapstart_08Feb2024.png)  
With **Lambda SnapStart** for Java, Lambda initializes functions as new versions are published. Lambda then takes a Firecracker microVM snapshot of the memory and disk state of the initialized execution environment, encrypts the snapshot, and caches it for low-latency access.

In this scenario, leveraging the cached initialized environment in Lambda SnapStart is, in a way, cheating cold starts.


---

## V. Lambda and Step Functions

> [!NOTE]
> While Lambda is for single, short-running tasks, **AWS Step Functions** is a serverless orchestrator that lets you build complex workflows by composing multiple Lambda functions and other AWS services.

-   **Use Case:** For multi-step business processes, data processing pipelines, or any workflow that involves sequencing, branching, parallelism, and error handling.
-   **How it works:** You define your workflow as a JSON state machine. Step Functions manages the state, retries, and execution flow.
-   **Key Benefit:** It solves the problem of "Lambda-pinball" or "Lambda-chains" where one function calls another, which is an anti-pattern. Step Functions provides a robust, visible, and manageable way to orchestrate complex processes. It has a maximum execution time of **1 year**.

---

## VI. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Serverless:** Eliminates all server management, including patching, provisioning, and OS maintenance.
-   **Monitoring:** Deep integration with CloudWatch for logs, metrics (invocations, duration, errors), and with AWS X-Ray for distributed tracing.

### 2. Security
-   **IAM Execution Roles:** Enforces the principle of least privilege by defining granular permissions for each function.
-   **Ephemeral Environment:** The short-lived, isolated execution environment reduces the window of opportunity for an attacker.

### 3. Reliability
-   **High Availability:** Lambda is a regional service and runs your function across multiple AZs by default, making it highly available.
-   **Event-Driven Retries:** For asynchronous invocations (e.g., from S3 or SNS), Lambda has a built-in retry mechanism. If an execution fails, it will automatically retry twice. For failed asynchronous events, you can configure a **Dead-Letter Queue (DLQ)** using SQS or SNS to capture the event for later analysis.

### 4. Performance Efficiency
-   **Automatic Scaling:** Lambda scales precisely with the volume of requests, from zero to thousands per second, ensuring performance is maintained under load.
-   **Provisioned Concurrency:** Provides a way to eliminate cold-start latency for performance-critical applications.

### 5. Cost Optimization
-   **Pay-per-Use:** You are charged based on the number of requests for your functions and the duration (compute time) it takes for your code to execute.
-   **No Idle Cost:** If your code is not running, there is no charge. This makes it extremely cost-effective for applications with intermittent or unpredictable traffic.
-   **Graviton2 Support:** You can run your Lambda functions on ARM-based AWS Graviton2 processors for up to 34% better price-performance.