# AWS Developer Tools (CI/CD)

![[Pasted image 20250724103959.png]]

> [!NOTE] What are the AWS Developer Tools?
> This is a suite of services designed to enable developers and IT professionals to practice DevOps and build a CI/CD (Continuous Integration/Continuous Delivery) pipeline on AWS.

> [!TIP] TLDR
> These are the building blocks for creating an automated software delivery pipeline on AWS: CodeCommit for Git, CodeBuild for building/testing, CodeDeploy for deploying, and CodePipeline for orchestrating it all.

---

## I. Core CI/CD Services

### 1. AWS CodeCommit
-   **Function:** A fully-managed source control service that hosts secure Git-based repositories.
-   **Analogy:** AWS's version of GitHub or GitLab.
-   **Key Features:**
    -   Private repositories.
    -   Secure (encrypted at rest and in transit).
    -   Integrates with IAM for granular access control.
    -   Code is stored in S3 and DynamoDB within the AWS ecosystem.

### 2. AWS CodeBuild
-   **Function:** A fully-managed continuous integration service that compiles source code, runs tests, and produces software packages that are ready to deploy.
-   **Analogy:** A serverless build/test server like Jenkins.
-   **Key Features:**
    -   **Serverless:** You don't manage any build servers. AWS provisions and scales the compute for you.
    -   **Pay-per-minute:** You pay only for the build minutes you consume.
    -   **Buildspec.yml:** A YAML file in the root of your source code that defines the build commands and settings.
    -   **Docker Support:** Can use Docker images for the build environment, providing consistency.

### 3. AWS CodeDeploy
-   **Function:** A fully-managed deployment service that automates software deployments to a variety of compute services.
-   **Analogy:** A tool for automating application deployments.
-   **Key Features:**
    -   **Deployment Targets:** Can deploy to [[EC2]], on-premise servers, [[Lambda]], and [[ECS]].
    -   **Deployment Strategies:** Supports in-place deployments (update existing instances) and blue/green deployments (create a new environment and switch traffic).
    -   **AppSpec.yml:** A YAML file that defines the deployment actions (hooks) for CodeDeploy to execute.
    -   **Rollbacks:** Can automatically roll back to the previous version if deployment health checks fail.

### 4. AWS CodePipeline
-   **Function:** A fully-managed continuous delivery service that helps you automate your release pipelines for fast and reliable application and infrastructure updates.
-   **Analogy:** The orchestrator for your entire CI/CD process.
-   **Key Features:**
    -   **Visual Workflow:** Provides a graphical interface to define, visualize, and manage the stages of your release process.
    -   **Stages:** A pipeline is made up of stages (e.g., Source, Build, Test, Deploy).
    -   **Integrations:** Integrates with AWS services (like CodeCommit, CodeBuild, CodeDeploy) and third-party tools (like GitHub or Jenkins).

---

## II. Other Key Developer Tools

### AWS CodeStar
-   A unified user interface that makes it easy to quickly develop, build, and deploy applications on AWS.
-   It creates the entire CI/CD pipeline (CodeCommit, CodeBuild, CodeDeploy, CodePipeline) for you using pre-built templates. It's a great way to get started quickly.

### AWS OpsWorks
-   **Function:** A configuration management service that provides managed instances of **Chef and Puppet**.
-   **Use Case:** Use this when you need to automate how servers are configured, deployed, and managed across your EC2 instances or on-premise compute environments. It's an alternative to using AWS Systems Manager for configuration management.

---

## III. Well-Architected Framework

### 1. Operational Excellence
-   **Automation:** This entire suite of tools is designed to automate the software release process, which is a core principle of Operational Excellence. It reduces manual errors, increases speed, and provides consistency.
-   **Infrastructure as Code:** CI/CD pipelines can be defined and provisioned using AWS CloudFormation.

### 2. Reliability
-   **Automated Testing:** CodeBuild allows you to run automated tests at every code change, catching bugs early in the development cycle.
-   **Controlled Deployments:** CodeDeploy's strategies (like blue/green) and automatic rollback capabilities significantly reduce the risk of production deployments, improving the reliability of your application.

### 3. Performance Efficiency
-   **Serverless Build:** CodeBuild's serverless nature means you always have the right amount of compute for your build jobs without managing any infrastructure.

### 4. Security
-   **IAM Integration:** All developer tools are deeply integrated with IAM, allowing you to enforce the principle of least privilege for every step of your pipeline.
-   **Secure Storage:** CodeCommit ensures your source code is securely stored and encrypted within the AWS cloud.