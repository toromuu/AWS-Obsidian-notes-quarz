# Amazon GuardDuty

![[Pasted image 20221102195508.png]]

> [!NOTE] What is Amazon GuardDuty?
> Amazon GuardDuty is an intelligent threat detection service that continuously monitors your AWS accounts and workloads for malicious activity and delivers detailed security findings for visibility and remediation.

> [!TIP] TLDR
> A machine learning-based service for continuous monitoring and threat detection, particularly effective against cryptocurrency mining exploits.

---

## I. Core Concepts

-   **Function:** Intelligent and continuous threat detection.
-   **Scope:** Monitors AWS accounts, workloads, and data stored in Amazon S3.
-   **Intelligence:**
    -   Integrates with threat intelligence feeds (e.g., lists of known malicious IP addresses and domains).
    -   Uses machine learning (ML) to detect anomalies and uncover hidden threats like cryptocurrency mining.

---

## II. Data Sources for Analysis

GuardDuty analyzes events and logs from multiple AWS sources without requiring you to enable them manually:

-   **AWS CloudTrail Management Events:** Monitors for API calls that indicate policy changes, unauthorized user activity, or reconnaissance.
-   **AWS CloudTrail S3 Data Events:** Monitors for suspicious data access patterns in S3.
-   **VPC Flow Logs:** Analyzes network traffic for unusual patterns or connections to malicious IPs.
-   **DNS Logs:** Monitors DNS queries to identify communication with malicious domains.
-   **Amazon EKS Audit Logs:** Monitors Kubernetes audit logs for potential threats within your EKS clusters.

---
## III. Findings and Remediation

-   **Findings:** When GuardDuty detects a potential security issue, it generates a "finding."
-   **Alerting:** Findings are sent to Amazon EventBridge (formerly CloudWatch Events).
-   **Automation:** You can create EventBridge rules to trigger automated remediation actions, such as:
    -   Invoking an AWS Lambda function to isolate a compromised resource.
    -   Sending a notification via Amazon SNS.

> [!WARNING]
> If you disable GuardDuty, it will reset the service and permanently delete all existing findings and configuration data. This action cannot be undone.