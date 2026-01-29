# AWS Organizations

![[Pasted image 20250721150647.png]]

> [!NOTE] What is AWS Organizations?
> AWS Organizations is a global service that allows you to centrally manage and govern your environment as you grow and scale your AWS resources. You can programmatically create new AWS accounts, group them hierarchically, and apply policies for governance.

---

## I. Core Concepts & Structure

-   **Management Account:** When you create an organization, your AWS account becomes the management account. This account is responsible for paying all charges for the accounts in the organization and cannot be changed.
-   **Member Accounts:** All other accounts that join the organization are member accounts.
-   **Organizational Units (OUs):** An OU is a container for accounts within the organization's root. OUs can also contain other OUs, allowing you to create a hierarchy that resembles an upside-down tree. This structure is used to apply governance policies to groups of accounts.
-   **Single Account Membership:** An AWS account can only be a member of one organization at a time.

![[Pasted image 20221031091158.png]]

---

## II. Key Features & Capabilities

### 1. Centralized Account Management
-   **Programmatic Account Creation:** Use the AWS API to automate the creation of new AWS accounts.
-   **Hierarchical Grouping:** Organize accounts into OUs based on function, environment (e.g., Prod, Dev), or compliance requirements.

### 2. Consolidated Billing
-   **Single Bill:** Get one bill for all the AWS accounts in your organization.
-   **Cost Sharing Benefits:** Aggregate usage across accounts to qualify for volume pricing discounts, and share Reserved Instance and Savings Plans discounts across the organization's accounts.

### 3. Governance with Service Control Policies (SCPs)
-   **What are SCPs?** SCPs are a type of policy that you can use to manage permissions in your organization. They act as **guardrails**, defining the **maximum** permissions available for IAM users and roles in the member accounts.
-   **How they work:** SCPs do **not** grant permissions. Instead, they specify the boundary of what an administrator in a member account can delegate. If an SCP denies an action, no user or role in that account can perform it, even if their IAM policy allows it (`Explicit Deny`).
-   **Use Cases:**
    -   Restrict access to specific AWS services (e.g., prevent accounts in a "Dev" OU from using certain expensive services).
    -   Enforce regional compliance by denying actions outside of approved AWS Regions.
    -   Prevent users from disabling critical security services like AWS CloudTrail or AWS Config.

![[Pasted image 20250722163422.png]]

### 4. Centralized Services & Resource Sharing
-   **Central Logging:** Configure all member accounts to send logs (like CloudTrail logs) to a central S3 bucket in a designated "Log Archive" account.
-   **Central Security:** Designate a central "Security" account for running security tools and managing cross-account access for security audits.
-   **VPC Sharing:** Share subnets from a central networking VPC with other accounts in the same organization.



---

Account drift

The feature mechanisms that enable the management of account drift are already built into the Control Tower. It requires no further engineering setup and avoids fragmenting administration to yet another service. This directly supports monitoring changes in the OU hierarchy, such as accounts being added or removed, enabling stakeholders to easily subscribe to alerts on these events.


## III. Well-Architected Framework & Best Practices

### 1. Security
-   **Multi-Account Strategy:** The best practice for security and billing isolation is to use multiple AWS accounts. AWS Organizations is the key service to manage this strategy.
-   **Use SCPs as Guardrails:** Implement SCPs to enforce your security and compliance policies at a high level. This provides a strong preventive control across your entire environment.
-   **Dedicated Accounts for Functions:** Create separate accounts for different business units, environments (prod/dev/test), and central functions (logging, security, networking). This limits the "blast radius" of a security incident.

### 2. Cost Optimization
-   **Leverage Consolidated Billing:** Take full advantage of shared Reserved Instances/Savings Plans and tiered pricing to reduce overall costs.
-   **Cost Visibility:** Use the management account's billing console to get a consolidated view of costs across the entire organization, helping you identify areas for optimization.

### 3. Operational Excellence
-   **Automate Account Provisioning:** Use the Account Factory feature in AWS Control Tower (which builds on Organizations) to automate the creation of new, compliant AWS accounts.
-   **Organize OUs Logically:** Structure your OUs in a way that reflects your business needs. This makes it easier to apply targeted SCPs and manage your environment as it grows.




