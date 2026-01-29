![[Pasted image 20250724101415.png]]
# Amazon CloudFront & AWS Global Accelerator

## I. Amazon CloudFront

> [!NOTE] What is Amazon CloudFront?
> Amazon CloudFront is a content delivery network (CDN) service that securely delivers data, videos, applications, and APIs to customers globally with low latency and high transfer speeds. It improves read performance by caching content at AWS's numerous edge locations.

**Core Problem Solved:** It reduces latency by serving content from edge locations closer to users, and enhances security with features like DDoS protection and integration with AWS WAF.

---

### How CloudFront Works
CloudFront works by caching copies of your content (like images, videos, or static files) in a global network of edge locations. When a user requests your content, they are routed to the edge location that provides the lowest latency, so content is delivered with the best possible performance.

-   **General Architecture:**
    ![[Pasted image 20250724101337.png]]

	 QUESTION
	A retail company's dynamic website is hosted using on-premises servers in its data center in the United States. The company is launching its website in Asia, and it wants to optimize the website loading times for new users in Asia. The website's backend must remain in the United States. The website is being launched in a few days, and an immediate solution is needed.
	
	What would you recommend?
	
	**Use Amazon CloudFront with a custom origin pointing to the on-premises servers**
	
	An origin server stores the original, definitive version of your objects. If you're serving content over HTTP, your origin server is either an Amazon S3 bucket or an HTTP server, such as a web server. Your HTTP server can run on an Amazon Elastic Compute Cloud (Amazon EC2) instance or on a server that you manage; these servers are also known as custom origins.
	
	
	**X INCORRECT --> Use Amazon CloudFront with a custom origin pointing to the DNS record of the website on Amazon Route 53** - CloudFront cannot have a custom origin pointing to the DNS record of the website on Route 53.


-   **With Amazon S3 Origin:**
    ![[Pasted image 20250724101332.png]]
-   **With EC2 or ELB Origin:**
    ![[Pasted image 20250724101325.png]]



COOKIE PRESIGNED URLS

Many companies that distribute content over the internet want to restrict access to documents, business data, media streams, or content that is intended for selected users, for example, users who have paid a fee. To securely serve this private content by using CloudFront, you can do the following:

– Require that your users access your private content by using special CloudFront signed URLs or signed cookies.

– Require that your users access your content by using CloudFront URLs, not URLs that access content directly on the origin server (for example, Amazon S3 or a private HTTP server). Requiring CloudFront URLs isn’t necessary, but we recommend it to prevent users from bypassing the restrictions that you specify in signed URLs or signed cookies.

CloudFront signed URLs and signed cookies provide the same basic functionality: they allow you to control who can access your content.

