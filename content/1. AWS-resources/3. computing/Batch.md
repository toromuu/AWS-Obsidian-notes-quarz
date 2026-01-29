![[Pasted image 20221030223211.png]]
# AWS Batch

> [!NOTE] What is AWS Batch?
> AWS Batch is a fully managed service that enables developers, scientists, and engineers to easily and efficiently run hundreds of thousands of batch computing jobs on AWS. It dynamically provisions the optimal quantity and type of compute resources based on the volume and specific resource requirements of the batch jobs submitted.

**Core Problem Solved:** It removes the heavy lifting of managing and scaling compute resources for batch workloads, allowing you to focus on your application logic.

---

## I. Core Components

1.  **Job:**
    -   The unit of work submitted to AWS Batch (e.g., a shell script, a Linux executable, or a Docker container image).
    -   It has a defined start and end.
    -   Jobs can be dependent on the successful completion of other jobs (creating a dependency graph).

2.  **Job Definition:**
    -   A template for your jobs. It specifies how jobs are to be run.
    -   Defines parameters like:
        -   The Docker image to use for the job.
        -   vCPU and memory requirements.
        -   IAM role for the job to access other AWS services.
        -   Retry strategies.

3.  **Job Queue:**
    -   The queue where your jobs reside until they are scheduled to run in a compute environment.
    -   You can have multiple queues with different priorities. For example, a high-priority queue for urgent jobs and a low-priority queue for background tasks.

4.  **Compute Environment:**
    -   The set of managed or unmanaged compute resources that are used to run jobs.
    -   **Managed Environment (Most Common):** AWS Batch manages the capacity and instance types of the compute resources (EC2 or Fargate) within the environment. You can specify criteria like using Spot Instances for cost savings or specific instance families.
    -   **Unmanaged Environment:** You manage your own compute resources (your own EC2 instances). This is less common and used for cases where you need highly custom configurations.

---

## II. How AWS Batch Works

1.  **Submit:** You submit a job to a specific job queue.
2.  **Schedule:** The AWS Batch scheduler evaluates the jobs in the queue.
3.  **Provision:** Based on the job's requirements (CPU, memory), the scheduler provisions the necessary compute resources in the associated compute environment. It can dynamically launch On-Demand Instances, Spot Instances, or Fargate tasks.
4.  **Execute:** The job (as a container) is run on the provisioned resource.
5.  **Terminate:** Once the job is complete, the resource can be terminated if it's no longer needed, optimizing costs.

---

## III. AWS Batch vs. AWS Lambda

> [!TIP] For the Exam
> Differentiating Batch and Lambda is a common scenario question. The key differences are duration, resource limits, and the execution model.

| Feature | AWS Batch | AWS Lambda |
| :--- | :--- | :--- |
| **Max Duration** | **No time limit** | **15 minutes** |
| **Compute Resources** | High CPU & Memory (vCPU/RAM configurable) | Limited CPU & Memory (up to 10 GB RAM) |
| **Execution Model** | Runs containerized applications on EC2/Fargate | Runs code in a managed, serverless environment |
| **Disk Space** | Access to large [[EBS & EFS]] or Instance Store | Limited to a 512 MB `/tmp` directory (plus a 10GB container image) |
| **Use Case** | Long-running, compute-intensive tasks: genomics, financial modeling, transcoding, scientific simulations. | Short-running, event-driven tasks: data processing, API backends, real-time file processing. |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Service:** Batch removes the need to install, manage, and scale your own batch computing software or cluster management systems, significantly reducing operational overhead.
-   **Monitoring:** Integrates with CloudWatch and CloudTrail, providing detailed logs and monitoring for job status and API calls, which simplifies troubleshooting.

### 2. Security
-   **IAM Integration:** Uses IAM roles at the job level (via the Job Definition) to grant granular, least-privilege access to other AWS resources.
-   **VPC Environment:** Compute resources run within a VPC, allowing you to use security groups and network ACLs to control network access and isolate your batch workloads.

### 3. Reliability
-   **Managed Scaling:** Batch automatically manages the scaling of compute resources to meet the demands of the job queue, ensuring jobs are processed in a timely manner.
-   **Retry Strategy:** You can define automated retry strategies in the Job Definition to handle transient failures, improving the resilience of your workloads.

### 4. Performance Efficiency
-   **Optimal Resource Provisioning:** The Batch scheduler is designed to provision the right type and amount of compute resources for your jobs, ensuring efficient use of infrastructure.
-   **Parallel Processing:** Batch is designed to run massively parallel workloads, allowing you to process huge datasets or run complex simulations far more quickly than on a single machine.

### 5. Cost Optimization
-   **Spot Instances:** This is a key feature. Batch can be configured to heavily favor Spot Instances, which can reduce the cost of your batch computing workloads by up to 90%. It intelligently bids for and manages the Spot fleet.
-   **Pay-per-Use:** You only pay for the underlying compute resources (EC2 or Fargate) while your jobs are running. There is no additional charge for the Batch service itself.
-   **Resource Optimization:** By provisioning resources only when jobs are ready to run and terminating them afterward, Batch eliminates the cost of idle infrastructure.