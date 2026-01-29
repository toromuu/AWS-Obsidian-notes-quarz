# Elastic Load Balancing (ELB)

![[Pasted image 20221101114927.png]]

> [!NOTE] What is Elastic Load Balancing?
> Elastic Load Balancing (ELB) automatically distributes incoming application traffic across multiple targets, such as Amazon EC2 instances, containers, and IP addresses, in one or more Availability Zones.

> [!TIP] TLDR
> ELB is a family of managed load balancers used to spread traffic across a group of backend resources, increasing the availability and fault tolerance of your applications.

---

## I. Core Concepts

-   **High Availability:** ELBs are inherently highly available, with nodes automatically provisioned across multiple Availability Zones within a region.
-   **Health Checks:** ELBs continuously monitor the health of their registered targets and only route traffic to healthy ones. If a target fails its health check, the ELB stops sending traffic to it.
-   **Single Point of Access:** Provides a single DNS endpoint for clients to access your application, abstracting away the individual backend instances.
-   **SSL/TLS Termination:** ELBs can terminate SSL/TLS connections, offloading the work of encryption and decryption from your backend instances. This simplifies certificate management.
-   **Internal vs. External:** An ELB can be internet-facing (public) or internal (private), accessible only from within your VPC.

---

## II. Load Balancer Types (as of 2025)

As a Solutions Architect, knowing which load balancer to choose for a given scenario is critical.

| Feature | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Gateway Load Balancer (GWLB) |
| :--- | :--- | :--- | :--- |
| **Layer** | **Layer 7 (HTTP/HTTPS)** | **Layer 4 (TCP/UDP/TLS)** | **Layer 3 (IP)** |
| **Primary Use Case** | Flexible application load balancing. Perfect for microservices, containers, and web applications. | **Extreme performance**, low-latency applications. Static IP addresses. | Deploying, scaling, and managing third-party virtual network appliances (firewalls, IDS/IPS). |
| **Routing** | **Advanced:** Path-based, host-based, query string, HTTP header. | Simple: Forwards traffic to a target group based on port. | Transparently passes traffic through virtual appliances. |
| **IP Address** | Has a static DNS name. IP addresses change. | **Provides a static IP address per AZ.** Can be assigned an Elastic IP. | - |
| **Target Types** | EC2, ECS, Lambda, IP addresses. | EC2, IP addresses, **ALB**. | EC2, IP addresses. |
| **Key Feature** | Content-based routing. | Ultra-low latency and static IPs. | Transparent network gateway for security appliances. |
| **Protocol** | HTTP, HTTPS, gRPC | TCP, UDP, TLS | IP (uses GENEVE protocol on port 6081) |

> [!WARNING]
> **Classic Load Balancer (CLB):** This is a legacy, previous-generation load balancer. It is **deprecated** and should not be used for any new applications. You may encounter it in exam questions related to migrating older architectures.

---

## III. Key Features & Concepts

### 1. Target Groups
-   A target group is a logical grouping of your backend resources (e.g., a set of EC2 instances).
-   An ELB routes requests to the targets in a target group.
-   Health checks are configured at the target group level.

### 2. Sticky Sessions (Session Affinity)
-   A mechanism to route requests from the same client to the same target instance.
-   This is useful for applications that maintain session state on the server.
-   Implemented using cookies managed by the load balancer (ALB and CLB).
-   **Exam Consideration:** While useful, enabling sticky sessions can lead to an uneven distribution of load across your instances.

### 3. Cross-Zone Load Balancing
-   A feature that distributes traffic evenly across all registered instances in all enabled Availability Zones.
-   **ALB:** Enabled by default and cannot be disabled.
-   **NLB:** **Disabled by default.** A key exam point is knowing that you should enable this to ensure high availability and even traffic distribution if one AZ fails or has fewer instances.

### 4. Security
-   **Security Groups:** ELBs are associated with security groups that control the traffic allowed to and from the load balancer.
-   **SSL/TLS:** Integrates with AWS Certificate Manager (ACM) for easy management of SSL certificates.
-   **AWS WAF:** Application Load Balancers can be protected by AWS WAF to block common web exploits.


ALB feature

**Path-based Routing**

Elastic Load Balancing automatically distributes incoming application traffic across multiple targets, such as Amazon EC2 instances, containers, IP addresses, and AWS Lambda functions.

If your application is composed of several individual services, an Application Load Balancer can route a request to a service based on the content of the request. Here are the different types -

Host-based Routing:

You can route a client request based on the Host field of the HTTP header allowing you to route to multiple domains from the same load balancer.

Path-based Routing:

You can route a client request based on the URL path of the HTTP header.

HTTP header-based routing:

You can route a client request based on the value of any standard or custom HTTP header.

HTTP method-based routing:

You can route a client request based on any standard or custom HTTP method.

Query string parameter-based routing:

You can route a client request based on the query string or query parameters.

