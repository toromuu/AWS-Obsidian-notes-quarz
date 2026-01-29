# AWS Secrets Manager

> [!NOTE] What is AWS Secrets Manager?
> AWS Secrets Manager is a secrets management service that helps you protect access to your applications, services, and IT resources. This service enables you to easily rotate, manage, and retrieve database credentials, API keys, and other secrets throughout their lifecycle.

---

## I. Core Concepts

-   **Purpose:** A dedicated service for storing and managing secrets like database credentials, API keys, and other sensitive tokens.
-   **Lifecycle Management:** Enables you to replace hardcoded credentials in your code with a programmatic API call to retrieve secrets.
-   **Encryption:** All secrets stored in Secrets Manager are encrypted by default using AWS KMS.

---

## II. Key Features

### 1. Automatic Secret Rotation
-   **Primary Advantage:** Secrets Manager can be configured to **automatically rotate secrets** on a schedule you define (e.g., every 30, 60, or 90 days).
-   **Mechanism:** Rotation is handled by a custom AWS Lambda function that knows how to change the secret in the target service (like a database) and then update the value in Secrets Manager.
-   **RDS Integration:** Provides built-in, seamless integration for rotating credentials for Amazon RDS databases.

### 2. Multi-Region Secrets
-   **Replication:** You can replicate secrets across multiple AWS Regions.
-   **Use Case:** Primarily used for disaster recovery scenarios. For example, if you have a multi-region RDS deployment, you can replicate the database credentials.
-   **Promotion:** A replica secret can be promoted to a standalone (primary) secret as part of a failover process.

### 3. Cross-Account Access
-   Secrets can be securely shared with other AWS accounts.

---

## III. Secrets Manager vs. SSM Parameter Store

| Feature | AWS Secrets Manager | SSM Parameter Store |
| :--- | :--- | :--- |
| **Primary Use Case** | Managing and **automatically rotating** secrets. | Storing configuration data and secrets. |
| **Rotation** | **Automated, native rotation** via Lambda functions. | Manual rotation (can be automated with custom solution). |
| **Cost** | Pricier: Charged per secret per month and per API call. | Cheaper: Standard parameters are free; advanced parameters have a cost. |
| **Integration** | Deep integration with RDS, DocumentDB, and Redshift. | General-purpose, integrates with many AWS services. |
| **Best For** | Storing database credentials and other secrets that require regular, automated rotation. | Storing configuration data, feature flags, and secrets that do not require automated rotation. |