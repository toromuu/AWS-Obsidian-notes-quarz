![[Pasted image 20221030234403.png]]
# AWS Proton

> [!NOTE] What is AWS Proton?
> AWS Proton is a fully managed application delivery service that helps platform engineering teams define, vend, and maintain infrastructure templates for self-service deployments. It standardizes and automates the deployment of serverless and container-based applications.

**Core Problem Solved:** Proton bridges the gap between platform/infrastructure teams and development teams.
-   **Platform Teams** create and manage reusable, version-controlled templates that define the architecture, resources, and CI/CD pipelines.
-   **Development Teams** use these templates to deploy their applications in a self-service manner without needing deep AWS expertise.

---

## I. Core Proton Components

> [!IMPORTANT]
> Proton's structure is built on a clear separation of duties between two key personas: the **Platform Administrator** and the **Developer**.

### For Platform Administrators

1.  **Environment Template:**
    -   A bundle that defines the **shared infrastructure** used by multiple applications or services.
    -   This includes resources like a VPC, subnets, ECS Cluster, or an EKS Cluster.
    -   It is defined using Infrastructure as Code (IaC), typically **CloudFormation** or **Terraform**.

2.  **Service Template:**
    -   A bundle that defines the infrastructure, monitoring, and CI/CD resources needed for a **single service or application**.
    -   It consists of two parts:
        -   **Service IaC:** Defines the specific resources for the service (e.g., an ECS Service, Lambda function, DynamoDB table).
        -   **Pipeline IaC:** Defines the CI/CD pipeline to build and deploy the service (e.g., AWS CodePipeline).

### For Developers

1.  **Environment:**
    -   An instantiated **Environment Template**. For example, a "staging" or "production" environment is created from the official "production-vpc" environment template.

2.  **Service:**
    -   An instantiated **Service Template**. A developer selects a service template (e.g., "fargate-load-balanced-service"), provides their source code repository, and Proton provisions the service infrastructure and the CI/CD pipeline.

3.  **Service Instance:**
    -   A specific deployment of a service into an environment (e.g., deploying the "payment-service" into the "production" environment).

---

## II. How Proton Works: The Workflow

1.  **Define (Platform Team):** The platform team creates and registers versioned **Environment Templates** and **Service Templates** in the Proton service catalog.
2.  **Deploy (Developer):** A developer browses the catalog and selects a service template. They provide inputs, like the link to their source code repository.
3.  **Provision:** Proton uses the templates to provision:
    -   The service's infrastructure (e.g., ECS Task Definition, ALB Target Group).
    -   A CI/CD pipeline connected to the developer's source code.
4.  **Update (Platform Team):** When the platform team needs to update the infrastructure (e.g., for a security patch or a new standard), they create a new version of the template.
5.  **Maintain (Proton):** Proton detects that a new template version is available. It provides a dashboard where developers can see that their deployed services are out-of-date and can choose to update them with a few clicks. Proton manages the update process.

---

## III. Well-Architected Framework Perspective

> [!TIP] For the Exam
> Proton is primarily a tool for governance and operational excellence. It ensures that development teams can move fast while still adhering to the best practices defined by the central platform team.

### 1. Operational Excellence
-   **Standardization:** Proton enforces the use of standardized, approved templates, which leads to consistent, predictable, and manageable deployments.
-   **Infrastructure as Code (IaC):** Proton is built entirely on IaC (CloudFormation/Terraform), enabling automated, version-controlled, and repeatable infrastructure management.
-   **Managed Updates:** It simplifies and centralizes the process of updating dozens or hundreds of microservices when underlying infrastructure standards change, reducing operational burden.

### 2. Security
-   **Centralized Governance:** The platform team can embed security best practices directly into the templates. This includes pre-configured security groups, IAM roles with least privilege, encryption settings, and logging configurations.
-   **Reduced Misconfiguration:** Developers deploy applications using pre-approved, secure-by-default templates, significantly reducing the risk of manual security misconfigurations.

### 3. Reliability
-   **Proven Architectures:** Templates can be designed to follow best practices for high availability and fault tolerance (e.g., multi-AZ deployments, auto-scaling configurations), and developers get this reliability "for free."

### 4. Performance Efficiency & 5. Cost Optimization
-   **Enforced Best Practices:** Templates can enforce the use of cost-effective and performant resources. For example, a template can be configured to use Graviton (ARM) instances or to set up auto-scaling correctly, helping to optimize both performance and cost across all services that use it.