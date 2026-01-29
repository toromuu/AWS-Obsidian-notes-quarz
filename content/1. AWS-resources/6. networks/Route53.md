![[Pasted image 20221101114116.png]]
# Amazon Route 53

> [!NOTE] What is Amazon Route 53?
> Amazon Route 53 is a highly available and scalable cloud Domain Name System (DNS) web service. It is designed to give developers and businesses an extremely reliable and cost-effective way to route end users to Internet applications by translating human-readable names, like `www.example.com`, into the numeric IP addresses, like `192.0.2.1`, that computers use to connect to each other.

> [!TIP] TLDR
> Route 53 is AWS's DNS service, used for domain registration, DNS routing, and health checking.

---

## I. DNS Fundamentals

1.  **DNS (Domain Name System):** The service that translates human-friendly domain names into machine-readable IP addresses.
2.  **Top Level Domain (TLD):** The last part of a domain name (e.g., `.com`, `.gov`, `.org`). Managed by the Internet Assigned Numbers Authority (IANA).
3.  **Domain Registrar:** An authority that can assign domain names under one or more TLDs (e.g., GoDaddy, Namecheap, and Route 53 itself).
4.  **TTL (Time to Live):** The amount of time, in seconds, that a DNS record is cached by a resolver (like a browser or ISP). A lower TTL means DNS changes propagate faster. TTL is mandatory for every DNS record.
5.  **Hosted Zone:** A container for records that define how you want to route traffic for a domain (e.g., `example.com`) and its subdomains. You pay a monthly fee (e.g., $0.50) per hosted zone.

---

## II. Route 53 Records

Route 53 supports several types of DNS records. The most common are:

| Record Type | Purpose | Example |
| :--- | :--- | :--- |
| **A** | Maps a hostname to an **IPv4** address. | `example.com` -> `192.0.2.1` |
| **AAAA** | Maps a hostname to an **IPv6** address. | `example.com` -> `2001:0db8:85a3::8a2e:0370:7334` |
| **CNAME** | Canonical Name. Maps a hostname to another **hostname**. | `app.example.com` -> `mobile.example.com` |
| **Alias** | Maps a hostname to an **AWS resource**. | `example.com` -> an ELB, CloudFront distribution, S3 bucket, etc. |

### CNAME vs. Alias Records

| Feature | CNAME Record | Alias Record |
| :--- | :--- | :--- |
| **Target** | Points to any hostname. | Points to specific **AWS resources**. |
| **Root Domain** | **Cannot** be used for the root/apex/naked domain (e.g., `example.com`). | **Can** be used for the root domain. |
| **Cost** | You are charged for CNAME queries. | **Free** of charge. |
| **Health Checks**| No native health check integration. | **Native health check integration** from the target resource (e.g., ELB health checks). |
| **Recommendation**| **Always prefer an Alias record over a CNAME record when routing to an AWS resource.** | |

> [!IMPORTANT]
> You CANNOT point an Alias record directly at an on-premises web server or an EC2 instance's IP address; you must point it to a supported AWS resource like an ELB.

---

## III. Route 53 as a Domain Registrar

1.  Route 53 can act as your domain registrar, allowing you to purchase and manage domain names directly within AWS.
2.  If you buy your domain from a third-party registrar (like GoDaddy), you can still use Route 53 for your DNS hosting.
    -   **Step 1:** Create a "Hosted Zone" for your domain in Route 53.
    -   **Step 2:** Route 53 will provide you with a set of Name Server (NS) records.
    -   **Step 3:** Update the NS records on your third-party registrar's website to point to the Route 53 name servers.

---

## IV. Health Checks

1.  Route 53 can monitor the health and performance of your application servers and other resources.
2.  **How it works:**
    -   A majority of about 15 global health checkers check your endpoint's health.
    -   **Default Interval:** 30 seconds (can be set to 10 seconds for a higher cost).
    -   **Failure Threshold:** An endpoint is marked unhealthy after a configurable number of consecutive failed checks (default: 3).
    -   **Protocols:** Supports HTTP, HTTPS, and TCP health checks.
3.  Health checks are a fundamental component of creating failover and latency-based routing configurations.

![[Pasted image 20250724100612.png]]

---

## V. Routing Policies

Routing policies determine how Route 53 responds to DNS queries.

