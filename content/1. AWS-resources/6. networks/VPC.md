![[Pasted image 20221101210003.png]]
# VPC: Virtual Private Cloud

> [!NOTE] What is a VPC?
> A Virtual Private Cloud (VPC) is a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. It provides complete control over your networking environment, including selection of your own IP address range, creation of subnets, and configuration of route tables and network gateways.

> [!TIP] TLDR
> A VPC is a stack of AWS resources, more clearly the connectivity and setup options for and between these resources.

---

## I. Introduction

1.  VPC lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. It provides complete control over networking environment, including selection of your own IP address range, creation of subnets and configuration of route tables and network gateways.
2.  **Uses of VPC:**
    -   Launch instances into a subnet of your choosing.
    -   Assign custom IP address ranges in each subnet.
    -   Configure route tables between subnets.
    -   Create an internet gateway and attach it to your VPC.
    -   Achieve much better security control over your AWS resources.
    -   Utilize instance security groups.
    -   Implement subnet Access Control Lists (ACLs).
3.  **Default VPC** is user-friendly, allowing you to immediately deploy instances.
4.  All subnets in the default VPC have a route out to the internet.

## II. Creating a VPC

1.  **When you create a VPC, a route table, network ACL, and security group are created by default. You have to create subnets manually.** If you don't specify a different security group when you launch an instance, AWS associates the default security group with it.
2.  AWS reserves five IP addresses for its own use within a VPC's CIDR block.
3.  `10.0.0.0/16` is the largest CIDR block allowed for a primary VPC CIDR.
4.  Only one Internet Gateway (IGW) can be attached per VPC.
5.  **Best Practice:** Keep your main route table private and create separate route tables for public subnets.

## III. VPC Peering

*(Note: User reminder to review this after section XV)*

1.  Allows you to connect one VPC with another via a direct network route using private IP addresses.
2.  The two VPCs must have **non-overlapping CIDRs**.
3.  Traffic always stays on the global AWS backbone, avoiding bandwidth bottlenecks.
4.  Instances behave as if they were on the same private network.
5.  You can peer VPCs with other AWS accounts as well as with other VPCs in the same account.
6.  **No transitive peering.** (If A is peered with B, and B is peered with C, A cannot talk to C).
7.  You can peer between regions.
8.  **Crucial Step:** You **must update route tables** in each VPC's subnets to enable communication over the peering connection.

![[Pasted image 20250724102331.png]]
![[Pasted image 20250724102347.png]]

## IV. Default VPC Walkthrough

1.  All new AWS accounts have a default VPC.
2.  New instances are launched into the default VPC if no subnet is specified.
3.  The default VPC has internet connectivity, and all instances launched within it receive a public IP address.
4.  Instances in the default VPC also get both a public and a private DNS name.

## V. VPC Sizing and IP Ranges

1.  You can have multiple VPCs in a region (default limit is 5 per region, but this is a soft limit).
2.  You can have a maximum of 5 CIDR blocks per VPC. For each CIDR:
    -   Minimum size is `/28` (16 IPs)
    -   Maximum size is `/16` (65,536 IPs)
3.  VPCs use private IP ranges as defined by RFC 1918:
    -   `10.0.0.0` - `10.255.255.255` (`10.0.0.0/8`)
    -   `172.16.0.0` - `172.31.255.255` (`172.16.0.0/12`)
    -   `192.168.0.0` - `192.168.255.255` (`192.168.0.0/16`)
4.  Your VPC CIDR should **not overlap** with your other networks (e.g., corporate, on-premises).
5.  **Reserved IPs:** In every subnet, AWS reserves the first four and the last IP address. For a subnet `10.0.0.0/24`:
    -   `10.0.0.0`: Network address
    -   `10.0.0.1`: Reserved for the VPC router
    -   `10.0.0.2`: Reserved for the AWS DNS server
    -   `10.0.0.3`: Reserved for future use
    -   `10.0.0.255`: Network broadcast address (AWS does not support broadcast in a VPC)
