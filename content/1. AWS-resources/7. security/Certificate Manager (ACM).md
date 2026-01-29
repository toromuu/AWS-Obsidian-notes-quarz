
> [!NOTE] What is AWS Certificate Manager?
> AWS Certificate Manager (ACM) is a service that lets you easily provision, manage, and deploy public and private Secure Sockets Layer/Transport Layer Security (SSL/TLS) certificates for use with AWS services and your internal connected resources.

---

## I. Core Concepts

-   **Purpose:** Manages the provisioning and deployment of SSL/TLS certificates to provide in-transit encryption.
-   **Certificate Types:** Supports both public and private certificates.
-   **Renewal:** Provides automatic renewal for certificates managed by ACM.
    -   **Imported Certificates:** You can import third-party certificates into ACM, but they are **not** eligible for automatic renewal.
-   **Validation Methods:**
    -   **DNS Validation:** You validate domain ownership by adding a CNAME record to your DNS configuration. This is the recommended method.
    -   **Email Validation:** ACM sends validation emails to the registered domain owner.

---

## II. Integrations

ACM certificates can be deployed on the following AWS services:

-   Elastic Load Balancing (ELB)
-   Amazon CloudFront
-   Amazon API Gateway

> [!IMPORTANT]
> You **cannot** directly install an ACM certificate on an Amazon EC2 instance. You must front the instance with an integrated service like an Application Load Balancer.

---

## III. Regional Considerations

-   **CloudFront:** To use an ACM certificate with a CloudFront distribution, the certificate **must** be requested or imported in the **`us-east-1` (N. Virginia)** region.
-   **API Gateway & Other Regional Services:** For other regional services like API Gateway or ELB, the ACM certificate must be created in the **same AWS region** as the resource.

---

## IV. Certificate Options

-   **Fully Qualified Domain Name (FQDN):** A certificate for a specific domain name (e.g., `www.example.com`).
-   **Wildcard Certificate:** A certificate that can protect a domain's subdomains (e.g., `*.example.com` would cover `blog.example.com`, `api.example.com`, etc.).

---

## V. Monitoring Certificate Expiration

It's crucial to monitor certificate expiration, especially for imported certificates that are not automatically renewed.

-   **Amazon EventBridge:** ACM sends daily expiration events to EventBridge, which can trigger notifications or automated actions.
-   **AWS Config:** Use the `acm-certificate-expiration-check` managed rule in AWS Config to verify that your ACM certificates are not about to expire.
