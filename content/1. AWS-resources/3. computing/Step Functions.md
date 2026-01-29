# AWS Step Functions

> [!NOTE] What are Step Functions?
> AWS Step Functions is a serverless function orchestrator that makes it easy to sequence multiple AWS services (like [[Lambda]] functions, [[ECS]] tasks, or API calls) into resilient, visual workflows. It allows you to build complex, multi-step applications by composing smaller, independent components.

**Core Problem Solved:** It eliminates the need for complex, custom code to handle retries, error handling, parallelism, and state management in distributed applications. It solves the "Lambda pinball" anti-pattern where one function triggers another in a brittle chain.

![[Pasted image 20250724103651.png]]

---

## I. Core Concepts

-   **State Machine:** The core of Step Functions. It's a visual workflow defined in a JSON-based structure called the **Amazon States Language**.
-   **State:** A single step in your workflow. A state can perform work, make a choice, wait, or end the workflow.
-   **Task State:** The most common type of state. It represents a single unit of work performed by another AWS service (e.g., invoking a Lambda function, running an ECS task, inserting an item into DynamoDB).
-   **Flow State:** States that control the flow of the execution, such as:
    -   `Choice`: Adds branching logic to the workflow.
    -   `Parallel`: Executes multiple branches of the workflow at the same time.
    -   `Map`: Dynamically iterates over an array in the input, running a set of steps for each item (e.g., processing all items in an S3 bucket).
    -   `Wait`: Pauses the execution for a specified amount of time.
-   **Execution:** A running instance of your state machine. Each execution receives a JSON input and produces a JSON output.

---

## II. Workflow Types

> [!IMPORTANT] For the Exam
> Knowing when to use Standard vs. Express Workflows is a key design decision based on the duration, durability, and cost requirements of your use case.

### 1. Standard Workflows (Default)
-   **Use Case:** For long-running, durable, and auditable workflows. Ideal for order processing, data processing pipelines, and human-in-the-loop processes.
-   **Execution Model:** **Exactly-once.** Each step will be executed exactly one time.
-   **Max Duration:** Up to **1 year**.
-   **Pricing:** Billed per state transition.
-   **Execution History:** Provides a detailed, visual history of every step of the execution, which is great for debugging and auditing.

### 2. Express Workflows
-   **Use Case:** For high-volume, short-duration, event-processing workloads. Ideal for streaming data processing, IoT data ingestion, and high-traffic microservice orchestration.
-   **Execution Model:** **At-least-once.** A step might be executed more than once in rare cases.
-   **Max Duration:** Up to **5 minutes**.
-   **Pricing:** Billed by the number of executions, execution duration, and memory consumed (much cheaper for high-volume workloads).
-   **Execution History:** Only sends detailed logs to CloudWatch Logs (no visual history in the console).

![[Pasted image 20250724103656.png]]

---

## III. Service Integrations

Step Functions can integrate with over 200 AWS services directly from a `Task` state. There are three integration patterns:

1.  **Request-Response (Default):**
    -   Step Functions calls a service and waits for it to complete the job before moving to the next state.
    -   Example: Invoke a Lambda function and wait for its response.

2.  **Run a Job (.sync):**
    -   Step Functions calls a service and waits for the job to complete, but it waits by polling for a status update.
    -   Used for long-running jobs like submitting a job to AWS Batch or running an ECS task.
    -   Example: `arn:aws:states:::batch:submitJob.sync`

3.  **Wait for a Callback (.waitForTaskToken):**
    -   Step Functions calls a service and then pauses, providing a unique **task token**.
    -   The workflow will only resume when that token is returned by an external process via the `SendTaskSuccess` or `SendTaskFailure` API call.
    -   **Use Case:** Essential for integrating with **human approval steps** or for coordinating with legacy, on-premises systems.

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Visibility:** The visual representation of the workflow makes it easy to understand, monitor, and debug complex business processes.
-   **IaC:** State machines are defined as code (JSON/YAML), allowing them to be version-controlled and deployed as part of a CI/CD pipeline.

### 2. Security
-   **IAM Roles:** Each state machine has an IAM role that grants it the specific permissions needed to invoke other AWS services, enforcing the principle of least privilege.

### 3. Reliability
-   **State Management:** Step Functions manages the state of your workflow, so you don't have to build complex state-tracking logic into your functions.
-   **Built-in Error Handling:** You can define `Retry` and `Catch` blocks directly in your state machine definition. This allows you to build robust error handling and retry logic for transient failures without writing any custom code.
-   **Durability (Standard Workflows):** The state of your workflow is saved at each step, ensuring that the workflow can resume correctly even if there are underlying service disruptions.

### 4. Performance Efficiency
-   **Orchestration, not Computation:** Step Functions is designed for service orchestration. It offloads the actual compute work to other services (like Lambda or ECS), allowing each component to be scaled and optimized independently.

### 5. Cost Optimization
-   **Serverless:** You pay only for the state transitions (Standard) or execution time (Express). There is no idle cost.
-   **Reduced Code Complexity:** By handling orchestration logic (retries, branching, state), Step Functions reduces the amount of custom code you need to write, test, and maintain, which lowers development costs.