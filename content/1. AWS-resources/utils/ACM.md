# AWS Certificate Manager (ACM)

> [!NOTE] What is AWS Certificate Manager?
> AWS Certificate Manager (ACM) is a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services and your internal connected resources.

> [!TIP] TLDR
> ACM is the service for creating, managing, and deploying SSL/TLS certificates to secure network communications.

---

## I. Core Concepts for a Solutions Architect

-   **Free Public Certificates:** Public SSL/TLS certificates provided by ACM are free. You only pay for the AWS resources you create to run your application.
-   **Automatic Certificate Renewal:** This is a key feature. ACM automatically handles the process of renewing your certificates before they expire, which eliminates a common and critical operational burden.
-   **Regional Service:** Certificates provisioned by ACM are stored and managed regionally. To use a certificate with a global service like Amazon CloudFront, you must request the certificate in the **us-east-1 (N. Virginia)** region. This is a critical exam point.

---

## II. Public vs. Private Certificates

| Feature | Public Certificates | Private Certificates (ACM Private CA) |
| :--- | :--- | :--- |
| **Trust** | Trusted by default in all major web browsers and operating systems. | Trusted only within your own organization's PKI. Not publicly trusted. |
| **Use Case** | Securing public-facing websites and applications (e.g., on ELB, CloudFront, API Gateway). | Securing internal communications between resources within your private network (e.g., internal servers, IoT devices). |
| **Validation** | Requires domain validation (via DNS or email) to prove you own the domain. | No domain validation needed as it's for internal use. |
| **Cost** | Free. | Paid service. You pay for the operation of the private CA and for each certificate issued. |

---

## III. Integration with AWS Services

ACM integrates seamlessly with several AWS services to enable SSL/TLS. The most common ones are:
-   **Elastic Load Balancing (ELB):** Terminate SSL/TLS at the load balancer.
-   **Amazon CloudFront:** Secure content delivery to users globally.
-   **Amazon API Gateway:** Secure your RESTful APIs.
-   **AWS Elastic Beanstalk:** Deploy and manage applications with SSL.

> [!WARNING]
> You **cannot** install an ACM-provided certificate directly on an EC2 instance. ACM manages the private key and only installs the certificate on integrated services. If you need to manage the certificate and key yourself on an EC2 instance, you must obtain a certificate from a third-party provider or use the IAM Certificate Store.

---

## IV. ACM vs. IAM Certificate Store

| Feature | AWS Certificate Manager (ACM) | IAM Certificate Store |
| :--- | :--- | :--- |
| **Primary Use** | **Preferred method.** Provisioning, managing, and deploying certificates for integrated AWS services. | Legacy method. For managing third-party certificates, or for regions where ACM is not available. |
| **Renewal** | **Automatic.** | **Manual.** You are responsible for tracking expiration and renewing. |
| **Management** | Centralized management via the ACM console. | Managed via the IAM CLI or API. |
| **Cost** | Public certificates are free. | No direct cost, but you pay for the third-party certificate. |

---

## V. Well-Architected Framework for a Solutions Architect

### 1. Security
-   **Encryption in Transit:** This is the primary purpose of ACM. It enables you to encrypt data in transit, which is a fundamental security best practice for protecting sensitive information.
-   **Centralized Management:** Simplifies certificate management, reducing the risk of human error that could lead to expired or misconfigured certificates, which are common security vulnerabilities.

### 2. Operational Excellence
-   **Automatic Renewals:** This is a massive operational win. It eliminates the manual, error-prone process of tracking certificate expiration dates and renewing them, preventing outages caused by expired certificates.
-   **Infrastructure as Code:** ACM certificates can be provisioned and managed using AWS CloudFormation, enabling you to automate your security infrastructure.

### 3. Reliability
-   **Prevents Outages:** By automating renewals, ACM prevents application outages that occur when a critical SSL certificate expires.
-   **Managed Service:** ACM is a highly available, managed service, removing the operational burden of maintaining your own certificate authority or management system.
