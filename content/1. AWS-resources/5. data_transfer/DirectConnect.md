![[Pasted image 20221031105646.png]]
# AWS Direct Connect

> [!NOTE] What is AWS Direct Connect?
> AWS Direct Connect is a cloud service solution that makes it easy to establish a **dedicated, private network connection** from your on-premises data center to AWS. This connection does **not** traverse the public internet.

**Core Problem Solved:** It provides a more consistent, reliable, and lower-latency network experience compared to internet-based connections like VPNs. It is ideal for workloads that require stable, high-bandwidth connectivity between on-premises environments and AWS.

---

## I. How Direct Connect Works

1.  **Physical Connection:** You establish a dedicated, private fiber-optic connection from your data center, office, or colocation environment to an AWS Direct Connect location.
2.  **Cross-Connect:** At the Direct Connect location, this cable is physically connected to the AWS network in a process called a cross-connect.
3.  **Virtual Interfaces (VIFs):** Once the physical connection is established, you create one or more logical connections called Virtual Interfaces (VIFs) to access AWS services.

![[Pasted image 20250724150010.png]]

---

## II. Key Concepts & Features

-   **Dedicated Connection:** A private, physical connection ensures that your data traffic is not competing with other internet traffic, leading to predictable performance.
-   **Connection Speeds:**
    -   **Dedicated Connections:** 1 Gbps, 10 Gbps, 100 Gbps.
    -   **Hosted Connections (via Partners):** 50 Mbps, 100 Mbps, 200 Mbps, 300 Mbps, 400 Mbps, 500 Mbps, 1 Gbps, 2 Gbps, 5 Gbps, 10 Gbps.
-   **Virtual Interfaces (VIFs):**
    -   **Private VIF:** Connects to a [[VPC]]. Allows access to private resources like [[EC2]] instances and [[RDS]] databases using their private IP addresses.
    -   **Public VIF:** Connects to public AWS services like [[S3]], [[DynamoDB]], and Glacier, using their public endpoints but still over the private Direct Connect link.
    -   **Transit VIF:** Connects to a Transit Gateway, enabling you to connect your on-premises network to multiple VPCs in a hub-and-spoke model.
-   **Link Aggregation Group (LAG):** You can bundle multiple Direct Connect connections at a single AWS Direct Connect location to increase bandwidth and provide redundancy.

---

## III. Direct Connect vs. Site-to-Site VPN

| Feature | AWS Direct Connect | AWS Site-to-Site VPN |
| :--- | :--- | :--- |
| **Connection Path** | Private, dedicated fiber connection | Over the public internet |
| **Performance** | Consistent, low latency, high bandwidth | Variable latency and bandwidth |
| **Security** | Inherently private. Data can be encrypted. | Encrypted by default (IPsec) |
| **Cost** | Higher setup and ongoing costs (port hours, data transfer) | Lower cost, primarily based on connection hours and data transfer |
| **Setup Time** | Can take weeks to months | Can be set up in minutes |

> [!TIP]
> - Use **Direct Connect** for critical production workloads requiring high, stable bandwidth and low latency.
> - Use **Site-to-Site VPN** for a quick, cost-effective, and secure connection for non-critical or lower-bandwidth needs, or as a backup to a Direct Connect link.

---

USE CASE 

The engineering team at an e-commerce company wants to establish a dedicated, encrypted, low latency, and high throughput connection between its data center and AWS Cloud. The engineering team has set aside sufficient time to account for the operational overhead of establishing this connection.

As a solutions architect, which of the following solutions would you recommend to the company?

**Use AWS Direct Connect plus virtual private network (VPN) to establish a connection between the data center and AWS Cloud**

AWS Direct Connect is a cloud service solution that makes it easy to establish a dedicated network connection from your premises to AWS. AWS Direct Connect lets you establish a dedicated network connection between your network and one of the AWS Direct Connect locations.

With AWS Direct Connect plus VPN, you can combine one or more AWS Direct Connect dedicated network connections with the Amazon VPC VPN. This combination provides an IPsec-encrypted private connection that also reduces network costs, increases bandwidth throughput, and provides a more consistent network experience than internet-based VPN connections.

This solution combines the AWS managed benefits of the VPN solution with low latency, increased bandwidth, more consistent benefits of the AWS Direct Connect solution, and an end-to-end, secure IPsec connection. Therefore, AWS Direct Connect plus VPN is the correct solution for this use-case.

AWS Direct Connect Plus VPN: 

![](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/images/image10.png)

 via - [https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-vpn.html](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-vpn.html)

Incorrect options:

**Use AWS site-to-site VPN to establish a connection between the data center and AWS Cloud** - AWS Site-to-Site VPN enables you to securely connect your on-premises network or branch office site to your Amazon Virtual Private Cloud (Amazon VPC). A VPC VPN Connection utilizes IPSec to establish encrypted network connectivity between your intranet and Amazon VPC over the Internet. VPN Connections are a good solution if you have an immediate need, have low to modest bandwidth requirements, and can tolerate the inherent variability in Internet-based connectivity. However, Site-to-site VPN cannot provide low latency and high throughput connection, therefore this option is ruled out.

**Use AWS Transit Gateway to establish a connection between the data center and AWS Cloud** - AWS Transit Gateway is a network transit hub that you can use to interconnect your virtual private clouds (VPC) and on-premises networks. AWS Transit Gateway by itself cannot establish a low latency and high throughput connection between a data center and AWS Cloud. Hence this option is incorrect.

**Use AWS Direct Connect to establish a connection between the data center and AWS Cloud** - AWS Direct Connect by itself cannot provide an encrypted connection between a data center and AWS Cloud, so this option is ruled out.

References:

[https://aws.amazon.com/directconnect/](https://aws.amazon.com/directconnect/)

[https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-plus-vpn-network-to-amazon.html](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-plus-vpn-network-to-amazon.html)



## IV. Well-Architected Framework Perspective

### 1. Operational Excellence
-   **Predictable Performance:** Simplifies network planning and operations by providing a consistent network experience.
-   **Monitoring:** Integrates with CloudWatch to monitor connection state, data throughput, and errors.

### 2. Security
-   **Private Network:** Data does not traverse the public internet, reducing exposure to external threats.
-   **MACsec Encryption:** For 10Gbps and 100Gbps dedicated connections, you can enable MACsec (802.1AE) for point-to-point encryption at the physical layer.

### 3. Reliability
-   **High Availability:** You can achieve high availability by provisioning a second, redundant Direct Connect connection at a different Direct Connect location. This is a common design pattern for critical workloads.
-   **SLA:** AWS provides a Service Level Agreement for Direct Connect, guaranteeing a certain level of availability.

### 4. Performance Efficiency
-   **High Throughput & Low Latency:** The dedicated nature of the connection provides superior performance compared to internet-based alternatives.
-   **LAG:** Allows for scaling bandwidth by aggregating multiple connections.

### 5. Cost Optimization
-   **Reduced Data Transfer Costs:** Data transfer out of AWS over a Direct Connect connection is charged at a lower rate than data transfer over the internet.
-   **Predictable Billing:** While the initial setup cost is high, the data transfer costs are predictable and can be more economical for high-volume traffic.