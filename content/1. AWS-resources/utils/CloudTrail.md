
# AWS CloudTrail

> [!NOTE] What is AWS CloudTrail?
> AWS CloudTrail is a service that provides event history of your AWS account activity, including actions taken through the AWS Management Console, AWS SDKs, command line tools, and other AWS services. This event history simplifies security analysis, resource change tracking, and troubleshooting.

> [!TIP] TLDR
> CloudTrail is the audit log for your AWS account. It answers the question, "Who did what, when, and from where?" by recording all API calls.

---

## I. Core Concepts for a Solutions Architect

-   **API Call Logging:** This is the core function. CloudTrail records almost every API call made in your account.
-   **Audit Trail:** It provides a comprehensive audit trail for governance, compliance, and security analysis. If a resource was deleted or changed, CloudTrail is the first place to look to find out who did it.
-   **Enabled by Default:** Basic CloudTrail event history (for the last 90 days) is enabled by default on all AWS accounts.
-   **Trails:** To retain event history beyond 90 days and to gain more control, you must create a **trail**. A trail enables CloudTrail to deliver log files to an Amazon S3 bucket.

---

## II. Key Features

### 1. Trail Configuration
-   **Apply to All Regions:** A best practice is to create a trail that applies to all regions. This ensures that you capture API activity from any region, which is critical for detecting unauthorized activity in unused regions.
-   **Log File Delivery:** Trails deliver log files to a specified S3 bucket. They can also be configured to deliver logs to CloudWatch Logs for real-time monitoring and alarming.
-   **Log File Integrity Validation:** This feature allows you to verify that the log files have not been tampered with after being delivered to S3. It creates a digitally signed digest file containing a hash of the logs.

### 2. Types of Events
-   **Management Events:**
    -   Provide visibility into management operations ("control plane" operations).
    -   Examples: Creating an S3 bucket, launching an EC2 instance, creating an IAM user.
    -   **Logged by default** when you create a trail.
-   **Data Events:**
    -   Provide visibility into resource operations performed on or within a resource ("data plane" operations).
    -   Examples: `GetObject`, `PutObject` for S3 objects; `Invoke` for Lambda functions.
    -   These are often high-volume and are **NOT logged by default**. You must explicitly enable them for specific resources.
-   **CloudTrail Insights Events:**
    -   An optional feature that uses machine learning to analyze your normal management API activity and detect unusual patterns (e.g., a sudden spike in `RunInstances` calls).

### 3. Organizational Trails
-   You can create a trail in an AWS Organizations management account that will log all events for all AWS accounts in that organization. This is essential for centralized security governance.

---

## III. CloudTrail vs. AWS Config vs. CloudWatch

This is a critical comparison for the exam.

| Service | Primary Question | Focus | Example |
| :--- | :--- | :--- | :--- |
| **CloudTrail** | **Who did what?** | **API Activity (Audit)** | "Who made the API call to delete the S3 bucket?" |
| **AWS Config** | **What does my resource look like?** | **Resource Configuration (Compliance)** | "Is my S3 bucket currently public?" |
| **CloudWatch** | **What is the performance of my resource?** | **Metrics & Logs (Performance)** | "What is the CPU utilization of my EC2 instance?" |

---

## IV. Well-Architected Framework

### 1. Security
-   **Auditing & Forensics:** This is the primary security use case. CloudTrail provides the detailed logs needed to investigate security incidents and perform forensic analysis.
-   **Detection:** By integrating CloudTrail with CloudWatch Alarms or other security tools, you can create alerts for suspicious API activity (e.g., disabling CloudTrail logging, root user logins).

### 2. Operational Excellence
-   **Troubleshooting:** CloudTrail is invaluable for troubleshooting operational issues. If an application stops working, you can check the event history to see if a recent API call changed a critical resource's configuration.
-   **Change Tracking:** Provides a complete history of all changes made to your environment.

### 3. Reliability
-   By providing a clear audit trail, CloudTrail helps you understand the sequence of events that may have led to a service failure, which aids in faster recovery and prevention of future issues.
    2. Evaluate resources against compliance rules
    3. Get timeline of changes and compliance