| Policy | Use Case | How it Works |
| :--- | :--- | :--- |
| **Simple** | A single resource that performs a given function for your domain. | Returns a single value or a list of values in a random order. Does not support health checks. |
| **Weighted** | To route traffic to multiple resources in proportions that you specify (e.g., 80% to one, 20% to another). | You assign a weight to each record. Route 53 sends traffic to records based on their relative weights. Useful for A/B testing and blue-green deployments. |
| **Latency** | When you have resources in multiple AWS Regions and you want to route users to the region that provides the best latency. | Route 53 responds with the resource from the region with the lowest latency to the user. |
| **Failover** | To create an active-passive setup. | Designates a primary and a secondary (standby) resource. Route 53 routes traffic to the primary as long as it is healthy. If it fails, traffic is routed to the secondary. |
| **Geolocation** | To route traffic based on the geographic location of your users. | You can specify that traffic from a certain continent or country should be routed to a specific endpoint. |
| **Geoproximity** | To route traffic based on the geographic location of your resources, with the option to shift traffic using a "bias". | Routes traffic to the closest resource by geographic distance. You can use a bias to expand or shrink the geographic region from which traffic is routed to a resource. Requires Route 53 Traffic Flow. |
| **Multivalue Answer**| To have Route 53 respond to DNS queries with up to eight healthy records selected at random. | Similar to Simple routing but with integrated health checks. It's a way to do client-side load balancing. |

---

## VI. Failover Configurations

1.  **Active-Active Failover:**
    -   All resources are active and available the majority of the time.
    -   When responding to queries, Route 53 includes all healthy resources. If a resource becomes unhealthy, it is removed from the DNS response.
    -   Typically implemented using **Weighted**, **Latency**, or **Geolocation** routing policies.
2.  **Active-Passive Failover:**
    -   A primary resource is active, and a secondary resource is on standby.
    -   Route 53 only includes the healthy primary resource in DNS responses. If all primary resources become unhealthy, Route 53 begins responding with the secondary resource.
    -   Implemented using the **Failover** routing policy.

---



USE CASE 

A healthcare company is developing a secure internal web portal hosted on AWS. The application must communicate with legacy systems that reside in the company's on-premises data centers. These data centers are connected to AWS via a site-to-site VPN. The company uses Amazon Route 53 as its DNS solution and requires the application to resolve private DNS records for the on-premises services from within its Amazon VPC.

**Create a Route 53 Resolver outbound endpoint. Define a forwarding rule that routes DNS queries for on-premises domains to the on-premises DNS server. Associate the rule with the VPC**

This solution allows DNS queries from AWS-based workloads (inside the VPC) to resolve private on-premises domain names using a Route 53 Resolver outbound endpoint. The outbound endpoint forwards DNS queries from the VPC to the on-premises DNS server across the site-to-site VPN. The forwarding rules determine which domain names are sent to the on-premises DNS server. Associating the rule with the correct VPC ensures that the application can securely resolve on-premises DNS records. This method follows AWS best practices for hybrid DNS resolution.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q63-i4.jpg)



## VII. Well-Architected Framework Perspective

### 1. Reliability
-   **Global Infrastructure:** Route 53 is designed to be highly available and is built on AWS's global infrastructure, providing a 100% availability SLA.
-   **Health Checks & Failover:** The core of building reliable, multi-region architectures. Automated health checks and failover routing allow you to build applications that can withstand regional outages.

### 2. Performance Efficiency
-   **Latency-Based Routing:** Directly improves user experience by routing them to the AWS region with the lowest network latency.
-   **Global Reach:** As a global service, DNS queries are answered from a location near the user, reducing DNS resolution time.

### 3. Security
-   **DNSSEC:** Helps protect your applications from DNS spoofing or cache poisoning attacks by adding a layer of authentication to your DNS records.
-   **Private Hosted Zones:** You can use Route 53 to manage private domain names for your internal applications within your VPCs, without exposing that DNS information to the public internet.

### 4. Cost Optimization
-   **Alias Records:** Using Alias records for AWS resources is free and can be more efficient than CNAME records.
-   **Pay-as-you-go:** You pay for what you use (per hosted zone, per query), which can be more cost-effective than managing your own DNS servers.

### 5. Operational Excellence
-   **Infrastructure as Code:** Manage your DNS records as code using CloudFormation or Terraform for automated and repeatable deployments.
-   **Integration:** Tightly integrated with other AWS services, making it easy to map domains to resources like ELBs, S3 buckets, and CloudFront distributions.
    3. If ALL the primary resources are unhealthy, Route 53 begins to include only the healthy secondary resources in response to DNS queries.

