# AWS Systems Manager Parameter Store

> [!NOTE] What is Parameter Store?
> AWS Systems Manager Parameter Store provides secure, hierarchical storage for configuration data management and secrets management. You can store data such as passwords, database strings, and license codes as parameter values.

---

## I. Core Concepts

-   **Purpose:** Secure storage for configuration data and secrets.
-   **Encryption:** Offers optional, seamless encryption using AWS KMS.
-   **Serverless:** A fully managed, serverless service.
-   **SDK Integration:** Easy to integrate with applications using the AWS SDK.
-   **Versioning:** Automatically tracks versions of each parameter, allowing you to retrieve previous values.
-   **IAM Control:** Access to parameters is controlled through IAM policies.
-   **CloudFormation Support:** Natively supported in AWS CloudFormation for referencing parameters in your templates.

---

## II. Hierarchical Paths

-   Parameters are organized into hierarchies using paths, similar to a file system directory structure.
-   **Example:** `/prod/db/password` or `/dev/api/key`
-   This structure allows you to manage access at different levels using IAM policies.

---

## III. Parameter Tiers & Cost

| Feature | Standard Tier | Advanced Tier |
| :--- | :--- | :--- |
| **Number of Parameters** | Up to 10,000 | Up to 100,000 |
| **Max Parameter Size** | 4 KB | 8 KB |
| **Policies** | Not supported | **Supported** (e.g., TTL, notifications) |
| **Cost** | Free for storage. API calls may incur costs at higher throughputs. | $0.05 per parameter per month. API calls may incur costs. |
| **API Throughput** | Standard throughput. Higher throughput is a paid option. | Standard throughput. Higher throughput is a paid option. |

---

## IV. Advanced Parameter Policies

Advanced parameters support policies that provide additional control:

-   **Expiration (TTL):** Assign a Time-to-Live (TTL) to a parameter to enforce its deletion after a certain time.
-   **Notifications:** Configure notifications via Amazon EventBridge to be alerted when a parameter is about to expire or has been changed.
-   You can assign multiple policies to a single advanced parameter.