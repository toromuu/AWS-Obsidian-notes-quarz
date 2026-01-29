# 

> [!NOTE] What is AWS Config?
> AWS Config is a service that enables you to assess, audit, and evaluate the configurations of your AWS resources. Config continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations.

> [!TIP] TLDR
> AWS Config is a configuration auditing and compliance tool. It answers the question, "What does my AWS environment look like, and has it changed?"

---
Although AWS Config Rules are able to span multiple accounts, it’s primarily designed for evaluating resource configurations across accounts, not changes to an OU hierarchy.


## I. Core Concepts for a Solutions Architect

-   **Resource Configuration History:** Config captures a "snapshot" of your resource configurations at a point in time and records any changes to those configurations. This provides a detailed history of how a resource has been configured over time.
-   **Configuration Items (CIs):** A CI is a record of the configuration of a resource at a specific point in time. It includes metadata, attributes, relationships, and events.
-   **Compliance Auditing:** The primary use case is to ensure that your resource configurations comply with your internal policies and regulatory requirements.
-   **Regional Service:** AWS Config must be enabled on a per-region basis.

---

## II. Key Features

### 1. Config Rules
-   **Function:** Rules represent your desired configuration settings. AWS Config continuously evaluates your resource configurations against these rules.
-   **Types of Rules:**
    -   **AWS Managed Rules:** A predefined, customizable set of rules provided by AWS (e.g., `s3-bucket-public-read-prohibited`, `encrypted-volumes`).
    -   **Custom Rules:** You can create your own custom rules using AWS Lambda functions to represent your specific compliance requirements.
-   **Compliance Status:** A resource is flagged as either **compliant** or **non-compliant** based on the rules.

### 2. Conformance Packs
-   A collection of AWS Config rules and remediation actions that can be easily deployed as a single entity in an account and region, or across an entire organization.
-   They are often used to package the controls needed to comply with a specific regulatory framework (e.g., PCI-DSS, HIPAA).

### 3. Remediation Actions
-   You can configure AWS Config to automatically remediate non-compliant resources.
-   This is done using **AWS Systems Manager Automation documents**. For example, if an S3 bucket is found to be public, a remediation action could automatically disable public access.

---

## III. AWS Config vs. AWS CloudTrail

This is a very common comparison on the exam.

| Feature | AWS Config | AWS CloudTrail |
| :--- | :--- | :--- |
| **Primary Question** | **What does my resource look like?** | **Who made an API call?** |
| **Focus** | The **state** of your resources and their configuration. | The **actions** taken by users, roles, or services (API calls). |
| **Output** | Configuration Items, compliance status. | Log files of API events. |
| **Example** | "Is any of my S3 buckets public?" | "Who made the `PutBucketPolicy` API call to make that S3 bucket public?" |

> [!TIP]
> Think of it this way: CloudTrail tells you *who* opened the window. Config tells you *that* the window is open.

---

## IV. Well-Architected Framework

### 1. Security
-   **Auditing & Compliance:** This is the core strength of AWS Config. It provides the detailed information and automated checks required to prove that your environment meets security standards.
-   **Change Management:** It gives you full visibility into configuration changes, helping you detect unauthorized or insecure configurations.
-   **Automated Remediation:** The ability to automatically fix non-compliant settings is a powerful security feature that reduces the window of exposure.

### 2. Operational Excellence
-   **Configuration Management:** Provides a single source of truth for the configuration of your AWS resources.
-   **Troubleshooting:** The configuration history is invaluable for troubleshooting operational issues by allowing you to see what changed and when.

### 3. Reliability
-   By enforcing best practice configurations (e.g., ensuring RDS instances have backups enabled), Config can help improve the overall reliability of your architecture.