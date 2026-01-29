# Amazon Inspector

![[Pasted image 20221101121751.png]]

> [!NOTE] What is Amazon Inspector?
> Amazon Inspector is an automated vulnerability management service that continually scans your AWS workloads for software vulnerabilities and unintended network exposure.

---

## I. Core Concepts

-   **Function:** Automated security assessment and vulnerability scanning.
-   **Continuous Scanning:** Continuously scans your cloud infrastructure to identify potential security issues.
-   **Risk Scoring:** Generates a risk score for findings to help you prioritize remediation efforts.

---

## II. Scanned Resources

### 1. Amazon EC2 Instances
-   **Agent:** Uses the AWS Systems Manager (SSM) Agent to collect data from your EC2 instances. There is no need to install a separate Inspector agent.
-   **Analysis:**
    -   **Package Vulnerabilities:** Analyzes the operating system and installed software packages for known vulnerabilities (Common Vulnerabilities and Exposures - CVEs).
    -   **Network Reachability:** Assesses whether your EC2 instances are reachable from the internet, which could indicate unintended network exposure.

### 2. Container Images in Amazon ECR
-   **Trigger:** Automatically scans container images when they are pushed to Amazon Elastic Container Registry (ECR).
-   **Analysis:** Identifies software vulnerabilities within your container images.

---

## III. Integrations

-   **AWS Security Hub:** Inspector findings are automatically sent to AWS Security Hub, providing a centralized view of your security posture.
-   **Amazon EventBridge:** Sends findings as events to Amazon EventBridge, allowing you to create custom automated workflows for notification and remediation (e.g., triggering an AWS Lambda function).