6.  This means if you need 29 usable IPs, a `/27` subnet (which has 32 total IPs) is not enough (32 - 5 = 27 usable IPs). You would need a `/26`.

## VI. Internet Gateway (IGW)

1.  An IGW allows resources in your VPC (like EC2 instances) to connect to the internet. Think of it as a modem for your VPC.
2.  It is **horizontally scaled, redundant, and highly available.**
3.  It must be created separately and then attached to a VPC.
4.  Provides **unlimited bandwidth.**
5.  A VPC can only be attached to **one IGW**, and an IGW can only be attached to **one VPC**.
6.  An IGW performs Network Address Translation (NAT) for instances that have a public IPv4 address.
7.  Attaching an IGW is not enough for internet access; you must also **edit the route table** to direct traffic to it (e.g., `0.0.0.0/0 -> igw-id`).

## VII. NAT Instances (Legacy)

1.  A NAT (Network Address Translation) Instance is an EC2 instance that allows instances in private subnets to connect to the internet or other AWS services, while preventing the internet from initiating connections with those instances.
2.  **Configuration Steps:**
    -   Must be launched in a **public subnet**.
    -   Must have the EC2 **Source/Destination Check** flag disabled.
    -   Must have an Elastic IP attached to it.
    -   The route table for the **private subnet** must be configured to route outbound traffic (`0.0.0.0/0`) to the NAT instance.

![[Pasted image 20250724102402.png]]

## IX. NAT Gateways (Modern)

1.  The modern, AWS-managed NAT service.
2.  **Highly available within a single Availability Zone.** For multi-AZ redundancy, you must create a NAT Gateway in each AZ.
3.  **Scalable bandwidth** up to 45 Gbps.
4.  Higher throughput and no administration needed compared to NAT Instances.
5.  A NAT Gateway is created in a specific **public subnet** and uses an Elastic IP.
6.  Priced per hour and per GB processed.
7.  Cannot be used by an instance in the same subnet it resides in.
8.  **Requires an IGW** to function. The route is: Private Subnet -> NAT Gateway -> IGW.
9.  No security groups to manage for the NAT Gateway itself.

![[Pasted image 20250724102417.png]]

## X. DNS Resolution in a VPC

| Setting | `enableDnsSupport` | `enableDnsHostnames` |
| :--- | :--- | :--- |
| **Default (New VPC)** | `true` | `false` |
| **Default (Default VPC)**| `true` | `true` |
| **Purpose** | Enables DNS resolution through the AWS DNS server (`169.254.169.253`). | Assigns a public DNS hostname to instances that have a public IP. |
| **Dependency** | `enableDnsHostnames` has no effect if this is `false`. | |

-   If you use a custom DNS domain name in a private Route 53 hosted zone, you must set both attributes to `true`.

## XI. Network ACLs vs. Security Groups

| Feature | Network ACL (NACL) | Security Group (SG) |
| :--- | :--- | :--- |
| **Scope** | Subnet Level (Firewall for the subnet) | Instance Level (Firewall for the EC2 instance) |
| **State** | **Stateless:** Return traffic must be explicitly allowed. | **Stateful:** Return traffic is automatically allowed, regardless of rules. |
| **Rules** | Allow and Deny rules. | Allow rules only. |
| **Rule Evaluation**| Evaluated in order by rule number (lowest first). | All rules are evaluated before decision. |
| **Default (Default VPC)** | Allows all inbound and outbound traffic. | Allows all outbound traffic, all inbound traffic from the same SG, and denies all other inbound. |
| **Default (Custom)** | Denies all inbound and outbound traffic. | Allows all outbound, denies all inbound. |

-   **NACLs** are a great way of blocking a specific IP address at the subnet level.
-   **Ephemeral Ports:** For NACLs, to allow return traffic from the internet, you must open a range of high-numbered ports (e.g., `1024-65535`).
-   **Security Group Chaining:** You can reference another security group as the source or destination in a rule.

![[Pasted image 20250724102445.png]]
![[Pasted image 20250724102451.png]]
![[Pasted image 20250724102506.png]]
![[Pasted image 20250724102513.png]]

