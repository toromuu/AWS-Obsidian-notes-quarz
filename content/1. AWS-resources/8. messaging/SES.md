# Amazon Simple Email Service (SES)

> [!NOTE] What is Amazon SES?
> Amazon Simple Email Service (SES) is a cost-effective, flexible, and scalable email service that enables developers to send mail from within any application.

> [!TIP] TLDR
> SES is AWS's service for sending and receiving email at scale. It's a foundational building block for applications that need email functionality.

---

## I. Core Concepts

-   **Email Sending & Receiving:** A fully managed service for both outbound and inbound email.
-   **High Deliverability:** SES is focused on maintaining a high sender reputation to ensure reliable email delivery. It provides features to help manage bounces, complaints, and delivery rates.
-   **Use Cases:**
    -   **Transactional Emails:** Sending automated emails for events like password resets, order confirmations, and shipping notifications.
    -   **Marketing Emails:** Sending bulk marketing communications, newsletters, and promotional offers.
    -   **Receiving Email:** Programmatically receive and process incoming emails.

---

## II. Key Features

-   **Sending Mechanisms:** You can send email via:
    -   **SES API:** Direct integration with your applications using the AWS SDK.
    -   **SMTP Interface:** Configure your existing email clients or applications to send through the SES SMTP endpoint.
-   **Identity Management:** You must verify your identity (either a domain or a specific email address) to prove you own it before you can send emails.
-   **Sender Authentication:**
    -   **SPF (Sender Policy Framework):** A DNS record that identifies which mail servers are permitted to send email on behalf of your domain.
    -   **DKIM (DomainKeys Identified Mail):** Adds a digital signature to your emails, allowing receiving servers to verify that the message hasn't been tampered with.
-   **IP Address Management:**
    -   **Shared IPs:** By default, you send from a pool of IP addresses shared with other SES customers.
    -   **Dedicated IPs:** You can lease dedicated IP addresses for your exclusive use to have full control over your sender reputation.
-   **Analytics & Monitoring:**
    -   Provides a dashboard with statistics on sends, deliveries, bounces, complaints, and rejections.
    -   Can be configured to stream detailed engagement events (opens, clicks) for further analysis.

---

## III. Inbound Email Processing

-   When you configure SES to receive email for your domain, you can create **receipt rules**.
-   These rules define what happens to an incoming email, such as:
    -   Saving the email to an **Amazon S3** bucket.
    -   Triggering an **AWS Lambda** function to process the email content.
    -   Publishing a notification to **Amazon SNS**.

---

## IV. Well-Architected Framework Perspective

### 1. Reliability
-   **High Availability:** Built on AWS's highly available and redundant infrastructure, ensuring reliable email sending and receiving.
-   **Deliverability Tools:** Features like reputation monitoring, bounce handling, and sender authentication help ensure your emails reliably reach their destination.

### 2. Performance Efficiency
-   **Scalability:** Designed to send billions of emails per day, scaling automatically with your volume.
-   **Global Infrastructure:** Leverages AWS's global network to send emails with low latency.

### 3. Operational Excellence
-   **Managed Service:** Offloads the significant operational burden of managing and maintaining an email server infrastructure.
-   **Monitoring:** Provides detailed dashboards and metrics, giving you full visibility into your email sending activity.

### 4. Security
-   **Sender Authentication:** SPF and DKIM help protect your domain's reputation and prevent spoofing.
-   **IAM Integration:** Fine-grained access control to SES resources and actions is managed through IAM.
-   **VPC Endpoints:** Allows you to send email from within your VPC without the traffic traversing the public internet.

### 5. Cost Optimization
-   **Pay-as-you-go:** You pay only for the number of emails you send and receive, plus data transfer. There are no upfront investments or minimum fees.
-   **Free Tier:** Emails sent from an application hosted on Amazon EC2 have a generous free tier.