Source IP address CIDR-based routing:

You can route a client request based on source IP address CIDR from where the request originates.

Path-based Routing Overview:

You can use path conditions to define rules that route requests based on the URL in the request (also known as path-based routing).

The path pattern is applied only to the path of the URL, not to its query parameters. 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q48-i1.jpg)

 via - [https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html#path-conditions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html#path-conditions)



---

## IV. Well-Architected Framework for a Solutions Architect

### 1. Reliability
-   **High Availability:** This is the primary purpose of an ELB. By distributing traffic across multiple targets in multiple AZs, it removes single points of failure.
-   **Health Checks:** Automatically routing traffic away from unhealthy instances is a fundamental reliability pattern.
-   **Cross-Zone Load Balancing:** For NLBs, enabling this is critical for fault tolerance. If one AZ fails, traffic is automatically redistributed to the remaining healthy AZs.

### 2. Performance Efficiency
-   **Scalability:** ELBs scale automatically as your application traffic changes over time.
-   **Choosing the Right Type:** Selecting the correct load balancer is key for performance. Use an NLB for extreme performance, low-latency TCP/UDP applications. Use an ALB for flexible HTTP/S routing.
-   **SSL Offloading:** Terminating TLS at the load balancer offloads CPU-intensive work from your backend instances, allowing them to focus on their primary tasks.

### 3. Security
-   **Decoupling:** An ELB provides a layer of separation between the internet and your backend instances. You can place backend instances in private subnets, with only the ELB exposed publicly.
-   **Centralized Security Management:** By integrating with WAF and ACM, the ALB provides a central point to manage web security and SSL/TLS certificates for your application.

### 4. Cost Optimization
-   **Elasticity:** ELBs scale with your traffic, so you don't pay for idle capacity.
-   **ALB for Microservices:** A single ALB can route traffic to hundreds of different microservices using host-based or path-based routing, which is far more cost-effective than deploying a separate load balancer for each service.

### 5. Operational Excellence
-   **Managed Service:** ELB is a fully managed service, removing the operational burden of patching, maintaining, and scaling a load balancing fleet.
-   **Monitoring:** Integrates with CloudWatch to provide detailed metrics (request count, latency, error rates) and Access Logs (stored in S3) for deep visibility into traffic patterns.

#### Application based  custom cookie
- generated by the target
- can include any custom attributes
- cookie name is set in target group
- dont use AWSALB, AWSSALBAPP or AWSSALBTG, there are reserved for use by ELB

##### Application cookie
- generated by ELB
- Cookie name is AWSALBAPP 

#### Duration Based Cookies
- generated by ELB
- name AWSALB or AWSELB for CLB

## Cross AZ Load Balancing
- distributes evenly across all az instances
- if not enabled distributes evenly across all az but not instances
- ALB always enabled no extra cost
- NLB disabled by default cost extra
- CLB disabled by default can be enabled no extra cost

## SSL/ TLS
- ELB uses x.509 cert
- can use AWS Certificate Manager ([[1. AWS-resources/utils/ACM]])
- can upload own certificales
- required for https listener
- can add multiple to support multiple domains
- can modify securitty policy to support older versions of SSL

### SNI (Server Name Indication)
- clients can use this to specify the hostname they reach
- how do you load multiple certs on on server to serve multiple https website on one server
- client indicateds hostname of the target server in inital handshake
- only for ALB or NLB or [[Cloudfront & Global Accelerator]]

### CLB
- only one ssl cert
- must use multiple clb if multiple domains via https

### ALB
- multiple listeners with multi ssl certs
- SNI

### NLB
- multiple listeners multi certs
- SNI
- used for routing tcp traffic (e.g. ssh)

## Connection Draining/ Deregistration Delay
- Time to complete in flight request while instance is going to be no longer targetet by ELB
- between 0 to 3600 seconds, default is 300
- low value if requests are short

### Launch Template
- AMI
- Instance Type
- [[EC2]] User Data
-  [[SecurityGroup]]
- SSH Key Pair
- [[IAM - Identities]] Roles for the EC2
- Network and Subnets information
- ELB Information 
- min max size
- scaling policies

### [[CloudWatch]] Alarms
- monitor metic and scale out or in

### Scaling Policies

#### Cooldown period
- Afer scaling no other scaling can be done for a period
- default 300 seconds
- allows metrics to stabilized
- use AMIs to launch instances faster and use less cooldown period

#### Good Metrics To Check
- CPU Utilization
- Request Count per Target
- Average Network io
- Any custom metric via [[CloudWatch]]

#### Dynamic Scaling

##### Target Tracking
- i want cpu to stay around 50%
- no cooldown period

##### Simple Step Scaling
- when cpu > 70 add 2 && when cpu < 10% remove 2

##### Scheduled Actions
- based on time

#### Preditive Scaling
- Analyse historical load
- ML
- hands of approach