## XII. VPC Endpoints

VPC endpoints allow you to connect to AWS services using the private AWS network instead of the public internet. They are horizontally scaled, redundant, and remove the need for an IGW or NAT Gateway to access supported AWS services.

| Type | Gateway Endpoint | Interface Endpoint |
| :--- | :--- | :--- |
| **Mechanism** | A gateway that is used as a **target in a route table**. | An **Elastic Network Interface (ENI)** with a private IP address. |
| **Services** | **S3**, **DynamoDB** | Most other AWS services (e.g., SQS, Kinesis, KMS). Powered by AWS PrivateLink. |
| **Access** | From within the same region only. | Can be accessed from on-premises via VPN or Direct Connect. |
| **Security** | Use Endpoint Policies (JSON documents). | Use Security Groups attached to the ENI. |

-   **Troubleshooting:** If you have issues, check:
    1.  DNS settings in your VPC (`enableDnsSupport`).
    2.  Route tables (for Gateway Endpoints).
    3.  Security Groups (for Interface Endpoints).
    4.  That your CLI/SDK is configured for the correct region.

![[Pasted image 20250724102523.png]]

## XIII. VPC Flow Logs

1.  Captures information about the IP traffic going to and from network interfaces in your VPC. Think of it like a network sniffer (e.g., Wireshark) for your VPC.
2.  Can be enabled at three levels: **VPC**, **Subnet**, or **Elastic Network Interface (ENI)**.
3.  Helps monitor and troubleshoot connectivity issues.
4.  Data can be published to **Amazon S3** or **CloudWatch Logs**.
5.  Can be used by services like **GuardDuty** for threat detection.
6.  Captures traffic from AWS managed interfaces too (e.g., ELB, RDS, NAT Gateway).
7.  You can query VPC Flow Logs using **Amazon Athena** (if in S3) or **CloudWatch Logs Insights**.

![[Pasted image 20250724102529.png]]

## XIV. Bastion Hosts (Jump Boxes)

1.  A Bastion Host is a special-purpose EC2 instance that is designed to be the single point of entry from the internet to access instances in a private subnet.
2.  It is placed in a **public subnet**.
3.  **Security Best Practices:**
    -   The Bastion's security group should be heavily restricted, allowing SSH (port 22) or RDP (port 3389) access only from a specific, known IP address range (e.g., your corporate office).
    -   Do not allow access from the security groups of your other instances.
    -   Use a small instance type (e.g., `t2.micro`), as it doesn't require significant resources.

## XV. Virtual Private Gateway (VGW) & Site-to-Site VPN

1.  A **Virtual Private Gateway (VGW)** is the VPN concentrator on the AWS side of a Site-to-Site VPN connection. It is attached to your VPC.
2.  A **Customer Gateway (CGW)** is a resource in AWS that represents the physical or software VPN appliance on your on-premises network.
3.  A **Site-to-Site VPN Connection** links the VGW and the CGW, creating secure tunnels over the public internet.
4.  The connection runs at up to **1.25 Gbps** per tunnel.

![[Pasted image 20250724102540.png]]
![[Pasted image 20250724102548.png]]

## XVI. AWS Direct Connect (DX)

1.  Provides a **dedicated, private physical connection** from your on-premises network to an AWS Direct Connect location.
2.  **Use Cases:**
    -   Workloads requiring higher bandwidth and more consistent network performance than internet-based connections.
    -   Hybrid environments.
    -   Transferring large datasets.
3.  **Key Features:**
    -   Data in transit is **not encrypted by default** but is on a private line. For encryption, you can run a VPN over your Direct Connect connection.
    -   Can reduce data transfer costs out of AWS.
    -   Can be backed up with a secondary DX or a Site-to-Site VPN for high availability.
    -   **Direct Connect Gateway:** A global resource that allows you to connect a single DX connection to multiple VPCs across different regions.

![[Pasted image 20250724102558.png]]
![[Pasted image 20250724102607.png]]
![[Pasted image 20250724102616.png]]
![[Pasted image 20250724102621.png]]

