# AWS Security Services Comparison

> [!NOTE] At a Glance
> A quick comparison of key AWS security services for threat detection, investigation, and assessment.

| Service | Primary Function | Scope | Key Characteristic |
| :--- | :--- | :--- | :--- |
| **Amazon GuardDuty** | **Threat Detection** | AWS Account & Workloads (VPC, CloudTrail, DNS) | Continuously monitors for malicious activity and unauthorized behavior. |
| **Amazon Inspector** | **Vulnerability Assessment** | Amazon EC2 Instances & Container Images | Scans for software vulnerabilities and unintended network exposure. |
| **Amazon Macie** | **Data Security & Privacy** | Amazon S3 | Discovers and protects sensitive data (like PII) using machine learning. |
| **Amazon Detective** | **Security Investigation** | AWS Resources & Logs | Analyzes and visualizes log data to help you investigate security incidents. |

---

## I. Amazon GuardDuty

> [!NOTE] What is GuardDuty?
> Amazon GuardDuty is a threat detection service that continuously monitors for malicious activity and unauthorized behavior to protect your AWS accounts, workloads, and data stored in Amazon S3.

-   **Function:** Threat detection.
-   **Data Sources:** Analyzes billions of events from:
    -   AWS CloudTrail logs
    -   VPC Flow Logs
    -   DNS logs
-   **Scope:** Provides broad protection of AWS accounts and workloads.
-   **Service Level:** Regional service.

---

## II. Amazon Inspector

> [!NOTE] What is Inspector?
> Amazon Inspector is an automated vulnerability management service that continually scans your AWS workloads for software vulnerabilities and unintended network exposure.

-   **Function:** EC2 & container security assessment.
-   **How it Works:**
    -   An agentless service that automatically discovers and scans running EC2 instances and container images residing in Amazon ECR.
    -   Performs security testing for network accessibility and known vulnerabilities.
-   **Pricing:** Based on the number of instances and container images scanned.

---

## III. Amazon Macie

> [!NOTE] What is Macie?
> Amazon Macie is a fully managed data security and data privacy service that uses machine learning and pattern matching to discover and protect your sensitive data in Amazon S3.

-   **Function:** Discover and protect sensitive data.
-   **Primary Data Source:** Amazon S3 objects.
-   **Capabilities:**
    -   Uses AI/ML to identify potential Personally Identifiable Information (PII) and Intellectual Property (IP).
    -   Provides dashboards and alerts to give you visibility into your data security.
-   **Limitations:** Does not support all file formats.

---

## IV. Amazon Detective

> [!NOTE] What is Detective?
> Amazon Detective makes it easy to analyze, investigate, and quickly identify the root cause of potential security issues or suspicious activities.

-   **Function:** Security investigation and analysis.
-   **How it Works:**
    -   Automatically collects log data from your AWS resources.
    -   Uses machine learning, statistical analysis, and graph theory to build a linked set of data that enables you to easily conduct faster and more efficient security investigations.
-   **Integrations:**
    -   Amazon GuardDuty
    -   Amazon Macie
    -   AWS Security Hub
    -   VPC Flow Logs
    -   AWS CloudTrail
-   **Service Level:** Regional, multi-account service.