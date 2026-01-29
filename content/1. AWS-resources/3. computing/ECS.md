![[Pasted image 20221030231124.png]]
# Elastic Container Service (ECS)

> [!NOTE] What is ECS?
> Amazon Elastic Container Service (ECS) is a fully managed container orchestration service that helps you easily deploy, manage, and scale containerized applications. It integrates deeply with the AWS ecosystem.

---

## I. Core ECS Components

1.  **Cluster:** A logical grouping of tasks or services. A cluster is region-specific and can contain a mix of Fargate and EC2-based capacity.
2.  **Task Definition:** A JSON text file that describes one or more containers (up to a maximum of ten) that form your application. It's the blueprint for your application, specifying:
    -   Docker image(s) to use (from ECR or Docker Hub).
    -   CPU and memory allocation.
    -   Launch type (Fargate or EC2).
    -   Networking mode.
    -   IAM roles.
    -   Storage configurations.
3.  **Task:** A running instance of a Task Definition within a cluster.
4.  **Service:** Allows you to run and maintain a specified number of instances of a task definition simultaneously in a cluster. If a task fails, the service scheduler launches another instance of your task definition to replace it. It also handles integration with load balancers and service auto-scaling.
5.  **Container Registry (ECR):** Amazon Elastic Container Registry is a fully-managed Docker container registry that makes it easy to store, manage, and deploy Docker container images. It's private, secure, and integrated with IAM.

![[Pasted image 20250724103313.png]]

---

## II. Launch Types: Fargate vs. EC2

> [!IMPORTANT] For the Exam
> Choosing between Fargate and EC2 is a fundamental design decision. Understand the trade-offs.

### 1. AWS Fargate (Serverless)
-   **What it is:** A serverless, pay-as-you-go compute engine for containers. You don't need to provision or manage any underlying EC2 instances.
-   **Use Case:** The default choice for most modern applications. Ideal for workloads where you want to focus on the application, not the infrastructure. Perfect for microservices, batch jobs, and web applications.
-   **Billing:** You pay for the vCPU and memory resources your application requests, billed from the time your container image is pulled until the task terminates.
-   **Pros:**
    -   No server management (no patching, scaling, or securing EC2 instances).
    -   Faster to get started.
    -   Automatic scaling of the underlying compute.
    -   Enhanced security isolation as each task runs on its own dedicated environment.
-   **Cons:**
    -   Less control over the underlying environment (e.g., no custom AMIs, no control over specific instance types).
    -   Can be more expensive than EC2 for very large, steady-state workloads.

### 2. EC2 Launch Type
-   **What it is:** You provision and manage a cluster of [[EC2]] instances, and ECS schedules tasks onto them.
-   **Use Case:** For workloads that require more control over the underlying infrastructure, need specific instance types (e.g., GPU-optimized), or for large-scale applications where you can achieve significant cost savings by managing your own cluster.
-   **Billing:** You pay for the [[EC2]] instances you launch, regardless of whether they are running tasks.
-   **Pros:**
    -   Full control over instance type, AMI, and OS.
    -   Can be more cost-effective for long-running, predictable workloads, especially when combined with Savings Plans or Spot Instances.
    -   Supports more advanced networking and storage options.
-   **Cons:**
    -   You are responsible for managing the EC2 fleet (patching, security, scaling via **Capacity Providers**).
    -   More operational overhead.

### 3. ECS Anywhere (Hybrid)
-   A feature that allows you to run ECS tasks on your own on-premises servers or other cloud providers. This is for hybrid cloud scenarios.

---

## III. Key Features & Concepts

### IAM Roles for ECS

> [!IMPORTANT]
> Understanding the difference between the Task Role and the Task Execution Role is critical for security and troubleshooting.

1.  **Task Role (For your Application):**
    -   Grants permissions to the containers *within the task*.
    -   This is how your application code gets permission to call other AWS services (e.g., read from an S3 bucket or write to a DynamoDB table).
    -   **1 Task Definition = 1 Task Role.** If different containers need different permissions, you must create separate task definitions.

2.  **Task Execution Role (For the ECS Agent):**
    -   Grants the ECS agent permission to perform actions on your behalf.
    -   Required permissions include:
        -   Pulling a container image from ECR (`ecr:GetAuthorizationToken`, `ecr:BatchCheckLayerAvailability`, etc.).
        -   Writing logs to CloudWatch (`logs:CreateLogStream`, `logs:PutLogEvents`).

