![[Pasted image 20221030110733.png]]

> [!NOTE] What is AWS CloudShell?
> AWS CloudShell is a browser-based shell environment, accessible directly from the AWS Management Console. It provides immediate command-line access to your AWS resources.

> [!TIP] TLDR
> CloudShell gives you a pre-authenticated AWS CLI in your browser. It's perfect for running quick commands without any local setup.

---

## I. Core Concepts for a Solutions Architect

-   **Pre-Authenticated Environment:** When you launch CloudShell, it automatically authenticates using the same credentials you used to sign in to the AWS Management Console. This means you don't need to configure access keys manually.
-   **Pre-Installed Tools:** The CloudShell environment comes with the AWS CLI, AWS SAM CLI, and other common development tools (like Git, Node.js, Python) pre-installed and ready to use.
-   **Persistent Storage:** CloudShell provides 1 GB of persistent storage per AWS Region in your home directory (`$HOME`). This allows you to store scripts, configuration files, and other data between sessions. This storage is private to you.
-   **Regional Service:** CloudShell sessions are regional. The AWS Region you launch it from determines the default region for your CLI commands and where your 1 GB of persistent storage is located.

---

## II. Common Use Cases

-   **Quick CLI Access:** Run ad-hoc AWS CLI commands to check resource status, make quick changes, or troubleshoot issues without needing to install or configure the CLI on your local machine.
-   **Running Scripts:** You can upload scripts to your persistent storage and execute them directly within CloudShell.
-   **Learning and Exploration:** It's an excellent tool for beginners to learn the AWS CLI in a safe, pre-configured environment.
-   **Tutorials and Demos:** Quickly follow along with AWS tutorials that require CLI access.

---

## III. Well-Architected Framework & Best Practices

### 1. Security
-   **Inherited Permissions:** CloudShell operates with the permissions of the IAM identity (user or role) that is logged into the console. This is a key security feature. If you are logged in as an administrator, CloudShell has admin privileges. If you are logged in with a read-only role, CloudShell will have read-only access.
-   **No Credential Management:** Because it uses the console's session credentials, you avoid the risk associated with creating, managing, and potentially exposing long-term access keys.
-   **Principle of Least Privilege:** The security of CloudShell is directly tied to the permissions of the logged-in user. Always follow the principle of least privilege for your console sessions to limit the potential impact of any commands run in CloudShell.

### 2. Operational Excellence
-   **Accessibility:** Provides a standardized and consistent command-line environment for all users in your organization, regardless of their local machine's setup.
-   **Rapid Response:** Enables administrators and developers to quickly respond to operational events by providing immediate access to the necessary tools.

### 3. Cost Optimization
-   **Free to Use:** AWS CloudShell is available at no additional charge, though you still pay for any AWS resources you create or use via the shell.
-   **Resource Management:** Use CloudShell to run scripts that identify and terminate idle or underutilized resources, helping to control costs.
