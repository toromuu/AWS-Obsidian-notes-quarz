# AWS Control Tower & Guardrails

> [!NOTE] What is AWS Control Tower?
> AWS Control Tower provides the easiest way to set up and govern a new, secure, multi-account AWS environment based on AWS best practices. It automates the creation of a "landing zone," giving you a well-architected environment to build and deploy your workloads.

> [!TIP] TLDR
> Control Tower is an orchestrator that sits on top of AWS Organizations. It automates the setup of a best-practice multi-account environment and enforces ongoing governance using "Guardrails."

---

## I. Core Components of Control Tower

### 1. Landing Zone
A landing zone is a well-architected, multi-account AWS environment that is a starting point from which you can deploy your workloads and applications. Control Tower automates the setup of this landing zone, which includes:
-   **AWS Organizations:** Creates the foundational multi-account structure.
-   **Core Accounts:**
    -   **Management Account:** The central account for billing and organization management.
    -   **Log Archive Account:** A centralized repository for all audit and activity logs from all accounts.
    -   **Audit Account:** A restricted account for your security and compliance teams to get read-only access to all accounts in the organization for auditing purposes.
-   **IAM Identity Center (SSO):** Configures centralized user access to all the accounts.
-   **Standardized OUs:** Creates initial Organizational Units (e.g., for "Core" and "Custom" accounts).

![[Pasted image 20250721154656.png]]

### 2. Account Factory
-   **What it is:** A standardized and automated way to provision new AWS accounts.
-   **Function:** It's like a vending machine for new accounts. When you need a new account, you use the Account Factory. It ensures that the new account is created with your organization's baseline configuration, network settings, and governance policies (Guardrails) already applied.

![[Pasted image 20250721161453.png]]

### 3. Guardrails
-   **What they are:** High-level governance rules that provide ongoing control over your entire AWS environment. They are the primary mechanism for enforcing your policies.
-   **Two Types of Guardrails:**
    -   **Preventive Guardrails:** These are proactive and prevent policy violations from happening. They are implemented using **Service Control Policies (SCPs)** from AWS Organizations.
        -   *Example:* A preventive guardrail could disallow the creation of resources in non-approved AWS Regions.
    -   **Detective Guardrails:** These are reactive and detect policy violations after they have occurred. They are implemented using **AWS Config** rules.
        -   *Example:* A detective guardrail could detect and flag any S3 buckets that are publicly accessible.

![[Pasted image 20250722171110.png]]

---

## II. Well-Architected Framework & Best Practices

### 1. Security
-   **Automated Security Baseline:** Control Tower provides a strong security foundation out-of-the-box by centralizing logging and creating a dedicated audit account.
-   **Continuous Compliance:** Guardrails continuously enforce your security policies. The dashboard gives you a centralized view of the compliance status of all your accounts, making it easier to identify and remediate issues.
-   **Proactive Governance:** Preventive guardrails are a powerful tool for enforcing security at scale, ensuring that non-compliant actions are blocked before they can even happen.

### 2. Operational Excellence
-   **Standardization:** The Account Factory ensures that all new accounts are provisioned in a consistent, repeatable, and compliant manner. This eliminates configuration drift and reduces manual setup effort.
-   **Abstracts Complexity:** Control Tower simplifies the management of multiple underlying AWS services (Organizations, Config, IAM Identity Center, etc.), allowing you to focus on governance rather than service orchestration.

### 3. Cost Optimization
-   **Governance for Cost:** You can implement guardrails to enforce cost-optimization best practices. For example, a detective guardrail could identify idle EC2 instances or unencrypted EBS volumes that could be deleted to save money.

### 4. Reliability
-   **Best-Practice Foundation:** The landing zone set up by Control Tower is based on AWS's extensive experience with cloud architecture, providing a reliable foundation for your workloads.