3.  **EC2 Instance Profile Role (EC2 Launch Type Only):**
    -   Grants the ECS agent running on your EC2 instances permission to communicate with the ECS control plane (to register/de-register from the cluster, etc.).

![[Pasted image 20250724103253.png]]

### Networking & Load Balancing
-   **ALB Integration:** ECS integrates seamlessly with Application Load Balancers.
-   **Dynamic Port Mapping:** Allows you to run multiple tasks from a single service on the same EC2 instance. The ALB automatically finds the correct ephemeral port for each task, which is essential for microservices.
-   **`awsvpc` Network Mode:** The standard for modern ECS tasks. Each task gets its own Elastic Network Interface (ENI) and a primary private IP address. This simplifies networking and enhances security, as you can attach security groups directly to tasks.

![[Pasted image 20250724103259.png]]

### Storage
-   **Fargate Storage:** By default, Fargate tasks get 20 GB of ephemeral storage. For persistent storage, you must integrate with **Amazon EFS (Elastic File System)**.
-   **EC2 Storage:** Tasks can use the host EC2 instance's storage or mount EBS volumes. EFS is also a common choice for shared, persistent storage across tasks.

---

## IV. Scaling & Deployments

### Service Auto Scaling
-   You can automatically scale the number of tasks in your service up or down based on CloudWatch metrics.
-   **Target Tracking:** The most common method (e.g., "keep average CPU utilization at 75%").
-   **Step Scaling:** For more granular control based on alarm thresholds.

### Cluster Scaling (EC2 Launch Type)
-   **Capacity Providers:** The modern way to manage scaling for the EC2 instances in your cluster. A capacity provider links your ECS cluster to an Auto Scaling Group (ASG).
-   ECS can then automatically signal the ASG to scale the number of EC2 instances in or out based on the resource demands of your tasks.

### Deployment Strategies
1.  **Rolling Update (Default):** ECS gradually replaces old tasks with new ones, ensuring a minimum number of healthy tasks are always running.
2.  **Blue/Green Deployment:** Uses **AWS CodeDeploy** to shift traffic from the old version to the new version after the new deployment is verified. This is safer and allows for easy rollback.

---

## V. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Infrastructure as Code:** Define your Task Definitions, Services, and Clusters in CloudFormation or Terraform for automated and repeatable deployments.
-   **CI/CD:** Build a pipeline (e.g., with AWS CodePipeline) that automatically builds your Docker image, pushes it to ECR, and updates your ECS service.
-   **Monitoring:** Use **ECS Container Insights** to collect, aggregate, and summarize metrics and logs from your containerized applications for detailed performance visibility.

### 2. Security
-   **Image Scanning:** Use ECR to automatically scan your container images for known vulnerabilities.
-   **Least Privilege:** Always use a **Task Role** with the minimum necessary permissions for your application. Never embed credentials in your container image.
-   **Secrets Management:** Use **AWS Secrets Manager** or **Parameter Store** to inject secrets (like database passwords) into your containers securely.
-   **Network Security:** Use Security Groups to control traffic to and from your tasks at a granular level (especially with `awsvpc` mode).

### 3. Reliability
-   **High Availability:** Design your ECS service to run tasks across multiple Availability Zones. The ECS scheduler will automatically balance tasks.
-   **Automated Healing:** The ECS service scheduler will automatically replace tasks that fail their health checks, ensuring your application self-heals.
-   **Decoupling:** Use services like SQS to decouple your application components. For example, an ECS service can process messages from an SQS queue for asynchronous, resilient batch processing.

### 4. Performance Efficiency
-   **Right-Sizing:** Correctly size the CPU and memory for your tasks. Over-provisioning wastes money, while under-provisioning hurts performance. Use Container Insights to monitor usage and adjust.
-   **Choose the Right Launch Type:** Use Fargate for ease of use and serverless benefits. Use EC2 with Graviton (ARM) instances for the best price-performance if you need more control or have a very large, steady-state workload.

### 5. Cost Optimization
-   **Fargate Spot / EC2 Spot:** Run fault-tolerant workloads on Spot for up to a 70-90% discount. ECS can gracefully handle Spot interruptions.
-   **Auto Scaling:** Scale your tasks (and for EC2, your cluster) to match demand perfectly, so you don't pay for idle resources.
-   **Graviton Processors:** Using the EC2 launch type with ARM-based Graviton instances can provide significant cost savings over x86.