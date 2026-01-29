# AWS Firewall Manager

![[Pasted image 20221102200008.png]]

> [!NOTE] What is AWS Firewall Manager?
> AWS Firewall Manager is a security management service that allows you to centrally configure and manage firewall rules across your accounts and applications in an AWS Organization.

> [!TIP] TLDR
> Centrally manage firewall configurations and rules for your entire AWS Organization.

---

## I. Core Concepts

-   **Centralized Management:** Simplifies the administration of firewall rules by allowing you to build policies and apply them consistently across your entire infrastructure.
-   **AWS Organizations Integration:** Firewall Manager is designed to work with AWS Organizations, enabling you to enforce security policies on all accounts, including new ones as they are added.
-   **Regional Scope:** Policies are configured at the regional level.

---

## II. Supported AWS Services

Firewall Manager can centrally manage the policies for the following services:

| Service | Protection Type |
| :--- | :--- |
| **AWS WAF** | Application Layer Protection |
| **AWS Shield Advanced** | DDoS Protection |
| **VPC Security Groups** | Instance-Level Firewall |
| **AWS Network Firewall** | Network-Level Firewall |
| **Amazon Route 53 Resolver DNS Firewall** | DNS Query Filtering |

---

## III. Key Features

-   **Policy Enforcement:** Automatically applies rules and protections to new or existing resources as they are created, ensuring compliance with your security standards.
-   **Hierarchical Rules:** You can create a hierarchy of rules, allowing for both common organization-wide policies and specific application-level customizations.
-   **Compliance and Reporting:** Provides visibility into non-compliant resources and helps you meet security and compliance requirements.