# AWS Systems Manager (SSM)

![[Pasted image 20221031093822.png]]

> [!NOTE] What is AWS Systems Manager?
> AWS Systems Manager is a secure, end-to-end management solution for your hybrid cloud environment. It provides a unified user interface so you can view operational data from multiple AWS services and automate operational tasks across your AWS resources.

> [!TIP] TLDR
> SSM is your operational toolkit for managing fleets of servers (both EC2 and on-premises). It helps with patching, configuration, remote access, and automation.

---

## I. Core Capabilities of Systems Manager

Systems Manager is a suite of over a dozen tools. For the SAA-C03 exam, it's important to understand the purpose of the key capabilities.

### 1. Operations Management
-   **OpsCenter:** A central location where operations engineers can view, investigate, and resolve operational work items (OpsItems) related to AWS resources. An OpsItem provides a summary of an issue, its source, and its status. It helps standardize investigation and remediation.
-   **Incident Manager:** Helps you prepare for and respond to incidents. It can automate response plans, escalate issues to the right people, and facilitate collaboration during critical events.

### 2. Application Management
-   **Application Manager:** Helps you investigate and remediate issues with your applications within the context of Systems Manager.
-   **Parameter Store:** Provides secure, hierarchical storage for configuration data and secrets management. (See detailed notes in `1. access/SSM.md`).

### 3. Change Management
-   **Change Manager:** A central place for managing change requests. It simplifies the process of requesting, approving, implementing, and reporting on operational changes to your application configuration and infrastructure.
-   **Automation:** Allows you to author custom **runbooks** (automation workflows) to perform common operational tasks, such as creating an AMI, patching an instance, or restarting a service.

### 4. Node Management
This is the most heavily tested area of SSM. It requires the **SSM Agent** to be installed on your managed nodes (EC2 instances, on-premises servers, etc.).
-   **Session Manager:** Provides secure, auditable, shell-based access to your instances without needing to open inbound ports (like SSH or RDP), manage bastion hosts, or handle SSH keys. (See detailed notes in `1. access/SSM.md`).
-   **Run Command:** Allows you to remotely and securely execute one-off commands on a fleet of managed nodes.
-   **Patch Manager:** Automates the process of patching your managed nodes for both operating system and application updates. You can define patch baselines and maintenance windows.
-   **State Manager:** Ensures that your servers and applications are in a consistent state as defined by your configuration policies. It automatically applies configurations at a specified frequency.
-   **Inventory:** Collects metadata from your managed nodes about their configuration, installed applications, network settings, etc.

---

## II. Well-Architected Framework & Best Practices

### 1. Security
-   **Eliminate Open Ports:** Use **Session Manager** for interactive access instead of SSH or RDP. This drastically reduces the attack surface of your instances by removing the need for open inbound ports.
-   **Centralized Auditing:** All actions performed through Systems Manager (Session Manager sessions, Run Command executions) are logged in AWS CloudTrail, providing a complete audit trail.
-   **Automated Patching:** Use **Patch Manager** to ensure your instances are consistently patched and up-to-date, protecting them from known vulnerabilities.
-   **Secrets Management:** Use **Parameter Store** `SecureString` parameters to securely store and manage secrets, separating them from your application code.

### 2. Operational Excellence
-   **Automation is Key:** Automate everything you can. Use **Automation runbooks** for repeatable tasks, **State Manager** for configuration enforcement, and **Patch Manager** for patching. This reduces manual effort and human error.
-   **Standardized Operations:** Use **OpsCenter** and **Change Manager** to standardize your operational procedures for incident response and change management.
-   **Fleet-wide Management:** SSM is designed to manage resources at scale. Instead of managing servers one by one, you can target fleets of instances based on tags.

### 3. Reliability
-   **Consistent State:** Use **State Manager** to prevent configuration drift and ensure that your instances are always in a known, good state.
-   **Automated Recovery:** Use Automation runbooks to define automated recovery actions in response to CloudWatch alarms or other events.

### 4. Cost Optimization
-   **Free for EC2:** Most features of Systems Manager are free for managing EC2 instances.
-   **Automate Cost-Saving Tasks:** Write runbooks to automate cost-saving measures, such as stopping non-production instances at night or identifying and terminating idle resources based on Inventory data. 