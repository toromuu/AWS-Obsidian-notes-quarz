# AWS Shield & WAF

![[Pasted image 20221101165431.png]]

---

## I. AWS Shield

> [!NOTE] What is AWS Shield?
> AWS Shield is a managed Distributed Denial of Service (DDoS) protection service that safeguards applications running on AWS.

> [!TIP] TLDR
> Shield protects your AWS resources from DDoS attacks.

### 1. Shield Standard
-   **Cost:** Free, activated by default for all AWS customers.
-   **Protection Level:** Protects against most common Layer 3 (Network) and Layer 4 (Transport) DDoS attacks.
-   **Examples:** Protects against SYN/UDP floods, Reflection attacks.
-   **Limitation:** Does not protect against application layer attacks like Cross-Site Scripting (XSS). For that, you need AWS WAF.

### 2. Shield Advanced
-   **Cost:** Optional service at $3,000 per month per organization.
-   **Protection Level:** Provides enhanced protection for internet-facing applications against more sophisticated and larger DDoS attacks at Layer 3, 4, and 7.
-   **Key Features:**
    -   24/7 access to the AWS DDoS Response Team (DRT).
    -   Advanced, real-time visibility into attacks.
    -   Cost protection against scaling charges incurred due to a DDoS attack.
    -   Automatically deploys state-of-the-art WAF rules to mitigate application-layer attacks.
-   **Protected Resources:**
    -   Amazon EC2 instances
    -   Elastic Load Balancing (ELB)
    -   Amazon CloudFront
    -   AWS Global Accelerator
    -   Amazon Route 53

---
****
For higher levels of protection against attacks targeting your applications running on Amazon Elastic Compute Cloud (EC2), Elastic Load Balancing(ELB), Amazon CloudFront, and Amazon Route 53 resources, you can subscribe to AWS Shield Advanced. In addition to the network and transport layer protections that come with Standard, AWS Shield Advanced provides additional detection and mitigation against large and sophisticated DDoS attacks, near real-time visibility into attacks, and integration with AWS WAF, a web application firewall.

