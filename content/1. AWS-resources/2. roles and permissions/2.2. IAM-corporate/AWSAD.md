

# AWS Directory Service

> [!NOTE] What is AWS Directory Service?
> AWS Directory Service provides multiple ways to use Microsoft Active Directory (AD) with other AWS services. It allows you to run a fully managed AD in the cloud or connect your existing on-premises AD to AWS, enabling you to use your corporate credentials to access AWS resources and applications.

---

## I. What is Microsoft Active Directory?

Before diving into the AWS service, it's important to understand what Active Directory is. AD is a directory service from Microsoft used in Windows environments to manage users, computers, and other network resources. It provides authentication and authorization services.

-   **Domain:** A logical group of AD objects (users, computers) that share the same database.
-   **Tree & Forest:** Hierarchical structures for organizing multiple domains.
-   **Organizational Units (OUs):** Containers within a domain to organize objects and apply group policies.

---

## II. AWS Directory Service Options

AWS offers several options to integrate with or run Active Directory.

![[Pasted image 20250722165833.png]]

### 1. AWS Managed Microsoft AD
-   **What it is:** A fully managed, real Microsoft Active Directory hosted on AWS. AWS handles the infrastructure, patching, monitoring, and replication.
-   **Key Feature:** You can establish a **trust relationship** (two-way or one-way) with your on-premises AD. This allows users from both directories to access resources in either environment.
-   **Best For:**
    -   When you need a genuine Microsoft AD in the cloud for AD-dependent applications (like Amazon RDS for SQL Server or Amazon FSx for Windows).
    -   Migrating AD-dependent applications to AWS.
    -   Extending your on-premises AD to the cloud for high availability.

### 2. AD Connector
-   **What it is:** A directory gateway or **proxy** that redirects authentication requests from AWS back to your on-premises Active Directory.
-   **Key Feature:** No user data or passwords are stored in AWS. It acts as a stateless bridge.
-   **Best For:**
    -   When you want to use your existing on-premises AD to authenticate users for AWS services (like logging into the AWS Console or Amazon WorkSpaces).
    -   When you have strict policies against storing user credentials in the cloud.
    -   Requires a stable network connection (VPN or Direct Connect) to your on-premises environment.

### 3. Simple AD
-   **What it is:** A low-cost, standalone, Microsoft AD-compatible directory powered by Samba 4.
-   **Key Feature:** Provides basic AD functionality like user accounts, group management, and the ability to join EC2 instances to a domain. It does **not** support trust relationships with other AD domains.
-   **Best For:**
    -   Small environments (< 5,000 users) that need basic AD features without the complexity or cost of a full Microsoft AD.
    -   Development and test environments.
    -   When you don't have an existing on-premises AD.

---

## III. Well-Architected Framework & Best Practices

### 1. Security
-   **Federation over Duplication:** Use AD Connector or a trust with AWS Managed Microsoft AD to leverage your existing corporate identities. This centralizes user management and avoids duplicating user accounts.
-   **Network Security:** When connecting to an on-premises AD, ensure the connection is secured using AWS Direct Connect or a VPN. Restrict network access to your directory controllers using security groups and network ACLs.
-   **MFA Integration:** Integrate your directory with IAM Identity Center (SSO) to enforce Multi-Factor Authentication for all users accessing AWS.

### 2. Reliability
-   **Multi-AZ Deployment:** Both AWS Managed Microsoft AD and AD Connector can be deployed across multiple Availability Zones for high availability. If one AZ fails, the directory service remains available.
-   **Trust Relationships:** A trust relationship with your on-premises AD can provide a resilient hybrid identity solution.

### 3. Operational Excellence
-   **Choose the Right Service:** Selecting the correct directory type is crucial.
    -   Need full AD features or trust? Use **AWS Managed Microsoft AD**.
    -   Want to use on-prem AD without storing data in AWS? Use **AD Connector**.
    -   Need a simple, cheap directory for a small workload? Use **Simple AD**.
-   **Automation:** Use automation to manage group memberships and policies within your directory.

### Quick Comparison Table

| Feature                 | AWS Managed Microsoft AD                               | AD Connector                               | Simple AD                                  |
| ----------------------- | ------------------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| **Directory Type**      | Real Microsoft AD                                      | Proxy to on-prem AD                        | Samba-based, AD-compatible                 |
| **Managed by AWS**      | ✅ Yes                                                 | ✅ Yes (the proxy, not your AD)              | ✅ Yes                                     |
| **Trust Relationship**  | ✅ Yes (two-way with on-prem)                          | ❌ No                                      | ❌ No                                      |
| **On-prem AD Required?**| ❌ No                                                  | ✅ Yes                                     | ❌ No                                      |
| **Use Case**            | Full-featured AD in the cloud, hybrid identity         | Extend on-prem AD to AWS without sync      | Low-cost, basic directory needs            |
| **MFA Support**         | ✅ Yes (via RADIUS or IAM Identity Center)             | ✅ Yes (via RADIUS or IAM Identity Center) | ✅ Yes (via RADIUS or IAM Identity Center) |