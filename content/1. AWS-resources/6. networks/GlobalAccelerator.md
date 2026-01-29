# AWS Global Accelerator

> [!NOTE] What is AWS Global Accelerator?
> AWS Global Accelerator is a networking service that improves the availability and performance of your applications for local or global users. It directs traffic to optimal endpoints over the AWS global network, providing a more consistent user experience.

**Core Problem Solved:** It provides **two static Anycast IP addresses** that act as a fixed, single entry point for your applications. It then uses the congestion-free AWS global network to route users to the nearest healthy application endpoint, reducing latency and improving reliability, especially for real-time and non-HTTP applications.

![[Pasted image 20221101170746.png]]

---

AWS Global Accelerator supports integration with AWS WAF and can reduce global latency, this solution does not address high availability adequately because it deploys EC2 instances in a single Availability Zone. This creates a single point of failure and doesn't offer automatic scaling. Moreover, Global Accelerator is best suited for global user performance optimization, not for replacing the load balancing and scaling functionality of ALB and Auto Scaling groups.

## I. How Global Accelerator Works

1.  **Static IP Addresses:** Global Accelerator provides you with two static IP addresses that are advertised from multiple AWS edge locations (Anycast). This is the fixed entry point for your users.
2.  **Intelligent Routing:** When a user sends traffic to one of the static IPs, Global Accelerator accepts the traffic at the nearest edge location. It then routes the packets over the optimized and reliable AWS global network to the healthiest application endpoint in the nearest appropriate AWS Region.
3.  **Endpoints:** Your application endpoints can be Network Load Balancers, Application Load Balancers, EC2 Instances, or Elastic IPs.

---

## II. Key Features & Concepts

-   **Static Anycast IPs:** You get a fixed pair of IP addresses that do not change. This simplifies firewall rules and allows you to switch out backend resources (e.g., for blue/green deployments or A/B testing) without any client-side changes.
-   **Performance Improvement:** By routing traffic over the AWS private global network instead of the public internet, Global Accelerator avoids network congestion and provides lower, more consistent latency.
-   **High Availability & Fast Failover:**
    -   Global Accelerator continuously monitors the health of your application endpoints.
    -   If it detects an unhealthy endpoint, it instantly (in under a minute) reroutes traffic to the next nearest healthy endpoint, providing near-instantaneous regional failover. This makes it excellent for disaster recovery strategies.
-   **Protocol Support:** It is a good fit for both HTTP and non-HTTP use cases, such as gaming (UDP), IoT (MQTT), or Voice over IP (VoIP), as it works at the transport layer (TCP/UDP).
-   **Security:**
    -   Your application is protected because your true endpoints (like your ALBs or EC2 instances) are not directly exposed to the public internet. Users only access the Global Accelerator static IPs.
    -   It integrates with **AWS Shield Standard** by default for DDoS protection.

---

## III. Global Accelerator vs. CloudFront

While both services use the AWS global network and edge locations, they solve different problems.

| Feature | AWS Global Accelerator | Amazon CloudFront |
| :--- | :--- | :--- |
| **Primary Use** | **Network layer performance and availability.** | **Application layer content caching (CDN).** |
| **Protocols** | TCP, UDP, HTTP, HTTPS. | HTTP/HTTPS, WebSocket. |
| **IP Addresses** | **Two static Anycast IPs.** | A large, dynamic set of IPs. |
| **Main Benefit** | Optimizing the network path and providing fast failover. | Caching content at the edge to reduce latency. |
| **Good For** | Gaming, VoIP, IoT, live video, applications needing static IPs. | Websites, video-on-demand, API acceleration. |

> [!TIP]
> You can use both services together. For example, you can use Global Accelerator to direct traffic to a CloudFront distribution to get the benefits of both optimized network path and edge caching.

---

USE CASE
A video conferencing platform serves users worldwide through a globally distributed deployment of Amazon EC2 instances behind Network Load Balancers (NLBs) in several AWS Regions. The platform's architecture currently allows clients to connect to any Region via public endpoints, depending on how DNS resolves. However, users in regions far from the load balancers frequently experience high latency and slow connection times, especially during session initiation. The company wants to optimize the experience for global users by reducing end-to-end latency and load time while keeping the existing NLBs and EC2-based application infrastructure in place.

Which solution will best meet these requirements?



**Deploy a standard accelerator in AWS Global Accelerator and register the existing regional NLBs as endpoints. Use the accelerator to route user requests through AWS’s global edge network to the closest healthy Regional NLB**

AWS Global Accelerator provides static anycast IP addresses that route incoming user traffic through the AWS global edge network to the closest AWS Regional endpoint (in this case, the NLBs). It supports TCP and UDP, making it ideal for real-time applications. Global Accelerator reduces latency by using optimized AWS routes instead of the unpredictable public internet. By configuring existing NLBs as endpoints, the company avoids modifying its core infrastructure while dramatically improving global performance.

How AWS Global Accelerator works: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q7-i1.jpg)

 via - [https://aws.amazon.com/blogs/networking-and-content-delivery/configuring-client-ip-address-preservation-with-a-network-load-balancer-in-aws-global-accelerator/](https://aws.amazon.com/blogs/networking-and-content-delivery/configuring-client-ip-address-preservation-with-a-network-load-balancer-in-aws-global-accelerator/)

Incorrect options:





## IV. Well-Architected Framework Perspective

### 1. Performance Efficiency
-   **Intelligent Routing:** The core feature of Global Accelerator is its ability to route traffic over the optimized AWS global network, which is more performant and predictable than the public internet.
-   **Consistent Performance:** By avoiding public internet issues, it provides a more consistent experience for users.

### 2. Reliability
-   **Fast Regional Failover:** The health checking and instant re-routing capabilities make it a powerful tool for building highly available, multi-region applications.
-   **Disaster Recovery:** It is an excellent service for implementing disaster recovery strategies, as it can automatically fail over traffic between regions.

### 3. Security
-   **Hides Origin:** Your application endpoints are not directly exposed, reducing the attack surface.
-   **DDoS Protection:** AWS Shield Standard is enabled by default, protecting your application from common network-layer DDoS attacks.

### 4. Operational Excellence
-   **Simplified Client Configuration:** The static IP addresses mean you never have to update client applications or DNS records when you change your backend infrastructure.
-   **Blue/Green Deployments:** You can easily shift traffic between different sets of endpoints for testing or deployments without impacting users.

### 5. Cost Optimization
-   While Global Accelerator has a fixed hourly fee and a data transfer premium, it can potentially reduce costs by improving application performance and availability, which can lead to better user retention and engagement. It may also simplify your architecture, reducing management overhead.