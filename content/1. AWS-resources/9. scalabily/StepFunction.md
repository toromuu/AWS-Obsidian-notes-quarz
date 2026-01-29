# AWS Step Functions

> [!NOTE] What are Step Functions?
> AWS Step Functions is a serverless orchestration service that lets you combine AWS Lambda functions and other AWS services to build business-critical applications. Through a visual workflow, you can build and run a series of checkpointed and event-driven workflows.

> [!TIP] TLDR
> Step Functions allow you to build and visualize serverless workflows (state machines) to orchestrate multiple microservices, replacing the need for complex, custom-written orchestrator code.

---

## I. Core Concepts

-   **State Machine:** This is the core of Step Functions. It's a workflow defined in Amazon States Language (a JSON-based, structured language). Each state machine is made up of a series of steps, with the output of one step passing to the input of the next.
-   **Tasks:** A state in a workflow that represents a single unit of work. This is typically where Step Functions integrates with other AWS services.
-   **Visual Workflow:** The AWS console provides a graphical representation of your state machine, making it easy to visualize, understand, and debug your application's logic.
-   **Error Handling:** Provides built-in `try/catch/finally` patterns, allowing you to handle different types of errors and define custom retry logic.
-   **Human Approval:** Workflows can pause and wait for human input before proceeding, which is useful for tasks like manual approvals.

---

## II. State Types

A state machine is composed of various state types that control the flow of execution.

| State Type | Description |
| :--- | :--- |
| **Task** | Performs work by invoking an AWS service (e.g., a Lambda function). |
| **Choice** | Adds branching logic to a state machine. |
| **Fail / Succeed** | Stops an execution with a failure or success. |
| **Pass** | Passes its input to its output, useful for transforming data. |
| **Wait** | Delays the state machine from continuing for a specified time. |
| **Parallel** | Begins parallel branches of execution. |
| **Map** | Dynamically runs a set of steps for each element of an input array (dynamic parallelism). |

---

## III. Execution Types (as of 2025)

Choosing the right execution type is a key consideration for a Solutions Architect.

### 1. Standard Workflows
-   **Duration:** Long-running, durable workflows that can run for **up to one year**.
-   **Execution Model:** **Exactly-once.** Each step is guaranteed to execute exactly once.
-   **Use Case:** Ideal for orchestrating long-running processes like order fulfillment, data processing pipelines, and any workflow that requires durability and auditability.
-   **Pricing:** Priced per state transition.

### 2. Express Workflows
-   **Duration:** Short-lived, high-volume workflows that can run for **up to five minutes**.
-   **Execution Model:** **At-least-once.** Steps may be executed more than once in some failure scenarios.
-   **Use Case:** Ideal for high-volume, event-processing workloads, such as IoT data ingestion, streaming data processing, and high-traffic mobile application backends.
-   **Pricing:** Priced by the number of executions, duration, and memory consumed.

> [!TIP]
> For the SAA-C03 exam, remember: **Standard** for long, durable, auditable processes. **Express** for high-volume, short-duration, event-driven workloads.

---

## IV. Key Integrations

Step Functions can integrate with over 200 AWS services. Key integrations for the exam include:
-   **Compute:** [[Lambda]], [[EC2]], [[ECS]], [[Fargate]]
-   **Messaging:** [[SQS]], [[SNS]]
-   **Databases:** [[DynamoDB]]
-   **API Management:** [[APIGateway]]
-   **On-Premise Servers:** Using Step Functions to orchestrate tasks on on-premise servers.

---

## V. Well-Architected Framework for a Solutions Architect

### 1. Reliability
-   **Managed Service:** Step Functions manages the state, checkpoints, and restarts of your workflow, ensuring that the steps run in order and as expected.
-   **Error Handling & Retries:** The built-in error handling and retry logic makes it easy to build resilient workflows that can automatically recover from transient failures in downstream services.
-   **Durability (Standard Workflows):** Standard workflows maintain the history of each execution for up to 90 days, providing a full audit trail.

### 2. Performance Efficiency
-   **Serverless:** No servers to manage or provision. It scales automatically to meet the needs of your application.
-   **Parallelism:** The `Parallel` and `Map` states allow you to execute multiple branches of your workflow concurrently, significantly reducing the total execution time for complex processes.

### 3. Security
-   **IAM Roles:** Each state machine executes with an IAM role, allowing you to enforce the principle of least privilege by granting it only the permissions it needs to invoke other services.
-   **VPC Endpoints:** You can use VPC endpoints to invoke Step Functions from within your VPC without traffic traversing the public internet.

### 4. Cost Optimization
-   **Pay-per-use:** You pay only for the state transitions or the execution time/memory used, with no idle costs.
-   **Orchestration Logic:** It eliminates the need to write and maintain complex, custom orchestration code within your Lambda functions, which can reduce development and maintenance costs.
-   **Choosing the Right Type:** Selecting Express Workflows for high-volume, short-duration tasks is significantly more cost-effective than using Standard Workflows for the same purpose.

### 5. Operational Excellence
-   **Visibility & Debugging:** The visual workflow makes it easy to understand the application logic at a glance. The detailed execution history allows you to trace each step, including its inputs and outputs, which simplifies debugging.
-   **Infrastructure as Code:** State machines can be defined and deployed using frameworks like AWS SAM, CloudFormation, or Terraform, enabling automation and CI/CD best practices.