# AWS Compute Optimizer

![[Pasted image 20221031094503.png]]

> [!NOTE] What is AWS Compute Optimizer?
> AWS Compute Optimizer is a service that analyzes the configuration and utilization metrics of your AWS resources. It uses machine learning to identify under-provisioned and over-provisioned resources and generates recommendations to help you save money and improve performance.

> [!TIP] TLDR
> This tool helps you right-size your compute resources (like EC2, ASG, EBS, Lambda) by providing data-driven recommendations, preventing you from overpaying for idle capacity or suffering from poor performance.

---

## I. Core Concepts for a Solutions Architect

-   **Right-Sizing:** This is the primary goal of Compute Optimizer. It's the process of matching instance types and sizes to your workload performance and capacity requirements at the lowest possible cost.
-   **Machine Learning-Based:** The service analyzes historical utilization data from CloudWatch (CPU, memory, disk, network) to generate its recommendations. It needs at least **30 hours** of historical data to provide reliable recommendations.
-   **Finding Status:** For each resource, Compute Optimizer will report a finding:
    -   **Under-provisioned:** The resource is constrained (e.g., high CPU utilization), leading to poor performance.
    -   **Over-provisioned:** The resource has low utilization, meaning you are paying for capacity you don't need.
    -   **Optimized:** The resource is well-sized for the workload.

---

## II. Supported Resources (as of 2025)

Compute Optimizer provides recommendations for a growing list of services:

| Service | Recommendation Focus |
| :--- | :--- |
| **EC2 Instances** | Recommends optimal instance types and sizes. |
| **Auto Scaling Groups (ASGs)** | Recommends instance types for the group's launch configuration/template. |
| **EBS Volumes** | Recommends the optimal volume type (e.g., gp2, gp3) and size. |
| **Lambda Functions** | Recommends the optimal memory size configuration. |
| **ECS Services on Fargate** | Recommends optimal CPU and memory settings. |

---

## III. Key Features

-   **Multiple Recommendations:** Provides up to three different "right-sizing" options for each resource, allowing you to choose based on your priorities (e.g., lowest cost vs. best performance).
-   **Performance Risk:** Assesses the risk of a recommended instance type not meeting the performance requirements of your workload.
-   **Opt-In Service:** Compute Optimizer is an opt-in service that you must enable from the console. It can be enabled for the entire organization via AWS Organizations.

---

## IV. Well-Architected Framework for a Solutions Architect

### 1. Cost Optimization
-   **Primary Tool:** This is a cornerstone service for the Cost Optimization pillar. Its entire purpose is to identify and eliminate waste in your compute spending.
-   **Data-Driven Decisions:** It moves the process of right-sizing from guesswork to a data-driven analysis, which is a key principle of cost optimization. A Solutions Architect should always recommend using this tool before making long-term commitments like Savings Plans or Reserved Instances.

### 2. Performance Efficiency
-   **Resource Sizing:** By identifying under-provisioned resources, Compute Optimizer helps you improve application performance and prevent bottlenecks.
-   **Workload Matching:** The recommendations help you select the most appropriate compute resources for your specific workload, ensuring you have the right performance profile (e.g., CPU-intensive, memory-intensive).

### 3. Reliability
-   **Preventing Failures:** Under-provisioned resources are a common cause of application failures (e.g., an out-of-memory error on a Lambda function or a CPU-constrained EC2 instance). By flagging these, Compute Optimizer helps improve the overall reliability of your architecture.

### 4. Operational Excellence
-   **Continuous Improvement:** Right-sizing is not a one-time activity. Workloads change over time. Compute Optimizer provides an ongoing, automated mechanism to continuously review and optimize your resource configurations.
-   **Reduces Manual Effort:** It automates the complex and time-consuming task of analyzing performance metrics across thousands of resources.