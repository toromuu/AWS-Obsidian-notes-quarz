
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




A media company has created an AWS Direct Connect connection for migrating its flagship application to the AWS Cloud. The on-premises application writes hundreds of video files into a mounted NFS file system daily. Post-migration, the company will host the application on an Amazon EC2 instance with a mounted Amazon Elastic File System (Amazon EFS) file system. Before the migration cutover, the company must build a process that will replicate the newly created on-premises video files to the Amazon EFS file system.

Which of the following represents the MOST operationally efficient way to meet this requirement?

**Configure an AWS DataSync agent on the on-premises server that has access to the NFS file system. Transfer data over the AWS Direct Connect connection to an AWS PrivateLink interface VPC endpoint for Amazon EFS by using a private VIF. Set up an AWS DataSync scheduled task to send the video files to the Amazon EFS file system every 24 hours**

AWS DataSync is an online data transfer service that simplifies, automates, and accelerates copying large amounts of data between on-premises storage systems and AWS Storage services, as well as between AWS Storage services.

You can use AWS DataSync to migrate data located on-premises, at the edge, or in other clouds to Amazon S3, Amazon EFS, Amazon FSx for Windows File Server, Amazon FSx for Lustre, Amazon FSx for OpenZFS, and Amazon FSx for NetApp ONTAP.

AWS DataSync: 

![](https://d1.awsstatic.com/Digital%20Marketing/House/Editorial/products/DataSync/Product-Page-Diagram_AWS-DataSync_On-Premises-to-AWS%402x.8769b9dea1615c18ee0597b236946cbe0103b2da.png)

 via - [https://aws.amazon.com/datasync/](https://aws.amazon.com/datasync/)

To establish a private connection between your virtual private cloud (VPC) and the Amazon EFS API, you can create an interface VPC endpoint. You can also access the interface VPC endpoint from on-premises environments or other VPCs using AWS VPN, AWS Direct Connect, or VPC peering.

AWS Direct Connect provides three types of virtual interfaces: public, private, and transit.

AWS Direct Connect VIFs: 

![](https://assets-pt.media.datacumulus.com/aws-saa-pt/assets/pt2-q11-i1.jpg)

 via - [https://aws.amazon.com/premiumsupport/knowledge-center/public-private-interface-dx/](https://aws.amazon.com/premiumsupport/knowledge-center/public-private-interface-dx/)

For the given use case, you can send data over the Direct Connect connection to an AWS PrivateLink interface VPC endpoint for Amazon EFS by using a private VIF.

Using task scheduling in AWS DataSync, you can periodically execute a transfer task from your source storage system to the destination. You can use the DataSync scheduled task to send the video files to the Amazon EFS file system every 24 hours.