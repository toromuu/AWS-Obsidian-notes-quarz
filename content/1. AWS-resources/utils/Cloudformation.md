# AWS CloudFormation

![[Pasted image 20221101172817.png]]

> [!NOTE] What is AWS CloudFormation?
> AWS CloudFormation is a service that helps you model and set up your Amazon Web Services resources so that you can spend less time managing those resources and more time focusing on your applications. You create a template that describes all the AWS resources that you want, and CloudFormation takes care of provisioning and configuring those resources for you.

> [!TIP] TLDR
> CloudFormation is the primary Infrastructure as Code (IaC) service on AWS. You write a template (in YAML or JSON), and CloudFormation builds the specified infrastructure for you.

---

## I. Core Concepts for a Solutions Architect

-   **Infrastructure as Code (IaC):** Instead of manually creating resources through the console, you define them in code. This enables version control, peer review, and automated, repeatable deployments.
-   **Templates:** The heart of CloudFormation. A template is a text file (YAML or JSON) that defines a collection of AWS resources.
-   **Stacks:** A collection of AWS resources that you can manage as a single unit. When you deploy a CloudFormation template, it creates a stack. Updating or deleting the stack updates or deletes all the resources within it.
-   **Declarative:** You declare the desired state of your infrastructure in the template, and CloudFormation figures out the correct API calls to make to achieve that state.

---

## II. Template Structure

A CloudFormation template has several key sections:

-   **`Resources` (Required):** The only mandatory section. This is where you declare the AWS resources to be created, such as an `AWS::EC2::Instance` or an `AWS::S3::Bucket`.
-   **`Parameters`:** Defines dynamic inputs for your template. This allows you to reuse the same template with different values (e.g., passing in a different EC2 instance type).
-   **`Mappings`:** A collection of static key-value pairs. Useful for selecting a value based on a condition, like choosing an AMI ID based on the selected region.
-   **`Outputs`:** Declares output values that you can view, import into other stacks, or use to easily find information about your created resources (e.g., the URL of a load balancer).
-   **`Conditions`:** Controls whether certain resources are created or properties are assigned based on a condition (e.g., create a resource only if the environment is "production").

---

## III. Key Features & Concepts

### 1. Change Sets
-   Before updating a stack, you can create a **change set**, which is a summary of the proposed changes.
-   It shows you exactly what CloudFormation will add, modify, or delete. This allows you to review changes before executing them, preventing unintended consequences.

### 2. Drift Detection
-   Drift detection enables you to detect whether a stack's actual configuration differs from its expected configuration as defined in the template.
-   This is useful for identifying manual, out-of-band changes made to your resources outside of CloudFormation.

### 3. StackSets
-   A powerful feature that lets you roll out CloudFormation stacks across **multiple AWS accounts and regions** from a single template and a central administrator account.
-   This is essential for enforcing standardized baselines or deploying common resources across an organization.

### 4. Deletion Policies & Rollbacks
-   **Rollback on Failure:** If a resource cannot be created, CloudFormation will, by default, roll the entire stack back to its previous state, deleting any resources that were successfully created during the failed update.
-   **`DeletionPolicy`:** You can add a `DeletionPolicy` attribute to any resource.
    -   `Retain`: Preserves the resource when the stack is deleted.
    -   `Snapshot`: Takes a snapshot of the resource (e.g., for EBS volumes or RDS databases) before deleting it.

### 5. Nested Stacks
-   You can break down complex templates into smaller, reusable templates. One CloudFormation stack can create another as part of its resources.

---

## IV. Well-Architected Framework

### 1. Operational Excellence
-   **Infrastructure as Code:** This is the cornerstone of Operational Excellence. It allows for automated, repeatable, and consistent environment provisioning.
-   **Change Management:** Using templates, version control, and change sets provides a controlled and predictable way to manage infrastructure changes.

### 2. Reliability
-   **Automated Provisioning:** Reduces the risk of human error that can occur during manual setup, leading to more reliable and consistent environments.
-   **Rollbacks:** The automatic rollback feature ensures that a failed update does not leave your environment in a broken, intermediate state.

### 3. Security
-   **Standardized Baselines:** You can create "golden" templates for security groups, IAM roles, and VPCs to ensure that all deployed environments adhere to your security standards.
-   **Auditing:** The template itself serves as documentation for your infrastructure's security configuration. It can be reviewed and audited.

### 4. Cost Optimization
-   **Resource Management:** By defining all resources in a template, you have a clear view of what you are running, which helps prevent orphaned or forgotten resources.
-   **Ephemeral Environments:** You can easily create and destroy entire environments (e.g., for development or testing) with a single command, ensuring you only pay for resources when they are actively in use.