![WEB APP DDOS Mitigation](https://media.tutorialsdojo.com/web-app-ddos-mitigation.4fc1b1d10a6e8517dcd80547544c1ee4f423da1b.png)

**AWS Shield Advanced** also gives you 24×7 access to the AWS DDoS Response Team (DRT) and protection against DDoS related spikes in your Amazon Elastic Compute Cloud (EC2), Elastic Load Balancing(ELB), Amazon CloudFront, and Amazon Route 53 charges.

Hence, the correct answer is: **Use AWS Shield Advanced to detect and mitigate DDoS attacks.**

The option that says: **Using the AWS Firewall Manager, set up a security layer that will prevent SYN floods, UDP reflection attacks and other DDoS attacks** is incorrect because AWS Firewall Manager is mainly used to simplify your AWS WAF administration and maintenance tasks across multiple accounts and resources. It does not protect your VPC against DDoS attacks.

The option that says: **Set up a web application firewall using AWS WAF to filter, monitor, and block HTTP traffic** is incorrect. Even though AWS WAF can help you block common attack patterns to your VPC such as SQL injection or cross-site scripting, this is still not enough to withstand DDoS attacks. It is just better to use AWS Shield in this scenario.









## II. AWS WAF (Web Application Firewall)

![[Pasted image 20221101171725.png]]

> [!NOTE] What is AWS WAF?
> AWS WAF is a web application firewall that helps protect your web applications or APIs against common web exploits that may affect availability, compromise security, or consume excessive resources.

### 1. Key Features
-   **Protection Level:** Protects against Layer 7 (Application) exploits like SQL injection, Cross-Site Scripting (XSS), and Cross-Site Request Forgery (CSRF).
-   **Rules Engine:** Configure rules to `ALLOW`, `BLOCK`, or `MONITOR` web requests based on conditions you define.
-   **Managed Rules:** Use pre-configured rules from AWS (AWS Managed Rules) or from AWS Marketplace sellers to protect against common threats like the OWASP Top 10.
-   **Visibility:** Provides real-time metrics and captures raw requests with details about IP addresses, geographic locations, URIs, User-Agents, and referrers.
-   **Blocking:** The best option to quickly and temporarily block malicious IP addresses.

### 2. Deployment Targets
WAF can be deployed on the following services:

| Service | Scope |
| :--- | :--- |
| Application Load Balancer (ALB) | Regional |
| Amazon API Gateway | Regional |
| Amazon CloudFront | **Global** |
| AWS AppSync GraphQL API | Regional |
| Amazon Cognito User Pool | Regional |

### 3. Web Access Control List (Web ACL)
-   A Web ACL is the core resource in WAF, containing a set of rules that define the inspection and handling criteria for web requests.
-   **Rule Conditions:**
    -   IP address sets (up to 10,000 IPs per set)
    -   HTTP headers and body content
    -   URI strings
    -   Request size constraints
    -   Geographic location (Geo Match)
    -   Rate-based rules (to mitigate DDoS attacks)



A company hosted an e-commerce website on an Auto Scaling group of Amazon EC2 instances behind an Application Load Balancer. The Solutions Architect noticed that the website is receiving a high number of illegitimate external requests from multiple systems with frequently changing IP addresses. To address the performance issues, the Solutions Architect must implement a solution that would block these requests while having minimal impact on legitimate traffic.

Which of the following options fulfills this requirement?

- Create a custom network ACL and associate it with the subnet of the Application Load Balancer to block the offending requests.
- Create a custom rule in the security group of the Application Load Balancer to block the offending requests.
- Create a regular rule in AWS WAF and associate the web ACL to an Application Load Balancer.
- Create a rate-based rule in AWS WAF and associate the web ACL to an Application Load Balancer.

Correct

**AWS WAF** is tightly integrated with Amazon CloudFront, the Application Load Balancer (ALB), Amazon API Gateway, and AWS AppSync – services that AWS customers commonly use to deliver content for their websites and applications. When you use AWS WAF on Amazon CloudFront, your rules run in all AWS Edge Locations, located around the world close to your end-users. This means security doesn’t come at the expense of performance. Blocked requests are stopped before they reach your web servers. When you use AWS WAF on regional services, such as Application Load Balancer, Amazon API Gateway, and AWS AppSync, your rules run in the region and can be used to protect Internet-facing resources as well as internal resources.

**![AWS WAF Rate Limit](https://media.tutorialsdojo.com/public/TD-AWS-WAF-RateLimit.png)**

A rate-based rule tracks the rate of requests for each originating IP address and triggers the rule action on IPs with rates that go over a limit. You set the limit as the number of requests per 5-minute time span. You can use this type of rule to put a temporary block on requests from an IP address that’s sending excessive requests.

Based on the given scenario, the requirement is to limit the number of requests from the illegitimate requests without affecting the genuine requests. To accomplish this requirement, you can use AWS WAF web ACL. There are two types of rules in creating your own web ACL rule: regular and rate-based rules. You need to select the latter to add a rate limit to your web ACL. After creating the web ACL, you can associate it with ALB. When the rule action triggers, AWS WAF applies the action to additional requests from the IP address until the request rate falls below the limit.

Hence, the correct answer is: **Create a rate-based rule in AWS WAF and associate the web ACL to an Application Load Balancer.**

The option that says: **Create a regular rule in AWS WAF and associate the web ACL to an Application Load Balancer** is incorrect because a regular rule typically matches the statement defined in the rule. If you need to add a rate limit to your rule, you should create a rate-based rule.



---

## III. AWS Firewall Manager

![[Pasted image 20250724103051.png]]

-   **Purpose:** A security management service that allows you to centrally configure and manage firewall rules across your accounts and applications in an AWS Organization.
-   **Managed Services:**
    -   AWS WAF rules (for ALB, API Gateway, CloudFront)
    -   AWS Shield Advanced protection
    -   Security Groups for EC2 and ENI resources
    -   AWS Network Firewall policies
    -   Route 53 Resolver DNS Firewall rules

---

## IV. Shared Responsibility Model

![[Pasted image 20250724103056.png]]

-   **AWS Responsibility ("Security of the Cloud"):** AWS is responsible for protecting the underlying infrastructure that runs all of the services offered in the AWS Cloud. This includes hardware, software, networking, and facilities.
-   **Customer Responsibility ("Security in the Cloud"):** The customer is responsible for managing guest OS patching, firewall and network configuration, Identity and Access Management (IAM), and data encryption.
-   **Example (Amazon S3):**
    -   **AWS:** Guarantees unlimited storage, data durability, and separation of data between customers.
    -   **Customer:** Responsible for S3 bucket configuration, access policies, IAM user permissions, and enabling encryption.