## VIII. Route53 Tips

1. If you already have a domain name from another registrar, you can use `CreateHostedZone` API to create a hosted zone that can store DNS records for your domain.
2. Your hosted zone will be initially populated with a basic set of DNS records, including four virtual name servers that will answer queries for your domain.
3. **Route 53 uses AWS' infrastructure backbone to provide HA.**
4. You can create multiple hosted zones for the same domain name.
5. Supports wildcard entries
6. Amazon Route 53 does not support DNSSEC for DNS at this time. But Amazon Route 53 allows DNSSEC on domain registration.
7. You can map your zone apex (**[app.com](http://app.com)** vs [www.app.com](http://www.app.com)) to S3, CloudFront, Beanstalk, API Gateway and VPC.
8. Private DNS is a Route 53 feature that lets you have authoritative DNS within your VPCs without exposing your DNS records (including the name of the resource and its IP address(es) to the Internet.
9. You can configure DNS Failover for Elastic Load Balancers (ELBs). To enable DNS Failover for an ELB endpoint, create an Alias record pointing to the ELB and set the `EvaluateTargetHealth` parameter to `true`. Route 53 creates and manages the health checks for your ELB automatically.
10. **You can use DNS Failover to maintain a backup site (for example, a static site running on an Amazon S3 website bucket) and fail over to this site in the event that your primary site becomes unreachable.** ([Link](https://aws.amazon.com/premiumsupport/knowledge-center/route-53-dns-health-checks/))
11. **Route 53 can only fail over to an endpoint that is healthy. If there are no healthy endpoints remaining in a resource record set, Route 53 will behave as if all health checks are passing.**
12. CloudWatch metrics for Route 53 health checks are available free of charge.
13. Amazon Route 53 is both an Authoritative DNS service and Recursive DNS service. Authoritative DNS contains the final answer to a DNS query, generally an IP address. Clients (such as mobile devices, applications running in the cloud, or servers in your datacenter) don’t actually talk directly to authoritative DNS services, except in very rare cases. Instead, clients talk to recursive DNS services (also known as DNS resolvers) which find the correct authoritative answer for any DNS query. Route 53 Resolver is a recursive DNS service.
14. A DNS endpoint includes one or more elastic network interfaces (ENI) that attach to your Amazon Virtual Private Cloud (VPC). Each ENI is assigned an IP address from the subnet space of the VPC where it is located. This IP address can then serve as a forwarding target for on-premises DNS servers to forward queries.



# Routings

![[Pasted image 20250726170636.png]]

1. **Simple**
    - Only one record for multiple IPs
    - If you specify multiple IPs, Route53 would return them in random order
    - No health checks
2. **Weighted**
    - Splits traffic based on rule
    - Used with active-active systems
    - e.g. 80% to us-east-1 and 20% to eu-west-1
    - Helpful in situations when you want a small % of traffic going to new app version
    - Can be associated with health checks
3. **Latency-based**
    - Selects the route with lowest network latency for the end user
    -
 it determines which AWS Regions you've created latency records for, determines which region gives the user the lowest latency, and then selects a latency record for that region. Route 53 responds with the value from the selected record, such as the IP address for a web server.

As customers in Europe are facing performance issues with high application load time, you can use latency based routing to reduce the latency. Hence this is the correct option.
1. **Failover**
    - Selects based on health of the server
    - Used for disaster recovery
    - Used with active-passive policy
    - e.g. primary EC2 in us-east-1 and secondary S3 in eu-west-1
2. **Geolocation**
    - Routing based on location of the end user

Geolocation routing lets you choose the resources that serve your traffic based on the geographic location of your users, meaning the location that DNS queries originate from. For example, you might want all queries from Europe to be routed to an ELB load balancer in the Frankfurt region. You can also use geolocation routing to restrict the distribution of content to only the locations in which you have distribution rights. You cannot use geolocation routing to reduce latency, hence this option is incorrect.



6. **Geoproximity**
    - Routing based on geographical location of users as well as resources
    - Optionally choose to drive more/less traffic (aka throttle) to a given resource by a value, known as **bias**
    - A **bias** expands or shrinks the size of the geographic region from which traffic is routed to a resource
7. **Multi-value Answer**
    - Same as simple routing with health checks
    - Up to 8 healthy records are returned for each multi-value query
    - It's not a substitute for ELB