-   **Connection Types:**
    -   **Dedicated:** 1, 10, 100 Gbps physical port. Takes a long time (often 1+ month) to set up.
    -   **Hosted:** 50 Mbps to 10 Gbps. Provided by AWS Partners, more flexible capacity.

![[Pasted image 20250724102632.png]]

## XVII. Egress-Only Internet Gateway

1.  A stateful gateway for IPv6 traffic.
2.  In IPv6, addresses are public by default. An Egress-Only IGW allows instances in your VPC to make **outbound connections** to the internet over IPv6, but **prevents the internet from initiating connections** to your instances.
3.  It's the IPv6 equivalent of a NAT Gateway's outbound functionality.
4.  You must add a route (`::/0`) to your route table pointing to the Egress-Only IGW.

## XVIII. AWS PrivateLink (VPC Endpoint Services)

1.  Allows you to expose a service running in your VPC to other VPCs (in the same or different accounts) as if it were a native AWS service.
2.  **Architecture:**
    -   **Service Provider VPC:** A **Network Load Balancer (NLB)** is placed in front of the application servers. An Endpoint Service is created that points to this NLB.
    -   **Service Consumer VPC:** The consumer creates an **Interface Endpoint (ENI)** in their VPC to connect to the provider's service.
3.  Traffic never leaves the AWS network.
4.  Does not require VPC Peering, IGW, or NAT Gateways.
5.  The solution is fault-tolerant if the NLB and ENIs are deployed in multiple AZs.

![[Pasted image 20250724102642.png]]
![[Pasted image 20250724102649.png]]

## XIX. EC2-Classic & ClassicLink (Deprecated)

-   **EC2-Classic:** The original EC2 platform where instances ran in a single, flat network shared with other customers.
-   **ClassicLink:** A feature that allowed you to link EC2-Classic instances to a VPC in your account. Both are now deprecated.

## XX. VPN CloudHub

1.  A hub-and-spoke model that can be created using a **Virtual Private Gateway (VGW)**.
2.  Allows multiple on-premises sites (spokes) with VPN connections to communicate securely with each other through the AWS hub.
3.  Traffic goes over the public internet.

![[Pasted image 20250724102701.png]]

## XXI. AWS Transit Gateway (TGW)

1.  A **regional virtual router** that acts as a central hub to interconnect thousands of VPCs and on-premises networks.
2.  Simplifies network topology by creating a hub-and-spoke model, avoiding complex VPC peering meshes.
3.  **Key Features:**
    -   It is a regional resource but can be peered across regions.
    -   Can be shared across accounts using AWS Resource Access Manager (RAM).
    -   Attachments include: VPCs, VPN connections, Direct Connect Gateways, and Peering Connections to other TGWs.
    -   Supports IP Multicast.

![[Pasted image 20250724102717.png]]
![[Pasted image 20250724102727.png]]
![[Pasted image 20250724102733.png]]

## XXII. Networking Costs in AWS

-   Data transfer **IN** to AWS from the internet is **FREE**.
-   Data transfer **OUT** from AWS to the internet is **charged per GB**.
-   Data transfer between EC2 instances in **different AZs** within the same region has a cost.
-   Data transfer between EC2 instances in the **same AZ** using **private IPs** is **FREE**.
-   **Cost Saving Tip:** For high-traffic applications, co-locating instances in the same AZ can reduce costs, but this is a trade-off against high availability.

![[Pasted image 20250724102738.png]]

## XXIII. Subnet and Routing Deep Dive

1.  A **"default subnet"** in a default VPC is a **public subnet** because its associated route table has a route to an Internet Gateway.
2.  You can make a public subnet private by removing the `0.0.0.0/0` route to the IGW.
3.  Instances in a **default subnet** get both a public and private IPv4 address. Instances in a **non-default subnet** do not get a public IP by default.
4.  **Route Table Logic:** Uses the **Longest Prefix Match** to determine the route for traffic. A more specific route (e.g., `10.0.0.0/24`) will be chosen over a less specific one (e.g., `0.0.0.0/0`).
5.  A subnet can only be associated with **one route table** at a time.
6.  To provide internet access to an instance on a public subnet, you need:
    -   An IGW attached to the VPC.
    -   A route in the subnet's route table pointing `0.0.0.0/0` to the IGW.
    -   A public or Elastic IP address on the instance.
    -   Security Group and NACL rules allowing the traffic.

