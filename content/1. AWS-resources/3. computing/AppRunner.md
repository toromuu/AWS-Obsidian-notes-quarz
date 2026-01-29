![[Pasted image 20221030222001.png]]
# AWS App Runner

> [!NOTE] What is App Runner?
> AWS App Runner is a fully managed service that makes it easy for developers to quickly deploy containerized web applications and APIs, at scale and with no prior infrastructure experience required. It is one of the highest-level abstractions for running containers on AWS.

Think of it as a direct path from your source code or container image to a scalable, secure web application.

---

## I. Core Concepts

App Runner handles everything required to run your application, including:
-   Provisioning compute and memory resources.
-   Building and deploying your application.
-   Load balancing traffic.
-   Scaling automatically to meet demand.
-   Providing SSL/TLS encryption.
-   Issuing a public endpoint URL.

### How it Works: Two Paths to Deployment

1.  **Source Code Repository:**
    -   You point App Runner to your source code in a **GitHub** or **Bitbucket** repository.
    -   App Runner detects the runtime (e.g., Python, Node.js) and uses a managed runtime environment to build the container image for you.
    -   It then deploys the application and sets up a CI/CD pipeline. When you push new code to your repository, App Runner automatically rebuilds and redeploys the application.

2.  **Container Image:**
    -   You point App Runner to a container image stored in **Amazon ECR (Elastic Container Registry)**, either public or private.
    -   App Runner deploys the container and manages its lifecycle.
    -   You can configure it to automatically deploy a new version when a new image is pushed to the ECR repository.

---

## II. Key Features

-   **Fully Managed:** No infrastructure to manage. App Runner is built on top of [[ECS]] with AWS Fargate, but this is completely abstracted away from the user.
-   **Auto Scaling:** Automatically scales the number of containers up or down based on the number of concurrent requests. You can configure the concurrency target.
-   **Load Balancing:** Includes a built-in, fully managed load balancer.
-   **Secure by Default:**
    -   Provides automatic SSL/TLS encryption for your application's domain.
    -   Runs your application in a secure, isolated VPC environment managed by AWS.
-   **VPC Integration (Optional):** You can connect your App Runner service to your own VPC to access resources that are not publicly accessible, such as databases in a private subnet.
-   **Monitoring:** Integrates with CloudWatch for application logs and performance metrics.

---

## III. App Runner vs. Other Compute Services

> [!TIP] For the Exam
> Understanding where App Runner fits is key. It's about the trade-off between ease of use and control.

| Service | Level of Abstraction | Control | Use Case |
| :--- | :--- | :--- | :--- |
| **App Runner** | **Highest** | **Least** | Developers who want the fastest way to deploy a web app or API from code/image without thinking about infrastructure. |
| **[[ElasticBeanstalk]]** | High | Medium | Developers who want an easy-to-use platform but need more control over the underlying resources (EC2 instance types, OS, load balancers). |
| **[[ECS]] + Fargate** | Medium | High | Teams that need granular control over container orchestration, networking, and IAM policies, without managing the underlying servers. |
| **[[EC2]]** | **Lowest** | **Most** | Teams that need full control over the entire stack, from the operating system up. |

---

## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed CI/CD:** App Runner's tight integration with source code repositories provides a simple, "hands-off" continuous deployment pipeline, reducing operational overhead for development teams.
-   **Simplicity:** By abstracting away the complexity of servers, containers, and load balancers, it allows developers to focus solely on their application code.

### 2. Security
-   **Managed Environment:** AWS manages the patching and security of the underlying infrastructure and container runtimes, reducing the security burden on the user.
-   **VPC Integration:** Allows services to securely access private resources without exposing them to the public internet.

### 3. Reliability
-   **Managed Scaling & Healing:** App Runner automatically replaces unhealthy containers and scales capacity to maintain application availability and performance.
-   **Load Balancing:** The built-in load balancer distributes traffic across multiple container instances, improving fault tolerance.

### 4. Performance Efficiency
-   **Concurrency-Based Scaling:** App Runner's scaling model is optimized for web applications and APIs, efficiently matching compute capacity to the number of concurrent requests.

### 5. Cost Optimization
-   **Pay-per-Use:** You pay for the compute and memory resources consumed by your application. When your application is not receiving traffic, it can scale down to a provisioned instance (which incurs a lower cost) to be ready for the next request.
-   **No Idle Infrastructure:** Because it's serverless, you are not paying for idle EC2 instances, which can be a significant cost saving compared to traditional hosting.