![Amazon CloudFront signed URL signed Cookies](https://media.tutorialsdojo.com/amazon-cloud-front-signed-URL-signed-Cookies.png)

If you want to serve private content through CloudFront and you’re trying to decide whether to use signed URLs or signed cookies, consider the following:

Use **signed URLs** for the following cases:

– You want to use an RTMP distribution. Signed cookies aren’t supported for RTMP distributions.

– You want to restrict access to individual files, for example, an installation download for your application.

– Your users are using a client (for example, a custom HTTP client) that doesn’t support cookies.

Use **signed cookies** for the following cases:

– You want to provide access to multiple restricted files, for example, all of the files for a video in HLS format or all of the files in the subscribers’ area of a website.

– You don’t want to change your current URLs.

Hence, the correct answer is: **Use Signed Cookies to control who can access the private files in your CloudFront distribution by modifying your application to determine whether a user should have access to your content. For members, send the required `Set-Cookie` headers to the viewer which will unlock the content only to them.**


### Key CloudFront Features & Concepts

#### Caching and Content Delivery
-   **TTL (Time to Live):** Files are cached at edge locations for a specified TTL. The default TTL is 24 hours.
-   **Supported Content:** Supports HTTP and WebSocket protocols, including dynamic pages (HTML, PHP), static files (images, video), and live or on-demand media streaming.
-   **Cache Invalidation:** You can force CloudFront to fetch the latest version of a file from the origin before the TTL expires.
-   **HTTP Methods:** Caches responses for `GET`, `HEAD`, and `OPTIONS` requests. It does **not** cache responses to `POST`, `PUT`, `PATCH`, or `DELETE` requests by default; it forwards them to the origin.
-   **Query Strings:** You can configure CloudFront to consider query string parameters when caching, allowing you to serve different versions of content based on the URL.
-   **Compression:** Supports `gzip` compression to speed up file delivery. The client must include the `Accept-Encoding: gzip` header in the request.
-   **File Size Limit:** The maximum size of a single file that can be delivered is 20 GB.
-   **Custom Headers:** You can configure CloudFront to add custom headers to requests that it forwards to your origin.
-   **Cookie Forwarding:** CloudFront can be configured to forward HTTP cookies to your origin, which is useful for delivering personalized or dynamic content.

#### Security
-   **Origin Access Identity (OAI):** A special CloudFront user that you can use to restrict access to content in an Amazon S3 bucket. This ensures that users can only access your files through CloudFront and not directly from the S3 bucket URL. OAI does not work for EC2 or ELB origins.
-   **Signed URLs and Signed Cookies:** The private content feature allows you to restrict access to your files.
    -   **Signed URL:** Provides temporary, secure access to a single file.
    -   **Signed Cookie:** Provides temporary, secure access to multiple files (e.g., all files under a specific directory).
    -   Policies can include URL expiration, IP ranges, and trusted signers.
    ![[Pasted image 20250724101314.png]]
-   **Geo-blocking (Geofencing):** You can whitelist or blacklist countries to control who can access your content. Only CloudFront and AWS WAF can block traffic by country; security groups cannot.
-   **Perfect Forward Secrecy (PFS):** A feature of TLS that provides additional safeguards against eavesdropping by using a unique random session key for each session. CloudFront and ELB are two services that support PFS.
-   **Compliance:** CloudFront is both HIPAA and PCI compliant.

#### High Availability & Logging
-   **Multi-Origin Failover:** You can specify multiple origin servers. If your primary origin is unavailable, CloudFront will automatically fail over to a secondary origin.
-   **Custom Error Pages:** You can configure CloudFront to return custom error pages for specific 4xx and 5xx HTTP status codes, which is a simpler alternative to Route 53 failover for some use cases.
-   **Logging:**
    -   **Standard Logs:** Delivered to an S3 bucket.
    -   **Real-time Logs:** Delivered to Amazon Kinesis Data Streams for real-time monitoring and analysis.

---

## II. AWS Global Accelerator

> [!NOTE] What is AWS Global Accelerator?
> AWS Global Accelerator is a networking service that improves the availability and performance of your applications with local or global users. It uses the AWS global network to find the optimal pathway from your users to your applications.

**Core Problem Solved:** It provides static IP addresses that act as a fixed entry point to your application endpoints (like ALBs, NLBs, or EC2 instances) in one or more AWS Regions. It is particularly good for non-HTTP and real-time applications.

---

## III. CloudFront vs. Global Accelerator

| Feature | Amazon CloudFront | AWS Global Accelerator |
| :--- | :--- | :--- |
| **Primary Use** | Caching static and dynamic web content (CDN). | Improving performance and availability for TCP/UDP applications. |
| **Protocols** | HTTP/HTTPS, WebSocket. | HTTP, HTTPS, TCP, UDP. |
| **IP Addresses** | Uses a large, dynamic set of IP addresses. | Provides **two static Anycast IP addresses**. |
| **Main Benefit** | Caching at the edge to reduce latency for content delivery. | Optimizing the network path to the application endpoint. |
| **Good For** | Websites, video streaming, API acceleration. | Gaming, VoIP, IoT, or any non-HTTP application needing low latency. |
| **Pricing** | Based on data transfer out and number of requests. | Fixed hourly fee plus a data transfer premium. |

---

## IV. CloudFront vs. S3 Cross-Region Replication

| Feature | Amazon CloudFront | S3 Cross-Region Replication (CRR) |
| :--- | :--- | :--- |
| **Network** | Global Edge Network. | Replication between specific AWS Regions. |
| **Content Update**| Files are cached for a TTL; updates require invalidation or waiting for TTL to expire. | Files are updated in near real-time. |
| **Use Case** | Great for static content that must be available everywhere with low latency. | Great for dynamic content that needs to be available at low latency in a few specific regions. |

---

## V. Signed URL Comparison

| Feature | CloudFront Signed URL | S3 Pre-signed URL |
| :--- | :--- | :--- |
| **Access Point** | Restricts access to content in the **CloudFront edge cache** or the origin. | Restricts access directly to the **object in the S3 bucket**. |
| **Scope** | Can create a signed URL (single file) or signed cookie (multiple files). | Access is for a single object only. |
| **Configuration**| Requires creating a trusted key group (signer). | Uses the IAM credentials of the user/role creating the URL. |

---

## VI. Well-Architected Framework Perspective

### 1. Performance Efficiency
-   **Caching:** CloudFront's primary benefit is caching content close to users, drastically reducing latency.
-   **Optimized Network Path:** Global Accelerator directs traffic over the congestion-free AWS global network.
-   **Compression:** CloudFront supports `gzip` compression to reduce file sizes and speed up downloads.

### 2. Security
-   **DDoS Protection:** Both services integrate with AWS Shield Standard for DDoS protection at no extra cost.
-   **WAF Integration:** Both can be integrated with AWS WAF to protect against common web exploits.
-   **Private Content:** CloudFront's OAI, signed URLs, and signed cookies provide robust mechanisms for securing content.
-   **Encryption:** Both services support end-to-end traffic encryption. CloudFront also supports Perfect Forward Secrecy.

### 3. Reliability
-   **Multi-Origin Failover:** CloudFront can automatically route traffic to a secondary origin if the primary fails.
-   **Global Traffic Management:** Global Accelerator can automatically re-route traffic to your nearest healthy application endpoint.
-   **Custom Error Pages:** CloudFront can serve custom error pages from an S3 bucket, improving the user experience during an outage.

### 4. Cost Optimization
-   **Reduced Data Transfer:** By caching content at the edge, CloudFront reduces the amount of data that needs to be fetched from your origin, which can lower data transfer out costs.
-   **Pricing Models:** The services have different pricing models. Choose the one that best fits your application's traffic patterns.

### 5. Operational Excellence
-   **Logging:** Both services provide access logs (CloudFront to S3/Kinesis, Global Accelerator via Flow Logs) for monitoring and troubleshooting.
-   **Managed Service:** Both are fully managed by AWS, reducing the operational burden of managing a global content delivery or network optimization infrastructure.
21. You can also set up CloudFront with origin failover for scenarios that require high availability. An origin group may contain two origins: a primary and a secondary. If the primary origin is unavailable or returns specific HTTP response status codes that indicate a failure, CloudFront automatically switches to the secondary origin. To set up origin failover, you must have a distribution with at least two origins.
22. You can create a static website using Amazon S3 with a custom domain name. However, you cannot connect to an Amazon S3 static website using HTTPS (only HTTP) so this solution does not work. **Must use CloudFront + S3 for hosting static sites over HTTPS**.
23. When given a choice between CloudFront and GA for simple tasks, choose CloudFront as it's cheaper.
24. Look for the following keywords if you think GA is the answer.
    1. Traffic traverses AWS global network
    2. Static IP
    3. Auto failover
    4. Deterministic routing
    5. Real-time apps, VoIP
    6. A/B testing




