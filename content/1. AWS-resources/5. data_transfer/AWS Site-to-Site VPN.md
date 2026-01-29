![[Pasted image 20221031111307.png]]
# AWS Site-to-Site VPN

> [!NOTE] What is AWS Site-to-Site VPN?
> AWS Site-to-Site VPN creates a secure, encrypted connection between your on-premises network (or data center) and your Amazon [[VPC]]. This connection, known as a VPN tunnel, extends your on-premises network to the AWS cloud and travels securely over the public internet.

**Core Problem Solved:** It provides a fast, easy, and cost-effective way to establish a secure connection to AWS for hybrid cloud scenarios, allowing on-premises resources to communicate with VPC resources as if they were on the same network.

---

## I. Core Components of a Site-to-Site VPN

A standard Site-to-Site VPN connection involves two main components:

1.  **Customer Gateway (CGW):** A resource you create in AWS that represents your physical or software-based VPN appliance in your on-premises network. You provide information about your device, such as its public IP address.
2.  **Virtual Private Gateway (VGW) / Transit Gateway (TGW):**
    -   **Virtual Private Gateway (VGW):** The VPN concentrator on the Amazon side of the connection. You attach it to the VPC that you want to connect to. A VGW is used for connecting to a single VPC.
    -   **Transit Gateway (TGW):** A network transit hub that you can use to interconnect your VPCs and on-premises networks. When using a TGW, it replaces the VGW as the target for the VPN connection, allowing one VPN to connect to many VPCs.

![[Pasted image 20250724180010.png]]

---

## II. Hybrid Connectivity Architectures

AWS offers several patterns to connect your on-premises network, ranging from simple VPNs to dedicated private connections.

### 1. AWS Managed VPN over Internet
-   **Description:** The standard Site-to-Site VPN connection over the public internet. AWS automatically provisions two redundant VPN tunnels for high availability.
-   **Use Case:** A cost-effective, highly available connection to a single VPC (using a VGW) or multiple VPCs (using a TGW).
-   **Pros:** Quick to set up, leverages existing internet connection, managed by AWS.
-   **Cons:** Performance can be variable as it depends on the public internet.

### 2. AWS Direct Connect
-   **Description:** A dedicated, private physical connection from your data center to AWS. It does **not** use the public internet.
-   **Use Case:** For workloads that require high, consistent bandwidth and low latency.
-   **Pros:** Predictable performance, potentially lower data transfer costs at scale.
-   **Cons:** Higher initial cost, takes weeks or months to set up.

### 3. AWS Direct Connect + VPN (Backup)
-   **Description:** A common high-availability pattern where [[DirectConnect]] is the primary connection and a lower-cost Site-to-Site VPN serves as a backup. If the Direct Connect link fails, traffic automatically fails over to the VPN tunnel.
-   **Use Case:** Critical workloads that need the performance of Direct Connect and the resilience of a failover path.

### 4. Using AWS Transit Gateway
-   **Description:** A [[TransitGateway]] acts as a regional cloud router. You can connect your VPNs, [[DirectConnect]] gateways, and multiple VPCs to a single Transit Gateway.
-   **Use Case:** Simplifying network architecture for organizations with many VPCs. It creates a hub-and-spoke model, avoiding complex VPC peering meshes.
-   **Pros:** Highly scalable (connect thousands of VPCs), simplifies routing and management.

### 5. AWS VPN CloudHub
-   **Description:** A specific hub-and-spoke model you can build on a Virtual Private Gateway (VGW) without a Transit Gateway. It allows multiple on-premises sites (spokes) to communicate with each other via the AWS VPN hub.
-   **Use Case:** Securely connecting branch offices to each other and to your VPC.

---

## III. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Managed Service:** AWS manages the VPN endpoints, including patching, high availability, and monitoring, reducing your operational burden.
-   **Monitoring:** Integrates with CloudWatch to monitor tunnel status, data in/out, and provides logs for troubleshooting.

### 2. Security
-   **Encryption:** All data traversing a Site-to-Site VPN tunnel is encrypted using the industry-standard IPsec protocol.
-   **Private Communication:** Allows on-premises resources to communicate with VPC resources using private IP addresses.

### 3. Reliability
-   **Redundancy:** By default, AWS provisions two tunnels for each VPN connection, terminating in different Availability Zones for high availability.
-   **Failover:** Can be used as a reliable backup for a [[DirectConnect]] connection.

### 4. Performance Efficiency
-   **ECMP with Transit Gateway:** When connecting a VPN to a Transit Gateway, you can use Equal-Cost Multi-Path (ECMP) routing to aggregate the bandwidth of multiple VPN tunnels, increasing total throughput.
-   **Variable Performance:** Performance is dependent on the quality and congestion of your internet connection. For consistent performance, [[DirectConnect]] is the preferred solution.

### 5. Cost Optimization
-   **Cost-Effective:** Generally lower cost than [[DirectConnect]], as it uses your existing internet connection.
-   **Pay-as-you-go:** Pricing is based on the hours the VPN connection is provisioned and the amount of data transferred out of AWS.
- Software applicance-based VPN connection over the internet

#### Pros
- supports wider range of VPN vendors, products and protocols
- Fully customer manged solution

#### Cons
- customer is responsible for implementing high availabilty for all endpoints

## IPSec
- also known as Site to Site VPN
- connect to a vpc from on premise/remote

### Virtual Private Gateway
- also known as VPN Gateway
- entrypoint to AWS [[VPC]] side of your VPN Connection

### VPN Tunnel
- encryted link where data can pass from the customer network to, or from aws

### Customer Gatway
- An AWS Resource that provides Information to AWS about your Customer Gateway device

### Customer Gateway Device
- Physical or Software
- On customer side (on premise/remote) to establish VPN connection