![[Pasted image 20250724102746.png]]
![[Pasted image 20250724102751.png]]

## XXV. General VPC Tips

1.  Launching an EC2 instance in a VPC ensures its static private IP does not change on restart.
2.  A Site-to-Site VPN connection consists of a **Virtual Private Gateway** (AWS side) and a **Customer Gateway** (your side).
3.  If your VPN device supports BGP, choose **dynamic routing**. Otherwise, use **static routing**.
4.  **Common AWS Charges:**
    -   VPN connection-hours.
    -   NAT Gateway-hours and data processing fees.
    -   Data transfer out to the internet.
    -   Charges for idle or unattached Elastic IPs.

---

## Foundational Concepts

### I. IP Addressing Basics

1.  **Public IP:** A unique, internet-routable address.
2.  **Private IP:** An address used within a private network, not unique globally.
3.  **Elastic IP:** A static public IPv4 address that you own in your account until you release it. AWS accounts have a default limit of 5.
4.  **CIDR (Classless Inter-Domain Routing):** The notation for representing a range of IP addresses (e.g., `192.168.1.0/24`).

![[Pasted image 20250724102907.png]]

### II. Understanding CIDR

1.  A CIDR has two parts: the **Base IP** (e.g., `1.2.3.4`) and the **Subnet Mask** (e.g., `/24`).
2.  The subnet mask defines how many bits of the IP address are fixed, which determines the size of the range.
3.  Subnet CIDRs within the same VPC cannot overlap.

![[Pasted image 20250724102914.png]]
![[Pasted image 20250724102923.png]]

### III. Private vs. Public IP Ranges

1.  The Internet Assigned Numbers Authority (IANA) has reserved specific blocks for private use. Any IP outside these ranges is public.
    -   `10.0.0.0/8` (Class A)
    -   `172.16.0.0/12` (Class B)
    -   `192.168.0.0/16` (Class C)
2.  You **cannot change the size** of a CIDR block after it has been associated with a VPC.
3.  **Best Practice:** Avoid using public IPs on individual instances. Place instances in private subnets and use an Elastic Load Balancer (ELB) in a public subnet to expose your application to the internet.

---
A biotech research company needs to perform data analytics on real-time lab results provided by a partner organization. The partner stores these lab results in an Amazon RDS for MySQL instance within the partner’s own AWS account. The research company has a private VPC that does not have internet access, Direct Connect, or a VPN connection. However, the company must establish secure and private connectivity to the RDS database in the partner’s VPC. The solution must allow the research company to connect from its VPC while minimizing complexity and complying with data security requirements.

Which solution will meet these requirements?



Correct option:

**Instruct the partner to create a Network Load Balancer (NLB) in front of the Amazon RDS for MySQL instance. Use AWS PrivateLink to expose the NLB as an interface VPC endpoint in the research company’s VPC**

This is the correct and most secure solution. Since the RDS instance cannot be directly exposed via PrivateLink, the partner can create a Network Load Balancer (NLB) in front of a proxy or custom endpoint that connects to RDS (e.g., using RDS Proxy or an EC2-based MySQL proxy). The partner then creates a PrivateLink service (interface endpoint service) that the research company can connect to privately via an interface VPC endpoint in its own VPC. This architecture keeps traffic within the AWS network without requiring an internet gateway, VPN, or Direct Connect.

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q39-i2.jpg)

 via - [https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)

Share your services through AWS PrivateLink: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt1-q39-i3.jpg)

 via - [https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html)

Incorrect options:

