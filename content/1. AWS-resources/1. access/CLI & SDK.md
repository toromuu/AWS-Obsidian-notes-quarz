
# AWS CLI & SDK

![[Pasted image 20221030110235.png]]

> [!NOTE] What are the AWS CLI & SDK?
> The AWS Command Line Interface (CLI) and Software Development Kits (SDKs) are tools that allow you to interact with AWS services programmatically from the command line or within your application code, respectively.

> [!TIP] TLDR
> These are the tools for controlling and automating AWS services outside of the Management Console. The CLI is for command-line access, and the SDKs are for integrating AWS into your code.

---

## I. Core Concepts for a Solutions Architect

-   **Programmatic Access:** Both tools provide programmatic access to the public AWS service APIs. Anything you can do in the console, you can do with the CLI and SDKs.
-   **Automation:** Their primary purpose is to enable automation. You can script complex sequences of commands (CLI) or build sophisticated applications that manage AWS resources (SDK).
-   **Authentication:** To use the CLI or SDK, you need to provide AWS credentials. This is typically done using **access keys** (an Access Key ID and a Secret Access Key) associated with an IAM user or role.

![[Pasted image 20250722154819.png]]

---

## II. AWS Command Line Interface (CLI)

-   **Function:** A unified tool to manage your AWS services from a terminal.
-   **Configuration:** You configure the CLI using the `aws configure` command, which prompts you for your access keys, default region, and default output format. This information is stored in a local `~/.aws/credentials` file.
-   **Profiles:** You can configure multiple named profiles (`aws configure --profile <profile-name>`) to manage credentials for different users or accounts. You can then specify which profile to use for a command with the `--profile` flag.

---

## III. AWS Software Development Kits (SDKs)

-   **Function:** Provide language-specific APIs for AWS services, simplifying the use of services in your applications without you needing to handle the low-level API requests and responses.
-   **Languages:** SDKs are available for most popular programming languages, including Python (Boto3), JavaScript, Java, .NET, Go, and more.
-   **Credential Provider Chain:** When your application running on an AWS service (like an EC2 instance) needs credentials, the SDK automatically searches for them in a specific order:
    1.  IAM Role assigned to the resource (e.g., EC2 Instance Profile). **(Best Practice)**
    2.  Environment variables.
    3.  Local credentials file (`~/.aws/credentials`).

![[Pasted image 20250722154807.png]]

---

## IV. Well-Architected Framework & Best Practices

### 1. Security
-   **NEVER hardcode credentials in your code.** This is a major security risk.
-   **Use IAM Roles:** When running code on AWS services (like EC2, Lambda, ECS), always use an **IAM Role** to grant temporary credentials to the application via the EC2 Instance Profile. This is the most secure method and avoids the need to manage long-lived access keys.
-   **Principle of Least Privilege:** Ensure the IAM user or role associated with the credentials has only the minimum permissions necessary to perform its tasks.
-   **Access Keys are like a password:** Treat your Secret Access Key with the same level of security as a password. Do not share it or commit it to a public repository.

### 2. Operational Excellence
-   **Automation:** The CLI and SDK are the primary tools for automating operational tasks, such as deploying infrastructure, managing resources, and creating backups.
-   **Repeatability:** Using scripts (CLI) or applications (SDK) ensures that operational procedures are performed consistently every time, reducing the risk of human error.

### 3. Performance Efficiency
-   **Exponential Backoff:** When making API calls that might be throttled (rate-limited) by an AWS service, the SDKs automatically implement an exponential backoff and retry mechanism. This is a required pattern for building resilient applications that can handle API throttling gracefully.

### 4. Cost Optimization
-   **Automation for Cost Savings:** You can use the CLI or SDK to write scripts that automate cost-saving measures, such as stopping non-production EC2 instances outside of business hours or identifying and deleting unused resources.