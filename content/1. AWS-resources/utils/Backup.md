# AWS Backup

![[Pasted image 20221102200732.png]]

> [!NOTE] What is AWS Backup?
> AWS Backup is a fully managed backup service that makes it easy to centralize and automate the backup of data across AWS services in the cloud and on-premises.

> [!TIP] TLDR
> AWS Backup is a central console to create and manage your backup policies across multiple AWS services, instead of managing backups service-by-service.

---

## I. Core Concepts for a Solutions Architect

-   **Centralized Management:** This is the key value proposition. Instead of creating backup plans for RDS, EBS, and DynamoDB separately, you can create a single policy in AWS Backup to manage them all.
-   **Backup Plan:** This is the core component of AWS Backup. A backup plan is a policy expression that defines:
    -   **Backup Frequency:** How often to take a backup (e.g., every 12 hours, daily, weekly).
    -   **Backup Window:** The window of time when the backup job will start.
    -   **Lifecycle Rules:** When to transition the backup to cold storage (e.g., move to Glacier after 90 days) and when to expire (delete) it.
    -   **Target Backup Vault:** The encrypted vault where the backups are stored.
-   **Resource Assignment:** You assign AWS resources to a backup plan either by specifying tags or by resource ID. Using tags is a highly recommended best practice for scalability.

---

## II. Key Features

### 1. Supported Services
-   AWS Backup supports a wide range of services, including:
    -   **Compute:** [[EC2]] (via EBS snapshots)
    -   **Storage:** [[EBS & EFS]], [[S3]]
    -   **Databases:** [[RDS]], [[Aurora]], [[DynamoDB]]
    -   **Hybrid:** [[StorageGateway]]

### 2. Cross-Region & Cross-Account Backup
-   You can configure your backup plan to automatically copy backups to other AWS regions and other AWS accounts. This is a critical feature for disaster recovery and compliance.

### 3. Point-in-Time Recovery (PITR)
-   For supported services like RDS and DynamoDB, AWS Backup can manage continuous backups to enable point-in-time recovery.

### 4. AWS Backup Vault Lock
-   **Function:** A feature that helps you enforce a Write-Once-Read-Many (WORM) model for your backups.
-   **Benefit:** Once a vault is locked, you can no longer delete backups from it (even as the root user) until their retention period expires. This protects your backups from accidental or malicious deletion and helps meet compliance requirements (e.g., SEC Rule 17a-4).

---

## III. Well-Architected Framework

### 1. Reliability
-   **Data Protection & Disaster Recovery:** This is the primary purpose of AWS Backup. By automating backups and enabling cross-region copies, it provides a robust solution for data protection and disaster recovery.
-   **Centralized Auditing:** Provides a central dashboard to monitor the status of your backup jobs, making it easy to verify that your data is being protected as expected.

### 2. Security
-   **Backup Vault Lock (WORM):** Provides strong protection against ransomware attacks or insider threats by making your backups immutable.
-   **Encryption:** Backups are encrypted both in transit and at rest in the backup vault, ensuring the confidentiality of your data.

### 3. Operational Excellence
-   **Automation & Policy-Based Management:** Automates the entire backup lifecycle, from creation to expiration. Using tag-based policies for resource assignment ensures that new resources are automatically included in your backup plan, reducing manual effort and the risk of human error.
-   **Simplified Compliance:** Centralizes backup policies and monitoring, which simplifies the process of demonstrating compliance with data retention requirements.

### 4. Cost Optimization
-   **Lifecycle Policies:** The ability to automatically transition backups to lower-cost cold storage (like Amazon S3 Glacier) and expire them when they are no longer needed is a key cost optimization feature. It ensures you are not paying to store backups indefinitely.