**Instruct the partner to enable public access on the Amazon RDS instance and add a security group rule to allow inbound access from the company’s IP range. The company accesses the database over the public internet through a NAT Gateway configured in a private subnet** - This option violates the requirement for no internet access in the company's VPC. Publicly exposing RDS by enabling public access and accessing it via NAT over the internet also raises serious security and compliance concerns. Furthermore, a NAT Gateway cannot exist in a subnet that has no internet gateway, making this solution infeasible in the given environment.

**Set up VPC peering between the company’s VPC and the partner’s VPC. Use AWS Transit Gateway in the partner's account to route traffic from the company’s VPC to the database. Modify the RDS subnet route tables to allow access from the company’s CIDR block** - VPC peering allows direct private communication, but you cannot use Transit Gateway and VPC peering together for a single pair of VPCs—this is an architectural contradiction. You either use Transit Gateway to route traffic between VPCs or use VPC peering—not both. Additionally, RDS traffic routing through Transit Gateway requires more complex configuration and is unnecessary in this scenario.

**Configure a client VPN endpoint in the company’s account. Have researchers connect to the VPN from their local machines. Establish a Direct Connect gateway to the partner’s VPC and route RDS traffic via this connection** - This option introduces multiple incorrect assumptions. First, Direct Connect is not available, as per the question’s conditions. Second, Client VPN is for user-based access, not VPC-to-VPC communication. This solution involves unnecessary complexity, adds VPN management, and fails to satisfy the requirement of connecting from the VPC itself to the RDS instance.
---
## Well-Architected Framework Perspective

### 1. Operational Excellence
-   **VPC Flow Logs:** Use Flow Logs sent to CloudWatch Logs or S3 to monitor network traffic, troubleshoot connectivity issues, and automate network diagnostics.
-   **Infrastructure as Code (IaC):** Define your VPC, subnets, route tables, and security groups using tools like CloudFormation or Terraform for repeatable and consistent deployments.
-   **Tagging:** Implement a consistent tagging strategy for all your network resources to manage, identify, and filter resources for cost allocation and automation.

### 2. Security
-   **Defense in Depth:** Use both **Security Groups** (at the instance level) and **Network ACLs** (at the subnet level) to create multiple layers of security.
-   **Principle of Least Privilege:** Configure security groups and NACLs to only allow the specific traffic required for your application to function.
-   **Private Subnets:** Place resources that do not need direct internet access (like databases and application servers) in private subnets.
-   **VPC Endpoints:** Use VPC Endpoints to access AWS services privately without traversing the public internet, reducing the attack surface.

### 3. Reliability
-   **Multi-AZ Architecture:** Deploy your application across multiple Availability Zones for high availability. This involves creating subnets in each AZ and deploying resources like NAT Gateways and EC2 instances across them.
-   **Redundant Connectivity:** For critical on-premises connections, use a combination of AWS Direct Connect and a backup Site-to-Site VPN to ensure resilient connectivity.
-   **Elastic Load Balancing (ELB):** Use an ELB to distribute traffic across instances in multiple AZs, automatically routing traffic away from failed instances.

### 4. Performance Efficiency
-   **Right-Sizing:** Choose the appropriate instance types for NAT instances or other network appliances.
-   **AWS Global Accelerator:** For applications with a global user base, use Global Accelerator to direct traffic over the optimized AWS global network, improving latency and performance.
-   **Jumbo Frames:** For traffic within your VPC, enable jumbo frames on your EC2 instances to increase the payload size per packet and improve throughput.

### 5. Cost Optimization
-   **NAT Gateway vs. NAT Instance:** Choose the most cost-effective NAT solution. NAT Gateways are easier to manage but have an hourly cost, while NAT Instances can be cheaper if you use reserved instances or have low traffic, but require more management.
-   **Data Transfer Costs:** Be mindful of data transfer costs between AZs and out to the internet. Design your application to minimize cross-AZ traffic where possible without sacrificing reliability.
-   **VPC Endpoints:** Gateway VPC Endpoints for S3 and DynamoDB are free. Using them can save on data processing costs that would otherwise be incurred by a NAT Gateway.