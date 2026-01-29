# AWS Systems Manager (SSM)

![[Pasted image 20221030220736.png]]

> [!NOTE] What is AWS Systems Manager?
> AWS Systems Manager (SSM) is a suite of tools that provides a unified operational interface for managing your cloud and hybrid infrastructure. It allows you to automate operational tasks, manage server configurations, and gain visibility and control over your environment.

---

## I. SSM Session Manager

> [!TIP] TLDR
> Session Manager is a feature of SSM that lets you securely connect to your EC2 instances (and on-premises servers) through a browser-based shell or the AWS CLI, without needing to open inbound ports (like SSH or RDP), manage bastion hosts, or handle SSH keys.

### Core Concepts for a Solutions Architect
-   **Secure, Key-less Access:** It is the most secure method for interactive access to instances. It eliminates the need for public-facing open ports, bastion hosts, and SSH key management, significantly reducing the attack surface of your infrastructure.
-   **How it Works:** The SSM Agent, running on your instance, establishes an outbound connection to the Systems Manager service endpoint in the AWS cloud. Your connection is then proxied through the SSM service to the instance.
-   **IAM Control:** Access is controlled entirely through IAM policies, allowing for fine-grained permissions.
-   **Logging & Auditing:** All session activity can be logged to Amazon S3 or CloudWatch Logs, providing a detailed audit trail of commands executed and by whom.
-   **Connectivity:** Because the connection is initiated from the instance outwards, it works seamlessly for instances in both public and private subnets without any special network configuration.

---

## II. SSM Parameter Store

> [!TIP] TLDR
> Parameter Store provides secure, hierarchical storage for configuration data and secrets management. You can store data such as passwords, database strings, and license codes as parameter values.

### Core Concepts for a Solutions Architect
-   **Function:** A centralized place to store and manage configuration data, separating it from your application code.
-   **Hierarchy:** Parameters can be organized into hierarchies (e.g., `/app/dev/db/password`), which allows for easier management and enables granting IAM permissions to a specific path.
-   **Parameter Types:**
    -   `String`: Plain text.
    -   `StringList`: A comma-separated list of strings.
    -   `SecureString`: Data that you want to store and reference in a secure manner. `SecureString` parameters are encrypted using an AWS KMS key.
-   **Tiers:**
    -   **Standard Tier:** (Free) Up to 10,000 parameters, max size of 4 KB.
    -   **Advanced Tier:** (Paid) Up to 100,000 parameters, max size of 8 KB, and allows for parameter policies (e.g., expiration).
-   **Integration:** Integrates with many AWS services, including CloudFormation, EC2, and Lambda, allowing you to reference stored parameters dynamically.

---

## III. Well-Architected Framework & Best Practices

### 1. Security
-   **Session Manager is the Gold Standard:** For interactive access, prefer Session Manager over SSH, RDP, or even EC2 Instance Connect. It provides the most secure access method by removing open ports and centralizing access control via IAM.
-   **Encrypt Sensitive Data:** Always use the `SecureString` parameter type for secrets and other sensitive configuration data in Parameter Store. Use your own customer-managed KMS key for maximum control.
-   **Least Privilege IAM Policies:**
    -   For Session Manager, grant `ssm:StartSession` permissions only to the users and roles that require it, and scope the policy to specific instances using tags.
    -   For Parameter Store, grant read access (`ssm:GetParameter`) only to the specific parameter paths that an application or user needs.
-   **Audit Everything:** Enable CloudTrail logging for all SSM actions and configure Session Manager to stream session logs to CloudWatch Logs or S3 for auditing and alerting on suspicious activity.

### 2. Operational Excellence
-   **Centralized Configuration:** Use Parameter Store to manage your application configuration. This prevents configuration drift and separates configuration from code, making deployments and updates safer and easier to manage.
-   **Automation:** SSM provides many other capabilities beyond Session Manager and Parameter Store, such as **Run Command** (for executing one-off commands), **State Manager** (for ensuring instances are in a desired state), and **Patch Manager** (for automating OS patching).

### 3. Reliability
-   **SSM Agent:** The reliability of all SSM features depends on the SSM Agent running on the instance and its ability to communicate with the SSM service endpoint. Ensure the agent is installed, up-to-date, and has network connectivity.
-   **VPC Endpoints:** For instances in private subnets with no internet access, you must create VPC endpoints for SSM to allow the agent to communicate with the service without traversing the public internet.

### 4. Cost Optimization
-   **Use Standard Tiers:** For most use cases, the standard, free tiers of Parameter Store and other SSM features are sufficient. Only use advanced-tier parameters when you need larger parameter sizes or parameter policies.
-   **Reduce Operational Cost:** By automating tasks like patching and configuration management, SSM significantly reduces the operational overhead and cost of managing a large fleet of servers.